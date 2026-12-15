# 用 GPIO 控制 LED

假设现在要把 LED 驱动移到另一款芯片上。灯仍然接在一根 GPIO 引脚上，但寄存器地址、位号和引脚配置方式都变了。能不能让驱动只做申请线路、设为输出、切换亮灭这三件事？

## 1. 谁负责选引脚，谁负责写寄存器

Linux 把各类 GPIO 控制器的共同操作整理成一套接口，叫 **GPIO 子系统**。芯片对应的控制器驱动负责[读写寄存器](02_基于寄存器的LED驱动.md)，LED 驱动作为线路的使用者，通过这套接口申请并操作一根线。

**pinctrl** 是 pin control 的缩写，指内核的引脚控制子系统。它负责选择引脚的复用功能，也可以设置引脚的电气特性。例如引脚接成输入时是否启用内部上拉，作为输出时采用多大的驱动能力。选择 GPIO 功能之后，再由 GPIO 接口指定这一路是输入还是输出。

### 设备树里为什么要写两处配置

沿用[设备树](04_驱动如何使用设备树.md)里的 `status-led`。下面是同一个节点补上引脚配置后的写法。第一段放在对应的 i.MX 引脚控制器节点内，第二段放在根节点内。

第一段定义引脚组。`pinctrl_led` 是引用它的标签，`ledgrp` 是节点名。`fsl,pins` 是这类 i.MX 引脚控制器约定的属性。每组配置的前一部分用芯片头文件里的宏表示引脚和功能，后一部分给出电气配置值。

`MX6UL_PAD_GPIO1_IO03__GPIO1_IO03` 中，`PAD` 后面是芯片引脚名，双下划线后面是选中的功能。这里二者同名，因为恰好选择了这个引脚的 GPIO 功能。`0x10b0` 则把多项电气设置编码在一起，不能把这个值当成 GPIO 编号，也不能直接搬到另一款芯片上。

```dts
pinctrl_led: ledgrp {
    fsl,pins = <MX6UL_PAD_GPIO1_IO03__GPIO1_IO03 0x10b0>;
};
```

```dts
status_led: status-led {
    compatible = "demo,status-led";
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_led>;
    led-gpios = <&gpio1 3 GPIO_ACTIVE_LOW>;
    status = "okay";
};
```

- `pinctrl-names` 按顺序给引脚状态取名。`default` 排在第 0 项，就到 `pinctrl-0` 找配置。这里引用的 `pinctrl_led` 选中了 GPIO 功能。
- `led-gpios` 描述 LED 用哪一路。这里的 3 是 GPIO1 控制器内部的线路编号，和 `pinctrl-0` 的 0 无关。
- 正常按平台设备绑定时，内核可以在进入 `probe()` 前应用默认引脚状态。自己按路径找到节点，只能说明能读到这些属性。

旧工程里也可能把节点写成 `/gpioled`，把属性叫作 `led-gpio`。按路径和属性名查找时，代码必须与实际 DTS 一致。本文统一使用 `/status-led` 和 `led-gpios`。自定义的 `compatible` 也要和平台驱动的匹配表同步。

## 2. 先分清线路编号、描述符和逻辑值

整数编号接口用一个数标识一条线路。`gpio` 是内核使用的线路编号，不一定等于设备树中控制器内部的 3。给 `gpio_set_value(gpio, level)` 传入的 `level` 是实际电平。

描述符接口使用 `struct gpio_desc *`。这是指向内核所管理的一条 GPIO 线路的指针。它关联着控制器、具体线路和有效电平等信息。变量常取名 `desc` 或 `line`，驱动通过 `gpiod_` 开头的函数操作它，不用自己访问描述符内部的成员。

**逻辑值**表示希望设备是否生效。对 LED，1 表示亮，0 表示灭。**原始值**表示要输出的实际电平。接线极性决定这两种值是否相反。下面假设控制器就在处理器芯片内部，可以直接访问。

```c
gpio_set_value(gpio, 0);    /* 整数编号接口，给引脚输出低电平 */
gpiod_set_value(desc, 1);   /* 描述符接口，让这条低有效线路生效 */
```

