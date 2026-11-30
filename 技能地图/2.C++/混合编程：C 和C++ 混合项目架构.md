
> 本课讨论如何在同一固件工程中组织 C 与 C++ 模块：语言边界放在哪里、依赖如何流动、构建与链接如何配置、C++ 运行时如何裁剪，以及如何在不牺牲实时性和可维护性的前提下渐进迁移。重点不是“让两种语言能链接”，而是建立**清晰、可测、可演进的模块边界**。

---

## 1. 学习目标

### 理解

- 理解 C/C++ 混合工程中编译、链接、初始化与运行时支持的差异。
- 理解 C ABI 与 C++ 内部接口各自适用的边界。
- 理解 C++ 静态对象初始化、异常、RTTI、堆分配对嵌入式工程的影响。

### 掌握

- 掌握 C/C++ 文件、头文件、模块和构建目标的组织方式。
- 掌握用 C ABI 封装 C++ 实现、用 C++ 包装遗留 C 模块的基本架构。
- 掌握统一编译选项、链接驱动、启动文件和运行库配置的方法。

### 精通

- 能诊断混合工程中的符号链接失败、初始化顺序问题、重复运行库、ABI 配置不一致和静态构造开销。
- 能设计 C 与 C++ 的所有权、错误传递、回调、并发和测试边界。
- 能制定逐步迁移方案，让旧 C 代码与新 C++ 模块并行演进。

### 能够设计

- 能设计适用于 MCU、RTOS 或 Bootloader 的混合语言分层架构。
- 能基于实时性、资源预算、团队协作和工具链约束选择 C/C++ 边界。
- 能建立构建检查、符号审计、代码规范和回归测试机制。

---

## 2. 前置要求

### 知识要求

- 熟悉 C 与 C++ 基本语法、头文件、函数指针、结构体和模块化编译。
- 理解目标文件、静态库、链接脚本、启动文件和符号解析。
- 了解 MCU 启动流程：复位入口、`.data` 拷贝、`.bss` 清零、运行时初始化和 `main()`。
- 了解 RTOS 任务、ISR、队列、互斥锁及对象生命周期。

### 技能要求

- 能使用 C 和 C++ 编译器分别生成目标文件。
- 能阅读构建系统（Make、CMake、IDE 工程文件）中的源文件语言、编译选项和链接选项。
- 能使用 `nm`、`readelf`、`objdump` 和 map 文件定位链接问题。
- 能在目标板测量代码大小、RAM 占用、启动时间和调用延迟。

---

## 3. 技术概述

### 3.1 混合项目架构的定义

C/C++ 混合项目是指一个固件中同时存在由 C 编译器编译的 `.c` 文件和由 C++ 编译器编译的 `.cpp` 文件，最终由链接器合并成同一映像。

典型目标不是让所有代码都遵循同一种语言风格，而是：

- 用 C 维持稳定、轻量、工具链依赖少的底层接口；
- 用 C++ 在合适的模块内封装状态、资源生命周期和复杂逻辑；
- 用明确的边界控制 ABI、运行时、错误和所有权。

### 3.2 技术价值

- **渐进迁移**：不需要一次性重写成熟 C 驱动和协议栈。
- **边界稳定**：C ABI 适合跨模块、跨团队和供应商接口。
- **局部表达能力**：C++ 可在模块内部使用 RAII、封装和类型安全。
- **故障隔离**：把异常、动态分配和复杂运行时限制在可控区域。
- **成本可量化**：可以逐模块评估代码尺寸、RAM、启动时间和维护成本。

### 3.3 常见架构形态

1. **C 核心 + C++ 新模块**：旧系统主体为 C，新功能使用 C++，通过 C ABI 集成。
2. **C++ 应用 + C 底层库**：上层服务用 C++，底层 HAL/SDK/协议栈保持 C。
3. **C ABI 门面 + C++ 实现**：对外暴露 C 函数和不透明句柄，内部使用 C++ 类。
4. **分层混合**：启动与芯片底层为 C/汇编，驱动和服务混合，应用层主要使用 C++。
5. **双镜像共享 ABI**：Bootloader 与应用分别构建，通过版本化 C ABI 或序列化数据交互。

---

## 4. 核心特性横向对比

