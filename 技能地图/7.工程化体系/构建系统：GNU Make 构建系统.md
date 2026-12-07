
> 本课面向 **Cortex-M 裸机 / RTOS、GNU Arm Embedded Toolchain、GNU Make、CMake 生成 Makefile 的底层构建机制**。重点不在于记忆 `make` 语法，而在于建立**可复现、可增量、可审计、可并行、可诊断**的工业级固件构建系统。
> 
> 本课示例默认使用 `arm-none-eabi-gcc`，但 GNU Make 本身与编译器解耦。实际工程应通过工具链文件、板级配置和 CI 参数确定具体编译器、CPU、FPU、ABI 及链接脚本。

## 1. 学习目标

### 理解

- 理解 GNU Make 的目标、依赖、规则、时间戳和增量构建模型。
- 理解 Makefile 解析阶段、展开阶段、执行阶段以及递归 Make 的风险。
- 理解自动依赖文件、静态模式规则、模式规则、订单约束和并行构建之间的关系。
- 理解构建系统与编译器、链接脚本、生成代码、测试框架、烧录工具之间的边界。

### 掌握

- 掌握编写多目录、分层、支持 Debug / Release / Test 的 Makefile。
- 掌握基于 `.d` 文件实现头文件依赖自动追踪。
- 掌握 `make -j` 并行构建、构建目录隔离和自动生成目录管理。
- 掌握利用 `make -n`、`make -p`、`make --debug` 和构建日志定位问题。

### 精通

- 精通增量构建失效、头文件依赖遗漏、递归 Make、变量展开时机和并行竞态的根因。
- 精通编译命令、工具链版本、配置参数和链接脚本变化对缓存有效性的影响。
- 精通构建可复现性、依赖图完整性、构建性能和产物追溯设计。

### 能够设计

- 能够设计适用于多板卡、多产品、多配置的 GNU Make 构建系统。
- 能够设计 CI 中的构建矩阵、工具链检查、尺寸预算、单元测试和发布打包流程。
- 能够设计不依赖开发者本地环境、支持并行和增量构建的工程化 Make 架构。

## 2. 前置要求

### 知识要求

- 熟悉 C / C++ 编译、预处理、汇编、链接和链接脚本。
- 了解目标文件、静态库、ELF、map 文件和 `.d` 依赖文件。
- 了解 Cortex-M 的启动文件、Flash / RAM、Bootloader 和不同构建配置。
- 了解 Shell 基础语法、环境变量和基本命令行工具。

### 技能要求

- 能独立使用 `gcc`、`ld`、`objcopy`、`size`、`nm` 和 `ar`。
- 能阅读完整编译命令和链接命令。
- 能使用 Git、CI 环境和容器或固定工具链目录。
- 能通过构建日志复现并定位编译、链接和打包问题。

## 3. 技术概述

### 3.1 GNU Make 的核心模型

GNU Make 本质上维护一个有向无环依赖图：

```
目标文件
  ▲
  │ 依赖关系
源文件 / 头文件 / 配置 / 脚本
```

基本规则：

```
target: prerequisites
	recipe
```

例如：

```
build/main.o: src/main.c include/config.h
	$(CC) $(CFLAGS) -c $< -o $@
```

含义：

- `target`：要生成的目标。
- `prerequisites`：目标依赖的文件或目标。
- `recipe`：生成目标的命令。
- `$@`：当前目标。
- `$<`：第一个依赖。
- `$^`：全部依赖。
- Make 通过时间戳判断目标是否需要重新生成。

### 3.2 Make 的增量构建判断

对普通文件目标：

```
若目标不存在 → 执行规则
若任一依赖不存在 → 执行规则
若任一依赖更新时间晚于目标 → 执行规则
否则 → 认为目标是最新的
```

因此，Make 的正确性依赖于：

1. 依赖图完整。
2. 规则输出路径准确。
3. 生成文件被声明为目标。
4. 编译命令变化能触发重编译。
5. 并行构建时没有隐式顺序依赖。

**只要依赖图不完整，增量构建就可能生成错误固件。**

### 3.3 工程化构建目标

工业级构建系统应同时满足：

|目标|说明|
|---|---|
|正确性|源码、头文件、配置变化能触发必要重建|
|可复现性|相同源码、工具链和配置得到一致产物|
|增量性|只重新构建受影响目标|
|并行性|支持 `make -j`，且无竞态|
|可诊断性|能输出完整命令、依赖和版本信息|
|可扩展性|支持多板卡、多配置、测试和发布|
|可审计性|能追踪产物来源、参数、工具链和依赖|
|安全性|不执行未经校验的外部命令和路径|

## 4. 核心特性横向对比

### 4.1 常见构建方式对比

|方式|优点|缺点|适用场景|
|---|---|---|---|
|单文件 Makefile|简单直观|规模增长后难维护|小型固件、原型|
|分层 Makefile|模块边界清晰|需治理变量和递归调用|中大型项目|
|非递归 Make|依赖图完整、并行性好|初期设计复杂|工业级大型工程|
|递归 Make|模块自治、迁移简单|跨模块依赖和并行构建困难|历史项目、独立组件|
|CMake 生成 Makefile|跨平台、配置抽象好|需理解生成层与底层 Make|多平台 / 多工具链|
|Ninja 后端|并行快、依赖明确|不直接使用 Make 语法|大型项目、高速 CI|

### 4.2 变量定义方式

|方式|解析时机|典型用途|
|---|---|---|
|`=`|延迟展开|依赖后续变量值的递归变量|
|`:=`|立即展开|固定路径、立即计算的值|
|`?=`|仅变量未定义时赋值|允许命令行或环境覆盖默认值|
|`+=`|追加|增加编译选项或源文件|
|`override`|覆盖命令行变量|慎用，避免破坏 CI 参数|
|`define`|定义多行变量 / 函数|复杂命令模板|

工程中应优先使用 `:=` 构建稳定的路径和文件列表；对需要动态依赖其他变量的场景使用 `=`，但要明确展开时机。

### 4.3 规则类型对比

|规则|示例|适用场景|
|---|---|---|
|显式规则|`build/main.o: src/main.c`|特殊目标、生成代码|
|模式规则|`build/%.o: src/%.c`|常规源文件编译|
|静态模式规则|`$(OBJS): build/%.o: src/%.c`|已知目标集合的统一规则|
|后缀规则|`.c.o:`|兼容旧工程，不推荐复杂项目使用|
|订单约束|`a:|b`|
|伪目标|`.PHONY: clean`|clean、all、flash 等命令目标|

