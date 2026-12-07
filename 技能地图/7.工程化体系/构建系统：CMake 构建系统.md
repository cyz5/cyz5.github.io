
> 本课面向使用 CMake 管理 **Cortex-M 裸机 / RTOS 固件**的工程师，重点讲解 target-based 架构、工具链配置、交叉编译、链接脚本、生成文件、构建目录隔离和 CI。
> 
> **CMake 负责生成构建图，不负责替代编译器和链接器。** 最终行为取决于生成器（Ninja、Unix Makefiles 等）、编译器和工具链。示例中的芯片、启动文件和地址均为占位配置，需按实际工程修改。

## 1. 学习目标

### 理解

- 理解 CMake 的 configure、generate、build 三阶段。
- 理解 target-based 架构、`PRIVATE` / `PUBLIC` / `INTERFACE` 属性的传播语义。
- 理解 CMake 工程如何描述源文件、头文件、编译选项、链接库和链接脚本。
- 理解交叉编译工具链文件、缓存变量和构建目录之间的关系。

### 掌握

- 掌握编写面向固件的 `CMakeLists.txt`。
- 掌握为 Cortex-M 配置 CPU、FPU、ABI、链接脚本和固件产物转换。
- 掌握使用独立 build directory 构建多个板卡和配置。
- 掌握生成代码、单元测试、尺寸检查和烧录目标的基本建模方式。

### 精通

- 精通 CMake target 属性传播、生成器表达式、构建配置和工具链初始化时机。
- 精通交叉编译下的 `try_compile()`、测试运行、链接器驱动和 sysroot 问题。
- 精通增量构建、依赖追踪、CMake 缓存、可复现性和 CI 构建矩阵治理。

### 能够设计

- 能够设计多板卡、多产品、多配置的 CMake 固件工程架构。
- 能够定义模块 target、依赖边界和统一的编译 / 链接策略。
- 能够建立覆盖配置、构建、测试、尺寸审查和发布打包的工程流水线。

## 2. 前置要求

### 知识要求

- 熟悉 C / C++ 编译、链接、目标文件、静态库和链接脚本。
- 了解 Cortex-M 启动流程、Flash / RAM 布局及启动代码初始化责任。
- 了解交叉编译、CPU / FPU / ABI 编译参数。
- 具备 GNU Make 或 Ninja 的基本使用经验。

### 技能要求

- 能使用 GCC / Clang 等工具链构建固件。
- 能阅读 ELF、map 文件和完整编译 / 链接命令。
- 能使用 CMake 命令行完成配置和构建。
- 能通过调试器检查向量表、栈指针和关键内存地址。

## 3. 技术概述

### 3.1 CMake 的职责

CMake 是构建系统生成器。它读取 `CMakeLists.txt` 和工具链配置，生成 Ninja、Unix Makefiles、Visual Studio 等构建系统所需的规则。

```
CMakeLists.txt + toolchain file + 配置参数
                   │
                   ▼
              CMake configure
                   │
                   ▼
               generate
                   │
                   ├── build.ninja
                   └── Makefile
                         │
                         ▼
                   编译器 / 链接器
                         │
                         ▼
                   ELF / map / BIN
```

三阶段：

1. **Configure**：读取项目配置、探测工具链和依赖，写入缓存。
2. **Generate**：根据 target 和依赖关系生成底层构建文件。
3. **Build**：由 Ninja、Make 等后端执行编译和链接。

### 3.2 Target-based 设计

现代 CMake 推荐围绕 target 建模：

```
add_library(driver STATIC ...)
target_include_directories(driver PUBLIC ...)
target_compile_definitions(driver PRIVATE ...)
target_link_libraries(firmware PRIVATE driver)
```

target 表达的不只是一个输出文件，还包含其接口属性：

- 公共 include 路径。
- 编译定义。
- 编译选项。
- 依赖库。
- 语言标准。
- 生成文件依赖。

比起全局设置 `include_directories()`、`add_definitions()` 和大量全局变量，target-based 方式更容易审计和复用。

### 3.3 CMake 在固件工程中的定位

|层次|主要职责|
|---|---|
|CMake 项目|描述 target、依赖关系、选项和产物|
|工具链文件|指定交叉编译器、目标系统和探测策略|
|编译器|将源文件编译为目标文件|
|链接器|按链接脚本组织内存布局|
|启动代码|初始化 RW、ZI、C/C++ 运行时等|
|打包工具|生成 BIN / HEX、签名或升级镜像|
|CI|验证构建矩阵、尺寸、测试和可追溯性|

### 3.4 主流生成器

|生成器|特点|常见用途|
|---|---|---|
|Ninja|并行调度快，错误信息简洁|固件 CI 和本地高速构建|
|Unix Makefiles|兼容面广，易调试|传统 Linux 环境和 GNU Make 用户|
|Xcode|IDE 集成|Apple 平台开发|
|Visual Studio|Windows IDE 集成|Windows 开发环境|

生成器应在配置时选择，构建目录通常不能在生成器之间复用。

## 4. 核心特性横向对比

### 4.1 CMake 组织方式

|方式|示例|适用性|常见问题|
|---|---|---|---|
|全局命令式配置|`include_directories()`|小型旧工程|选项无边界传播，难定位|
|Target-based|`target_include_directories()`|推荐|需理解属性传播|
|子目录组织|`add_subdirectory()`|模块化工程|子目录共享缓存和全局上下文|
|ExternalProject|独立构建第三方组件|工具链 / 构建流程独立的依赖|依赖同步和产物导入复杂|
|FetchContent|拉取并纳入当前构建|纯 CMake 第三方依赖|网络、版本固定和供应链管理|
|手工预编译库导入|`IMPORTED` target|供应商二进制库|ABI、工具链兼容需审查|

