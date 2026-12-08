# 用 GPIO 控制 LED

以 I.MX6U-ALPHA 开发板、Linux 4.1.15 为例，LED 接在 `GPIO1_IO03`，低电平点亮。pinctrl 选择引脚的 GPIO 功能，LED 驱动用 `gpio_direction_output()` 设置输出方向，再用 `gpio_set_value()` 切换电平。GPIO1 控制器驱动负责写入寄存器。

## pinctrl 和 GPIO 各管什么

- **pinctrl 选引脚的功能。** 一个引脚可能既能用作 GPIO，也能用作 UART。复用就是选择在芯片内部把这个引脚接到哪个模块。引脚的上拉、下拉和驱动能力也可由 pinctrl 设置。
- **GPIO 子系统控制选好的线路。** 申请线路后可设为输入或输出。设为输出时可以给出高低电平，接在引脚上的 LED 会随电平变化。

## 设备树怎样描述 LED 用的引脚

### 配置引脚组

在板级 DTS 的 IOMUXC 引脚配置中，添加标签为 `pinctrl_led` 的引脚组。IOMUXC 是芯片内控制引脚功能和电气属性的模块。

```dts
pinctrl_led: ledgrp {
    fsl,pins = <MX6UL_PAD_GPIO1_IO03__GPIO1_IO03 0x10b0>;
};
```

`pinctrl_led` 是后面引用这组配置用的标签。宏 `MX6UL_PAD_GPIO1_IO03__GPIO1_IO03` 选择 `GPIO1_IO03` 的 GPIO 功能，后面的 `0x10b0` 给出引脚电气配置。当内核应用这一组配置时，i.MX 的 pinctrl 驱动会把这些设置写入 IOMUXC 寄存器。

### 在设备节点中引用引脚

```dts
gpioled {
    compatible = "atkalpha-gpioled";
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_led>;
    led-gpio = <&gpio1 3 GPIO_ACTIVE_LOW>;
    status = "okay";
};
```

- `pinctrl-names` 的第一个名字是 `"default"`，所以 `pinctrl-0` 给出的配置是默认要应用的。`&pinctrl_led` 指向上一段的引脚组。当内核把设备交给对应驱动时，会在调用设备初始化回调 `.probe` 前应用默认配置。
- 简单说，`pinctrl-names` 就是按顺序给各个引脚状态（`pinctrl-0`、`pinctrl-1`等等）取名，而`pinctrl-0`这些就是指定每个状态要对应用什么配置。
- `led-gpio` 告诉驱动 LED 接在哪里。`&gpio1` 表示 GPIO1 控制器，`3` 表示控制器内编号为 3 的那一路，`GPIO_ACTIVE_LOW` 表示引脚为低电平时亮灯。驱动要用同一个属性名 `"led-gpio"` 读取这三项。

## 从设备树取得 GPIO

接口见 `<linux/of_gpio.h>`。下面的 `node` 是 `/gpioled` 对应的 `struct device_node *`，初始化时可按路径查找它。读取 `led-gpio = <&gpio1 3 GPIO_ACTIVE_LOW>` 后，保存 GPIO 编号，归还查找取得的节点引用。

### of_get_named_gpio

```c
int of_get_named_gpio(struct device_node *np, const char *propname, int index);
```

从设备树属性中取得内核使用的整数 GPIO 编号。

- `np` 是设备节点，`propname` 是属性名，`index` 表示从该属性取第几路，从 0 开始。
- 例如 `of_get_named_gpio(node, "led-gpio", 0)` 选中完整的第一项 `<&gpio1 3 GPIO_ACTIVE_LOW>`。函数找到 GPIO1 控制器，再把它的第 3 路换算成内核的 GPIO 编号。
- 成功返回非负编号，编号 0 也有效。失败返回负错误码。如果控制器尚未注册，可能返回 `-EPROBE_DEFER`。平台驱动可从 `.probe` 原样返回该错误码，让内核稍后重试。

### of_get_named_gpio_flags

```c
int of_get_named_gpio_flags(struct device_node *np, const char *propname,
                            int index, enum of_gpio_flags *flags);
```

取得 GPIO 编号，同时读出设备树给这一路 GPIO 设置的标志。

`np`、`propname`、`index` 分别指定节点、属性名和属性中的第几路。`flags` 指向接收标志的变量。成功时返回 GPIO 编号并写入标志，失败返回负错误码。比如读取上面的 `led-gpio`，用 `flags & OF_GPIO_ACTIVE_LOW` 判断出 LED 在低电平时点亮。

### of_gpio_named_count

```c
int of_gpio_named_count(struct device_node *np, const char *propname);
```

统计指定属性中列了几路 GPIO。`np` 是节点，`propname` 是属性名。例如本例 `of_gpio_named_count(node, "led-gpio")` 返回 1。属性不存在或格式错误时返回负错误码。

### of_gpio_count

```c
int of_gpio_count(struct device_node *np);
```

统计节点 `np` 的 `gpios` 属性里有几路 GPIO。它固定读取名为 `gpios` 的属性，成功返回项数，失败返回负错误码。这里使用自定义名字 `led-gpio`，要用上面的 `of_gpio_named_count()`。