## 5. 底层原理与功能特性深度解析

### 5.1 Make 的三个关键阶段

GNU Make 的行为可以理解为三个阶段：

```
读取 Makefile
  ↓
解析变量、规则和包含文件
  ↓
展开目标与依赖
  ↓
构造依赖图
  ↓
判断目标是否过期
  ↓
执行 recipe
```

需要特别注意：

- Makefile 中的变量展开不一定发生在赋值时。
- Shell 中的变量和 Make 变量是两套语法。
- Make 使用 `$`，Shell 变量通常使用 `$`，因此在 Makefile 中写 Shell `$` 往往需要 `$$`。
- recipe 中每一行默认由独立 Shell 执行。

错误示例：

```
print:
	count=0
	count=$$(($$count + 1))
	echo $$count
```

每一行可能运行于不同 Shell，最终 `count` 不会按预期保留。

正确方式：

```
print:
	count=0; \
	count=$$(($$count + 1)); \
	echo $$count
```

或者：

```
.ONESHELL:
print:
	count=0
	count=$$(($$count + 1))
	echo $$count
```

### 5.2 基础工程目录

推荐目录结构：

```
project/
├── Makefile
├── config/
│   ├── board_a.mk
│   └── board_b.mk
├── ld/
│   ├── board_a.ld
│   └── board_b.ld
├── src/
│   ├── main.c
│   └── app/
├── drivers/
├── middleware/
├── startup/
├── include/
├── generated/
├── build/
│   ├── board_a/
│   │   ├── debug/
│   │   └── release/
│   └── board_b/
└── tools/
```

关键原则：

- **源码目录不写入编译产物。**
- 不同板卡、不同配置使用不同构建目录。
- 生成代码与人工源码分开。
- 链接脚本纳入版本控制。
- 产物目录可整体删除并重新生成。

### 5.3 一个可维护的基础 Makefile

```
# -----------------------------
# 工具链与目标配置
# -----------------------------
TARGET      ?= firmware
BOARD       ?= board_a
BUILD       ?= build/$(BOARD)/$(CONFIG)

CONFIG      ?= debug
CROSS       ?= arm-none-eabi-

CC          := $(CROSS)gcc
CXX         := $(CROSS)g++
AS          := $(CROSS)gcc
AR          := $(CROSS)ar
OBJCOPY     := $(CROSS)objcopy
OBJDUMP     := $(CROSS)objdump
SIZE        := $(CROSS)size
NM          := $(CROSS)nm

# -----------------------------
# 目录
# -----------------------------
SRC_DIRS    := src drivers middleware startup
INC_DIRS    := include src drivers middleware startup
LD_DIR      := ld
MAP         := $(BUILD)/$(TARGET).map
ELF         := $(BUILD)/$(TARGET).elf
BIN         := $(BUILD)/$(TARGET).bin
HEX         := $(BUILD)/$(TARGET).hex

# -----------------------------
# 源文件发现
# 生产项目建议使用显式源文件清单；
# 此处仅展示便于理解的写法。
# -----------------------------
C_SRCS      := $(foreach d,$(SRC_DIRS),$(wildcard $(d)/*.c))
CPP_SRCS    := $(foreach d,$(SRC_DIRS),$(wildcard $(d)/*.cpp))
ASM_SRCS    := $(foreach d,$(SRC_DIRS),$(wildcard $(d)/*.S))

C_OBJS      := $(patsubst %.c,$(BUILD)/%.o,$(C_SRCS))
CPP_OBJS    := $(patsubst %.cpp,$(BUILD)/%.o,$(CPP_SRCS))
ASM_OBJS    := $(patsubst %.S,$(BUILD)/%.o,$(ASM_SRCS))
OBJS        := $(C_OBJS) $(CPP_OBJS) $(ASM_OBJS)

DEPS        := $(OBJS:.o=.d)

# -----------------------------
# 目标参数：必须与所有库和启动文件一致
# -----------------------------
CPU_FLAGS  := -mcpu=cortex-m4 -mthumb
FPU_FLAGS  := -mfpu=fpv4-sp-d16 -mfloat-abi=hard

CPPFLAGS   := $(addprefix -I,$(INC_DIRS)) \
              -D BOARD_$(shell echo $(BOARD) | tr '[:lower:]-' '[:upper:]_') \
              -MMD -MP

CFLAGS     := $(CPU_FLAGS) $(FPU_FLAGS) \
              -std=c11 \
              -ffunction-sections -fdata-sections \
              -Wall -Wextra -Wshadow -Wundef \
              -ffreestanding

CXXFLAGS   := $(CPU_FLAGS) $(FPU_FLAGS) \
              -std=c++17 \
              -fno-exceptions -fno-rtti \
              -ffunction-sections -fdata-sections \
              -Wall -Wextra -Wshadow -Wundef \
              -ffreestanding

ASFLAGS    := $(CPU_FLAGS) $(FPU_FLAGS) $(CPPFLAGS)

LDFLAGS    := $(CPU_FLAGS) $(FPU_FLAGS) \
              -T$(LD_DIR)/$(BOARD).ld \
              -Wl,-Map=$(MAP) \
              -Wl,--gc-sections \
              -Wl,--print-memory-usage

LDLIBS     := -lc -lm -lnosys

# -----------------------------
# 配置差异
# -----------------------------
ifeq ($(CONFIG),debug)
    CFLAGS   += -Og -g3
    CXXFLAGS += -Og -g3
else ifeq ($(CONFIG),release)
    CFLAGS   += -O2 -g
    CXXFLAGS += -O2 -g
else ifeq ($(CONFIG),size)
    CFLAGS   += -Os -g
    CXXFLAGS += -Os -g
else
    $(error Unsupported CONFIG=$(CONFIG))
endif

# -----------------------------
# 默认目标
# -----------------------------
.PHONY: all
all: $(BIN) $(HEX)

# -----------------------------
# 链接
# -----------------------------
$(ELF): $(OBJS) $(LD_DIR)/$(BOARD).ld
	@mkdir -p $(@D)
	@echo "  LD      $@"
	$(CXX) $(LDFLAGS) $(OBJS) $(LDLIBS) -o $@
	$(SIZE) $@

# -----------------------------
# 镜像转换
# -----------------------------
$(BIN): $(ELF)
	@echo "  OBJCOPY $@"
	$(OBJCOPY) -O binary $< $@

$(HEX): $(ELF)
	@echo "  OBJCOPY $@"
	$(OBJCOPY) -O ihex $< $@

# -----------------------------
# C 编译
# -----------------------------
$(BUILD)/%.o: %.c
	@mkdir -p $(@D)
	@echo "  CC      $<"
	$(CC) $(CPPFLAGS) $(CFLAGS) -MF $(@:.o=.d) -c $< -o $@

# -----------------------------
# C++ 编译
# -----------------------------
$(BUILD)/%.o: %.cpp
	@mkdir -p $(@D)
	@echo "  CXX     $<"
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) -MF $(@:.o=.d) -c $< -o $@

# -----------------------------
# 汇编编译
# -----------------------------
$(BUILD)/%.o: %.S
	@mkdir -p $(@D)
	@echo "  AS      $<"
	$(AS) $(ASFLAGS) -c $< -o $@

# -----------------------------
# 自动依赖
# -----------------------------
-include $(DEPS)

# -----------------------------
# 工程辅助目标
# -----------------------------
.PHONY: clean rebuild print-config size

clean:
	rm -rf build

rebuild:
	$(MAKE) clean
	$(MAKE) all

print-config:
	@echo "BOARD  = $(BOARD)"
	@echo "CONFIG = $(CONFIG)"
	@echo "BUILD  = $(BUILD)"
	@echo "CC     = $(CC)"
	@echo "CFLAGS = $(CFLAGS)"
	@echo "LDFLAGS= $(LDFLAGS)"

size: $(ELF)
	$(SIZE) -A $<
```

