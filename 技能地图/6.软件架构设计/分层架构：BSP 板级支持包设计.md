

BSP 要交付的是一个**状态明确、资源归属明确、可以交给驱动使用的硬件实例**。以 SPI NOR 为例，上一课的 HAL 定义一次 SPI 事务何时完成。本课的 BSP 决定这个实例接到哪个控制器、哪根线是片选、何时允许引脚驱动，以及初始化失败后板子停在哪个电气状态。

本课沿用 **STM32F407、C11 和上一课的 `spi_t` 接口**。A/B 版接线、板型编码和启动预算为教学配置。寄存器实现依据 STM32F407 的外设行为，代码与时间预算尚未经过目标板编译及波形验证。

## 1. 学习目标

|层级|本课能力产出|
|---|---|
|**理解**|根据原理图和启动链，确定板型识别、引脚复用、时钟、电源和外设实例装配的责任边界|
|**掌握**|用静态板型描述和有界初始化流程支持两版电路，保证未知板型安全停留、初始化失败可回退|
|**精通**|从复位入口、RCC、GPIO 输出锁存器和电源波形定位冷启动毛刺、总线反灌、定时器倍率错误和 IRQ 过早进入|
|**能够设计**|为多板型产品定义启动、运行、休眠与恢复契约，并建立可执行的资源冲突检查和板级验收项|

## 2. 前置要求

### 知识要求

- 熟悉 Cortex-M 的向量表、复位流程、启动文件、链接布局和 NVIC。
- 理解 STM32 GPIO 的 `MODER`、`ODR`、`BSRR`、`AFR`，以及 RCC 的外设时钟门控。
- 理解电源使能、PGOOD、上拉、掉电反灌和跨电压域信号约束。
- 熟悉上一课 `spi_t` 的事务预算、单所有者和显式恢复语义。

### 技能要求

- 能把原理图、电源树和器件时序要求整理成引脚及资源清单。
- 能用示波器测量模拟电源与数字信号的相对时序，用逻辑分析仪解码 SPI 首帧。
- 能查看 ELF、map 和反汇编，确认启动顺序、段布局与 MMIO 访问。

## 3. 技术概述

**BSP 将 PCB 连接关系、器件装配信息和板级时序约束转化为软件配置及初始化流程。** 同一个 SPI 控制器驱动可服务多块板。每块板的片选、电源域、接线和外设组合由各自的 BSP 装配。

|层级|主要责任|SPI NOR 示例|
|---|---|---|
|启动代码|建立 C 运行环境，按工程约定设置向量表和早期 CPU 状态|启动文件负责 `.data` 与 `.bss`，链接脚本决定装载及运行地址|
|SoC 支持层|实现片上资源操作与时钟计算|SPI1 时钟门控、TIM2 计数、SPI 状态机|
|**BSP**|描述板型、接线、电源域和初始化顺序，装配实例|选择 PA4 或 PB0 作为 CS，等待外置 Flash 供电有效|
|HAL|定义硬件能力、调用上下文、完成条件、错误与超时|向上提供 `spi_transfer()`|
|设备驱动|实现器件命令、状态与恢复流程|读取 JEDEC ID、检查 WIP、管理擦写|
|系统服务|决定启动降级、业务重试和故障上报|存储不可用时按产品策略启动|

常见实现有**构建期固定板型、运行期板型描述表、设备树或生成式配置**。三者都需要显式表达电源和时序依赖。原理图中的连接关系可以配置化，等 PGOOD、控制引脚驱动和失败回退仍要有执行语义。

## 4. 核心特性横向对比

|维度|构建期固定 BSP|单镜像与 C 板型描述表|设备树或生成式 BSP|
|---|---|---|---|
|绑定时机|编译与链接|早期启动识别后|由框架及产物格式决定|
|典型规模|一种板或少量独立镜像|同 SoC 的兼容 PCB 修订|设备、引脚组和依赖较多的平台|
|未知板型处理|依赖烧录及镜像匹配流程|显式拒绝板型并维持默认态|依赖平台匹配和绑定校验|
|资源冲突检查|构建规则或断言|生成检查，覆盖每个描述表项|绑定规则辅助检查，电气约束仍需板级验证|
|启动开销|直接装配|增加识别及表查找|可生成静态对象，也可运行时解析|
|主要维护成本|板型与镜像组合增多|识别路径和兼容矩阵|模式定义、生成链和框架约束|

**单镜像支持多板的前提是所有兼容板型共有一条安全识别路径。** 如果同一引脚在两版电路上需要相反的输出才能维持安全态，应在硬件设计或镜像发布阶段解决冲突。