### 4.2 属性传播范围

|范围|对当前 target|对依赖 target 的使用者|常见用途|
|---|---|---|---|
|`PRIVATE`|生效|不传播|内部实现选项|
|`PUBLIC`|生效|传播|公共头文件路径、接口宏|
|`INTERFACE`|不用于当前 target 编译|传播|仅提供给使用者的接口要求|

示例：

```
target_include_directories(driver
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)
```

### 4.3 构建类型

|构建类型|常见用途|典型策略|
|---|---|---|
|`Debug`|调试|低优化、调试信息、断言|
|`Release`|发布|运行时优化|
|`RelWithDebInfo`|线上诊断|优化并保留调试信息|
|`MinSizeRel`|尺寸优先|以尺寸优化为主|
|自定义配置|产品化固件|固定宏、优化、安全策略|

单配置生成器（如 Ninja、Unix Makefiles）通常通过 `CMAKE_BUILD_TYPE` 选择构建类型。多配置生成器则在 build 阶段选择配置，行为不同。

## 5. 底层原理与功能特性深度解析

### 5.1 工具链文件

交叉编译工程通常通过 `toolchain-arm-none-eabi.cmake` 指定编译器和目标信息。工具链文件在首次 configure 时加载，**应在第一次配置时指定**。

```
# cmake/toolchain-arm-none-eabi.cmake

set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR arm)

set(TOOLCHAIN_PREFIX arm-none-eabi)

find_program(CMAKE_C_COMPILER
    NAMES ${TOOLCHAIN_PREFIX}-gcc
    REQUIRED
)

find_program(CMAKE_CXX_COMPILER
    NAMES ${TOOLCHAIN_PREFIX}-g++
    REQUIRED
)

find_program(CMAKE_ASM_COMPILER
    NAMES ${TOOLCHAIN_PREFIX}-gcc
    REQUIRED
)

find_program(CMAKE_AR
    NAMES ${TOOLCHAIN_PREFIX}-ar
    REQUIRED
)

find_program(CMAKE_RANLIB
    NAMES ${TOOLCHAIN_PREFIX}-ranlib
    REQUIRED
)

set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

设计要点：

- `CMAKE_SYSTEM_NAME Generic` 表示没有通用桌面操作系统。
- `CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY` 常用于避免交叉编译探测阶段尝试链接目标程序；是否需要取决于工具链和项目。
- 工具链路径最好固定为已验证的工具链目录，或由 CI 容器提供。
- 不能把宿主机的头文件、库误当作目标平台依赖。

### 5.2 最小项目结构

```
firmware/
├── CMakeLists.txt
├── cmake/
│   └── toolchain-arm-none-eabi.cmake
├── ld/
│   └── board_a.ld
├── src/
│   ├── main.c
│   └── app.c
├── startup/
│   └── startup_stm32xx.S
├── drivers/
├── include/
└── build/
```

推荐使用 out-of-source build：

```
cmake -S . -B build/board_a-debug \
  -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=cmake/toolchain-arm-none-eabi.cmake \
  -DBOARD=board_a \
  -DCMAKE_BUILD_TYPE=Debug

cmake --build build/board_a-debug --parallel
```

不要在源码目录内混合生成文件、目标文件和缓存文件。

### 5.3 最小 Cortex-M 固件 CMakeLists

以下示例展示结构，CPU、FPU、启动文件、链接脚本和运行库参数需根据实际产品配置。

```
cmake_minimum_required(VERSION 3.24)

project(firmware
    VERSION 1.0.0
    LANGUAGES C CXX ASM
)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(BOARD "board_a" CACHE STRING "Target board")
set_property(CACHE BOARD PROPERTY STRINGS board_a board_b)

set(LINKER_SCRIPT
    "${CMAKE_CURRENT_SOURCE_DIR}/ld/${BOARD}.ld"
)

if(NOT EXISTS "${LINKER_SCRIPT}")
    message(FATAL_ERROR "Linker script not found: ${LINKER_SCRIPT}")
endif()

add_executable(firmware
    startup/startup_stm32xx.S
    src/main.c
    src/app.c
    drivers/gpio.c
)

target_include_directories(firmware PRIVATE
    include
    drivers/include
)

target_compile_definitions(firmware PRIVATE
    BOARD_${BOARD}=1
)

target_compile_features(firmware PRIVATE
    c_std_11
    cxx_std_17
)

set(CPU_FLAGS
    -mcpu=cortex-m4
    -mthumb
)

set(FPU_FLAGS
    -mfpu=fpv4-sp-d16
    -mfloat-abi=hard
)

target_compile_options(firmware PRIVATE
    ${CPU_FLAGS}
    ${FPU_FLAGS}
    $<$<COMPILE_LANGUAGE:C>:-ffunction-sections;-fdata-sections>
    $<$<COMPILE_LANGUAGE:CXX>:-ffunction-sections;-fdata-sections;-fno-exceptions;-fno-rtti>
    $<$<COMPILE_LANGUAGE:C>:-Wall;-Wextra;-Wshadow;-Wundef>
    $<$<COMPILE_LANGUAGE:CXX>:-Wall;-Wextra;-Wshadow;-Wundef>
)

target_link_options(firmware PRIVATE
    ${CPU_FLAGS}
    ${FPU_FLAGS}
    "-T${LINKER_SCRIPT}"
    "-Wl,-Map=${CMAKE_CURRENT_BINARY_DIR}/firmware.map"
    "-Wl,--gc-sections"
    "-Wl,--print-memory-usage"
)

# 改变链接脚本时，确保触发重新链接。
set_property(TARGET firmware APPEND PROPERTY
    LINK_DEPENDS "${LINKER_SCRIPT}"
)