该示例仍可进一步改进：

- 用显式源文件清单代替 `wildcard`。
- 将板级配置拆到 `config/board_a.mk`。
- 将工具链探测、版本校验、打包和烧录分离。
- 用命令签名文件处理编译选项变化。
- 对源文件列表、输出目录和生成代码建立更严格的依赖。

### 5.4 自动头文件依赖

推荐：

```
CPPFLAGS += -MMD -MP
DEPS := $(OBJS:.o=.d)
-include $(DEPS)
```

编译器会为每个目标文件生成依赖文件，例如：

```
build/src/main.o: src/main.c include/config.h include/board.h

include/config.h:
```

- `-MMD`：生成用户头文件依赖，通常不包含系统头文件。
- `-MP`：为依赖头文件生成伪目标，避免头文件删除后 Make 报错。
- `-include`：依赖文件不存在时不阻止首次构建。

如果使用 `-MD`，可能把系统头文件也纳入依赖，依赖文件更大，且工具链升级时可能触发更多重编译。

### 5.5 生成目录与目标路径映射

将：

```
src/app/main.c
```

映射为：

```
build/board_a/debug/src/app/main.o
```

通常使用：

```
OBJ := $(BUILD)/src/app/main.o
```

模式规则：

```
$(BUILD)/%.o: %.c
	@mkdir -p $(@D)
	$(CC) ... -c $< -o $@
```

`$(@D)` 表示目标所在目录。它比手工列出大量 `mkdir` 更稳健。

### 5.6 伪目标和 `.PHONY`

```
.PHONY: all clean flash test size
```

如果当前目录恰好存在名为 `clean` 的文件，没有 `.PHONY` 时：

```
make clean
```

可能被 Make 判断为目标已是最新而不执行。

典型伪目标：

```
.PHONY: all clean rebuild test flash package
```

不要把真实文件目标声明为 `.PHONY`，否则每次都会无条件执行。

### 5.7 订单约束与生成代码

如果一个目标必须在另一个目标之后执行，但内容上不依赖它，可使用订单约束：

```
firmware: | generated/config.h
```

如果生成的头文件会影响编译，则应让目标文件直接依赖它，通常通过 `.d` 文件或显式依赖表达：

```
$(OBJS): generated/config.h
```

生成代码示例：

```
GENERATED_DIR := $(BUILD)/generated
GENERATED_H   := $(GENERATED_DIR)/config.h

$(GENERATED_H): tools/gen_config.py config/product.yaml
	@mkdir -p $(@D)
	python3 tools/gen_config.py \
	    --input config/product.yaml \
	    --output $@
```

注意：生成脚本自身、输入配置和工具版本都应进入依赖或构建签名。否则脚本变化后可能不会触发重新生成。

### 5.8 并行构建

执行：

```
make -j8
```

并行构建的前提是依赖图完整。如果规则依赖隐式顺序，可能出现：

- 生成头文件尚未完成就开始编译。
- 多个任务同时创建或覆盖同一文件。
- 归档库正在更新，链接已经开始。
- 代码生成器输出多个文件，但 Make 只声明了其中一个。

并行安全示例：

```
libplatform.a: $(PLATFORM_OBJS)
	@mkdir -p $(@D)
	$(AR) rcs $@ $^

firmware.elf: $(APP_OBJS) libplatform.a
	$(CXX) $(LDFLAGS) $(APP_OBJS) libplatform.a $(LDLIBS) -o $@
```

不安全的隐式方式：

```
firmware.elf:
	make libplatform.a
	$(CXX) ...
```

递归命令未必被 Make 正确纳入父级依赖图，也可能导致并发竞态。

### 5.9 递归 Make 与非递归 Make

递归 Make：

```
subsystem:
	$(MAKE) -C drivers
	$(MAKE) -C middleware
```

优点：

- 子模块自治。
- 历史工程迁移成本低。
- 模块可以独立运行。

缺点：

- 父 Make 不知道子 Make 的完整依赖。
- 并行时跨目录依赖容易失效。
- 变量和工具链选项可能不一致。
- 全局清理、尺寸统计和库顺序难以统一。

非递归 Make 将所有目标放进一个依赖图中，能更好地支持：

- 并行构建。
- 全局增量判断。
- 统一工具链和配置。
- 跨模块头文件依赖。

对于大型工程，推荐**单一顶层依赖图 + 模块化变量文件**，而不是大量互相调用的递归 Make。

### 5.10 命令变化触发重建

普通 Make 主要依据文件时间戳，不会天然知道以下变化：

- `CFLAGS` 变了。
- 编译器路径变了。
- CPU / FPU / ABI 参数变了。
- 链接脚本参数变了。
- 宏定义变了。
- 工具链版本变了。

如果只执行：

```
make
```