|架构方案|典型边界|优点|代价|适用场景|
|---|---|---|---|---|
|全部 C|C 函数、结构体、函数指针|工具链简单，ABI 较直接，运行时需求少|资源所有权、模块封装需人工维护|小型固件、供应商 SDK、极限资源系统|
|C 主体 + C++ 功能模块|C API 进入 C++ 模块|迁移风险可控，适合存量系统|C ABI 门面需要维护|旧 C 产品逐步引入 C++|
|C++ 主体 + C 底层|C++ 封装 C HAL/SDK|上层类型安全、生命周期表达清晰|需要管理 C++ 运行时与启动初始化|中大型新项目|
|C ABI + C++ 实现|C 句柄和函数包装 C++ 对象|对外接口稳定，隐藏实现|包装层、句柄和错误转换有开销|插件式模块、跨团队 SDK、稳定接口|
|直接暴露 C++ ABI|类、模板、C++ 函数跨模块|使用便利，代码少|编译器和 ABI 耦合强|同一工具链、同一固件、强绑定模块|

---

## 5. 底层原理与功能特性深度解析

### 5.1 编译阶段与链接阶段

每个源文件独立编译：

```
driver.c      -> driver.o       (C 编译器)
service.cpp   -> service.o      (C++ 编译器)
startup.S     -> startup.o      (汇编器)
                         |
                         v
                    链接器 + 链接脚本
                         |
                         v
                     firmware.elf
```

重要原则：

- `.c` 文件通常由 C 编译器编译，`.cpp` 文件由 C++ 编译器编译。
- 头文件自身不单独编译；它的内容按包含它的源文件语言解释。
- 最终链接通常建议使用 C++ 驱动（如 `g++`、`arm-none-eabi-g++`），确保 C++ 运行库及初始化支持按预期链接。
- 只要直接调用正确的 C++ 链接驱动，仍需明确检查是否引入不需要的标准库、异常或其他运行时组件。

### 5.2 推荐分层

```
+---------------------------------------------------+
| 应用层：C++ 或 C，业务状态机、产品策略             |
+---------------------------------------------------+
| 服务层：可混合，队列、存储、通信、诊断             |
+---------------------------------------------------+
| C ABI 边界：稳定函数、错误码、句柄、回调           |
+---------------------------------------------------+
| 驱动/HAL/RTOS/供应商 SDK：多为 C                   |
+---------------------------------------------------+
| 启动、汇编、链接脚本、芯片寄存器：C/汇编           |
+---------------------------------------------------+
```

架构上应让依赖从上层向下层流动。底层驱动不应依赖应用层 C++ 类、业务对象或容器类型。

### 5.3 目录与目标组织

示例目录：

```
firmware/
├── startup/
│   ├── startup.S
│   └── system_init.c
├── platform/
│   ├── hal/
│   │   ├── uart.c
│   │   └── gpio.c
│   └── rtos/
├── components/
│   ├── sensor/
│   │   ├── include/sensor_api.h
│   │   ├── sensor_api.cpp
│   │   └── sensor_core.cpp
│   └── protocol/
│       ├── protocol.c
│       └── protocol.h
├── app/
│   └── main.cpp
└── tests/
```

文件命名不是架构本身，但能让语言边界、模块所有权和构建规则更容易审查。

### 5.4 C ABI 门面与 C++ 内部实现

公共头文件只表达 C 可理解的接口：

```
/* include/control_api.h */
#ifndef CONTROL_API_H
#define CONTROL_API_H

#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

typedef struct control_handle control_handle_t;

typedef enum {
    CONTROL_OK = 0,
    CONTROL_EINVAL = -1,
    CONTROL_ESTATE = -2,
    CONTROL_ENOMEM = -3,
    CONTROL_EINTERNAL = -4
} control_status_t;

control_status_t control_create(control_handle_t **out);
control_status_t control_start(control_handle_t *handle,
                               uint32_t mode);
control_status_t control_stop(control_handle_t *handle);
void control_destroy(control_handle_t *handle);

#ifdef __cplusplus
}
#endif

#endif
```

C++ 实现：