# 根据工程使用的 C 库和启动流程调整。
target_link_libraries(firmware PRIVATE
    c
    m
    nosys
)

set_target_properties(firmware PROPERTIES
    SUFFIX ".elf"
)

find_program(OBJCOPY
    NAMES arm-none-eabi-objcopy
    REQUIRED
)

add_custom_command(
    OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/firmware.bin"
    COMMAND "${OBJCOPY}" -O binary
            "$<TARGET_FILE:firmware>"
            "${CMAKE_CURRENT_BINARY_DIR}/firmware.bin"
    DEPENDS firmware
    VERBATIM
    COMMENT "Generating firmware.bin"
)

add_custom_target(firmware_bin
    DEPENDS "${CMAKE_CURRENT_BINARY_DIR}/firmware.bin"
)
```

注意事项：

- `target_compile_options()` 影响编译；链接阶段的 CPU / FPU 参数通常也要传给链接器驱动。
- 某些链接器选项应通过 `target_link_options()` 传入，避免误传给编译阶段。
- `-lc`、`-lm`、`-lnosys` 是否合适取决于工具链、系统调用实现和运行库配置。
- `target_link_libraries()` 中的裸库名在不同平台、工具链和链接方式下应验证实际解析结果。
- `firmware_bin` 是自定义产物 target；构建 `firmware` 本身不一定生成 BIN。

### 5.4 target-based 模块化

```
add_library(driver_gpio STATIC
    drivers/gpio/gpio.c
    drivers/gpio/gpio_irq.c
)

target_include_directories(driver_gpio
    PUBLIC
        drivers/gpio/include
    PRIVATE
        drivers/gpio/src
)

target_compile_definitions(driver_gpio
    PRIVATE
        DRIVER_GPIO_INTERNAL=1
)

target_compile_options(driver_gpio
    PRIVATE
        -ffunction-sections
        -fdata-sections
)

target_link_libraries(firmware
    PRIVATE
        driver_gpio
)
```

关键语义：

- `PRIVATE`：实现 target 自己使用。
- `PUBLIC`：实现 target 和使用者都使用。
- `INTERFACE`：只传播给使用者。

公共接口若依赖某宏或 include 路径，应声明为 `PUBLIC` / `INTERFACE`，不要靠全局变量让调用方“碰巧”编译通过。

### 5.5 配置宏与选项

优先用缓存变量或选项：

```
option(ENABLE_DIAGNOSTICS "Enable runtime diagnostics" ON)

if(ENABLE_DIAGNOSTICS)
    target_compile_definitions(firmware PRIVATE
        ENABLE_DIAGNOSTICS=1
    )
endif()
```

命令行配置：

```
cmake -S . -B build/debug \
  -DENABLE_DIAGNOSTICS=ON \
  -DCMAKE_BUILD_TYPE=Debug
```

对硬件型号、RTOS 配置、功能裁剪等应使用有文档的配置项，而不是把大量 `-D` 参数散落在 CI 脚本中。

### 5.6 Debug / Release 选项

不要无条件把优化等级写死到所有 target。可按配置表达：

```
target_compile_options(firmware PRIVATE
    $<$<CONFIG:Debug>:-Og>
    $<$<CONFIG:Debug>:-g3>
    $<$<CONFIG:Release>:-O2>
    $<$<CONFIG:RelWithDebInfo>:-O2>
    $<$<CONFIG:RelWithDebInfo>:-g>
    $<$<CONFIG:MinSizeRel>:-Os>
)
```

使用单配置 Ninja / Unix Makefiles 时：

```
cmake -S . -B build/release \
  -DCMAKE_BUILD_TYPE=Release
```

不同 `CMAKE_BUILD_TYPE` 应使用不同构建目录，避免缓存混用。

### 5.7 生成代码与自定义命令

```
set(GEN_DIR "${CMAKE_CURRENT_BINARY_DIR}/generated")
set(GEN_H "${GEN_DIR}/protocol_config.h")
set(GEN_C "${GEN_DIR}/protocol_table.c")

add_custom_command(
    OUTPUT "${GEN_H}" "${GEN_C}"
    COMMAND "${CMAKE_COMMAND}" -E make_directory "${GEN_DIR}"
    COMMAND Python3::Interpreter
            "${CMAKE_CURRENT_SOURCE_DIR}/tools/gen_protocol.py"
            --input "${CMAKE_CURRENT_SOURCE_DIR}/config/protocol.yaml"
            --out-dir "${GEN_DIR}"
    DEPENDS
        "${CMAKE_CURRENT_SOURCE_DIR}/tools/gen_protocol.py"
        "${CMAKE_CURRENT_SOURCE_DIR}/config/protocol.yaml"
    VERBATIM
    COMMENT "Generating protocol sources"
)

add_custom_target(protocol_codegen
    DEPENDS "${GEN_H}" "${GEN_C}"
)

target_sources(firmware PRIVATE
    "${GEN_C}"
)