可能继续复用旧的 `.o` 文件。

#### 方法一：配置文件作为依赖

```
BUILD_CONFIG := $(BUILD)/build-config.txt

$(BUILD_CONFIG):
	@mkdir -p $(@D)
	@printf '%s\n' \
	    "CC=$(CC)" \
	    "CFLAGS=$(CFLAGS)" \
	    "CPPFLAGS=$(CPPFLAGS)" \
	    "LDFLAGS=$(LDFLAGS)" \
	    "TOOLCHAIN_VERSION=$$( $(CC) --version | head -n 1 )" \
	    > $@
```

但仅生成配置文件还不够，需要让对象依赖它：

```
$(OBJS): $(BUILD_CONFIG)
```

每次配置发生变化时，要确保配置文件时间戳更新。更稳健的做法是比较内容后再替换：

```
$(BUILD_CONFIG): FORCE
	@mkdir -p $(@D)
	@tmp="$@.tmp"; \
	{ \
	  printf '%s\n' "CC=$(CC)"; \
	  printf '%s\n' "CFLAGS=$(CFLAGS)"; \
	  printf '%s\n' "CPPFLAGS=$(CPPFLAGS)"; \
	  printf '%s\n' "LDFLAGS=$(LDFLAGS)"; \
	  printf '%s\n' "TOOLCHAIN=$$( $(CC) --version | head -n 1 )"; \
	} > "$$tmp"; \
	if test -r "$@" && cmp -s "$$tmp" "$@"; then \
	    rm -f "$$tmp"; \
	else \
	    mv -f "$$tmp" "$@"; \
	fi

.PHONY: FORCE
FORCE:
```

#### 方法二：为命令生成签名

可以将编译命令、工具链版本和配置哈希写入目标目录，再在 CI 中检测。对于大型工程，推荐构建目录按配置隔离：

```
build/
├── board_a/debug/
├── board_a/release/
└── board_b/release/
```

这样可显著减少不同配置共用对象文件的风险。

### 5.11 编译器依赖文件与目录删除

`-MMD -MP` 解决了多数头文件依赖问题，但要注意：

- 删除头文件后，伪目标可以避免依赖错误，但源文件本身是否需要调整由开发者负责。
- 自动生成头文件必须声明生成规则。
- 预编译头、代码生成器和环境配置可能需要额外依赖。
- 依赖文件应放在独立构建目录，不能污染源码目录。

### 5.12 构建日志和可复现性

建议同时保存：

```
build/
├── firmware.elf
├── firmware.map
├── firmware.bin
├── compile_commands.json
├── build.log
├── build-config.txt
└── toolchain-version.txt
```

可复现构建需要固定：

- 源码版本。
- 工具链版本和路径。
- Make 变量与命令行参数。
- 主机环境和生成工具版本。
- 时间戳、绝对路径和随机内容。
- 归档库和第三方库版本。

可使用：

```
-fdebug-prefix-map=$(PWD)=.
-ffile-prefix-map=$(PWD)=.
```

减少调试信息中的本机绝对路径。对于包含构建时间的版本信息，应明确是否允许非确定性；若要求二进制可复现，应将时间作为显式、稳定的构建输入。

## 6. 性能量化分析

### 6.1 构建性能指标

构建系统至少应测量：

- 冷构建时间。
- 单文件修改后的增量构建时间。
- 仅头文件修改后的重建范围。
- 配置切换后的重建时间。
- `make -j1`、`make -jN` 的并行收益。
- CI 构建时间和缓存命中率。
- 最终固件 Flash / RAM 尺寸。

### 6.2 示例测量数据

下面数据是**示例基准，不是通用实测结论**。假设平台为：

```
主机：8 核 x86-64，NVMe SSD
工具链：GNU Arm Embedded GCC，版本按项目记录
工程：约 520 个 C/C++ 源文件，约 2,100 个头文件
目标：Cortex-M4 固件
```

示例结果：

|构建方式|冷构建|修改 1 个 `.c` 文件|修改公共头文件|备注|
|---|---|---|---|---|
|`make -j1`|96 s|0.82 s|41 s|串行|
|`make -j8`|21 s|0.31 s|12 s|依赖完整|
|缺失 `.d` 依赖|20 s|0.30 s|0.30 s|**结果可能错误**|
|递归 Make|29 s|0.44 s|17 s|跨模块依赖不完整|

并行加速比：

A8=T1T8=9621≈4.57A8​=T8​T1​​=2196​≈4.57

并行效率：

E8=A88≈57.1%E8​=8A8​​≈57.1%

主瓶颈通常包括：

- 链接阶段无法完全并行。
- 单个大源文件编译时间较长。
- 文件系统访问和依赖解析。
- C++ 模板实例化。
- LTO 链接阶段。
- 代码生成器或打包工具串行执行。

### 6.3 增量构建正确性优先于速度

错误的增量构建可能表现为“很快”，但生成的是旧代码。建议测试：

```
1. 冷构建
2. 修改单个源文件
3. 修改私有头文件
4. 修改公共头文件
5. 修改编译宏
6. 修改链接脚本
7. 修改代码生成输入
8. 修改工具链配置
9. 切换 Debug / Release
10. 删除部分构建产物后恢复
```

每种变化都要检查实际重新编译的目标是否符合预期。

### 6.4 构建瓶颈分析

命令示例：

```
time make -j8
make -n
make --debug=b
make -pRrq
```

若要分析单个命令：

```
$(info CFLAGS=$(CFLAGS))
$(info OBJS=$(OBJS))
```

也可使用编译器的 `-ftime-report` 分析单个翻译单元的编译耗时，但它会改变日志量，应只用于诊断构建。

### 6.5 优化手段与收益

|优化手段|主要收益|代价 / 风险|
|---|---|---|
|自动 `.d` 依赖|正确增量构建|依赖文件管理复杂度增加|
|`make -jN`|缩短冷构建时间|需要完整依赖图|
|构建目录隔离|减少配置污染|磁盘占用增加|
|显式源文件清单|可预测、易审计|新增文件需修改清单|
|非递归 Make|并行和增量更准确|初始设计成本较高|
|编译缓存|降低重复构建成本|缓存键、工具链和环境需管理|
|LTO|可能减小镜像或改善性能|链接时间、调试和兼容性成本|
|预编译头|C++ 大工程可能加速|依赖复杂、可复现性要求高|

## 7. 应用场景选型指南

