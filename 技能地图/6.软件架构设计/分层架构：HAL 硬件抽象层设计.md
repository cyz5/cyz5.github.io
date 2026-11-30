
## 1. 学习目标

|层级|本课能力产出|
|---|---|
|**理解**|画出 BSP、HAL、SoC 后端、设备驱动和应用服务的依赖关系，说明引脚配置、总线事务、设备协议和重试策略各由哪一层负责|
|**掌握**|用 C 定义一个可替换的 SPI HAL，明确事务边界、超时来源、缓冲区所有权、调用上下文和故障后的硬件状态|
|**精通**|沿着 C 调用、MMIO、SPI 移位寄存器和片选波形定位故障，区分软件分派开销、调度抖动和物理传输时间|
|**能够设计**|为多板型 MCU 产品选择静态绑定、操作表、RTOS 工作线程和 DMA 数据路径，并给出可在板上验证的接口契约与时序预算|

课程以 **STM32F407、SPI 主机、GPIO 软件片选、C11** 为参考实现，第 10 节组合 FreeRTOS。寄存器实现针对单主机、单从设备、8 位全双工事务。第 6 节给出的数值来自时钟配置和预算模型，并附板上实测方法。本课代码未做目标板编译和波形验证。

## 2. 前置要求

### 知识要求

- 熟悉 C 对象生命周期、`const`、`volatile`、函数指针和整数回绕。
- 熟悉 Cortex-M 异常优先级、MMIO、SPI 的 CPOL/CPHA、CS、移位寄存器和全双工数据流。
- 理解 RTOS 优先级继承、队列复制、ISR 上下文限制，以及带数据缓存平台上的 DMA 一致性问题。

### 技能要求

- 能阅读参考手册、芯片勘误和编译器反汇编，定位寄存器访问宽度及标志位清除序列。
- 能用逻辑分析仪关联 CS、SCK 和软件测量标记，并结合链接 map 量化 Flash、RAM 与任务栈。
- 能在主机侧注入时钟、模拟后端和故障返回，验证上层状态机。

## 3. 技术概述

**HAL 是一组有明确硬件语义、完成条件和故障行为的接口。** SPI HAL 返回成功时，调用者应能依据接口判断最后一位是否已经移出、CS 是否释放、接收缓冲区是否可读。只替换厂商 API 名称的封装无法回答这些问题。

|架构位置|所有权|本课示例|
|---|---|---|
|应用服务|业务截止时间、降级、再初始化和重试政策|采集任务决定何时丢弃一帧|
|设备驱动|芯片命令、寄存器布局、跨事务状态|Flash 的 `0x9F` 命令和 IMU FIFO 记录格式|
|HAL 接口|事务语义、调用上下文、时间预算、错误映射|`spi_transfer()`|
|SoC 后端|寄存器、IRQ、DMA、完成判据、硬件恢复|STM32F407 SPI1 与 GPIO BSRR|
|BSP 和启动配置|引脚复用、片选极性、时钟树、电源、板型实例|SPI1 使用哪组引脚，哪个 GPIO 对应 CS|

业务和设备驱动编译时依赖 HAL 接口。**BSP 在系统装配阶段把接口绑定到具体后端**。运行时事务经过设备驱动流向硬件，故障和完成状态沿接口返回。

实现分支包括编译期静态绑定、C 操作表绑定和 RTOS 原生设备模型。厂商 HAL、LL 与寄存器访问是后端实现选择，可以与这些绑定方式组合。

## 4. 核心特性横向对比

|维度|静态绑定与内联|C `ops + ctx`|RTOS 设备模型|
|---|---|---|---|
|绑定时机|构建期|装配期或启动期|系统设备注册或构建配置阶段，取决于框架|
|运行期实例选择|通过显式分支或不同入口|按句柄选择，多个实例可共享操作表|通过设备实例与框架配置|
|调用成本|支持内联，受编译器与链接配置影响|通常有间接调用，部分场景可去虚拟化|取决于设备查找、锁、调度和驱动路径|
|单元测试替换|测试目标替换链接实现|注入 fake 后端和虚拟时钟|使用框架模拟设备或替换驱动|
|生命周期|多为静态生命周期|由接口和装配层定义|可与框架设备初始化及电源管理集成|
|适用场景|固定板型和逐周期受控的热路径|产品线、多板型、独立可测协议栈|已统一使用设备树、设备模型和电源管理的产品|
|主要代价|变体数量增长后构建组合增多|需要管理实例生命周期和执行上下文|需要遵循框架的所有权、上下文和电源契约|

## 5. 底层原理与功能特性深度解析

### 5.1 公共契约与可替换实例

本课的 HAL 契约如下。