add_dependencies(firmware protocol_codegen)
target_include_directories(firmware PRIVATE "${GEN_DIR}")
```

示例中使用 `Python3::Interpreter` 前，应先调用：

```
find_package(Python3 COMPONENTS Interpreter REQUIRED)
```

生成规则应明确：

- 输入文件。
- 生成器脚本和版本。
- 全部输出文件。
- 输出所在目录。
- 失败时不会留下伪有效产物。
- 多个并行任务不会同时写同一文件。

### 5.8 启动文件与汇编语言

CMake 需启用汇编语言：

```
project(firmware LANGUAGES C CXX ASM)
```

汇编源文件可直接加入 target：

```
target_sources(firmware PRIVATE
    startup/startup.S
)
```

对预处理汇编 `.S` 和纯汇编 `.s`，编译器处理方式不同。工具链、include 路径和编译宏要按项目实际情况配置。

### 5.9 交叉编译配置和 `try_compile()`

交叉编译时，CMake 可能进行编译器能力探测。若探测阶段尝试生成并链接宿主可执行文件，可能失败或错误使用宿主工具链。

常见控制项：

```
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)
```

该设置适用于某些无法在 configure 阶段完成目标可执行文件链接的交叉工具链，但不应不加判断地复制。若项目依赖真实链接能力探测，应使用适合该工具链的配置方案。

此外：

- `find_program()` 通常寻找宿主机可执行工具，例如 `objcopy`、代码生成器。
- 目标平台头文件和库应通过 sysroot / root path 管理。
- 不能把目标平台工具和宿主机工具混为一谈。

### 5.10 导入预编译库

```
add_library(vendor_crypto STATIC IMPORTED GLOBAL)

set_target_properties(vendor_crypto PROPERTIES
    IMPORTED_LOCATION
        "${CMAKE_CURRENT_SOURCE_DIR}/third_party/lib/libcrypto.a"
    INTERFACE_INCLUDE_DIRECTORIES
        "${CMAKE_CURRENT_SOURCE_DIR}/third_party/include"
)

target_link_libraries(firmware PRIVATE vendor_crypto)
```

预编译库接入前应核对：

- 目标架构、FPU 和浮点 ABI。
- 工具链及 C / C++ ABI。
- 头文件与库版本一致性。
- 库的未定义依赖。
- 许可证、来源和哈希。
- 是否需要某些链接选项或初始化代码。

### 5.11 多板卡配置

方案一：缓存变量选择：

```
set(BOARD "board_a" CACHE STRING "Target board")
set_property(CACHE BOARD PROPERTY STRINGS board_a board_b)

if(BOARD STREQUAL "board_a")
    set(BOARD_SOURCES src/board_a/clock.c)
    set(LINKER_SCRIPT "${CMAKE_SOURCE_DIR}/ld/board_a.ld")
elseif(BOARD STREQUAL "board_b")
    set(BOARD_SOURCES src/board_b/clock.c)
    set(LINKER_SCRIPT "${CMAKE_SOURCE_DIR}/ld/board_b.ld")
else()
    message(FATAL_ERROR "Unsupported BOARD=${BOARD}")
endif()
```

方案二：每块板使用单独 preset / build directory。对于需要同时生成多个固件的项目，通常更容易审计。

### 5.12 Presets 与统一入口

`CMakePresets.json` 可固定常用配置：

```
{
  "version": 6,
  "configurePresets": [
    {
      "name": "board-a-debug",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/board-a-debug",
      "toolchainFile": "${sourceDir}/cmake/toolchain-arm-none-eabi.cmake",
      "cacheVariables": {
        "BOARD": "board_a",
        "CMAKE_BUILD_TYPE": "Debug"
      }
    },
    {
      "name": "board-a-release",
      "inherits": "board-a-debug",
      "binaryDir": "${sourceDir}/build/board-a-release",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release"
      }
    }
  ]
}
```

命令：

```
cmake --preset board-a-debug
cmake --build --preset board-a-debug --parallel
```

Preset 适合将本地、CI 和团队常用配置显式化。若工具链路径因平台不同而变化，可通过 `CMakeUserPresets.json` 提供不提交到仓库的本地覆盖。

## 6. 性能量化分析

### 6.1 CMake 不直接决定编译性能

构建性能主要由以下因素决定：

- 生成器与并行度。
- 编译器、C++ 模板、LTO 和优化等级。
- 头文件依赖和模块边界。
- 文件系统、缓存和存储设备。
- 自定义代码生成器和串行任务。
- 工具链启动开销和链接复杂度。

CMake 的工程质量会影响构建图是否完整、是否能正确并行、增量重建范围是否合理。

### 6.2 实测指标

建议在固定主机与固定工具链下记录：

|指标|测量方式|
|---|---|
|冷配置时间|删除 build 后运行 configure|
|冷构建时间|无对象缓存的完整构建|
|单文件增量时间|修改一个 `.c` / `.cpp`|
|公共头文件变化时间|修改公共头文件后重建|
|并行加速比|对比单线程与多线程 build 时间|
|链接时间|从 verbose 日志或构建系统 profiling 获取|
|最终资源|`size`、map、ELF 节表|

并行加速比：

AN=T1TNAN​=TN​T1​​

并行效率：

EN=ANNEN​=NAN​​

`N` 是并行任务数，`T_1` 和 `T_N` 分别为单线程及 N 线程构建时间。

### 6.3 示例数据与测量条件

以下为**示意性基准数据**，不是所有工程都能复现：

```
主机：8 核 x86-64，SSD
工程：约 500 个 C / C++ 翻译单元
目标：Cortex-M4，含静态库和代码生成
生成器：Ninja
```

|过程|示例耗时|
|---|---|
|冷配置|1.4 s|
|`--parallel 1` 冷构建|105 s|
|`--parallel 8` 冷构建|24 s|
|修改一个普通 `.c` 文件|0.5 s|
|修改公共头文件|14 s|

示例加速比：

A8=10524≈4.38A8​=24105​≈4.38E8=4.388≈54.8%E8​=84.38​≈54.8%

实际结果取决于核心数量、内存、文件系统、C++ 比例、代码生成和链接器。项目报告应保留测试机器、工具链版本、工程提交号及构建命令。

### 6.4 资源性能

固件尺寸通过目标工具链统计：

```
arm-none-eabi-size -A build/board-a-release/firmware.elf
arm-none-eabi-readelf -S -l build/board-a-release/firmware.elf
```

CMake target 并不会自动保证：

- `.text` 不超过 Flash。
- `.data + .bss` 不超过 RAM。
- 任务栈足够。
- Bootloader 分区未越界。

这些约束应通过链接器 `ASSERT()`、map 检查脚本和 CI 共同实现。

### 6.5 优化手段与收益

|优化|主要收益|风险 / 成本|
|---|---|---|
|Ninja 生成器|通常较低的调度开销和良好并行性|需要统一团队工具环境|
|Target-based 架构|依赖边界清晰、增量更可靠|初期迁移工作|
|构建目录隔离|防止配置产物污染|占用更多磁盘|
|Unity build|减少编译单元数量|文件隔离、宏污染和增量粒度变差|
|PCH|大量重复头文件时可能加速|配置和缓存管理复杂|
|LTO|可能改善尺寸或代码质量|链接变慢，需保证工具链兼容|
|编译缓存|重复构建可显著获益|缓存键和环境必须准确|

## 7. 应用场景选型指南

### 7.1 纯文本决策流程图

```
开始
  │
  ├─ 项目是否需要跨平台、IDE 和多工具链支持？
  │      ├─ 是 → 用 CMake 描述 target 和依赖
  │      └─ 否 → 简单项目可使用 Make / 厂商工程
  │
  ├─ 是否使用交叉编译？
  │      ├─ 是 → 单独维护工具链文件和目标参数
  │      └─ 否 → 使用原生 CMake 配置
  │
  ├─ 是否有多板卡、多配置？
  │      ├─ 是 → preset / 缓存变量 + 独立 build directory
  │      └─ 否 → 保持配置项最小且明确
  │
  ├─ 是否有预编译库或生成代码？
  │      ├─ 是 → IMPORTED target / 明确生成规则
  │      └─ 否 → 直接建立模块 target
  │
  └─ CI 验证：
         configure + build + test + map / size 检查
         + 工具链版本 + 产物归档