```
#include "control_api.h"

#include <new>

namespace {
class ControlService {
public:
    control_status_t start(uint32_t mode) noexcept
    {
        if (mode > 3U) {
            return CONTROL_EINVAL;
        }
        running_ = true;
        mode_ = mode;
        return CONTROL_OK;
    }

    control_status_t stop() noexcept
    {
        running_ = false;
        return CONTROL_OK;
    }

private:
    uint32_t mode_{0};
    bool running_{false};
};
}

struct control_handle {
    ControlService service;
};

extern "C" control_status_t control_create(control_handle_t **out)
{
    if (out == nullptr) {
        return CONTROL_EINVAL;
    }
    *out = nullptr;

    control_handle_t *h = new (std::nothrow) control_handle{};
    if (h == nullptr) {
        return CONTROL_ENOMEM;
    }

    *out = h;
    return CONTROL_OK;
}

extern "C" control_status_t control_start(control_handle_t *handle,
                                          uint32_t mode)
{
    if (handle == nullptr) {
        return CONTROL_EINVAL;
    }

    try {
        return handle->service.start(mode);
    } catch (...) {
        /* 不允许异常穿过 C ABI。若使用 -fno-exceptions，
           应去掉 try/catch，并确保实现不抛异常。 */
        return CONTROL_EINTERNAL;
    }
}

extern "C" control_status_t control_stop(control_handle_t *handle)
{
    if (handle == nullptr) {
        return CONTROL_EINVAL;
    }
    return handle->service.stop();
}

extern "C" void control_destroy(control_handle_t *handle)
{
    delete handle;
}
```

嵌入式项目若禁止堆分配，应将 `new` 替换为静态对象池或调用方提供存储的方案，并把线程安全和对象数量上限写入接口契约。

### 5.5 C++ 包装遗留 C 模块

遗留 C 模块：

```
/* legacy_timer.h */
#ifndef LEGACY_TIMER_H
#define LEGACY_TIMER_H

#ifdef __cplusplus
extern "C" {
#endif

typedef void (*legacy_timer_cb_t)(void *context);
int legacy_timer_start(uint32_t period_ms,
                       legacy_timer_cb_t callback,
                       void *context);
void legacy_timer_stop(void);

#ifdef __cplusplus
}
#endif

#endif
```

C++ 封装：

```
#include "legacy_timer.h"

#include <cstdint>

class TimerService {
public:
    int start(uint32_t period_ms)
    {
        return legacy_timer_start(period_ms, &TimerService::thunk, this);
    }

    void stop()
    {
        legacy_timer_stop();
    }

private:
    static void thunk(void *context)
    {
        if (context == nullptr) {
            return;
        }
        static_cast<TimerService *>(context)->onTimeout();
    }

    void onTimeout() noexcept
    {
        /* ISR/回调上下文应保持短小；重工作投递到任务。 */
    }
};
```

若回调来自中断，`thunk` 及其调用链必须符合 ISR 约束。析构对象前必须停止定时器，并确认无在途回调。

### 5.6 C++ 启动初始化与静态对象

C++ 全局/静态对象可能需要运行时初始化。常见启动路径：

```
Reset_Handler
  -> 系统时钟/内存初始化
  -> 拷贝 .data、清零 .bss
  -> 调用 C/C++ 初始化数组（工具链实现相关）
  -> main()
```

如果启动文件没有正确调用 `.init_array` 等初始化机制，带构造函数的全局对象可能未初始化。反之，开启后也可能增加启动时间和初始化依赖。

建议：

- 避免依赖跨翻译单元全局对象的初始化顺序。
- 优先使用局部静态对象时，要确认编译器对线程安全初始化的实现和成本。
- RTOS 启动前不要在全局构造函数中调用尚未初始化的 HAL、锁或队列。
- 对关键系统对象采用显式 `init()`，由应用启动顺序统一管理。
- 对工具链生成的初始化代码和链接脚本进行审查，而不是假设 IDE 自动处理正确。

---

## 6. 性能量化分析

### 6.1 不能用单一数字描述混合架构

C/C++ 混合本身没有固定的运行时开销。主要成本来自：

- C++ 运行库、异常、RTTI、标准库和静态构造；
- 边界包装层、句柄检查和间接回调；
- 动态分配、同步机制和对象生命周期管理；
- 编译选项、LTO、垃圾回收段和链接方式。

因此，性能数据必须以**目标平台、工具链、选项和构建镜像**为单位。

### 6.2 可执行测量计划

每个项目至少建立以下基线：

|指标|测量方式|记录项|
|---|---|---|
|Flash/ROM|ELF/map 文件段统计|`.text`、`.rodata`、初始化表、运行库段|
|静态 RAM|`.data + .bss`|按模块归属统计|
|栈峰值|RTOS 高水位标记、栈哨兵|任务名、负载、最大值|
|启动时间|GPIO 翻转、DWT/硬件定时器|Reset 到 `main()`、任务就绪时间|
|API 延迟|DWT 或定时器重复测量|中位数、最大值、频率、优化选项|
|最坏响应时间|高负载和中断干扰测试|优先级、干扰任务、超时条件|

建议在以下配置之间做增量对比：