- **一次调用对应一个 CS 窗口**。每个字节始终同时发生发送和接收。`tx == NULL` 时发送 `0xFF`，`rx == NULL` 时丢弃接收数据。非空缓冲区各自至少有 `n` 字节，两段缓冲区互不重叠。
- **句柄由单一执行上下文独占**。初始化完成后交给一个任务，或者在无 RTOS 系统里交给主循环。内部轮询和恢复均运行在该上下文。
- **预算以持续运行的 1 MHz 时基计量**。同步接口从进入 `spi_transfer()` 的有效调用路径开始计时，覆盖片选前保护间隔和外设等待。故障清理及 RTOS 抢占可能增加调用方观测到的返回延迟。
- **成功时**，最后一帧结束、CS 已释放，`rx` 可用。**失败时**，调用者丢弃整个 `rx`。后端使 CS 回到非激活电平，故障实例经显式恢复后方可再用。
- `max_frame` 非零，句柄、操作表、上下文及硬件资源的生命周期覆盖全部调用。示例中的装配对象只读，后端状态由所有者任务维护。

以下是共享头文件的核心内容。

```
#ifndef COURSE_SPI_HAL_H
#define COURSE_SPI_HAL_H

#include <stddef.h>
#include <stdint.h>

#define SPI_BUDGET_MAX_US UINT32_C(1000000)

typedef enum {
    SPI_OK = 0,
    SPI_EINVAL,
    SPI_ETIME,
    SPI_EIO,
    SPI_ESTATE,
    SPI_EBUSY
} spi_rc_t;

typedef struct {
    spi_rc_t (*transfer)(void *ctx, const uint8_t *tx, uint8_t *rx,
                         size_t n, uint32_t start, uint32_t budget);
    spi_rc_t (*recover)(void *ctx);
} spi_ops_t;

typedef struct {
    const spi_ops_t *ops;
    void *ctx;
    uint32_t (*now_us)(void);
    size_t max_frame;
} spi_t;

static inline spi_rc_t spi_transfer(const spi_t *s, const uint8_t *tx,
                                   uint8_t *rx, size_t n, uint32_t budget)
{
    if (s == NULL || s->ops == NULL || s->ops->transfer == NULL ||
        s->now_us == NULL || n == 0 || n > s->max_frame ||
        (tx == NULL && rx == NULL) ||
        budget == 0 || budget > SPI_BUDGET_MAX_US) {
        return SPI_EINVAL;
    }

    uint32_t start = s->now_us();
    return s->ops->transfer(s->ctx, tx, rx, n, start, budget);
}

static inline spi_rc_t spi_recover(const spi_t *s)
{
    if (s == NULL || s->ops == NULL || s->ops->recover == NULL) {
        return SPI_EINVAL;
    }

    return s->ops->recover(s->ctx);
}

#endif
```

`ctx` 允许不同实现持有不同状态。`now_us()` 让 SoC 后端和主机测试使用各自的时基。部分收发之后的错误统一按事务处理，避免设备驱动把半条命令或半帧数据当成有效结果。

### 5.2 从寄存器到线上的完成条件

STM32F407 SPI 主机的轮询数据路径如下。

```
CPU 写 DR → 发送缓冲 → 移位寄存器 → MOSI / SCK
CPU 读 DR ← 接收缓冲 ← 移位寄存器 ← MISO
```