```

### 7.2 场景—方案—理由

|场景|推荐方案|理由|
|---|---|---|
|单板裸机项目|单个 `firmware` target + 工具链文件|配置边界清楚|
|多板卡产品线|缓存变量或 presets + 独立构建目录|避免链接脚本和对象污染|
|多模块 RTOS 工程|每个模块定义 library target|接口和依赖可审计|
|第三方预编译库|`IMPORTED` target|依赖以 target 形式传播|
|主机单元测试 + MCU 固件|两套独立 target 和配置|避免交叉参数污染测试|
|多平台产品|CMake + 多套 toolchain / preset|同一目标模型支持不同生成器|

## 8. 工程最佳实践

### 8.1 设计原则

1. **用 target 表达依赖**，避免依赖全局编译状态。
2. **工具链文件与项目配置分离**，工具链描述编译器，项目 target 描述代码。
3. **每个构建配置独立 build directory**，不要切换编译器或生成器复用缓存。
4. **将链接脚本作为链接依赖**，并导出清晰的 CMake cache 配置。
5. **生成文件进入 build directory**，不修改源码树。
6. **编译选项按语言和 target 设置**，避免对 C、C++、ASM 无差别应用参数。
7. **测试 target 与固件 target 分离**，主机测试不要继承 MCU 链接参数。
8. **导入第三方库为 IMPORTED target**，避免把库路径散落在全局变量中。
9. **为产物转换和打包建立独立 target**，让 ELF、BIN、HEX 依赖关系明确。
10. **CI 固定工具链和配置入口**，使用 preset 或统一脚本。

### 8.2 选型决策矩阵

|决策项|推荐|注意事项|
|---|---|---|
|生成器|Ninja 或 Unix Makefiles|一个 build directory 不能随意切换生成器|
|工具链|独立 toolchain file|configure 时指定|
|编译选项|target 级命令|确保公共要求正确传播|
|板卡配置|cache variable / preset|校验不支持的值|
|模块组织|`add_library()` + `target_link_libraries()`|避免全局选项污染|
|生成代码|`add_custom_command(OUTPUT ... DEPENDS ...)`|明确所有输入、输出和依赖|
|固件打包|自定义 target|不把烧录动作放入默认构建|
|资源检查|链接脚本断言 + CI 脚本|CMake 本身不自动做内存预算|

### 8.3 工业级编码规范

- 使用 CMake 现代命令和 target 属性，避免大量遗留全局命令。
- 明确 `cmake_minimum_required()`，并在 CI 固定 CMake 版本范围。
- 使用 `find_package(... REQUIRED)`，避免依赖静默缺失。
- 自定义命令使用 `VERBATIM`，避免路径和引号问题。
- 生成文件使用绝对路径或明确的 binary directory 路径。
- 对公开头文件使用 `PUBLIC`，实现细节使用 `PRIVATE`。
- 为每个第三方库记录版本、来源、许可证、哈希和 ABI。
- 通过 `CMAKE_EXPORT_COMPILE_COMMANDS` 保存编译命令，辅助静态分析和排障。
- 对 CMake cache 中的用户输入做校验，错误配置应 `FATAL_ERROR`。
- 不要在 configure 阶段执行烧录、清空设备或修改目标硬件状态。

## 9. 常见错误与避坑指南

### 错误一：在第一次配置之后才指定工具链

**错误命令：**

```
cmake -S . -B build
cmake -S . -B build \
  -DCMAKE_TOOLCHAIN_FILE=cmake/toolchain.cmake
```

**根因：** 首次 configure 已缓存宿主编译器和探测结果；工具链变化不应依赖旧 build directory 的状态。

**正确实现：**

```
cmake -S . -B build/arm \
  -DCMAKE_TOOLCHAIN_FILE=cmake/toolchain.cmake