## 5. 底层原理与功能特性深度解析

### 5.1 复位边界与板型描述

本课采用以下接线。A/B 两版共享识别方式、SPI1 引脚组及电源控制，仅 CS 不同。

|板级资源|Rev A|Rev B|电气前提|
|---|---|---|---|
|板型识别|PC0/PC1 读到 `01b`|PC0/PC1 读到 `10b`|外部电阻定义电平，`00b` 与 `11b` 保留|
|SPI1|PA5/PA6/PA7，AF5|同左|对未上电器件保持 MCU 引脚高阻|
|NOR CS|PA4，低有效|PB0，低有效|外部上拉接到 NOR 的受控电源域|
|NOR 电源使能|PB1，高有效|同左|外部下拉保证 MCU 复位时关电|
|PGOOD|PB2，高有效|同左|关电时读到低，输出电平与 MCU 输入兼容|

从上电到第一条固件指令存在硬件窗口。外部电阻建立这个阶段的安全态。固件接管后，**先写 `BSRR` 预装输出锁存器，再把 `MODER` 切成输出**。顺序颠倒时，旧的 ODR 电平可能短暂出现在引脚上。`BSRR` 单次写入可避免对 ODR 做读改写，`MODER` 和 `AFR` 的读改写仍由 BSP 在启动期独占执行。