```
基线 C 工程
基线 + 空 C++ 翻译单元
基线 + C++ 对象/异常关闭
基线 + 当前生产 C++ 配置
基线 + LTO / 其他优化配置
```

“空 C++ 文件”通常不等同于“零成本”，因为驱动、链接和运行时配置可能带入额外符号。

### 6.3 量化公式

Flash 变化：

ΔFlash=FlashC/C++ build−FlashC baselineΔFlash=FlashC/C++ build​−FlashC baseline​

静态 RAM 变化：

ΔRAMstatic=(.data+.bss)C/C++−(.data+.bss)CΔRAMstatic​=(.data+.bss)C/C++​−(.data+.bss)C​

边界调用平均时间：

Tavg=Tend−TstartN−Tmeasurement overheadTavg​=NTend​−Tstart​​−Tmeasurement overhead​

栈预算应包含最坏调用链：

Stackrequired≥max⁡(Stackcall chain)+ISRnesting+safety marginStackrequired​≥max(Stackcall chain​)+ISRnesting​+safety margin

使用异常、递归、深层虚函数或复杂格式化时，必须单独核算最坏栈深度。

### 6.4 瓶颈与优化收益判断

- 若主要增加在 `.text`，审查运行库、模板实例化、异常、格式化和未裁剪段。
- 若 `.data` 增加，审查非零初始化全局对象和静态表。
- 若启动变慢，审查全局构造函数、初始化数组和启动阶段的硬件访问。
- 若栈增加，审查 C++ 异常展开信息、调用链、局部对象和回调嵌套。
- 若 API 延迟增加，比较反汇编并区分句柄检查、间接调用、锁和调度成本。

优化收益必须通过目标板 A/B 构建验证。关闭 RTTI 或异常可能缩小镜像，但也会改变错误处理和调试能力，不应只以代码体积做决策。

---

## 7. 应用场景选型指南

### 7.1 纯文本决策流程图

```
项目中是否已有成熟 C 模块或供应商 C SDK？
|
+-- 是 --> 保持其 C 接口稳定，不为“统一语言”强行重写
|          |
|          +-- 新模块是否需要封装状态和生命周期？
|                 |
|                 +-- 是 --> 内部使用 C++，对外暴露 C ABI 或受控 C++ 接口
|                 +-- 否 --> 继续使用 C，减少运行时与团队切换成本
|
+-- 否 --> 评估团队、工具链、资源预算和安全规范
           |
           +-- 需要跨团队/跨编译器稳定接口？
           |      +-- 是 --> C ABI 作为模块边界，内部语言可独立演进
           |
           +-- 主要在单一工具链和单一固件内部协作？
                  +-- 是 --> 可使用 C++ 内部接口，但限制 ABI 泄露
```

### 7.2 典型场景需求—方案—理由

|场景需求|推荐方案|理由|
|---|---|---|
|存量 C 产品加入新状态机|C 主体 + C++ 子模块 + C ABI|迁移范围小，回滚容易|
|厂商 HAL/协议栈为 C|保留 C 底层，C++ 在上层包装|避免复制或修改供应商代码|
|多团队交付独立组件|稳定 C ABI 或协议化消息边界|降低编译器与源码耦合|
|极限 ROM/RAM MCU|逐模块测量后引入 C++ 子集|避免未经验证的运行时成本|
|强调复杂资源生命周期|C++ 模块内部 RAII，边界保持 C ABI|内部安全性与外部稳定性兼得|
|Bootloader 与应用独立升级|版本化 C ABI、共享格式或 IPC|不能依赖相同 C++ 对象布局|

---

## 8. 工程最佳实践

### 8.1 设计原则

1. **语言不是分层依据**：按职责、变更频率和所有权分层，而非简单划分“C 在底层、C++ 在上层”。
2. **边界优先稳定**：长期接口优先使用 C ABI、明确消息格式或协议。
3. **C++ 运行时可见**：明确异常、RTTI、堆、静态构造、标准库的启用策略。
4. **依赖方向单向**：底层不依赖上层类型；避免 C 头文件包含 C++ 头文件。
5. **资源所有权唯一**：跨语言资源由创建方释放，或通过匹配 API 释放。
6. **错误语义一致**：跨边界使用错误码或状态结果，不依赖异常传播。
7. **并发契约显式**：标明 API 是否线程安全、是否可 ISR 调用、是否可能阻塞。

### 8.2 选型决策矩阵