```

如需更换工具链或生成器，创建新构建目录；不要依赖手工清理部分缓存。

**风险影响：** 宿主编译器与交叉编译器混用，探测结果错误或链接到宿主库。

### 错误二：依赖全局 `include_directories()` 和 `add_definitions()`

**错误代码：**

```
include_directories(include)
add_definitions(-DBOARD_A)
```

**根因：** 选项可能影响整个目录树，使模块依赖隐式化，也难以判断哪个 target 真正需要这些设置。

**正确实现：**

```
target_include_directories(driver PUBLIC include)
target_compile_definitions(driver PRIVATE BOARD_A=1)
```

**风险影响：** 宏污染、模块耦合、主机测试意外继承 MCU 配置。

### 错误三：同一个 build directory 切换板卡或编译器

**错误操作：**

```
cmake -S . -B build -DBOARD=board_a
cmake -S . -B build -DBOARD=board_b
```

**根因：** CMake cache、旧对象和生成器文件可能保留原板卡或原工具链状态。

**正确实现：**

```
build/board_a-debug
build/board_b-debug
```

每种工具链或生成器使用独立目录，或明确移除旧目录重新配置。

**风险影响：** 错误启动文件、链接脚本或宏被带入新配置。

### 错误四：链接脚本变化没有触发重新链接

**错误代码：**

```
target_link_options(firmware PRIVATE
    "-T${LINKER_SCRIPT}"
)
```

但没有把链接脚本声明为链接依赖。

**根因：** 某些生成器和配置下，仅把脚本路径作为参数不一定形成所需文件依赖。

**正确实现：**

```
set_property(TARGET firmware APPEND PROPERTY
    LINK_DEPENDS "${LINKER_SCRIPT}"
)
```

**风险影响：** 链接脚本已更新，但 ELF 沿用旧布局。

### 错误五：对所有语言无差别添加编译参数

**错误代码：**

```
target_compile_options(firmware PRIVATE
    -fno-exceptions
    -ffunction-sections
)
```

该 target 同时包含 C、C++ 和汇编。

**根因：** 参数可能不适用于所有语言，导致工具链报错或配置被忽略。

**正确实现：**

```
target_compile_options(firmware PRIVATE
    $<$<COMPILE_LANGUAGE:C>:-ffunction-sections>
    $<$<COMPILE_LANGUAGE:CXX>:-fno-exceptions;-fno-rtti>
)
```

必要时用 `COMPILE_LANGUAGE:ASM` 分开处理汇编参数。

**风险影响：** 构建依赖编译器宽容行为，换版本后失败或参数未生效。

### 错误六：生成代码没有声明完整输出和输入依赖

**错误设计：** `add_custom_command()` 只声明一个输出，但生成器实际写多个文件，或没有将脚本纳入 `DEPENDS`。

**根因：** 构建系统无法准确判断生成文件是否过期，也无法正确安排并行任务。

**正确实现：** 明确所有输出文件、输入文件和生成脚本；必要时通过一个 stamp 文件统一管理，并确保失败后不留下有效 stamp。

**风险影响：** 生成文件陈旧、重复并发生成、增量构建结果不一致。

### 错误七：交叉编译配置阶段误调用宿主链接器

**错误现象：** `try_compile()` 或探测检查在 configure 阶段失败，日志显示使用了宿主工具链或无法运行目标程序。

**根因：** 工具链文件没有配置交叉编译环境，或测试程序在宿主机不可执行。

**正确实现：** 检查 `CMAKE_SYSTEM_NAME`、编译器路径、sysroot 和 `CMAKE_TRY_COMPILE_TARGET_TYPE`。如果有必要的链接探测，不要盲目关闭，而要配置符合工具链的检查方式。

**风险影响：** configure 失败，或更危险地使用宿主库构建出错误目标。

### 错误八：默认构建触发烧录

**错误设计：**

```
add_custom_target(firmware ALL
    COMMAND openocd ... flash ...
)
```

**根因：** 把构建动作与有外部副作用的硬件操作混在一起。

**正确实现：** 构建、打包、烧录分别建 target；`flash` 不加入默认目标，并校验设备、镜像和用户参数。

**风险影响：** CI 或开发者误烧录错误设备、擦除数据或重复执行危险操作。

## 10. 多机制组合使用方案

### 10.1 工业级构建架构

```
CMakeLists.txt
  ├── 产品与板卡选择
  ├── 模块 targets
  ├── 测试 targets
  └── 固件后处理 targets
          │
          ▼
工具链文件 / Presets
  ├── 编译器与目标系统
  ├── CPU / FPU / ABI
  ├── 生成器与 build directory
  └── Debug / Release 配置
          │
          ▼
后端构建器
  ├── Ninja
  └── Unix Makefiles
          │
          ▼
ELF / map / BIN / HEX
          │
          ├── 尺寸与符号检查
          ├── 单元 / 集成测试
          ├── 镜像签名
          ├── 硬件测试
          └── CI 归档
```

### 10.2 模块库与固件 target

```
add_library(platform STATIC
    platform/clock.c
    platform/interrupts.c
)

target_include_directories(platform
    PUBLIC
        platform/include
)

target_compile_definitions(platform
    PRIVATE
        PLATFORM_INTERNAL=1
)

target_compile_options(platform
    PRIVATE
        -ffunction-sections
        -fdata-sections
)

add_executable(firmware
    startup/startup.S
    src/main.c
    src/app.c
)

target_link_libraries(firmware
    PRIVATE
        platform
)
```

产品 target 通过依赖继承模块接口。每个模块应只暴露真实需要的 include 路径和编译定义。

### 10.3 Host 单元测试与 MCU 固件分离

```
include(CTest)