### 7.1 纯文本决策流程图

```
开始
  │
  ├─ 工程规模是否很小？
  │      ├─ 是 → 单顶层 Makefile + 显式源文件清单
  │      └─ 否
  │
  ├─ 是否有多个板卡 / 产品 / 构建配置？
  │      ├─ 是 → 构建目录隔离 + 配置变量文件
  │      └─ 否
  │
  ├─ 是否需要高并行和精确增量构建？
  │      ├─ 是 → 非递归依赖图 + .d 文件 + 明确生成规则
  │      └─ 否 → 可保留模块化递归 Make，但严格管理边界
  │
  ├─ 是否需要跨平台工程生成？
  │      ├─ 是 → 评估 CMake / Meson 等生成器，Make 作为后端
  │      └─ 否 → 直接维护 GNU Make
  │
  └─ CI 验收：
         工具链检查 + 冷 / 增量构建 + 并行构建
         + 产物尺寸 + 构建日志 + 可复现性
```

### 7.2 场景—方案—理由

|场景|推荐方案|理由|
|---|---|---|
|小型裸机项目|单 Makefile、显式源文件|简洁且可审计|
|中型 RTOS 项目|顶层依赖图 + 模块变量文件|兼顾分层与增量正确性|
|多板卡项目|`BOARD` / `CONFIG` 参数 + 独立构建目录|避免对象和链接脚本混用|
|大型跨平台项目|CMake 生成 Make / Ninja|抽象平台与工具链差异|
|高频 CI 构建|`make -jN` + 编译缓存|降低构建等待|
|安全发布构建|固定工具链、命令日志和产物清单|便于追溯和审计|

## 8. 工程最佳实践

### 8.1 设计原则

1. **顶层入口唯一**：开发者和 CI 使用统一命令入口。
2. **配置显式化**：板卡、构建类型、工具链路径和版本不依赖隐式环境。
3. **依赖完整化**：头文件、生成脚本、配置文件、链接脚本和库均进入依赖图。
4. **产物隔离**：不同配置不能共用同一批对象文件。
5. **默认目标安全**：默认只构建，不自动烧录、不擦除、不执行危险操作。
6. **命令可见**：支持 `V=1` 输出完整命令，支持静默模式减少日志噪声。
7. **构建与烧录分离**：`flash`、`erase` 等目标显式触发并二次确认。
8. **工具链固定**：不允许 CI 使用开发者 PATH 中随机命中的编译器。
9. **构建失败快速暴露**：不要用 `-k` 作为正常 CI 构建策略。
10. **脚本自身可测试**：Makefile 变更应触发冷构建、并行构建和增量构建测试。

### 8.2 选型决策矩阵

|决策项|推荐|需要专项验证|
|---|---|---|
|源文件管理|中大型项目使用显式列表或生成清单|依赖 `wildcard` 自动发现新增文件|
|子模块组织|变量文件和统一依赖图|深层递归 Make|
|并行构建|完整依赖图后使用 `-jN`|存在隐式生成顺序|
|配置隔离|每个配置独立 `BUILD_DIR`|多配置共享 `.o`|
|工具链|固定绝对路径或容器|依赖用户 PATH|
|生成代码|明确输入、输出和脚本依赖|生成器隐式修改多个文件|
|构建缓存|统一命令和环境签名|缓存跨工具链、跨配置复用|

### 8.3 工业级 Make 编码规范

- 使用 Tab 作为 recipe 缩进，避免空格导致 `missing separator`。
- 使用 `:=` 定义固定路径，谨慎使用递归变量 `=`。
- 不在 recipe 中直接写死工具链路径。
- 使用 `$(MAKE)` 代替直接调用 `make`，以正确传递 `-j` 等参数。
- 目标文件使用 `$(BUILD_DIR)` 隔离。
- 每个生成文件只有一个主要生成规则。
- 使用 `@mkdir -p $(@D)`，避免并行创建目录竞态。
- 使用 `-MMD -MP` 管理头文件依赖。
- 重要目标使用 `$(error ...)`、`$(warning ...)` 进行参数校验。
- 构建命令中避免未加引号的用户输入路径。
- `clean`、`flash`、`erase` 等目标明确声明 `.PHONY`。
- 不使用 `rm -rf $(VAR)`，除非已验证变量非空且路径安全。

## 9. 常见错误与避坑指南

### 错误一：命令缩进使用空格

**错误代码：**

```
all: firmware
    echo "build"
```

**根因：** GNU Make recipe 默认必须以 Tab 开头，空格会被解析为 Makefile 语法而不是命令。

**正确实现：**

```
all: firmware
	@echo "build"
```

或在编辑器中启用可见空白检查。

**风险影响：** 直接报 `missing separator`，CI 与本地行为可能因编辑器设置不同而不一致。

### 错误二：未生成自动头文件依赖

**错误代码：**

```
build/main.o: src/main.c
	$(CC) $(CFLAGS) -c $< -o $@
```

但 `main.c` 包含了 `config.h`，Makefile 没有声明 `config.h`。

**根因：** Make 只知道显式依赖，不会自动解析 C 预处理器包含关系。

**正确实现：**

```
CPPFLAGS += -MMD -MP
DEPS := $(OBJS:.o=.d)
-include $(DEPS)
```

**风险影响：** 修改头文件后目标文件不重编译，最终固件混用新旧代码。

### 错误三：不同配置共用同一构建目录

**错误做法：**

```
make CONFIG=debug
make CONFIG=release
```

两次都输出到 `build/`。

**根因：** Make 只依据时间戳，不知道同一 `.o` 曾使用不同优化、宏定义或调试参数。

**正确实现：**

```
BUILD_DIR := build/$(BOARD)/$(CONFIG)
```

**风险影响：** Debug / Release 对象污染，出现优化、宏、链接脚本和 ABI 混用。

### 错误四：使用 `wildcard` 自动发现源文件，却未处理新增文件依赖

**错误代码：**

```
SRCS := $(wildcard src/*.c)
```

开发者新增 `src/new.c` 后，某些复杂场景下目标列表或生成依赖未按预期触发。

**根因：** Makefile 本身没有依赖目录内容；自动发现虽方便，但新增文件不一定使 Makefile 重新解析或触发相关目标。

**正确实现：**

- 中大型工程维护显式源文件清单；或
- 生成源文件清单，并把清单生成脚本 / 输入目录作为构建入口依赖；或
- 在 CI 中执行 clean build，验证源文件发现完整性。