|维度|倾向全 C|倾向引入 C++|判断要点|
|---|---|---|---|
|供应商接口|是|包装即可|不修改外部 ABI|
|多实例状态管理|可实现但易复杂|是|C++ 封装所有权更自然|
|ROM/RAM 极限|倾向|需测量|目标板测量优先于语言偏好|
|复杂资源生命周期|人工约定多|倾向|RAII 可降低遗漏释放风险|
|跨工具链长期 ABI|C ABI|C++ 内部实现|接口与实现语言分离|
|团队熟练度不足|倾向|逐步引入|先建立子集和审查规范|
|安全认证/可审计性|依赖规范|可用受限子集|以项目编码标准为准|

### 8.3 工业级代码与构建规范

- C 文件使用 C 编译模式，C++ 文件使用 C++ 编译模式；禁止让构建系统将 `.c` 意外按 C++ 编译，反之亦然。
- 项目级统一 CPU、FPU、浮点 ABI、优化、告警、LTO 和调试信息选项。
- 链接阶段使用 C++ 驱动，并在 map 文件中审计实际进入镜像的运行库符号。
- 为 C++ 子集制定明确禁用项，例如异常、RTTI、全局构造函数、递归、堆分配等；是否禁用由项目需求决定。
- 头文件保持自包含，C ABI 头文件必须通过 C 和 C++ 双重编译测试。
- 将模块构建为独立库或目标，公开头文件与内部头文件分离。
- 对跨模块接口执行符号白名单、结构体布局检查和 ABI 版本检查。
- 不在公共头文件中暴露 `std::` 类型、C++ 引用、模板类和实现类布局。
- 使用 CI 运行静态分析、单元测试、链接符号检查和大小回归。

### 8.4 CMake 组织示例

```
cmake_minimum_required(VERSION 3.20)
project(firmware LANGUAGES C CXX ASM)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(platform STATIC
    platform/hal/gpio.c
    platform/hal/uart.c
)

target_include_directories(platform PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/platform/include
)

add_library(control STATIC
    components/control/control_api.cpp
    components/control/control_core.cpp
)

target_include_directories(control PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/components/control/include
)

target_link_libraries(control PRIVATE platform)

add_executable(firmware
    startup/startup.S
    startup/system_init.c
    app/main.cpp
)

target_link_libraries(firmware PRIVATE control platform)

# CPU、ABI、链接脚本等工程选项应统一放在 toolchain 文件或公共配置目标中。
target_compile_options(control PRIVATE
    $<$<COMPILE_LANGUAGE:CXX>:-Wall;-Wextra;-Werror>
)
```

提示：交叉编译器、裸机链接参数、启动文件、链接脚本和运行库选项通常应封装在 toolchain 文件或公共接口目标中，避免散落在各模块。

---

## 9. 常见错误与避坑指南

### 错误一：把整个工程都强制当成 C++ 编译

错误做法：

```
将所有 .c 文件都通过 C++ 编译器处理
```

根因：

- C 与 C++ 类型规则和关键字集合不同；
- 隐式 `void *` 转换、限定符和函数声明规则可能不同；
- 供应商 C 源码可能依赖 C 语言语义。

正确做法：

- `.c` 使用 C 编译器；
- `.cpp` 使用 C++ 编译器；
- 通过兼容头文件和 C ABI 连接。

风险：出现大量无关编译失败，或由于隐式转换与重载差异引入行为变化。

### 错误二：最终使用 C 链接驱动，漏掉 C++ 运行时

错误示例：

```
arm-none-eabi-gcc *.o -T linker.ld -o firmware.elf
```

根因：C 驱动可能没有按预期拉入 C++ 初始化支持或运行库。

正确做法：

```
arm-none-eabi-g++ startup.o main.o module.o \
    -T linker.ld -Wl,-Map=firmware.map -o firmware.elf
```

但仍需审查链接参数和运行库；“使用 C++ 驱动”不代表运行时配置自动正确。

风险：链接缺少 `__cxa_*`、初始化函数等符号，或运行期构造函数未执行。

### 错误三：假设全局 C++ 构造函数一定运行

错误做法：

```
static Driver g_driver;  // 假设 reset 后即可使用
```

根因：启动文件、链接脚本或工具链未正确处理 C++ 初始化数组；构造顺序也可能依赖不明确。

正确做法：

```
static Driver g_driver;

extern "C" int app_services_init(void)
{
    return g_driver.init();
}
```

并确认启动流程正确执行初始化；关键硬件初始化使用显式阶段化初始化更容易审计。

风险：对象内部状态未建立，访问未初始化硬件或造成启动阶段崩溃。

### 错误四：C 头文件直接暴露 C++ 类型

错误：