两行代码都能让同一盏低有效的灯亮起来。两种方式选一种即可。

| 接线 | 想让灯怎样 | 引脚需要的电平 | `gpio_set_value`  的参数 | `gpiod_set_value` 的参数 |
| --- | :-: | :-: | :-: | :-: |
| 低有效 | 亮 | 低 | 0 | 1 |
| 低有效 | 灭 | 高 | 1 | 0 |
| 高有效 | 亮 | 高 | 1 | 1 |
| 高有效 | 灭 | 低 | 0 | 0 |

`gpiod_set_value()` 按逻辑值操作。名字里带 `raw` 的 `gpiod_set_raw_value(desc, level)` 会直接设置原始电平，跳过极性换算。两者均无返回值。描述符已经记录低有效时，调用逻辑值接口前再写一次 `!on`，效果就会反过来。

## 3. 用描述符申请线路，让灯从熄灭开始

现在要把设备树里的 `led-gpios` 变成驱动可以使用的 `line`，并且在切换到输出的那一刻就让灯保持熄灭。下面这个函数可以在申请线路时一并设置方向和初始状态。

### devm_gpiod_get

```c
devm_gpiod_get(dev, con_id, flags)
```

- `dev` 指明正在初始化哪个设备。内核从这个设备的配置中查找线路。
- `con_id` 传 `"led"` 时，对应属性 `led-gpios`。`flags` 指定方向和初始状态。`GPIOD_OUT_LOW` 的初始**逻辑值为 0**，所以低有效 LED 得到高电平，保持熄灭。反过来，`GPIOD_OUT_HIGH` 把初始逻辑值设为 1，`GPIOD_IN` 则将线路设为输入。
- 成功返回描述符，已经完成线路申请和方向设置。失败时沿用[错误指针的处理方式](03_字符设备注册流程.md)，把原来的错误码返回给内核。

下面是 `probe()` 中准备 LED 的部分。`led` 指向为当前设备准备好的私有结构体，其中有成员 `struct gpio_desc *line`。假设后续的写回调也能通过 `filp->private_data` 取得这个结构体。

```c
led->line = devm_gpiod_get(&pdev->dev, "led", GPIOD_OUT_LOW);
if (IS_ERR(led->line))
    return PTR_ERR(led->line);
```

这里的 `devm_` 和[设备树篇](04_驱动如何使用设备树.md)中的资源管理规则相同，解绑前仍需让所有使用这根线的操作停止。

## 4. 写入时该用哪个函数

处理器内部的控制器一般可以直接操作。若 GPIO 来自外接扩展芯片，可能需要先经 I²C 这样的串行通信总线把命令发过去。传输期间线程可能要睡眠等待。选接口时要看两件事，控制器是否需要等待，当前这段代码是否允许等待。

### gpiod_cansleep

```c
int gpiod_cansleep(const struct gpio_desc *desc);
```

传入已经取得的描述符，非零表示访问可能睡眠，0 表示可以直接访问。普通写回调允许等待，可以统一用下面带 `_cansleep` 的接口。后面会遇到不允许等待的定时器回调，那时就要事先检查线路是否支持直接访问。

### gpiod_set_value_cansleep

```c
gpiod_set_value_cansleep(led->line, cmd);
```

第一个参数是已取得的描述符，第二个是逻辑值，函数无返回值。按[第三篇](03_字符设备注册流程.md)的写法，在 `.open` 里把设备指针存进 `filp->private_data`。写回调先用 `struct demo_dev *led = filp->private_data;` 取回设备，再按[第一篇](01_字符设备驱动基础.md)检查长度、拷贝结果和命令值。检查通过后执行上面这行，`cmd` 就能控制灯。这里假设已给 `struct demo_dev` 增加 `line` 成员。

### gpiod_set_value

```c
void gpiod_set_value(struct gpio_desc *desc, int value);
```

用 GPIO 描述符设置线路的有效状态，声明见 `<linux/gpio/consumer.h>`。`desc` 是已取得的 GPIO 描述符，`value` 为 1 表示有效、0 表示无效，函数无返回值。