**风险影响：** 新模块未参与编译，构建“成功”但功能缺失。

### 错误五：递归 Make 破坏并行依赖

**错误代码：**

```
all:
	$(MAKE) -C drivers
	$(MAKE) -C app
```

但 `app` 依赖 `drivers/libdrivers.a`，Makefile 没有显式表达这种依赖。

**根因：** 父 Make 不知道子 Make 的内部产物关系；并行执行时可能发生竞态。

**正确实现：**

```
drivers/libdrivers.a: $(DRIVER_OBJS)
	$(AR) rcs $@ $^

app/firmware.elf: $(APP_OBJS) drivers/libdrivers.a
	$(LD) ... -o $@
```

或者建立完整的非递归依赖图。

**风险影响：** 随机链接失败、旧库被链接、并行与串行结果不同。

### 错误六：Makefile 中直接调用 `make`

**错误代码：**

```
rebuild:
	make clean
	make all
```

**根因：** 直接调用 `make` 可能不会正确继承父 Make 的 `MAKEFLAGS`、并行度和变量语义。

**正确实现：**

```
rebuild:
	$(MAKE) clean
	$(MAKE) all
```

**风险影响：** `-j`、变量覆盖和工具链配置在子构建中失效，造成构建行为不一致。

### 错误七：危险的 `clean` 删除路径

**错误代码：**

```
BUILD_DIR ?=
clean:
	rm -rf $(BUILD_DIR)/*
```

当 `BUILD_DIR` 为空时，可能变成危险命令。

**根因：** 未校验变量值，Shell 会正常执行展开后的危险路径。

**正确实现：**

```
clean:
	@test -n "$(BUILD_DIR)"
	@test "$(BUILD_DIR)" != "/"
	rm -rf -- "$(BUILD_DIR)"
```

更推荐使用固定、受控的构建目录：

```
BUILD_DIR := $(CURDIR)/build/$(BOARD)/$(CONFIG)
```

**风险影响：** 误删源码、工作区或宿主机其他目录。

### 错误八：工具链或编译参数变化未触发重建

**错误现象：**

```
make CC=/opt/gcc-old/bin/arm-none-eabi-gcc
make CC=/opt/gcc-new/bin/arm-none-eabi-gcc
```

第二次没有重新编译对象文件。

**根因：** 文件时间戳未变化，Make 不知道命令和工具链发生了变化。

**正确实现：** 使用独立构建目录，或生成并依赖构建配置 / 工具链签名文件。

**风险影响：** 最终 ELF 混合来自不同工具链的目标文件，出现难以诊断的 ABI 或代码生成问题。

## 10. 多机制组合使用方案

### 10.1 工业级构建架构

```
用户入口
  ├── make BOARD=board_a CONFIG=debug
  ├── make BOARD=board_a CONFIG=release
  └── make test
          │
          ▼
配置层
  ├── toolchain.mk
  ├── board_a.mk
  ├── board_b.mk
  └── config.mk
          │
          ▼
依赖图层
  ├── C / C++ / ASM 源文件
  ├── 自动 .d 依赖
  ├── 生成代码依赖
  ├── 链接脚本依赖
  └── 静态库依赖
          │
          ▼
产物层
  ├── ELF / map
  ├── BIN / HEX
  ├── 尺寸报告
  ├── 符号报告
  └── 构建元数据
          │
          ▼
验证层
  ├── 单元测试
  ├── 静态分析
  ├── 硬件测试
  ├── 镜像签名
  └── CI 归档
```

### 10.2 配置文件分层

`config/toolchain.mk`：

```
CROSS ?= arm-none-eabi-

CC      := $(CROSS)gcc
CXX     := $(CROSS)g++
AR      := $(CROSS)ar
OBJCOPY := $(CROSS)objcopy
SIZE    := $(CROSS)size

CPU_FLAGS ?= -mcpu=cortex-m4 -mthumb
FPU_FLAGS ?= -mfpu=fpv4-sp-d16 -mfloat-abi=hard
```

`config/board_a.mk`：

```
BOARD_CFLAGS  := -DBOARD_A
BOARD_LDSCRIPT := ld/board_a.ld
BOARD_SOURCES := \
    src/board_a/board_init.c \
    src/board_a/clock.c
```

顶层 Makefile：

```
include config/toolchain.mk
include config/$(BOARD).mk

CFLAGS  += $(CPU_FLAGS) $(FPU_FLAGS) $(BOARD_CFLAGS)
LDFLAGS += -T$(BOARD_LDSCRIPT)
SRCS    += $(BOARD_SOURCES)
```

注意：配置文件应只描述配置，不应执行构建命令。构建规则集中在顶层或受控模块模板中。

### 10.3 自动生成构建元数据

```
BUILD_INFO := $(BUILD_DIR)/build-info.h

$(BUILD_INFO): FORCE
	@mkdir -p $(@D)
	@tmp="$@.tmp"; \
	{ \
	  printf '%s\n' '#ifndef BUILD_INFO_H'; \
	  printf '%s\n' '#define BUILD_INFO_H'; \
	  printf '%s\n' '#define BUILD_BOARD "$(BOARD)"'; \
	  printf '%s\n' '#define BUILD_CONFIG "$(CONFIG)"'; \
	  printf '%s\n' '#define BUILD_COMPILER "$(CC)"'; \
	  printf '%s\n' '#endif'; \
	} > "$$tmp"; \
	if test -r "$@" && cmp -s "$$tmp" "$@"; then \
	    rm -f "$$tmp"; \
	else \
	    mv -f "$$tmp" "$@"; \
	fi

.PHONY: FORCE
FORCE:
```

这类生成文件应作为依赖加入相关源文件：

```
$(OBJS): $(BUILD_INFO)
CPPFLAGS += -I$(BUILD_DIR)
```

生产环境还应记录 Git commit、dirty 状态、工具链版本和构建配置，但要避免将不稳定的当前时间直接写入影响可复现性的代码。

### 10.4 单元测试与目标固件分离

```
HOST_CC ?= gcc
TEST_BUILD := build/host-test

TEST_CFLAGS := -std=c11 -Wall -Wextra -O0 -g
TEST_SRCS   := test/test_sensor.c src/sensor/sensor.c
TEST_BIN    := $(TEST_BUILD)/test_sensor

$(TEST_BIN): $(TEST_SRCS)
	@mkdir -p $(@D)
	$(HOST_CC) $(TEST_CFLAGS) $(TEST_SRCS) -o $@

.PHONY: test
test: $(TEST_BIN)
	$<
```