```
#include <string>
void set_name(const std::string &name);
```

根因：C 编译器不能解析 C++ 头文件和类型，接口 ABI 也与特定实现绑定。

正确做法：

```
int set_name(const char *data, uint32_t length);
```

或者使用不透明句柄和 C ABI 函数。

风险：C 模块无法编译；接口被编译器、标准库版本和 ABI 绑定。

### 错误五：C 与 C++ 使用不同 ABI 编译选项

错误示例：

```
platform: -mfloat-abi=soft
application: -mfloat-abi=hard
```

根因：参数传递、寄存器约定或数据布局不一致。

正确做法：

- 将 CPU、FPU、浮点 ABI、对齐、打包和调用约定统一定义在公共构建配置中。
- 对每个静态库和目标文件检查属性与工具链报告。

风险：链接成功但调用时参数错乱，出现难以复现的运行期故障。

### 错误六：C 回调持有已销毁的 C++ 对象

错误：

```
register_callback(&Service::thunk, this);
delete this;
```

根因：注销与对象销毁竞争，仍有在途回调使用旧 `context`。

正确做法：

1. 禁止新的回调进入；
2. 注销回调；
3. 等待已进入回调退出；
4. 清空上下文；
5. 再销毁对象。

风险：Use-after-free、内存破坏、偶发 HardFault。

### 错误七：每个 C++ 模块自行定义运行库与全局配置

错误做法：各库分别设置异常、RTTI、ABI、浮点选项和标准库版本。

根因：构建配置没有统一所有权。

正确做法：在顶层 toolchain 文件或公共构建目标中集中定义，并通过 CI 检查各目标的实际编译命令。

风险：重复运行库、ODR 问题、链接行为不可预测和 ABI 不兼容。

---

## 10. 多机制组合使用方案

### 10.1 推荐协同架构

```
应用任务（C 或 C++）
       |
       | 稳定接口：错误码、句柄、固定宽度类型
       v
C ABI 边界层
       |
       +-- 参数检查
       +-- 所有权与生命周期管理
       +-- 错误映射
       +-- 回调上下文桥接
       +-- 异常隔离（若启用异常）
       |
       v
C++ 内部服务对象
       |
       +-- RAII 管理资源
       +-- 内部 C++ 接口
       +-- RTOS/驱动适配层
       v
C HAL / RTOS / 供应商库
```

边界层不应承载业务逻辑。其职责是建立语言和 ABI 适配，而不是形成第二套服务实现。

### 10.2 完整模块框架

```
components/storage/
├── include/
│   └── storage_api.h       # C ABI 公共接口
├── internal/
│   ├── storage_service.hpp # 仅 C++ 内部使用
│   └── storage_adapter.hpp
├── storage_api.cpp         # C ABI 门面
├── storage_service.cpp     # C++ 实现
├── storage_backend.c       # 可复用的 C 后端
└── CMakeLists.txt
```

C API 头文件：

```
#ifndef STORAGE_API_H
#define STORAGE_API_H

#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

typedef struct storage_handle storage_handle_t;

typedef enum {
    STORAGE_OK = 0,
    STORAGE_EINVAL = -1,
    STORAGE_EIO = -2,
    STORAGE_EBUSY = -3,
    STORAGE_EINTERNAL = -4
} storage_status_t;

typedef struct {
    uint32_t struct_size;
    uint32_t version;
    uint32_t flags;
} storage_config_t;

storage_status_t storage_open(const storage_config_t *config,
                              storage_handle_t **out);
storage_status_t storage_read(storage_handle_t *handle,
                              uint32_t offset,
                              void *buffer,
                              uint32_t length,
                              uint32_t *read_length);
storage_status_t storage_close(storage_handle_t *handle);

#ifdef __cplusplus
}
#endif

#endif
```

设计说明：

- `struct_size` 和 `version` 为接口演进预留条件。
- `buffer` 的有效期限制在调用期间，还是允许异步保留，必须写清楚。
- `read_length` 在失败时的值必须定义，避免调用方读取未初始化数据。
- API 若可能阻塞，应明确最大阻塞时间或改为异步接口。
- 无堆构建时，可使用固定容量对象池并返回 `STORAGE_EBUSY` 或资源耗尽错误。

---

## 11. 工业级实际案例分析

### 案例一：存量 C 工控产品逐步引入 C++

**需求**

- 现有固件由 C、RTOS 和供应商驱动构成；
- 新增多实例传感器管理、状态机和故障恢复逻辑；
- 需要控制迁移风险和代码尺寸变化。

**架构设计**