## 申请 GPIO 和设置方向

以下整数编号接口见 `<linux/gpio.h>`。

### gpio_request

```c
int gpio_request(unsigned gpio, const char *label);
```

请内核把一路 GPIO 留给当前驱动使用。`gpio` 是内核的 GPIO 编号，`label` 是便于调试的使用者名称，例如 `"gpioled"`。

成功返回 0，之后才设置方向、读写该引脚。失败返回负错误码，例如这一路已被其他设备申请时可返回 `-EBUSY`。

### gpio_free

```c
void gpio_free(unsigned gpio);
```

归还已经申请成功的一路 GPIO。`gpio` 要填先前传给 `gpio_request()` 的编号。函数无返回值，通常在驱动退出或后续初始化失败时调用。

### gpio_direction_input

```c
int gpio_direction_input(unsigned gpio);
```

把编号为 `gpio` 的线路设成输入，让控制器读取外部送来的电平。例如按键接入的 GPIO 设为输入。成功返回 0，失败返回负错误码。

### gpio_direction_output

```c
int gpio_direction_output(unsigned gpio, int value);
```

把编号为 `gpio` 的线路设成输出，并设定刚切换到输出时的电平。

`value` 为初始电平，0 表示低，1 表示高。ALPHA 板的 LED 在高电平下熄灭，所以用 `gpio_direction_output(gpio, 1)` 让它从熄灭开始。成功返回 0，失败返回负错误码。

## 读取和输出电平

### gpio_get_value

```c
int gpio_get_value(unsigned gpio);
```

读取编号为 `gpio` 的引脚电平。返回 0 表示低电平，正值表示高电平。这是引脚上的实际电平。

### gpio_set_value

```c
void gpio_set_value(unsigned gpio, int value);
```

给已配置为输出的 GPIO 设置电平。`gpio` 是线路编号，`value` 为 0 时输出低电平，为 1 时输出高电平。无返回值。

使用整数 GPIO 接口时，由 LED 驱动根据接线换算电平。例如低电平点亮的 LED，用 `gpio_set_value(gpio, 0)` 点亮，用 `gpio_set_value(gpio, 1)` 熄灭。

### gpio_cansleep

```c
int gpio_cansleep(unsigned gpio);
```

判断访问编号为 `gpio` 的线路时是否可能需要等待。例如 GPIO 接在 I²C 扩展芯片上，读写要等待一次 I²C 传输。返回非零时使用下面带 `_cansleep` 的接口，返回 0 时可以直接用 `gpio_get_value()` 或 `gpio_set_value()`。

### gpio_get_value_cansleep

```c
int gpio_get_value_cansleep(unsigned gpio);
```

读取编号为 `gpio` 的线路电平，适用于访问过程可能等待的控制器。读到低电平返回 0，读到高电平返回正值。应在允许线程等待的地方调用，例如应用触发的 `.read`。

### gpio_set_value_cansleep

```c
void gpio_set_value_cansleep(unsigned gpio, int value);
```

设置可能需要等待才能访问的 GPIO 电平。`gpio` 为线路编号，`value` 为要输出的实际电平，0 为低，1 为高，无返回值。应在允许线程等待的地方调用，例如应用触发的 `.write`。

### gpiod_set_value

```c
void gpiod_set_value(struct gpio_desc *desc, int value);
```

用 GPIO 描述符设置线路的有效状态，声明见 `<linux/gpio/consumer.h>`。`desc` 是已取得的 GPIO 描述符，`value` 为 1 表示有效、0 表示无效，函数无返回值。

例如对低电平点亮的 LED，`gpiod_set_value(desc, 1)` 表示点亮，GPIO 子系统会按描述符记录的极性换算成低电平。适用于可以直接访问的控制器。

## LED 亮灭流程

1. 从 `/gpioled` 读出线路编号和有效电平，用 `gpio_request()` 申请线路，再用 `gpio_direction_output(gpio, 1)` 把 LED 初始化为熄灭。如果设置方向失败，调用 `gpio_free(gpio)` 归还线路。通过 `of_find_node_by_path()` 得到的节点在读完属性后就可以 `of_node_put()`。
2. `.write` 检查请求长度，用 `copy_from_user()` 把一字节命令拷入内核。拷贝成功、命令值为 0 或 1 时才操作 GPIO。命令字节 `1` 表示点亮 LED。由于板上接的是低电平点亮的 LED，驱动调用 `gpio_set_value(gpio, 0)`，GPIO1 控制器驱动把输出寄存器的第 3 位清零。
3. 退出时调用 `gpio_free()` 释放 GPIO。
4. 上板时先用 `ls /proc/device-tree/gpioled` 确认正在使用的设备树里有这个节点。如果 `gpio_request()` 返回 `-EBUSY`，检查其他设备是否已申请 GPIO1 的第 3 路。例如板级 DTS 中若有触摸屏控制器 TSC 也使用 `GPIO1_IO03`，应根据实际接线解决引脚冲突。若申请成功但 LED 没按命令变化，再检查引脚是否切到了 GPIO 功能，以及开灯时驱动是否真的输出低电平。