不要让主固件的 Cortex-M 编译参数、启动文件和链接脚本污染 Host 单元测试。测试配置应有独立构建目录和编译参数。

## 11. 工业级实际案例分析

### 案例一：多板卡、多配置固件

**需求：**

- 支持 `board_a` 和 `board_b`。
- 每个板卡有独立链接脚本、启动文件和驱动实现。
- 支持 Debug、Release、Size 三种配置。
- 允许开发者执行并行构建。

**架构：**

```
build/
├── board_a/debug/
├── board_a/release/
├── board_b/debug/
└── board_b/release/
```

命令：

```
make BOARD=board_a CONFIG=debug -j8
make BOARD=board_a CONFIG=release -j8
make BOARD=board_b CONFIG=release -j8
```

**设计要点：**

- 每个 `BOARD + CONFIG` 有独立对象目录。
- `BOARD` 决定启动文件、链接脚本、芯片宏和板级源文件。
- `CONFIG` 决定优化等级、调试信息、断言和运行时检查。
- CI 为每个组合执行至少一次冷构建。

### 案例二：生成代码与协议描述文件

**需求：** 根据 YAML / JSON 协议描述生成 C 头文件和查找表。

**架构：**

```
config/protocol.yaml
        │
        ▼
tools/gen_protocol.py
        │
        ├── build/generated/protocol.h
        └── build/generated/protocol_table.c
                │
                ▼
          固件编译与链接
```

Make 规则：

```
GEN_DIR      := $(BUILD_DIR)/generated
GEN_H        := $(GEN_DIR)/protocol.h
GEN_C        := $(GEN_DIR)/protocol_table.c
GEN_SRCS     := $(GEN_C)

$(GEN_H) $(GEN_C): tools/gen_protocol.py config/protocol.yaml
	@mkdir -p $(GEN_DIR)
	python3 tools/gen_protocol.py \
	    --input config/protocol.yaml \
	    --out-dir $(GEN_DIR)

$(GEN_SRCS): $(GEN_H)
```

**设计要点：**

- 生成器所有输出都应在规则中明确。
- 不能让脚本偷偷修改源码目录。
- 生成器版本、输入文件和输出格式需要纳入版本控制或构建元数据。
- 并行构建时必须避免多个目标同时运行生成器并覆盖同一输出。

更稳健的方式是设置一个 stamp 目标：

```
GEN_STAMP := $(GEN_DIR)/.generated

$(GEN_STAMP): tools/gen_protocol.py config/protocol.yaml
	@mkdir -p $(GEN_DIR)
	python3 tools/gen_protocol.py \
	    --input config/protocol.yaml \
	    --out-dir $(GEN_DIR)
	@touch $@

$(GEN_H) $(GEN_C): $(GEN_STAMP)
```

若生成器可能失败，必须确保失败时不留下看似有效的 stamp 文件。

### 案例三：CI 发布构建与制品追溯

**需求：**

- 每次发布都能知道源码、工具链和构建参数。
- 自动生成 ELF、BIN、HEX、map、尺寸报告和 SHA-256。
- 对 Flash / RAM 超限直接失败。

**构建链：**

```
Git commit
  ↓
工具链校验
  ↓
make BOARD=... CONFIG=release
  ↓
ELF / map / BIN / HEX
  ↓
size / symbol / memory budget 检查
  ↓
SHA-256 / 签名
  ↓
归档构建元数据
```

示意目标：

```
SHA256 := $(BIN).sha256

$(SHA256): $(BIN)
	sha256sum $< > $@

.PHONY: package
package: $(ELF) $(MAP) $(BIN) $(HEX) $(SHA256)
	@echo "Artifacts are ready in $(BUILD_DIR)"
```

**设计要点：**

- 归档完整链接命令和工具链版本。
- 使用固定构建容器或固定工具链路径。
- 对 map 进行自动解析，检查 Flash / RAM / 栈预算。
- 不能只验证构建命令返回 0，还要验证产物内容和尺寸。

## 12. 高频问题深度答疑

### Q1：为什么修改头文件后 Make 没有重新编译？

最常见原因是没有使用编译器生成的 `.d` 依赖文件，或依赖文件没有被 `-include`。也可能是目标文件来自另一个构建目录、路径映射错误或构建系统使用了不完整的源文件规则。

### Q2：为什么 `make -j` 比串行构建更容易失败？

并行构建会暴露隐式依赖和共享输出竞态。例如生成头文件没有声明为依赖、静态库仍在归档但链接已经开始、多个规则同时写同一文件。修复方法不是降低并行度，而是补完整依赖图。

### Q3：为什么修改 `CFLAGS` 后对象文件没有重编译？

Make 默认只比较目标与依赖文件的时间戳，不比较 recipe 内容或变量值。应使用不同构建目录、配置签名文件或显式的命令哈希机制。

### Q4：为什么不推荐在大型工程中大量使用递归 Make？

递归 Make 将一个完整依赖图拆成多个局部图，父 Make 不知道子构建内部目标之间的关系。这会削弱并行构建、增量构建和全局诊断能力。应使用模块化变量文件，但尽量维护统一依赖图。

### Q5：为什么 `make clean` 后仍然链接出旧代码？

可能存在源码外的缓存、预编译库、外部对象文件、IDE 自己的构建目录或烧录工具使用了旧镜像。应检查完整链接命令、ELF 时间、map、目标路径和最终烧录输入文件。

### Q6：`wildcard` 自动搜索源文件是否不可靠？

它适合简单项目，但源文件新增、删除、重命名不会天然成为 Makefile 的依赖事件，且递归目录搜索通常需要额外函数。大项目推荐显式清单或由受控脚本生成清单，并在 CI 中执行 clean build 验证。

### Q7：什么时候使用 `.WAIT`、订单约束或串行化？

只在确实存在顺序要求、且该顺序不适合表达为内容依赖时使用。不能用全局串行化掩盖缺失依赖。对于生成文件、库文件和链接目标，应优先建立真实的文件依赖。

### Q8：为什么构建日志中的命令显示不完整？

可能使用了 `@` 隐藏命令，或 Makefile 自定义了静默输出。建议提供：

```
make V=1
```

并按变量控制：