例如对低电平点亮的 LED，`gpiod_set_value(desc, 1)` 表示点亮，GPIO 子系统会按描述符记录的极性换算成低电平。适用于可以直接访问的控制器。

## 5. 读旧驱动时，怎样看懂整数编号写法

旧代码经常把取编号、申请、设方向分成三次调用。下面的 `np` 指向同一个设备节点，`led->gpio` 是 `int`，`led->active_low` 是 `bool`。这个例子也能适应接线极性改变。

### 先取出编号和标志

`enum of_gpio_flags` 是内核用来表示设备树 GPIO 标志的枚举类型。标志把多项开关信息放在同一个整数的不同位里。DTS 文件用 `GPIO_ACTIVE_LOW` 描述接线，读进 C 代码后用 `OF_GPIO_ACTIVE_LOW` 检查返回的标志中对应的那一位。`!!x` 连续做两次逻辑非，把零变成 0，非零变成 1。

#### of_get_named_gpio

```c
int of_get_named_gpio(struct device_node *np, const char *propname, int index);
```

从设备树属性中取得内核使用的整数 GPIO 编号。

- `np` 是设备节点，`propname` 是属性名，`index` 表示从该属性取第几路，从 0 开始。
- 例如 `of_get_named_gpio(node, "led-gpios", 0)` 选中完整的第一项 `<&gpio1 3 GPIO_ACTIVE_LOW>`。函数找到 GPIO1 控制器，再把它的第 3 路换算成内核的 GPIO 编号。
- 成功返回非负编号，编号 0 也有效。失败返回负错误码。如果控制器尚未注册，原样返回 `-EPROBE_DEFER`。

#### of_get_named_gpio_flags

```c
int of_get_named_gpio_flags(struct device_node *np, const char *propname,
                            int index, enum of_gpio_flags *flags);
```

取得 GPIO 编号，同时读出设备树给这一路 GPIO 设置的标志。

`np`、`propname`、`index` 分别指定节点、属性名和属性中的第几路。`flags` 指向接收标志的变量。成功时返回 GPIO 编号并写入标志，失败返回负错误码。比如读取上面的 `led-gpios`，用 `flags & OF_GPIO_ACTIVE_LOW` 判断出 LED 在低电平时点亮。

#### of_gpio_named_count

```c
int of_gpio_named_count(struct device_node *np, const char *propname);
```

统计指定属性中列了几路 GPIO。`np` 是节点，`propname` 是属性名。例如本例 `of_gpio_named_count(node, "led-gpios")` 返回 1。属性不存在或格式错误时返回负错误码。

#### of_gpio_count

```c
int of_gpio_count(struct device_node *np);
```

统计节点 `np` 的 `gpios` 属性里有几路 GPIO。它固定读取名为 `gpios` 的属性，成功返回项数，失败返回负错误码。这里使用自定义名字 `led-gpios`，要用上面的 `of_gpio_named_count()`。

### 再申请线路和设置方向

以下整数编号接口见 `<linux/gpio.h>`。

#### gpio_request

```c
int gpio_request(unsigned gpio, const char *label);
```

请内核把一路 GPIO 留给当前驱动使用。`gpio` 是内核的 GPIO 编号，`label` 是便于调试的使用者名称，例如 `"gpioled"`。

成功返回 0，之后才设置方向、读写该引脚。失败返回负错误码，例如这一路已被其他设备申请时可返回 `-EBUSY`。

#### gpio_free

```c
void gpio_free(unsigned gpio);
```

归还已经申请成功的一路 GPIO。`gpio` 要填先前传给 `gpio_request()` 的编号。函数无返回值，通常在驱动退出或后续初始化失败时调用。

#### gpio_direction_input

```c
int gpio_direction_input(unsigned gpio);
```

把编号为 `gpio` 的线路设成输入，让控制器读取外部送来的电平。例如按键接入的 GPIO 设为输入。成功返回 0，失败返回负错误码。

#### gpio_direction_output

```c
int gpio_direction_output(unsigned gpio, int value);
```

把编号为 `gpio` 的线路设成输出，并设定刚切换到输出时的电平。