add_library(sensor_core STATIC
    src/sensor/sensor_core.c
)

target_include_directories(sensor_core PUBLIC
    src/sensor/include
)

add_executable(test_sensor
    tests/test_sensor.c
)

target_link_libraries(test_sensor PRIVATE sensor_core)

add_test(NAME sensor_unit_test
    COMMAND test_sensor
)
```

注意：交叉编译器生成的测试程序通常不能直接在构建主机上运行。可采用：

- 独立 Host build 目录，使用宿主编译器。
- 测试用纯算法模块同时构建为 Host target。
- 在模拟器或目标板上执行测试。
- CMake toolchain 的交叉测试模拟器配置。

不要为了方便将宿主测试和 MCU 固件共用一套全局编译参数。

### 10.4 CMake 与 Ninja 构建命令

```
cmake -S . -B build/board-a-debug \
  -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=cmake/toolchain-arm-none-eabi.cmake \
  -DBOARD=board_a \
  -DCMAKE_BUILD_TYPE=Debug

cmake --build build/board-a-debug --parallel

ctest --test-dir build/board-a-debug --output-on-failure
```

查看编译命令：

```
cmake --build build/board-a-debug --verbose
```

或者查看：

```
build/board-a-debug/compile_commands.json
```

## 11. 工业级实际案例分析

### 案例一：多板卡 RTOS 产品线

**需求：**

- 两种 MCU 板卡共享协议栈和业务逻辑。
- 每块板有不同启动文件、链接脚本、时钟配置和驱动。
- 支持 Debug、Release 与尺寸优化构建。

**架构设计：**

```
common_protocol target
business_logic target
platform_board_a target
platform_board_b target
firmware_board_a target
firmware_board_b target
```

**设计要点：**

- 公共模块通过 `PUBLIC` interface 暴露头文件。
- 板卡私有实现通过 `PRIVATE` 依赖隔离。
- 每个板卡使用独立链接脚本和构建目录。
- CPU、FPU、ABI 参数由统一平台配置设置，避免模块不一致。
- CI 对全部支持组合执行 configure、build 和尺寸检查。

### 案例二：生成寄存器和协议代码

**需求：** 从 SVD、YAML 或协议描述自动生成代码。

**架构设计：**

```
描述文件 + 生成器
       ↓
binary directory/generated/
       ↓
生成头文件 / C 源文件
       ↓
固件 target
```

**设计要点：**

- 生成物只写入 binary directory。
- 生成器脚本和全部输入文件作为 `DEPENDS`。
- 自定义命令声明全部输出。
- CMake target 对生成 target 建立显式依赖。
- 生成器版本固定，避免开发机和 CI 输出不一致。

### 案例三：发布固件与资源门禁

**需求：** Release 构建必须检查 Flash、RAM 和镜像签名。

**架构设计：**

```
firmware.elf
  ├── firmware.map
  ├── firmware.bin
  ├── size report
  ├── hash / signature
  └── release manifest