```
旧 C 任务/驱动
      |
      | C API
      v
C ABI 门面
      |
      v
C++ SensorManager / FaultManager
      |
      v
旧 C HAL/RTOS
```

**设计要点**

- 不修改稳定驱动接口，先由 C++ 侧包装。
- C++ 模块先从无异常、无 RTTI、无全局构造函数的受控子集开始。
- 每次引入一个模块，记录 `.text`、`.data`、`.bss`、栈和启动时间变化。
- 回滚方式是链接回旧 C 实现或使用构建开关，而非大规模分支改造。

### 案例二：C++ 应用调用厂商 C SDK

**需求**

- 供应商提供 C HAL 和通信 SDK；
- 上层业务有多个设备实例与复杂状态；
- SDK 更新时尽量不影响业务逻辑。

**架构设计**

```
C++ 业务服务
    |
C++ Adapter / RAII wrapper
    |
供应商 C SDK
    |
芯片外设
```

**设计要点**

- 用 C++ 适配器封装 C 资源句柄，但不把 SDK 类型传播到业务层。
- 统一检查 SDK 的线程安全、ISR 属性和回调注销语义。
- 由适配器负责配对调用 `open/close`、`register/unregister`。
- 若外部模块也需要调用该服务，另设版本化 C ABI，而不是直接暴露 C++ 类。

### 案例三：Bootloader 与应用共享升级能力

**需求**

- Bootloader 体积和启动时间严格受限；
- 应用使用 C++，Bootloader 主要使用 C；
- 升级镜像格式需长期兼容。

**架构设计**

- Bootloader 内部可继续使用 C；与应用交互采用明确的镜像格式、共享协议或版本化 C ABI。
- 需要跨映像传递的数据逐字段序列化，避免直接复制 C/C++ 结构体内存。
- 固定调用约定、地址布局、结构版本和 CRC/签名验证逻辑。
- C++ 构造、异常和标准库不能成为 Bootloader 外部接口依赖。

**设计要点**

Bootloader 与应用即使由同一工具链构建，也可能独立升级；因此不能依赖 C++ 类布局、全局初始化顺序或未版本化结构体。

---

## 12. 高频问题深度答疑

### Q1：混合工程中是否应该“上层 C++、底层 C”？

这是一种常见组织方式，但不是硬规则。更重要的是依赖方向和边界稳定性。若底层驱动由供应商提供，保持 C 往往合理；若某个驱动模块内部状态和资源复杂，也可用 C++ 实现，但不应让底层依赖业务对象。

### Q2：所有模块边界都应该使用 `extern "C"` 吗？

不应该。`extern "C"` 适合长期稳定、需要 C 调用或跨语言使用的接口。若模块在同一构建、同一工具链、同一发布单元内，C++ 内部接口可更自然。过度 C 化会增加包装和重复转换代码。

### Q3：C++ 运行时一定会显著增加固件体积吗？

不一定。增加多少取决于实际使用特性、链接器段回收、模板实例化和运行库配置。最可靠的方法是用相同工具链和选项做 A/B 构建，检查 map 文件和反汇编。不能用“C++ 一定大”或“只用一点 C++ 没成本”代替测量。

### Q4：项目禁用异常后，C++ 代码是否就没有运行时风险？

不是。禁用异常后仍可能有静态初始化、堆分配、标准库、线程安全初始化、虚函数和栈深度等问题。禁用异常还意味着必须使用明确错误返回机制，并确保代码不会触发需要异常处理的路径。

### Q5：为什么推荐 C ABI 门面，而不是让 C 直接调用 C++ 类？

C 不具备表达类、引用、模板和成员函数指针的能力；直接暴露 C++ ABI 会增加编译器和版本耦合。C ABI 门面使用函数、固定类型、错误码和不透明句柄，便于审查、测试和迁移。

### Q6：C++ 静态对象初始化由谁负责？

由工具链运行时、启动代码和链接脚本协同完成。启动文件需要在进入 `main()` 前执行相应初始化流程。裸机工程不能仅凭编译成功判断初始化正确，应检查启动汇编、链接段和初始化数组，并在目标板验证。

---

## 13. 课程核心总结