**TXE** 表示发送缓冲可接收新数据。**RXNE** 表示接收缓冲有数据。最后一帧读完后，仍要按该后端的结束序列确认 **TXE 置位、BSY 清零**，再满足从设备的 CS 保持时间并释放片选。连续发送却遗漏 DR 读取会积累接收数据并触发 **OVR**。参考手册为 OVR 规定了读 DR 后读 SR 的清除顺序。本课故障路径选择复位独占 SPI1，并保留故障状态供上层处理。 [STM32F4 RM0090 参考手册](https://www.st.com/resource/en/reference_manual/dm00031020.pdf)

以下为具体后端。它依赖 CMSIS 设备头文件、BSP 已配置的 GPIO 输出和引脚复用，以及启动阶段已建立的 TIM2 时基。示例使用 **Mode 0、APB2 84 MHz、分频 `/16`，SCK 为 5.25 MHz**。

```
#include <stdbool.h>
#include "stm32f407xx.h"
#include "spi_hal.h"

typedef struct {
    GPIO_TypeDef *cs_port;
    uint16_t cs_mask;       /* BSP 提供一个有效的 GPIO 位 */
    bool faulted;
} f407_spi1_t;

static uint32_t tim2_us(void)
{
    return TIM2->CNT;
}

static bool expired(uint32_t start, uint32_t budget)
{
    return (uint32_t)(tim2_us() - start) >= budget;
}

static void cs_write(const f407_spi1_t *d, bool asserted)
{
    uint32_t mask = d->cs_mask;
    d->cs_port->BSRR = asserted ? (mask << 16) : mask;
}

static void spi1_reset(void)
{
    /* BSP 串行化对 RCC APB2RSTR 的修改。SPI1 由本后端独占。 */
    RCC->APB2RSTR |= RCC_APB2RSTR_SPI1RST;
    (void)RCC->APB2RSTR;
    RCC->APB2RSTR &= ~RCC_APB2RSTR_SPI1RST;
    (void)RCC->APB2RSTR;
}

static spi_rc_t wait_sr(uint32_t mask, uint32_t wanted,
                        uint32_t start, uint32_t budget)
{
    for (;;) {
        if (expired(start, budget)) {
            return SPI_ETIME;
        }

        uint32_t sr = SPI1->SR;
        if ((sr & (SPI_SR_OVR | SPI_SR_MODF)) != 0u) {
            return SPI_EIO;
        }

        if ((sr & mask) == wanted) {
            return SPI_OK;
        }
    }
}

static spi_rc_t cs_guard(uint32_t start, uint32_t budget)
{
    uint32_t mark = tim2_us();

    /* 跨两个计数增量，为 1 MHz 时基的量化留一个计数余量。 */
    while ((uint32_t)(tim2_us() - mark) < 2u) {
        if (expired(start, budget)) {
            return SPI_ETIME;
        }
    }

    return expired(start, budget) ? SPI_ETIME : SPI_OK;
}

static spi_rc_t spi1_transfer(void *ctx, const uint8_t *tx, uint8_t *rx,
                             size_t n, uint32_t start, uint32_t budget)
{
    f407_spi1_t *d = ctx;
    if (d->faulted) {
        return SPI_ESTATE;
    }

    spi_rc_t rc = cs_guard(start, budget); /* 片选非激活间隔 */
    if (rc != SPI_OK) {
        return rc;
    }

    cs_write(d, true);
    rc = cs_guard(start, budget);         /* CS 建立时间 */

    volatile uint8_t *const dr = (volatile uint8_t *)&SPI1->DR;
    for (size_t i = 0; rc == SPI_OK && i < n; ++i) {
        rc = wait_sr(SPI_SR_TXE, SPI_SR_TXE, start, budget);
        if (rc != SPI_OK) {
            break;
        }

        *dr = tx != NULL ? tx[i] : 0xffu;
        rc = wait_sr(SPI_SR_RXNE, SPI_SR_RXNE, start, budget);
        if (rc == SPI_OK) {
            uint8_t value = *dr;
            if (rx != NULL) {
                rx[i] = value;
            }
        }
    }

    if (rc == SPI_OK) {
        rc = wait_sr(SPI_SR_TXE | SPI_SR_BSY, SPI_SR_TXE, start, budget);
    }
    if (rc == SPI_OK) {
        rc = cs_guard(start, budget);     /* CS 保持时间 */
    }

    if (rc != SPI_OK) {
        spi1_reset();                    /* 停止本控制器的数据路径 */
        d->faulted = true;
    }
    cs_write(d, false);
    return rc;
}

static spi_rc_t spi1_recover(void *ctx)
{
    f407_spi1_t *d = ctx;
    cs_write(d, false);
    spi1_reset();

    /* 复位后的默认帧宽、双线全双工和 MSB first 符合本接口。 */
    SPI1->CR1 = SPI_CR1_MSTR | SPI_CR1_SSM | SPI_CR1_SSI |
                SPI_CR1_BR_1 | SPI_CR1_BR_0;
    SPI1->CR1 |= SPI_CR1_SPE;

    if ((SPI1->CR1 & SPI_CR1_SPE) == 0u ||
        (SPI1->SR & SPI_SR_MODF) != 0u) {
        d->faulted = true;
        return SPI_EIO;
    }

    d->faulted = false;
    return SPI_OK;
}

static const spi_ops_t spi1_ops = {
    .transfer = spi1_transfer,
    .recover = spi1_recover
};
```

启动顺序为 **预置 CS 非激活输出电平 → 配置 GPIO 与复用 → 建立 TIM2 时基 → 打开 SPI1 外设时钟 → 按板型构造句柄 → `spi_recover()` → 启动所有者任务**。TIM2 使用向上计数、`ARR = UINT32_MAX`，并根据实际 APB1 定时器输入时钟配置 `PSC = f_TIM2 / 1 MHz − 1`。按板型核对 APB 定时器倍频和低功耗时钟门控，再用波形校验 GPIO 写入延迟及 CS 建立、保持时间。故障时复位 SPI 可能截断从设备命令，从设备重新同步由设备驱动决定。

## 6. 性能量化分析

### 6.1 时间和内存预算

基准配置选用 **STM32F407、HCLK 168 MHz、APB2 84 MHz、SPI 5.25 MHz、TIM2 1 MHz**。测量应记录编译器版本、优化级别、LTO、Flash wait state、代码所在存储器和中断负载。

Twire=8NfSCK,Tend-to-end=Tqueue+Tsetup+Twire+Tbyte-gap+Thold+Tpreempt+TpublishTwire​=fSCK​8N​,Tend-to-end​=Tqueue​+Tsetup​+Twire​+Tbyte-gap​+Thold​+Tpreempt​+Tpublish​

|指标|配置或计算值|工程含义|
|---|---|---|
|1 个 CPU cycle|**5.95 ns**|由 168 MHz 换算|
|4 字节 SPI 线时|**6.10 µs**|不含字节间空隙和 CS 保护时间|
|32 字节 SPI 线时|**48.76 µs**|对照 SCK 抓波的连续时钟下限|
|256 字节 SPI 线时|**390.10 µs**|后端至少需要覆盖该线时|
|256 字节改用 `/8`|**195.05 µs**|线时减少 **195.05 µs**，前提是从设备与板级时序允许 10.5 MHz|
|3 段 CS 保护|理想计数模型合计约 **3–6 µs**|计数器量化带来的区间，MMIO 和抢占可进一步拉长|
|`spi_t` 和 `spi_ops_t`|**16 B/实例 + 8 B/共享表**|按 Cortex-M 32 位 ABI 的字段布局计算，通过 `sizeof` 和 map 核验|
|TIM2 计数器回绕|**4294.97 s**|单次预算上限为 **1 s**。两次观测间隔必须小于完整回绕周期|

DMA 的盈亏平衡需要分别看**端到端延迟**和**CPU 占用**。例如，若板测得到 DMA 相对轮询多出固定 **3 µs**，但每字节减少 **0.15 µs** 的空隙，延迟平衡点为 `3 / 0.15 = 20 B`。这里的 **3 µs** 和 **0.15 µs** 是用于演算的假设值。带缓存平台还应单独计入 cache maintenance 或 bounce buffer 拷贝。

### 6.2 板上实测方法

使用 CMSIS 开启 DWT，分别测空调用、绑定后的调用和完整事务。放在任务上下文测量时，抢占时间自然计入周期差。

```
static bool cycle_counter_init(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
    if ((DWT->CTRL & DWT_CTRL_NOCYCCNT_Msk) != 0u) {
        return false;
    }

    DWT->CYCCNT = 0u;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
    return (DWT->CTRL & DWT_CTRL_CYCCNTENA_Msk) != 0u;
}

static uint32_t sample_transfer_cycles(const spi_t *bus, uint8_t *rx,
                                      spi_rc_t *status)
{
    static const uint8_t tx[4] = { 0x9fu, 0xffu, 0xffu, 0xffu };

    uint32_t begin = DWT->CYCCNT;
    *status = spi_transfer(bus, tx, rx, sizeof tx, 100u);
    return (uint32_t)(DWT->CYCCNT - begin);
}
```

每组采集 **10,000 次**，测 `4 / 32 / 256 B`，分别报告中断空载和满负载下的 `min / P50 / P99 / max`、错误数及空测量基线。同步抓取 **CS、SCK、测量用 GPIO**，区分软件时间与总线时间。用反汇编确认直接调用、间接调用和内联是否符合实验设计。**样本最大值用于描述实验观察**。硬实时上界还需纳入中断最大阻塞、任务响应时间和硬件超时机制。

## 7. 应用场景选型指南

```
确定一次操作的原子边界和截止时间
├─ 固定板型，路径需要逐周期审计
│  └─ 编译期绑定，热点后端使用内联或专用外设路径
├─ 多板型复用设备协议，或需要主机侧故障注入
│  └─ 使用 ops + ctx，在 BSP 装配实例
├─ 产品统一使用 RTOS 设备模型及运行时电源管理
│  └─ 优先复用原生设备接口，按产品需要补充事务适配层
└─ 有多个调用者或持续数据流
   ├─ 短事务，排队预算充足 → 单总线所有者与有界队列
   ├─ 长事务，CPU 占用超预算 → DMA，定义取消和缓冲区归属
   └─ 紧急任务受长帧阻塞 → 分独立总线，或按协议允许的边界切帧
```

|典型需求|方案|理由|
|---|---|---|
|启动期读取几字节设备标识|同步轮询|容易审计启动顺序和超时条件，数据量很小|
|同一传感器驱动覆盖多个 MCU|`ops + ctx` 与短事务接口|协议层可复用，寄存器和结束判据留在后端|
|存储读写和采集共用 SPI|单所有者调度完整事务，限制最大帧长|可明确核算低优先级事务已经开始后产生的阻塞|
|高频采样带连续大块输入|DMA 双缓冲或有界缓冲池|CPU 与传输重叠，缓冲区复用条件可验证|

## 8. 工程最佳实践

|设计决策|默认做法|需要重新评估的条件|
|---|---|---|
|接口粒度|按硬件事务表达语义，如 SPI CS 窗口或 I²C repeated-start|设备协议需要多段 TX/RX 或特定线间时序|
|独占单位|对控制器、当前设备配置和 CS 窗口统一仲裁|多核、共享外设时钟域或复杂电源切换|
|时钟与超时|事务共享一个起始时刻和预算，使用无符号差值|停机、动态调频或深睡眠期间时基可能停转|
|错误恢复|HAL 恢复控制器，驱动恢复设备协议，服务决定业务重试|写入可能已经部分提交或设备要求物理复位|
|版本演进|用新接口表达新事务语义，共用已有句柄和诊断设施|库存在独立升级的二进制 ABI|
|诊断|保存首个错误、事务阶段、控制器状态与累计计数|ISR 或热路径预算很紧时，使用固定长度缓冲延迟输出|

编码评审应覆盖三个可直接检查的属性。

- **调用上下文写进头文件**。同步轮询明确限定任务或主循环。ISR 只发布事件，调用 RTOS API 时遵守端口的优先级配置。
- **共享总线按完整 CS 窗口调度**。设备配置切换、CS、传输和完成判据处于同一所有权范围。持锁方案使用 RTOS mutex 并评估优先级继承。优先级继承可以缩短软件调度造成的阻塞，已经在移出的 SPI 长帧仍占用总线。
- **把布局和所有权纳入编译与链接检查**。协议层头文件只暴露 HAL 类型。使用 `static const` 存操作表，DMA 缓冲区的可达存储区和对齐由链接脚本及静态断言约束。

## 9. 常见错误与避坑指南

### 9.1 用 TXE 判断事务完成

```
/* 错误 */
*dr = byte;
while ((SPI1->SR & SPI_SR_TXE) == 0u) {}
cs_write(dev, false);

/* 正确，复用全双工事务后端 */
spi_rc_t rc = spi_transfer(bus, &byte, &reply, 1u, budget);
```

**根因**是 TXE 描述发送缓冲，最后一位仍可能在移位。遗漏 RXNE 处理还可能触发接收溢出。**风险**是尾字节被截断，故障概率随 SCK、编译优化和任务抢占变化。正确实现见第 5 节的 DR 读取与结束序列。

### 9.2 用绝对值比较会回绕的计数器

```
/* 错误 */
if (now >= start + budget) {
    return SPI_ETIME;
}

/* 正确，计数器连续运行，观测间隔小于完整回绕周期 */
if ((uint32_t)(now - start) >= budget) {
    return SPI_ETIME;
}
```

**根因**是绝对整数顺序在模 232232 边界失效。**风险**是边界附近立即超时，或者等待远超预算。TIM2 单元测试可从 `0xfffffff0` 开始，设置预算 `32`，检查 `0x0000000f` 尚未到期、`0x00000010` 恰好到期。

### 9.3 为每个字节或阶段重新分配整笔预算

```
/* 错误，最多重复使用 n 次整笔预算 */
for (size_t i = 0; i < n; ++i) {
    rc = send_byte_with_timeout(tx[i], budget);
    if (rc != SPI_OK) {
        return rc;
    }
}

/* 正确，所有阶段共享同一个事务预算 */
return spi_transfer(bus, tx, rx, n, budget);
```

**根因**是把阶段等待上限当成端到端上限。**风险**是慢外设或故障链路长时间占用控制器。若经过队列，工作线程还需扣除排队耗时，并在开始硬件操作前拒绝已过期的请求。

### 9.4 异步队列只复制栈缓冲区地址

```
/* 错误，函数返回后 local 的生命周期结束 */
uint8_t local[4] = { 0x9fu, 0xffu, 0xffu, 0xffu };
pointer_job_t bad = { .tx = local, .n = sizeof local };
return xQueueSend(queue, &bad, 0);

/* 正确，小帧请求结构内嵌字节，由队列按值拷贝 */
spi_job_t job = { .tx = { 0x9fu, 0xffu, 0xffu, 0xffu }, .n = 4u };
/* 第 10 节的提交入口继续填入时间字段并检查队列状态。 */
```

**根因**是队列复制了地址，缓冲区仍属于提交者。**风险**是间歇性错误命令、结果串线和越界读取。大帧可使用预分配缓冲池，成功提交后归工作线程所有，并在有明确的完成或取消确认后归还。

## 10. 多机制组合使用方案

### HAL + FreeRTOS 工作线程 + 有界请求和完成队列

**一个 SPI 控制器由一个工作线程持有**。示例使用单客户端、单在途请求、各深度为 1 的静态队列。提交无阻塞，请求带绝对起点，完成结果按值返回。每次只允许一个在途请求，因此 ISR 若要触发采样，只通知客户端任务，由该任务串行提交。

```
#include <stdbool.h>
#include <string.h>
#include "FreeRTOS.h"
#include "queue.h"
#include "task.h"
#include "spi_hal.h"

#define SPI_JOB_MAX 32u

typedef struct {
    uint32_t queued_at;
    uint32_t budget;
    uint8_t n;
    uint8_t tx[SPI_JOB_MAX];
} spi_job_t;

typedef struct {
    spi_rc_t rc;
    uint8_t n;
    uint8_t rx[SPI_JOB_MAX];
} spi_done_t;

typedef struct {
    const spi_t *bus;
    QueueHandle_t req;
    QueueHandle_t done;
    TaskHandle_t worker;
    StaticQueue_t req_cb;
    StaticQueue_t done_cb;
    StaticTask_t worker_cb;
    uint8_t req_storage[sizeof(spi_job_t)];
    uint8_t done_storage[sizeof(spi_done_t)];
    StackType_t worker_stack[configMINIMAL_STACK_SIZE];
    bool pending; /* 仅客户端任务读写 */
} spi_service_t;

static void spi_worker(void *arg)
{
    spi_service_t *s = arg;

    for (;;) {
        spi_job_t job;
        if (xQueueReceive(s->req, &job, portMAX_DELAY) != pdPASS) {
            continue;
        }

        spi_done_t done = { .rc = SPI_ETIME };
        uint32_t age = (uint32_t)(s->bus->now_us() - job.queued_at);

        if (age < job.budget) {
            done.rc = spi_transfer(s->bus, job.tx, done.rx, job.n,
                                   job.budget - age);
            if (done.rc == SPI_OK) {
                done.n = job.n;
            } else {
                memset(done.rx, 0, sizeof done.rx);
            }
        }

        /* 单在途请求保证旧结果已被客户端取走。 */
        if (xQueueSend(s->done, &done, 0) != pdPASS) {
            /* 无法确认结果归属时停止消费者，并交给系统故障处理。 */
            for (;;) {
                vTaskSuspend(NULL);
            }
        }
    }
}

static spi_rc_t spi_service_start(spi_service_t *s, const spi_t *bus,
                                  UBaseType_t priority)
{
    /* 生命周期为静态，一次性启动，在客户端和调度器启动前调用。 */
    if (s == NULL || bus == NULL || bus->now_us == NULL ||
        bus->max_frame == 0u || priority >= configMAX_PRIORITIES) {
        return SPI_EINVAL;
    }

    s->bus = bus;
    s->pending = false;
    s->req = xQueueCreateStatic(1, sizeof(spi_job_t), s->req_storage, &s->req_cb);
    s->done = xQueueCreateStatic(1, sizeof(spi_done_t),
                                 s->done_storage, &s->done_cb);
    if (s->req == NULL || s->done == NULL) {
        if (s->req != NULL) {
            vQueueDelete(s->req);
        }
        if (s->done != NULL) {
            vQueueDelete(s->done);
        }
        return SPI_EIO;
    }

    s->worker = xTaskCreateStatic(spi_worker, "spi", configMINIMAL_STACK_SIZE,
                                 s, priority, s->worker_stack, &s->worker_cb);
    if (s->worker == NULL) {
        vQueueDelete(s->done);
        vQueueDelete(s->req);
        return SPI_EIO;
    }

    return SPI_OK;
}

static spi_rc_t spi_submit(spi_service_t *s, const uint8_t *tx,
                           size_t n, uint32_t budget)
{
    if (s == NULL || tx == NULL || n == 0u || n > SPI_JOB_MAX ||
        n > s->bus->max_frame || budget == 0u ||
        budget > SPI_BUDGET_MAX_US) {
        return SPI_EINVAL;
    }
    if (s->pending) {
        return SPI_EBUSY;
    }

    spi_job_t job = {
        .queued_at = s->bus->now_us(),
        .budget = budget,
        .n = (uint8_t)n
    };
    memcpy(job.tx, tx, n);

    if (xQueueSend(s->req, &job, 0) != pdPASS) {
        return SPI_EBUSY;
    }

    s->pending = true;
    return SPI_OK;
}

static spi_rc_t spi_collect(spi_service_t *s, spi_done_t *out, TickType_t wait)
{
    if (s == NULL || out == NULL) {
        return SPI_EINVAL;
    }
    if (!s->pending) {
        return SPI_ESTATE;
    }
    if (xQueueReceive(s->done, out, wait) != pdPASS) {
        return SPI_ETIME; /* 请求仍在途，可以再次收取。 */
    }

    s->pending = false;
    return SPI_OK;       /* out->rc 才是硬件事务结果。 */
}
```

这个组合的 FreeRTOS 配置需支持静态分配和 `vTaskSuspend()`，并用实际高水位确定工作栈。按 32 位 ABI 且 `sizeof(spi_rc_t) == 4` 计算，请求对象约 **44 B**，完成对象约 **40 B**，另计两个 `StaticQueue_t`、`StaticTask_t`、工作栈和服务对象字段。启动成功后才允许调用 `spi_submit()` 或 `spi_collect()`。

该组合的排队预算提供**准入检查**。工作线程读出剩余预算后调用同步 HAL，中间仍有一次时基采样及可抢占窗口。若需要**队列和后端共享同一硬截止时间**，应将原始 `queued_at` 和 `budget` 一直传到后端，并给相关不可抢占段、总线停机和完成发布独立建立上界。恢复命令也应走所有者线程。生产项目可将示例的队列不变量失败分支接到已有的故障上报与监督器。

扩展为 DMA 时，同一所有者在生命周期内协调 **DMA 完成 → 等待 SPI 移位结束 → 释放 CS → 发布结果**。取消路径需先停止请求源，确认 DMA 不再访问内存，再交还缓冲区。带 D-cache 的平台按缓存行处理所有权，优先使用隔离且对齐的 DMA 缓冲区，并确保其位于 DMA 可达内存。

## 11. 工业级实际案例分析

以下案例选用工业产品中常见的真实器件和工作负载。时间指标用于设计演算。

### 11.1 工业网关识别外置 SPI NOR

**需求**是在启动期识别 Flash 型号，再按器件表选择容量和擦除参数。一次读取在同一 CS 窗口完成。控制器异常时进入启动降级路径。

**架构**为启动流程调用 NOR 驱动，驱动基于第 5 节 HAL 发出 `0x9F`，解释返回的 JEDEC ID。板型差异集中在 BSP 绑定。

```
static spi_rc_t nor_read_jedec_id(const spi_t *bus, uint8_t id[3])
{
    if (id == NULL) {
        return SPI_EINVAL;
    }

    const uint8_t tx[] = { 0x9fu, 0xffu, 0xffu, 0xffu };
    uint8_t rx[sizeof tx];

    spi_rc_t rc = spi_transfer(bus, tx, rx, sizeof tx, 100u);
    if (rc != SPI_OK) {
        return rc;
    }

    id[0] = rx[1];
    id[1] = rx[2];
    id[2] = rx[3];
    return SPI_OK;
}
```

**设计要点**是把传输成功与器件识别成功作为两个结果检查。用受支持的 ID 表判定兼容性。控制器恢复后可以再次读取 ID，已开始执行的编程或擦除应先根据器件状态寄存器和驱动状态机判定。

### 11.2 工业振动采集节点读取 LSM6DSO FIFO

**需求**是在 FIFO 水位中断后读取带 tag 的记录，区分各类型样本，向采集算法交付完整记录。采集任务需要识别 overrun 及协议失步。

**架构**为 GPIO ISR 通知采集任务，采集任务经 SPI 所有者读取 FIFO 状态和记录，再结合 tag、采样配置和时间戳解释数据。下面读取一条 tag 加六字节数据，假定设备已配置 SPI 和地址自增，且上层已确认有记录可读。

```
static spi_rc_t lsm6dso_fifo_read_one(const spi_t *bus, uint8_t record[7])
{
    if (record == NULL) {
        return SPI_EINVAL;
    }

    const uint8_t tx[8] = {
        0x80u | 0x78u, 0xffu, 0xffu, 0xffu,
        0xffu, 0xffu, 0xffu, 0xffu
    };
    uint8_t rx[sizeof tx];

    spi_rc_t rc = spi_transfer(bus, tx, rx, sizeof tx, 100u);
    if (rc != SPI_OK) {
        return rc;
    }

    for (size_t i = 0; i < 7u; ++i) {
        record[i] = rx[i + 1u];
    }
    return SPI_OK;
}
```

在 **5.25 MHz** 下，一条记录的 8 字节线时约 **12.19 µs**。连续读取 32 条记录的线时约 **390.10 µs**。本课后端每条记录分配三段 CS 间隔，理想计数模型再增加约 **96–192 µs**，还需计入帧间软件、轮询空隙和抢占。如果可用窗口为 **500 µs**，按记录逐条读取的设计已无法仅凭这些预算证明可行。应实测后评估提高合规 SCK、降低读取批次，或选择器件数据手册明确支持的批量读取序列。 [LSM6DSO 数据手册](https://www.st.com/resource/en/datasheet/lsm6dso.pdf)

## 12. 高频问题深度答疑

### 12.1 厂商已经提供 HAL，产品层还需要接口吗？

如果设备驱动需要跨 SoC 复用，或者产品要求统一超时、错误语义和故障注入，产品接口可以把这些约束固化下来，厂商 HAL 作为后端。固定平台且厂商接口能够直接满足调用方契约时，额外包装层的收益较低。

### 12.2 SPI 操作表会影响硬实时吗？

先看调用频率与调用粒度。一次 32 B 帧在 5.25 MHz 的线时为 **48.76 µs**。如果操作表按帧只分派一次，通常应优先核算队列、抢占和字节空隙。如果把分派放进逐字节或逐采样循环，开销会按调用次数累积。用反汇编确认生成路径，并用 DWT 测量目标构建。

### 12.3 HAL 应该包含 I²C repeated-start 或 SPI 命令和数据的组合吗？

应暴露通用总线原子性。I²C repeated-start 可以表达为消息数组，SPI 可以表达为同一 CS 窗口下的传输段列表。设备驱动负责解释哪一段是命令、地址、dummy byte 或负载。接口评审要检查每个后端是否能执行相同的波形语义。

### 12.4 API 返回超时后，是否可以马上重试？

要先确认三个状态。**控制器**是否重新可用，**从设备协议**是否还处于已知状态，**操作副作用**是否已经发生。超时发生在写命令的末尾时，从设备可能已经提交操作。检查器件忙状态、事务标识或读回结果，再由设备驱动决定恢复和重试。

### 12.5 总线 mutex 开启优先级继承，能否解决高优先级任务阻塞？

优先级继承可以使持锁任务更快获得 CPU。硬件已经开始的长帧仍需要完成，活跃 DMA 写入也有停止和清理成本。对紧急事务，应把低优先级最大帧、控制器恢复和交接时间纳入响应时间分析，再评估分帧或独立控制器。

### 12.6 DMA 完成中断里能直接通知设备驱动读取数据吗？

先确认中断的硬件含义。SPI TX DMA 完成通常只表明最后一个数据单元交给了外设，之后还需要等待移位结束。RX 方向还要按平台规则处理缓存与缓冲区所有权。ISR 可以记录完成事件，由所有者核对 SPI 状态、释放 CS 并发布可读缓冲区。

## 13. 课程核心总结

- 用**事务完成条件**定义 HAL。SPI 的完成条件同时涉及数据寄存器、移位状态、CS 时序和接收数据归属。
- 把 **BSP 配置、控制器恢复、设备协议恢复和业务重试**放在各自能验证的层级。
- 性能排序要明确指标。**调用开销**通常是内联最低，其次是直接或间接调用，跨任务提交还要计入队列与调度。**CPU 占用**方面，持续大块传输更可能受益于 DMA。**端到端延迟**取决于帧长、SCK、软件空隙、抢占和排队，需要板测。
- 选型顺序是**事务语义 → 所有权和上下文 → 时间预算 → 绑定与执行机制**。接口的可移植性最终由成功、超时及恢复行为的一致性验证。

## 14. 快速参考速查表

### 场景选型表

|场景|首选设计|验证重点|
|---|---|---|
|固定 MCU、启动期短帧|同步轮询与静态实例|首帧波形、CS、错误退出|
|多板型复用协议逻辑|`ops + ctx`|同一套协议测试能运行在 fake 和真实后端|
|多任务共享总线|单所有者与有界队列，或事务级 mutex|最大排队和阻塞、所有错误路径释放所有权|
|大块连续采样|DMA 与固定缓冲池|DMA 可达性、缓存一致性、完成及取消状态|
|低功耗外设域|在设备模型中集成电源状态|唤醒延迟、时基连续性、恢复与重配置顺序|

### 特性对比表

|特性|同步轮询|IRQ 驱动|DMA 驱动|
|---|---|---|---|
|CPU 工作量|等待加逐字节访问|随 IRQ 次数增长|配置、完成和错误处理为主|
|启动固定开销|低|取决于 IRQ 配置和通知路径|包含通道配置及缓冲管理|
|缓冲区归还|同步调用返回|完成或取消确认|DMA 停止访问且缓存同步完成|
|主要时序风险|抢占及字节间停顿|ISR 延迟和完成顺序|DMA TC 与外设结束时刻分离|
|典型负载|启动探测、短事务|中等吞吐、间歇事件|持续采样、大块数据搬运|

## 15. 学习效果自检

- [ ]  能为一个 SPI API 写出成功、超时、取消和恢复四种路径的硬件与缓冲区状态。
- [ ]  能用反汇编解释 DR 的 8 位访问，并用逻辑分析仪验证最后一个 SCK 边沿到 CS 释放的间隔。
- [ ]  能构造跨 TIM2 回绕、OVR、从设备不响应及在途帧超时测试。
- [ ]  能为共享总线计算最长低优先级事务对高优先级请求的阻塞。
- [ ]  能解释 FreeRTOS 收取超时后请求仍在途时，谁有权回收或复用缓冲区。
- [ ]  能拆分测量总线线时、CPU 周期、排队、抢占和结果发布延迟。

## 16. 实践与进阶路径

|梯度|实战任务|可验收成果|
|---|---|---|
|1. 契约与测试|实现 fake SPI 后端，对设备驱动注入成功、部分接收、超时和回绕|验证失败时上层丢弃数据，队列过期时后端未收到请求|
|2. 板级落地|在 STM32F407 接入 NOR，按照 CS、SCK 和 DR 顺序验证短帧|提交逻辑分析仪捕获、DWT 统计、链接 map 和故障恢复波形|
|3. 任务争用|引入 FreeRTOS 所有者线程，施加高优先级请求与长低优先级帧|提交队列水位、P99、最大观测阻塞及响应时间预算|
|4. DMA 迁移|加入 DMA 后端，测试中途取消、重复恢复及缓冲区复用|给出不同帧长下的 CPU 占用与端到端延迟交叉点|
|5. 产品化|移植到带 D-cache 的 MCU，补齐低功耗与运行时电源状态|证明时基、电源、缓存与设备生命周期在唤醒和故障路径中一致|

进阶可阅读 **CMSIS-Driver SPI、Zephyr 设备模型、Linux SPI message/transfer 模型**，重点比较它们如何表达一次事务、多个传输段、设备配置和异步完成。用同一设备驱动的实际时序需求检验抽象边界，比逐个对照 API 名称更能发现移植成本。