```
ifeq ($(V),1)
Q :=
else
Q := @
endif

$(Q)$(CC) ...
```

但 CI 发布构建应保留完整命令日志，便于追溯。

### Q9：怎样防止不同工具链版本混用旧对象？

为不同工具链使用独立构建目录，或生成包含编译器绝对路径、版本、目标参数和关键选项的配置签名文件，并让所有对象依赖该文件。发布 CI 不应复用开发者工作区对象。

### Q10：Makefile 是否应该自动烧录固件？

默认不应自动烧录。构建和设备写入属于不同风险等级的动作。建议：

```
make all
make flash DEVICE=/dev/ttyACM0
```

并让 `flash` 目标检查输入文件、设备参数和用户确认，避免 CI 或误操作擦除错误设备。

## 13. 课程核心总结

- **GNU Make 的核心不是命令集合，而是完整、准确的依赖图。**
- 头文件依赖、生成代码、链接脚本、工具链配置和库文件都必须进入依赖体系。
- `make -j` 能提升速度，但只会放大依赖图错误。
- 不同板卡、优化等级、工具链和 ABI 应使用隔离构建目录或配置签名。
- 递归 Make 适合模块自治，但大型项目应避免破坏全局依赖图。
- `-MMD -MP` 是 C / C++ 增量构建的基础配置。
- 构建系统必须同时关注**正确性、速度、可复现性、可诊断性和安全性**。
- **“构建成功”不等于“构建正确”** ；还要检查产物、尺寸、符号、版本和硬件行为。

### 常见方案排序

|维度|推荐方向|
|---|---|
|正确性|非递归依赖图 > 多层递归 Make|
|增量构建|自动 `.d` 依赖 + 配置签名 > 仅按时间戳|
|多配置管理|独立构建目录 > 共用对象目录|
|并行性能|完整依赖图 + `-jN` > 人工串行化|
|可追溯性|固定工具链 + 完整日志 + ELF / map > 只保留 BIN|
|可维护性|配置与规则分离 > 所有内容堆在一个巨大 recipe 中|

## 14. 快速参考速查表

### 14.1 常用变量

|变量|含义|
|---|---|
|`$@`|当前目标|
|`$<`|第一个依赖|
|`$^`|所有依赖，去重|
|`$+`|所有依赖，保留重复|
|`$?`|比目标更新的依赖|
|`$(@D)`|目标所在目录|
|`$(@F)`|目标文件名|
|`$(MAKE)`|当前 Make 程序，支持递归构建参数传递|

### 14.2 常用选项

|命令|作用|
|---|---|
|`make -j8`|8 路并行构建|
|`make -n`|只打印命令，不执行|
|`make -B`|强制重建|
|`make -C dir`|切换目录后执行|
|`make -k`|出错后继续尝试其他目标|
|`make --debug=b`|输出目标重建诊断|
|`make -pRrq`|查看解析后的规则和变量|
|`make V=1`|由工程约定输出完整命令|

### 14.3 常用模式

```
.PHONY: all clean test

all: firmware.elf

build/%.o: %.c
	@mkdir -p $(@D)
	$(CC) $(CPPFLAGS) $(CFLAGS) -MMD -MP -c $< -o $@

-include $(OBJS:.o=.d)

clean:
	rm -rf -- "$(BUILD_DIR)"
```

### 14.4 构建检查表

|检查项|方法|
|---|---|
|头文件依赖|`.d` 文件是否生成并被 include|
|配置隔离|不同 `BOARD / CONFIG` 是否使用不同目录|
|并行安全|`make -j8` 是否稳定通过|
|工具链一致|记录 `gcc --version`、目标参数和 ABI|
|链接脚本依赖|脚本变化是否触发重新链接|
|生成代码|输入、脚本和所有输出是否进入依赖|
|尺寸预算|`size`、map 和 `ASSERT()`|
|产物追溯|ELF、map、BIN、日志、哈希是否归档|

## 15. 学习效果自检

- [ ]  能解释 Make 的时间戳增量构建模型。
- [ ]  能写出 C / C++ / 汇编的模式规则。
- [ ]  能正确使用 `$@`、`$<`、`$^` 和 `$(@D)`。
- [ ]  能使用 `-MMD -MP` 管理头文件依赖。
- [ ]  能为不同板卡和构建类型隔离对象目录。
- [ ]  能解释 `make -j` 下生成代码和库构建的竞态来源。
- [ ]  能判断递归 Make 是否破坏全局依赖关系。
- [ ]  能让工具链、编译参数和链接脚本变化触发必要重建。
- [ ]  能用 map、尺寸报告和构建日志审计产物。
- [ ]  能设计发布构建的版本、工具链和哈希追溯信息。

## 16. 实践与进阶路径

### 梯度实战任务

1. **基础任务**：为一个 Cortex-M 工程编写 C / ASM 编译、链接、BIN 转换规则。
2. **目录任务**：将产物全部迁移到 `build/BOARD/CONFIG`，确保源码目录无中间文件。
3. **依赖任务**：启用 `-MMD -MP`，验证修改私有头文件和公共头文件的重建范围。
4. **配置任务**：实现 Debug / Release / Size 三种配置，并验证配置切换不会污染对象文件。
5. **并行任务**：使用 `make -j8`，构造生成代码与静态库依赖并修复竞态。
6. **工具链任务**：切换两个工具链版本，确保配置签名能触发完整重编译。
7. **CI 任务**：加入冷构建、增量构建、并行构建、尺寸预算、符号报告和产物归档。
8. **可复现任务**：固定容器和工具链，比较两次构建的 ELF / BIN 哈希及差异来源。

### 性能测试方法

- 分别测量 `-j1`、`-jN`、冷构建和增量构建。
- 使用固定主机、文件系统、工具链和源代码版本。
- 记录重建目标数量、编译器调用次数、链接耗时和最终产物尺寸。
- 修改源文件、私有头文件、公共头文件、配置宏和链接脚本，验证重建范围。
- 对 CI 构建保存完整日志、工具链版本、命令参数、map 和 ELF。

### 进阶方向

- GNU Make 的二级展开、静态模式规则和高级函数。
- 非递归 Make、生成式构建系统与 Ninja。
- CMake / Meson 作为多平台构建描述层。
- 编译缓存、远程构建和构建图分析。
- 可复现构建、SBOM、制品签名和供应链审计。
- 大型固件工程的模块化依赖治理、构建性能优化和 CI 构建矩阵。