- 混合工程的核心是**边界治理**，不是语言统一。
- C/C++ 文件应分别按其语言语义编译，通过明确接口连接。
- 面向长期稳定、跨团队或由 C 调用的接口，优先采用 C ABI；C++ 类和模板留在模块内部。
- 构建系统必须统一 CPU、浮点 ABI、调用约定、编译器选项和链接运行库。
- 裸机工程必须审查 C++ 初始化路径、静态构造和启动顺序。
- 异常、RTTI、堆、标准库和全局对象的使用策略应项目化，而不是由每个模块自行决定。
- 资源所有权、错误传递、线程安全、ISR 可调用性和回调注销必须写进接口契约。
- 性能与体积通过目标平台 A/B 测量；混合本身不存在固定成本。

通用选型结论：

```
稳定边界：C ABI / 明确协议
模块内部：按职责选择 C 或受控 C++ 子集
底层供应商代码：尽量保持原接口
构建和运行时：统一管理、持续测量
```

---

## 14. 快速参考速查表

### 14.1 场景选型表

|需求|建议|
|---|---|
|旧 C 系统逐步迁移|保留 C 主体，按模块引入 C++|
|供应商提供 C SDK|保留 SDK，增加 C++ 适配层|
|多语言团队共享接口|C ABI 或明确定义的消息协议|
|同一固件内部紧密协作|可用 C++ 内部接口，限制 ABI 泄露|
|Bootloader 与应用独立升级|版本化接口或序列化格式|
|资源极限系统|先做 A/B 构建和目标板测量，再决策|
|C++ 静态对象用于裸机启动|审查启动文件、链接脚本和初始化数组|

### 14.2 架构特性对比表

|维度|C 核心 + C++ 模块|C++ 核心 + C 底层|直接 C++ ABI 跨模块|
|---|---|---|---|
|存量迁移风险|低到中|中到高|高|
|C 接口兼容|高|高|低|
|内部封装能力|局部增强|强|强但耦合|
|工具链约束|中|中到高|高|
|运行时治理|局部|全面|全面且 ABI 敏感|
|适合作为长期外部接口|**适合 C ABI**|**适合 C ABI**|通常不推荐|

---

## 15. 学习效果自检

- [ ]  能画出 C/C++ 混合项目的编译、链接和启动初始化流程。
- [ ]  能设计按模块分层、依赖单向的项目目录和构建目标。
- [ ]  能说明为什么最终链接通常使用 C++ 编译驱动，并知道仍需审查运行库。
- [ ]  能为 C++ 模块设计 C ABI 门面和不透明句柄。
- [ ]  能说明 C++ 全局构造函数依赖启动文件、链接脚本和工具链运行时。
- [ ]  能制定异常、RTTI、堆分配和静态对象的项目策略。
- [ ]  能定位浮点 ABI 或编译选项不一致导致的链接/运行期问题。
- [ ]  能测量混合工程的 ROM、RAM、启动时间、栈和接口延迟。
- [ ]  能设计对象注销、回调同步和跨语言资源所有权规则。

---

## 16. 实践与进阶路径

### 阶段一：构建与链接验证

- 建立一个包含 C、C++ 和汇编启动文件的最小工程。
- 确认 `.c` 与 `.cpp` 分别由对应编译器处理。
- 将最终链接切换为 C++ 驱动，生成 map 文件并检查新增符号。
- 分别验证启用和禁用静态构造时的启动路径。

### 阶段二：模块边界设计

- 为一个 C++ 服务实现 C ABI 门面、不透明句柄、错误码和生命周期接口。
- 为一个遗留 C 驱动增加 C++ RAII 适配器。
- 编写 C 与 C++ 两份头文件独立编译测试。
- 对所有回调实现注销和在途回调保护。

### 阶段三：运行时与资源预算

- 分别构建 C 基线、最小 C++ 配置和生产 C++ 配置。
- 比较 `.text`、`.rodata`、`.data`、`.bss`、初始化表和 map 文件。
- 测量启动时间、任务栈水位和关键 API 延迟。
- 对异常、RTTI、堆分配、全局对象逐项做启用/禁用 A/B 验证。

### 阶段四：工业化治理

- 将 ABI 配置、编译选项和链接参数集中到 toolchain 文件或公共构建目标。
- 增加 CI：独立头文件编译、导出符号检查、大小回归、静态分析和单元测试。
- 对每个接口记录线程安全、阻塞性、ISR 属性、所有权与错误语义。
- 制定模块版本和迁移策略，防止 C++ 实现细节泄漏到稳定接口。

### 进阶方向

- C/C++ ABI 兼容性与工具链升级策略。
- 裸机 C++ 运行时裁剪与启动初始化机制。
- RTOS 下 RAII、任务取消和异步资源生命周期设计。
- 构建系统中的交叉编译、链接时优化和段回收。
- 混合工程的静态分析、接口契约测试与安全编码规范。