```

**设计要点：**

- 通过链接器 `ASSERT()` 进行硬边界保护。
- CI 解析 map / ELF 进行更细的内存预算检查。
- `BIN`、HEX 和签名产物依赖 ELF，不能独立于最终链接产物。
- 归档 Git commit、CMake 版本、工具链版本、参数和产物哈希。
- 烧录作为显式步骤，不由默认 build 自动执行。

## 12. 高频问题深度答疑

### Q1：CMake 与 Make / Ninja 是什么关系？

CMake 负责描述项目并生成构建系统文件；Make 或 Ninja 执行这些规则。CMake 不是编译器，也不是链接器。构建结果仍取决于编译器、链接器和目标配置。

### Q2：为什么同一个 build directory 不能随意切换工具链或生成器？

build directory 中缓存了编译器路径、能力探测结果、生成器和目标文件。切换后可能残留旧对象和配置。更换工具链或生成器时应创建新的构建目录。

### Q3：`PRIVATE`、`PUBLIC`、`INTERFACE` 怎么选？

- 实现 target 自用：`PRIVATE`。
- 实现 target 和使用者都需要：`PUBLIC`。
- 只供使用者使用：`INTERFACE`。

例如，公共头文件所在目录通常是 `PUBLIC`；某个库内部实现宏通常是 `PRIVATE`。

### Q4：为什么只改链接脚本没有重新链接？

链接脚本作为链接参数传入，并不总会自动形成文件级依赖。应将其加入 target 的 `LINK_DEPENDS`，并检查生成器的实际行为。

### Q5：为什么交叉编译时 `find_package()` 找到了宿主机库？

工具链的 root-path 搜索策略不正确，或包查找没有区分宿主工具和目标库。应配置 `CMAKE_FIND_ROOT_PATH_MODE_*`、sysroot 和目标包路径。生成器、Python 等宿主工具则通常需要从宿主环境查找。

### Q6：`CMAKE_BUILD_TYPE=Release` 为什么没生效？

`CMAKE_BUILD_TYPE` 主要适用于单配置生成器。多配置生成器要在 build 阶段选择配置。还应检查项目是否真的根据配置设置了对应编译选项。

### Q7：CMake 是否会自动管理头文件依赖？

对常规 C / C++ 编译，CMake 通常利用编译器生成的依赖信息驱动增量构建。但生成代码、脚本输入、自定义命令和非标准工具需要显式声明依赖与输出。

### Q8：是否应该在 CMake 中直接写 GCC 参数？

对嵌入式工程，CPU / FPU 等确有工具链专用属性，可有控制地设置；对通用编译选项，应优先采用 target 属性和编译特性。特别注意不能把只适用于 C++ 的参数无差别传给 C 或汇编。

### Q9：如何同时构建 Host 单元测试和 MCU 固件？

建议使用独立 build directory 或独立配置：Host 使用本机编译器，MCU 使用交叉工具链。可复用不依赖硬件的算法库源码，但不要让 Host target 继承 MCU 的 `-mcpu`、链接脚本和启动文件。

### Q10：何时使用 CMake Presets？

当团队需要统一常见构建入口、板卡配置和生成器时，Presets 能把配置保存为可共享的仓库文件。涉及本机绝对路径的工具链位置可放在本地用户 Preset，避免提交机器相关信息。

## 13. 课程核心总结

- **CMake 的核心资产是 target 和依赖图，不是命令行包装。**
- 用 target 属性组织 include、宏、编译选项和依赖，减少全局状态。
- 工具链文件应在首次配置时提供；更换工具链或生成器应使用新 build directory。
- 链接脚本、生成代码、预编译库和打包产物都要显式建模。
- 单配置与多配置生成器的配置方式不同，不能混用概念。
- 交叉编译配置必须区分宿主工具与目标库。
- 固件构建除了编译成功，还要检查 ELF、map、尺寸、启动流程和镜像地址。
- **CMake 不是固件正确性的保证；正确性依赖完整依赖图、ABI 一致性和目标硬件验证。**

## 14. 快速参考速查表

### 14.1 常用命令

|命令|用途|
|---|---|
|`cmake -S . -B build`|配置源码目录和构建目录|
|`cmake -G Ninja ...`|选择 Ninja 生成器|
|`-DCMAKE_TOOLCHAIN_FILE=...`|指定交叉编译工具链|
|`-DCMAKE_BUILD_TYPE=Debug`|设置单配置构建类型|
|`cmake --build build --parallel`|并行构建|
|`cmake --build build --verbose`|查看底层命令|
|`ctest --test-dir build --output-on-failure`|运行注册的测试|
|`cmake -LAH -B build`|查看缓存变量|
|`cmake --preset name`|使用配置 Preset|

### 14.2 常用 target 命令

|命令|用途|
|---|---|
|`add_executable()`|创建可执行 target|
|`add_library()`|创建库 target|
|`target_sources()`|添加 target 源文件|
|`target_include_directories()`|设置 include 路径|
|`target_compile_definitions()`|设置编译宏|
|`target_compile_options()`|设置编译选项|
|`target_link_options()`|设置链接选项|
|`target_link_libraries()`|声明依赖库|
|`add_custom_command()`|生成文件或后处理|
|`add_custom_target()`|定义非文件型构建目标|

### 14.3 构建检查表

|检查项|验证方式|
|---|---|
|工具链是否正确|查看 configure 日志和 `CMAKE_C_COMPILER`|
|CPU / FPU / ABI 是否统一|检查 verbose 编译命令和 ELF 属性|
|链接脚本是否生效|查看链接命令、map 和 ELF 地址|
|配置是否隔离|Debug / Release、板卡使用不同 build directory|
|生成规则是否完整|修改输入文件和生成器脚本后验证重建|
|固件尺寸是否合规|`size`、map、链接器断言|
|产物是否可追溯|归档版本、工具链、参数和哈希|

## 15. 学习效果自检

- [ ]  能说明 CMake configure、generate、build 的区别。
- [ ]  能用工具链文件配置 Cortex-M 交叉编译器。
- [ ]  能解释 `PRIVATE`、`PUBLIC`、`INTERFACE` 的传播语义。
- [ ]  能将链接脚本、启动文件和目标参数绑定到正确 target。
- [ ]  能让链接脚本变化触发重新链接。
- [ ]  能为生成代码声明完整输入、输出和依赖。
- [ ]  能隔离不同板卡、构建类型、工具链和生成器的 build directory。
- [ ]  能区分宿主工具与目标平台库。
- [ ]  能组织 Host 测试与 MCU 固件的独立构建。
- [ ]  能在 CI 中检查 ELF、map、尺寸、版本和构建参数。

## 16. 实践与进阶路径

### 梯度实战任务

1. **基础任务**：将单个 Cortex-M 工程迁移为 CMake target，生成 ELF 和 map。
2. **工具链任务**：编写 Arm GNU 工具链文件，在 Ninja 与 Unix Makefiles 下分别构建。
3. **模块任务**：将 GPIO、协议栈和平台层拆成独立库 target，明确接口传播。
4. **多板卡任务**：通过 Presets 或缓存变量构建两块板卡，使用不同启动文件和链接脚本。
5. **生成代码任务**：从 YAML / SVD 生成头文件和源文件，验证并行与增量行为。
6. **测试任务**：建立 Host 单元测试和 MCU 固件两个独立配置。
7. **CI 任务**：增加工具链版本检查、构建矩阵、尺寸门禁、map 归档和产物哈希。
8. **可复现任务**：固定容器、CMake、编译器和生成器，比较多次构建的 ELF / BIN 差异。

### 性能测试方法

- 固定主机、工具链、CMake 版本、生成器和源码提交号。
- 分别测量冷 configure、冷 build、单文件增量和公共头文件增量。
- 比较 Ninja 与 Unix Makefiles 的单线程和多线程耗时。
- 记录编译任务数、链接时间、CPU 利用率、缓存命中率和固件尺寸。
- 检查每种构建配置是否只重建预期 target，而不是无条件全量重编译。

### 进阶方向

- CMake Toolchain、Preset、生成器表达式与 target 属性建模。
- 多架构交叉编译、sysroot 和依赖包管理。
- ExternalProject、FetchContent 和第三方依赖锁定。
- CTest、硬件在环测试和模拟器集成。
- Ninja、编译缓存、LTO 和大型工程构建性能优化。
- 可复现构建、SBOM、制品签名和供应链安全。