启动汇编可能在 C 运行环境就绪之前调用 `SystemInit()`，也可能采用其他顺序。**依赖已初始化静态对象的 `board_init()` 放在 C 运行环境就绪之后。** 板上还应单独验证调试器复位、系统复位以及引导程序跳转，因为这些入口可能保留不同的外设状态。本课代码入口按硬件复位后的 GPIO 状态设计。无复位跳转需由交接协议先把相关资源带到该入口要求的状态。 [STM32F4 RM0090 参考手册](https://www.st.com/resource/en/reference_manual/dm00031020.pdf)

```
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include "stm32f407xx.h"
#include "spi_hal.h"

typedef struct {
    GPIO_TypeDef *port;
    uint8_t bit;                        /* 静态板级表限定为 0..15 */
} pin_t;

typedef struct {
    uint8_t strap_code;
    pin_t nor_cs;
} board_desc_t;

static const board_desc_t boards[] = {
    { .strap_code = 1u, .nor_cs = { GPIOA, 4u } },
    { .strap_code = 2u, .nor_cs = { GPIOB, 0u } }
};

static const pin_t nor_en = { GPIOB, 1u };
static const pin_t nor_pgood = { GPIOB, 2u };

static void gpio_mode(pin_t pin, uint32_t mode)
{
    uint32_t shift = 2u * pin.bit;
    pin.port->MODER = (pin.port->MODER & ~(3u << shift)) | (mode << shift);
}

static void gpio_no_pull(pin_t pin)
{
    pin.port->PUPDR &= ~(3u << (2u * pin.bit));
}

static void gpio_input(pin_t pin)
{
    gpio_mode(pin, 0u);
    gpio_no_pull(pin);
}

static void gpio_write(pin_t pin, bool high)
{
    uint32_t mask = UINT32_C(1) << pin.bit;
    pin.port->BSRR = high ? mask : (mask << 16);
}

static void gpio_output(pin_t pin, bool initial_high)
{
    gpio_write(pin, initial_high);
    pin.port->OTYPER &= ~(1u << pin.bit);
    pin.port->OSPEEDR &= ~(3u << (2u * pin.bit));
    gpio_no_pull(pin);
    gpio_mode(pin, 1u);                  /* 最后使能引脚驱动 */
}

static bool gpio_read(pin_t pin)
{
    return (pin.port->IDR & (1u << pin.bit)) != 0u;
}

static const board_desc_t *board_lookup(void)
{
    gpio_input((pin_t){ GPIOC, 0u });
    gpio_input((pin_t){ GPIOC, 1u });

    uint32_t code = GPIOC->IDR & 3u;
    for (size_t i = 0; i < sizeof boards / sizeof boards[0]; ++i) {
        if (boards[i].strap_code == code) {
            return &boards[i];
        }
    }
    return NULL;
}
```

此处绑带在启动时已由外部电路稳定。若板型来自 ADC 电阻编码，量产设计需为容差、温漂、供电变化和采样误差设置判定窗口，并保留非法区间。若板型来自 EEPROM，读 EEPROM 所需的电源和引脚组本身必须是各板型共有的早期资源。

### 5.2 时钟契约与独立超时

本课使用上一课的时钟点 **HCLK 168 MHz、PCLK1 42 MHz、PCLK2 84 MHz**。STM32F407 的 APB1 分频大于 1 时，TIM2 输入时钟为 `2 × PCLK1`，即 **84 MHz**。配置 `PSC = 83` 后得到 **1 MHz** 计数。

`board_init()` 接收由 SoC 时钟层根据**已生效的时钟配置**计算出的频率。时钟层应根据 `RCC_CFGR.SWS` 确认当前系统时钟源，并按实际分频及 PLL 配置计算频率。内部寄存器只能确认 MCU 对输入频率的配置假设。PCB 的 HSE 频率仍来自板级规格，并可用 MCO 或定时输出验证。若 HSE 是板型变量，先用共同的安全时钟识别板型，再应用对应的时钟计划。

```
typedef struct {
    uint32_t tim2_hz;
    uint32_t pclk2_hz;
} board_clocks_t;

static void tim2_start_1mhz(uint32_t tim2_hz)
{
    RCC->APB1ENR |= RCC_APB1ENR_TIM2EN;
    (void)RCC->APB1ENR;

    /* TIM2 由 BSP 独占。调用者已验证输入频率。 */
    TIM2->CR1 = 0u;
    TIM2->CR2 = 0u;
    TIM2->SMCR = 0u;
    TIM2->DIER = 0u;
    TIM2->PSC = tim2_hz / 1000000u - 1u;
    TIM2->ARR = UINT32_MAX;
    TIM2->EGR = TIM_EGR_UG;              /* 加载预分频器并重置计数 */
    TIM2->SR = 0u;                       /* 清除初始化产生的标志 */
    TIM2->CR1 = TIM_CR1_CEN;
}

static bool wait_nor_power(void)
{
    const uint32_t start = TIM2->CNT;

    do {
        if (gpio_read(nor_pgood)) {
            return true;
        }
    } while ((uint32_t)(TIM2->CNT - start) < 5000u);

    return false;
}

static bool wait_nor_settle(void)
{
    const uint32_t start = TIM2->CNT;

    /* 示例要求约 1.5 ms 最小等待。额外一 tick 覆盖采样相位量化。 */
    do {
        if (!gpio_read(nor_pgood)) {
            return false;
        }
    } while ((uint32_t)(TIM2->CNT - start) < 1501u);

    return true;
}
```

**用于等待某个时钟源的超时，必须依赖此前已经运行的时基。** TIM2 可以约束本例的 PGOOD 等待。它的输入时钟若在等待中被门控，计数比较也会停住。跨 STOP 或时钟切换的上界要基于对应状态下持续运行的时基。对有最小等待要求的器件，计数换算还需计入时钟精度。一个 tick 的余量只覆盖采样相位量化。

### 5.3 依赖顺序与电气回退

外置 NOR 的上电过程按以下顺序执行。

```
公共 GPIO 时钟 → 板型识别 → 相关 SPI 引脚高阻
                              ↓
                        NOR_EN 拉高
                              ↓
                   PGOOD 有效 → 满足器件等待
                              ↓
                  CS 输出高 → 初始化 SPI1
                              ↓
                       安装 SPI1 引脚复用
                              ↓
                       发布 spi_t 实例
```

**回退时先解除信号驱动，再切断外设电源。** 本例让 CS 在电源正常时先回到非激活电平，然后释放到输入，由外部上拉保持。SPI 引脚同样恢复高阻。若产品要求电压下降期间继续提供隔离，需由电路满足该要求，软件回退时序只能约束 MCU 接管后的引脚行为。

```
static void spi1_pins_input(void)
{
    for (uint8_t bit = 5u; bit <= 7u; ++bit) {
        gpio_input((pin_t){ GPIOA, bit });
    }
}

static void spi1_pins_af5(void)
{
    for (uint8_t bit = 5u; bit <= 7u; ++bit) {
        pin_t pin = { GPIOA, bit };
        uint32_t mode_shift = 2u * bit;
        uint32_t af_shift = 4u * bit;     /* PA5..PA7 均位于 AFR[0] */

        GPIOA->AFR[0] = (GPIOA->AFR[0] & ~(15u << af_shift)) |
                       (5u << af_shift);
        GPIOA->OTYPER &= ~(1u << bit);
        GPIOA->OSPEEDR = (GPIOA->OSPEEDR & ~(3u << mode_shift)) |
                        (2u << mode_shift);
        gpio_no_pull(pin);
        gpio_mode(pin, 2u);
    }
}

static void nor_power_off(const board_desc_t *desc, bool spi_clock_on)
{
    /* 前置条件是实例尚未发布，或所有者已经确认总线静默。 */
    gpio_write(desc->nor_cs, true);
    gpio_input(desc->nor_cs);
    spi1_pins_input();

    if (spi_clock_on) {
        SPI1->CR1 &= ~SPI_CR1_SPE;
        RCC->APB2ENR &= ~RCC_APB2ENR_SPI1EN;
        (void)RCC->APB2ENR;
    }

    gpio_write(nor_en, false);
}
```

本例 SPI1 由 BSP 独占，使用上一课的**轮询后端**。移植到 IRQ/DMA 后端时，静默还包括停止请求源、确认 DMA 释放缓冲区，以及处理外设标志与 NVIC pending。**关闭 NVIC 通道只阻止中断进入 CPU，DMA 和外设仍可能继续访问总线。**

## 6. 性能量化分析

### 6.1 可计算的预算

参考平台为 **STM32F407，HCLK 168 MHz，TIM2 1 MHz，SPI SCK 5.25 MHz**。下表中的时间分别来自时钟换算、配置预算和场景假设。该平台的板上实测数据尚未采集。

|指标|数值|来源或含义|
|---|---|---|
|CPU 周期|**5.95 ns**|1/168 MHz1/168MHz|
|TIM2 计数间隔|**1 µs**|`84 MHz / (83 + 1)`|
|PGOOD 等待预算|**5,000 ticks，约 5 ms**|启动轮询阈值，另计一次循环或中断延迟|
|PGOOD 后稳定等待|**1,501 ticks，约 1.5 ms**|教学配置，量产取自器件最小上电时序和时基容差|
|4 B JEDEC 读取线时|**6.10 µs**|`4 × 8 / 5.25 MHz`，另计 CS 与字节间空隙|
|两个 `board_desc_t`|**预计 24 B Flash**|常见 32 位 ABI 下每项 12 B，以 `sizeof` 和 map 核验|

对串行启动路径，可以按断点累计时间。

Tready=Treset→init+Tidentify+TEN→PGOOD+Tsettle+TSPI bind+TprobeTready​=Treset→init​+Tidentify​+TEN→PGOOD​+Tsettle​+TSPI bind​+Tprobe​

若实际记录得到 `EN→PGOOD = 2.0 ms`，则示例的上电窗口到稳定等待结束约为 **3.5 ms**。此时把 4 B 探测的 SCK 提高一倍只节省约 **3.05 µs** 的线时。若两条电源分支分别需要 **3.5 ms** 和 **2.0 ms**，且确认无供电依赖、浪涌额度充足并可同时推进，关键路径理论上可从 **5.5 ms** 降到 **3.5 ms**。波形验证应覆盖近同时启动时的电压跌落。

### 6.2 实测方案

|测量工具|取点|输出|
|---|---|---|
|示波器|NRST、NOR_EN、NOR VCC、PGOOD，再分组测 CS/SCK|电源爬升、阈值穿越、上电前的引脚驱动与片选毛刺|
|DWT `CYCCNT`|时钟稳定后记录 BSP 阶段入口和退出|每阶段 CPU 周期；时钟切换前后的周期分别按各自频率换算|
|逻辑分析仪|CS、SCK、MOSI、MISO|首帧时间、片选窗口与命令解码|
|map 与栈观测|板型表、初始化路径和工作任务|Flash/RAM 增量、栈峰值|

对每个板型分组进行**冷上电、系统复位、看门狗复位和故障注入**。报告 `min / P50 / P99 / max`、样本数及测试条件。产品硬上限还需覆盖器件数据手册的最坏条件、板级电源容差和启动期间允许的中断阻塞。

## 7. 应用场景选型指南

```
固件是否需要覆盖多个 PCB 版本？
├─ 否 → 构建期固定 BSP，链接单一板级配置
└─ 是
   ├─ 版本之间有共同的安全识别路径？
   │  └─ 否 → 使用独立镜像，或在硬件上统一识别和复位条件
   └─ 有
      ├─ 差异集中于少数接线和电源参数 → 静态描述表
      └─ 设备、引脚组和电源依赖已形成平台配置体系
         └─ 采用设备树或生成式配置，显式编排电源转换
```

|典型需求|方案|理由|
|---|---|---|
|工控节点只有一个量产板型|固定实例和顺序初始化|构建产物与原理图可直接对应|
|同平台两版 PCB 调整 NOR 片选|公共绑带与只读板型表|变更局限在资源描述，NOR 驱动继续复用|
|一个镜像支持多个选配模块|板型表加显式能力集合|上层按能力启动服务，缺件和启动故障可分别诊断|
|电池节点需要切断传感器电源|板级电源状态机与所有者交接|能规定断电、唤醒和缓冲区归还顺序|

## 8. 工程最佳实践

|设计项|默认决策|需要调整的条件|
|---|---|---|
|资源管理|每个引脚、定时器、DMA 请求和独立电源控制有明确所有者|引脚复用或共享电源域需要单独定义仲裁和切换状态|
|启动入口|分开记录复位原因、时钟配置、板型和首个失败阶段|引导程序跳转及 STOP 唤醒需要独立入口契约|
|电源控制|依赖对象按序启动，失败按依赖逆序释放|共享电源只有在全部使用者退出后才能关闭|
|设备发布|关键电气条件、后端配置和中断上下文准备好后发布句柄|运行期出现掉电时，由所有者撤回服务并协调恢复|
|原理图映射|每条资源记录关联信号名、有效电平、外部偏置及电源域|同一信号存在不同板版实现时，逐板型检查|
|构建校验|检查引脚所有权、合法 AF、DMA 冲突及启动依赖|动态共享资源还需覆盖运行期状态转换|

**保留首个失败阶段，同时独立记录回退失败。** PGOOD 超时、后端初始化失败和驱动探测失败对应不同检查路径。复位原因可在早期读取 `RCC->CSR` 的标志位，按系统约定清除，保留同时置位的标志。启动关键路径上的追踪适合固定长度内存记录或 GPIO 标记，串口同步输出会改变被测启动时间。

## 9. 常见错误与避坑指南

### 9.1 先切输出模式，再写非激活电平

```
/* 错误：输出锁存器原有低电平可能被驱动到 CS。 */
gpio_mode(desc->nor_cs, 1u);
gpio_write(desc->nor_cs, true);

/* 正确：准备输出锁存器、驱动属性和上下拉后，再接管引脚。 */
gpio_output(desc->nor_cs, true);
```

**根因**是 GPIO 输出驱动与输出锁存器是两个独立状态。**风险**是启动瞬间选中外设，邻近的 SCK 毛刺可能被器件解释为时钟。用 NRST 触发示波器检查 CS，覆盖冷启动和系统复位。

### 9.2 把 PCLK1 当作 TIM2 输入时钟

```
/* 错误：本配置下 TIM2 实际接收 84 MHz，结果是 2 MHz 计数。 */
TIM2->PSC = 42000000u / 1000000u - 1u;

/* 正确：从已生效的 HCLK 和 APB 分频推导 TIM2 输入时钟。 */
tim2_start_1mhz(clocks->tim2_hz);        /* 本例为 84000000u */
```

**根因**是总线时钟与部分定时器内核时钟采用不同的分频规则。**风险**是启动等待、SPI 超时和采样周期全部缩短一半。初始化后可输出已知周期的定时器信号，对照板上测量。

### 9.3 未知板型自动回退到 Rev A

```
/* 错误：识别失败时仍可能驱动其他版本的电路。 */
const board_desc_t *desc = board_lookup();
if (desc == NULL) {
    desc = &boards[0];
}

/* 正确：在接管板型专属引脚前拒绝该编码。 */
const board_desc_t *known = board_lookup();
if (known == NULL) {
    return BOARD_EID;
}
```

**根因**是默认值掩盖了绑带装配错误或未知 PCB。**风险**包括片选错路、GPIO 输出冲突和启动诊断失真。验收应覆盖所有非法编码，并观察 `NOR_EN` 是否持续低电平。

### 9.4 先断电，后停止外设引脚驱动

```
/* 错误：总线仍可能通过引脚向外设的掉电电源域注入电流。 */
gpio_write(nor_en, false);
spi1_pins_input();

/* 正确：所有者确认事务结束及硬件静默后，按电气顺序回退。 */
nor_power_off(desc, true);
```

**根因**是信号驱动和电源控制由不同资源组成。**风险**是目标电源轨滞留、静态电流增加和下一次上电复位不完整。示波器应同时测外设电源轨与 CS、SCK。若要求重新上电，按器件规格确认电源确已跌至复位阈值以下并满足最小关断时间。

## 10. 多机制组合使用方案

### 板型描述表 + 有界分阶段初始化 + HAL 实例装配

以下入口接续第 5 节。运行平台提供 `board_clocks_t`。入口在调度器启动前串行调用，板级上下文为静态对象。上一课 SPI1 后端提供私有装配函数 `soc_spi1_bind()`，它只填充后端上下文和 `spi_t`。**SPI1 的寄存器初始化由随后的 `spi_recover()` 执行。**

在上一课 SPI1 后端所在的 `.c` 文件加入装配函数，复用原有的 `f407_spi1_t`、`spi1_ops` 和 `tim2_us()`。

```
/* 后端私有接口。调用者已校验端口、引脚及资源独占性。 */
void soc_spi1_bind(GPIO_TypeDef *cs_port, uint8_t cs_bit, spi_t *out)
{
    static f407_spi1_t backend;

    backend.cs_port = cs_port;
    backend.cs_mask = (uint16_t)(1u << cs_bit);
    backend.faulted = true;

    *out = (spi_t){
        .ops = &spi1_ops,
        .ctx = &backend,
        .now_us = tim2_us,
        .max_frame = 256u
    };
}
```

BSP 持有实际的硬件装配。板型与时钟异常在上电前返回。供电失败和 SPI 初始化失败均释放相关资源，保留 GPIO、诊断上下文和共享时基。

```
typedef enum {
    BOARD_OK = 0,
    BOARD_EARG,
    BOARD_ESTATE,
    BOARD_EID,
    BOARD_ECLOCK,
    BOARD_EPGOOD,
    BOARD_ESETTLE,
    BOARD_ESPI
} board_rc_t;

typedef enum {
    BOARD_COLD = 0,
    BOARD_STARTING,
    BOARD_READY,
    BOARD_FAILED
} board_state_t;

extern void soc_spi1_bind(GPIO_TypeDef *cs_port, uint8_t cs_bit, spi_t *out);

static struct {
    board_state_t state;
    board_rc_t first_error;
    spi_t nor_bus;
} board;

static board_rc_t board_fail(board_rc_t rc)
{
    board.first_error = rc;
    board.state = BOARD_FAILED;
    return rc;
}

board_rc_t board_init(const board_clocks_t *clocks, const spi_t **nor_bus_out)
{
    if (nor_bus_out == NULL) {
        return BOARD_EARG;
    }
    if (board.state != BOARD_COLD) {
        return BOARD_ESTATE;
    }
    *nor_bus_out = NULL;
    if (clocks == NULL) {
        return BOARD_EARG;
    }

    board.state = BOARD_STARTING;
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN |
                   RCC_AHB1ENR_GPIOBEN |
                   RCC_AHB1ENR_GPIOCEN;
    (void)RCC->AHB1ENR;

    gpio_output(nor_en, false);         /* 所有受支持板型的公共安全动作 */
    gpio_input(nor_pgood);

    const board_desc_t *desc = board_lookup();
    if (desc == NULL) {
        return board_fail(BOARD_EID);
    }
    if (clocks->tim2_hz != 84000000u || clocks->pclk2_hz != 84000000u) {
        return board_fail(BOARD_ECLOCK);
    }

    gpio_input(desc->nor_cs);
    spi1_pins_input();
    tim2_start_1mhz(clocks->tim2_hz);

    gpio_write(nor_en, true);
    if (!wait_nor_power()) {
        nor_power_off(desc, false);
        return board_fail(BOARD_EPGOOD);
    }
    if (!wait_nor_settle()) {
        nor_power_off(desc, false);
        return board_fail(BOARD_ESETTLE);
    }

    gpio_output(desc->nor_cs, true);
    RCC->APB2ENR |= RCC_APB2ENR_SPI1EN;
    (void)RCC->APB2ENR;

    soc_spi1_bind(desc->nor_cs.port, desc->nor_cs.bit, &board.nor_bus);
    if (spi_recover(&board.nor_bus) != SPI_OK) {
        nor_power_off(desc, true);
        return board_fail(BOARD_ESPI);
    }

    spi1_pins_af5();
    board.state = BOARD_READY;
    *nor_bus_out = &board.nor_bus;
    return BOARD_OK;
}
```

这个实现采用**一次性启动入口**。启动成功后，系统把 `spi_t` 交给上一课的单总线所有者。若产品需要运行期掉电恢复，所有者先拒绝新请求并确认在途事务结束或取消，再允许 BSP 关电。重新供电时重新执行对应上电阶段，设备驱动随后重建 NOR 的协议状态。等待重新提交 I/O 的上层服务应以设备状态为准。

若组合 IRQ/DMA 后端，启动次序还应包含**安装 ISR 上下文、清除外设源和 NVIC pending、设定优先级，再开放中断**。FreeRTOS 的队列或任务通知接收者应在中断源开放前已经创建并处于定义好的状态。

## 11. 工业级实际案例分析

下列两种工作负载来自常见工业设备。器件采用真实的接口语义，接线和预算保留本课的教学设定。

### 11.1 工业网关的双 PCB 版本与外置 SPI NOR

**需求**是同一固件覆盖两版 PCB。Flash 不可用时，启动系统需要区分板级供电、SPI 事务和器件型号问题。

**架构**由 BSP 识别板型、控制电源和发布 `spi_t`。NOR 驱动读取 JEDEC ID，再由启动服务匹配器件表并决定存储能力是否可用。以下代码用于调度器启动前的独占探测，函数名沿用上一课。

```
const spi_t *nor_bus = NULL;
board_rc_t board_rc = board_init(&active_clocks, &nor_bus);

if (board_rc == BOARD_OK) {
    uint8_t id[3];
    spi_rc_t rc = nor_read_jedec_id(nor_bus, id);

    if (rc == SPI_OK && nor_id_supported(id)) {
        boot_storage_enable(nor_bus);
    } else {
        boot_storage_unavailable(rc, rc == SPI_OK ? id : NULL);
    }
} else {
    boot_record_board_failure(board_rc);
}
```

**设计要点**是分别处理线路无响应、接收到不支持的 ID 和传输控制器故障。`0xFF` 或 `0x00` 填充响应可能由开路、未选中、短路或供电异常造成，单靠字节取值无法定位。首帧波形与 PGOOD 时间可以把排查范围缩到板级、电气或协议阶段。

### 11.2 电池供电振动节点的 IMU 电源域

**需求**是长时间休眠，周期性给 IMU 上电并采样。断开传感器电源前，需要处理数据就绪中断和在途 SPI 请求。

**架构**由采集任务拥有设备和 SPI 访问权。板级 PM 控制传感器电源与引脚。下面是所有者内的挂起路径。`imu_quiesce_until()` 在调用方限定时间内关闭新请求入口、完成或确认取消在途传输、关闭数据就绪源并处理相应 pending。若静默失败，系统保留 IMU 电源并上报故障。

```
static pm_rc_t imu_suspend(imu_owner_t *owner, uint32_t budget_us)
{
    pm_rc_t rc = imu_quiesce_until(owner, budget_us);
    if (rc != PM_OK) {
        return rc;                       /* 总线状态未确认，保持供电 */
    }

    bsp_imu_bus_high_impedance();        /* 包括关联的 CS 和输出线 */
    bsp_imu_rail_enable(false);
    imu_mark_configuration_lost(owner);
    return PM_OK;
}
```

**设计要点**是让唤醒路径重新满足器件上电与采样稳定时间，并重新配置 FIFO 和中断。若 MCU 进入 STOP 后 TIM2 停止，睡眠窗口由 RTC 或该模式下持续运行的时基计量。`PM_OK` 在此表示已经解除驱动并发出关电指令。需要确认电源轨实际放电的系统，将该确认加入电源状态机的下一步。

## 12. 高频问题深度答疑

### 12.1 `SystemInit()` 与 `board_init()` 应该各做什么？

按实际启动汇编决定。早期代码可以建立 CPU 或 SoC 的最小运行条件。需要 `.data`、`.bss`、板型表或已初始化日志设施的流程，应在这些资源就绪后执行。如果器件的 HSE 或供电拓扑随板型变化，早期时钟配置要保持所有板型都能执行的识别入口。

### 12.2 BSP 可以直接调用厂商 HAL 吗？

可以。时钟、GPIO 和外设初始化可由厂商 HAL、LL 或寄存器实现。评审应追踪这些实现的隐含依赖。例如过早调用依赖系统 tick 的等待函数，可能在 tick 尚未建立时失去超时保证。还需确认厂商回调会不会重复配置 BSP 已占用的引脚或 IRQ。

### 12.3 如何判断一个资源应该进板型表？

只要换 PCB 就可能改变的接线、极性、器件安装、共享拓扑或时序约束，通常适合由 BSP 描述。SoC 固定寄存器地址及位定义归 SoC 支持层。若板型表开始出现大量逐板专属逻辑，可用独立实例或电源流程表达实际差异，同时保持公共交付接口。

### 12.4 PGOOD 有效以后，能否立刻访问 Flash？

看电源器件的 PGOOD 阈值和 Flash 数据手册的计时参考点。PGOOD 可能只说明电压穿过某个阈值，而 Flash 访问还要满足上电到首次选中时间或其他 POR 条件。应把两个器件的定义映射到同一张电源时序图，再设定软件等待。

### 12.5 复位后要不要总是给外设重新上电？

由复位类型、电源拓扑和外设协议状态决定。MCU 看门狗复位时，外设可能正在擦写或仍保持某个模式。系统需要在设备协议恢复与强制电源循环之间作出可验证的选择。强制电源循环还必须符合器件的写入完整性约束与最短断电条件。

### 12.6 低功耗恢复能否复用冷启动入口？

可以复用**可重入的阶段函数**，比如重建定时基准、配置 GPIO、启动受控电源。完整冷启动入口通常还包含一次性资源创建和板型识别。恢复路径应以该低功耗模式的保持清单为依据，按实际丢失的状态重建寄存器、设备配置和服务句柄。

## 13. 课程核心总结

- **从电气安全态出发设计 BSP**。把外部偏置、供电顺序、GPIO 接管和外设发布写成可验证的状态转换。
- **明确启动与回退的责任边界**。BSP 管板级资源和电源，SoC 后端管控制器，设备驱动管器件协议。所有者负责协调在途工作与运行期状态切换。
- **按关键路径优化启动**。在本例，毫秒级供电和稳定等待优先于微秒级 SPI 首帧，静态描述表查找及 GPIO 配置应通过板测确认其实际占比。
- **按差异规模选绑定方式**。固定板型用构建期绑定，少量兼容修订用板型描述表，复杂平台用经过约束校验的设备配置和显式电源编排。

## 14. 快速参考速查表

### 场景选型表

|场景|首选方案|验收抓手|
|---|---|---|
|固定板型、启动路径短|固定 BSP 与静态实例|map、复位波形、首帧时序|
|兼容 PCB 修订共用镜像|公共识别路径与只读板型表|全部合法及非法编码|
|外设可单独断电|BSP 电源状态机与总线所有者交接|掉电波形、取消确认、重复上电|
|高频或关键 IRQ 外设|明确中断开放阶段与优先级|启动 pending 注入、任务接收者状态|
|多选件平台|设备树或生成式资源描述|各板型冲突检查和能力矩阵|

### 特性对比表

|阶段|进入条件|退出条件|
|---|---|---|
|板型识别|使用公共安全时钟与引脚|匹配已知板型，或保持安全态并报错|
|电源启动|外设信号高阻，电源控制已接管|PGOOD 有效且满足器件上电等待|
|控制器装配|电源有效，CS 非激活|后端配置成功，复用就绪|
|发布|HAL 句柄、资源所有者及执行上下文明确|上层可提交事务|
|关断|禁止新事务，已确认在途工作静默|信号解除驱动，按板级契约关闭电源|

## 15. 学习效果自检

- [ ]  能从原理图列出所有在 MCU 复位期间必须保持确定状态的信号及其外部偏置。
- [ ]  能解释为什么 `BSRR` 要先于 `MODER`，并设计可重复捕获启动毛刺的实验。
- [ ]  能从生效的 APB 配置推导 TIM2 输入频率，解释为什么 PLL 启动不能依赖尚未建立的时基。
- [ ]  能按初始化阶段注入非法板型、PGOOD 不起和后端故障，检查首个错误及引脚终态。
- [ ]  能在关断前证明所有者已经处理在途事务，并说明 IRQ/DMA 后端额外需要的静默条件。
- [ ]  能针对冷启动、看门狗复位、引导程序跳转和 STOP 唤醒分别写出入口契约。

## 16. 实践与进阶路径

|梯度|实战任务|验收结果|
|---|---|---|
|1. 资源建模|从两版原理图抽取引脚、AF、供电、极性和所有者，生成描述表|检出未定义板型、引脚冲突与错误 AF|
|2. 启动与波形|在 F407 上实现板型识别、NOR 供电、首帧探测与错误回退|提交 NRST、VCC、PGOOD、CS 和 SCK 波形及启动分段统计|
|3. 故障注入|断开 PGOOD、引入非法绑带、触发看门狗复位|每个失败点有明确诊断，外设电源和信号停在定义状态|
|4. 低功耗恢复|增加总线静默握手、外设断电及唤醒重建|验证在途事务完成或取消，唤醒首帧可用，待机电流符合预算|
|5. 产品化|把板型映射、资源约束和镜像兼容关系纳入 CI 和硬件回归|每个受支持板型拥有可追溯的构建、启动时间和波形记录|

进阶可用同一块板比较手写 BSP 与 Zephyr 的 board、pinctrl 和设备树配置。用**同一组上电、复位、关断和唤醒波形**验收两套实现，检验声明式配置是否完整表达了板级约束。 [Zephyr Board Porting Guide](https://docs.zephyrproject.org/latest/hardware/porting/board_porting.html)