`value` 为初始电平，0 表示低，1 表示高。本例的 LED 在高电平下熄灭，所以用 `gpio_direction_output(gpio, 1)` 让它从熄灭开始。成功返回 0，失败返回负错误码。

### 读取和输出电平

旧接口传入的是整数编号，下面几项读写的都是原始电平。写回调所在的线程可以睡眠时，可以直接使用带 `_cansleep` 的版本。

#### gpio_get_value

```c
int gpio_get_value(unsigned gpio);
```

读取编号为 `gpio` 的引脚电平。返回 0 表示低电平，正值表示高电平。这里读的是原始电平，不会按低有效标志取反。

#### gpio_set_value

```c
void gpio_set_value(unsigned gpio, int value);
```

给已配置为输出的 GPIO 设置电平。`gpio` 是线路编号，`value` 为 0 时输出低电平，为 1 时输出高电平。无返回值。

使用整数 GPIO 接口时，由 LED 驱动根据接线换算电平。例如低电平点亮的 LED，用 `gpio_set_value(gpio, 0)` 点亮，用 `gpio_set_value(gpio, 1)` 熄灭。

#### gpio_cansleep

```c
int gpio_cansleep(unsigned gpio);
```

判断访问编号为 `gpio` 的线路时是否可能需要等待。例如 GPIO 接在 I²C 扩展芯片上，读写要等待一次 I²C 传输。返回非零时使用下面带 `_cansleep` 的接口，返回 0 时可以直接用 `gpio_get_value()` 或 `gpio_set_value()`。

#### gpio_get_value_cansleep

```c
int gpio_get_value_cansleep(unsigned gpio);
```

读取编号为 `gpio` 的线路电平，适用于访问过程可能等待的控制器。读到低电平返回 0，读到高电平返回正值。应在允许线程等待的地方调用，例如应用触发的 `.read`。

#### gpio_set_value_cansleep

```c
void gpio_set_value_cansleep(unsigned gpio, int value);
```

设置可能需要等待才能访问的 GPIO 电平。`gpio` 为线路编号，`value` 为要输出的实际电平，0 为低，1 为高，无返回值。应在允许线程等待的地方调用，例如应用触发的 `.write`。

### 串起来看一次初始化和写入

假设 `gpio` 和 `active_low` 是设备结构体的两个成员，`ret` 保存每次调用的返回值。先看失败分支，只有已经申请成功的 GPIO 才需要归还。

```c
enum of_gpio_flags flags;
int ret;

led->gpio = of_get_named_gpio_flags(np, "led-gpios", 0, &flags);
if (led->gpio < 0)
    return led->gpio;
led->active_low = !!(flags & OF_GPIO_ACTIVE_LOW);

ret = gpio_request(led->gpio, "status-led");
if (ret)
    return ret;

ret = gpio_direction_output(led->gpio, led->active_low ? 1 : 0);
if (ret) {
    gpio_free(led->gpio);
    return ret;
}
```

初始要灭灯，低有效就输出 1，高有效就输出 0。后续写入时也要做同样的换算。

```c
int level = led->active_low ? !cmd : cmd;
gpio_set_value_cansleep(led->gpio, level);
```

这里手工申请了 GPIO，后续注册字符设备失败或驱动退出时要自己调用 `gpio_free()`。同一路不要再用描述符接口申请第二次。

## 写成功了，灯却没有按预期变化

- **申请时报 `-EBUSY`**。检查板上是否已有 `gpio-leds` 或其他驱动申请了这一路。要先确认谁应该使用这根线。
- **开和关正好相反**。按开头的表核对接线、设备树极性和写入函数。尤其检查是否在逻辑值接口前又取反了一次。
- **引脚电平始终不变**。核对实际运行的设备树、引脚复用、线路编号和方向。如果电平已经变化，再检查 LED 的接法和供电。

`gpio-leds` 是内核已有的通用 GPIO 指示灯驱动。普通指示灯也可以交给它管理，通过 `/sys/class/leds/` 下的亮度接口控制。这里保留自定义写回调，便于观察应用命令怎样变成引脚电平。
