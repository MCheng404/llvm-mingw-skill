# LLVM-MinGW (Clang) 开发环境 Skill

## 概述

LLVM-MinGW 是基于 LLVM/Clang 的 Windows 原生工具链，使用 MinGW-w64 头文件和库，提供不依赖 Visual Studio 的 GNU 风格 C/C++ 开发环境。本 skill 覆盖 Windows 11 原生开发、Linux/macOS 交叉编译、CMake/Meson/Autotools 多构建系统、多架构 (x86_64/i686/ARM64/ARM32) 适配、从安装到 CI/CD 生产部署的全流程。

---

## 一、核心架构

| 层级 | 组件 | 说明 |
|------|------|------|
| 编译器前端 | clang / clang++ | 解析 C/C++ 源码，生成 LLVM IR |
| 优化与代码生成 | LLVM Backend | 优化 IR，生成目标机器码 |
| 链接器 | lld (ld.lld) | LLVM 原生链接器，替代 GNU ld 和 MSVC link.exe |
| 标准库 | libstdc++（默认） | GNU C++ 标准库，与 MinGW-w64 GCC ABI 完全兼容 |
| 运行时 | compiler-rt | Sanitizers、builtins 等运行时支持 |
| 调试器 | lldb | LLVM 原生调试器 |
| Windows API | MinGW-w64 headers/libs | 提供 Windows.h、kernel32 等系统 API 的 GNU 风格封装 |

---

## 二、与其他工具链对比

| | LLVM-MinGW | MinGW-w64 (GCC) | MSVC | Clang-cl |
|---|---|---|---|---|
| 编译器 | clang++ | g++ | cl.exe | clang-cl |
| 标准库 | libstdc++ | libstdc++ | MSVC STL | MSVC STL |
| ABI | GNU | GNU | MSVC | MSVC |
| 链接器 | lld | ld | link.exe | lld / link.exe |
| 异常模型 | Itanium (DWARF/SEH) | DWARF/SEH | SEH | SEH |
| 调试信息 | PDB / DWARF | DWARF | PDB | PDB |
| 需要 VS 安装 | 否 | 否 | 是 | 是 |

**关键规则**：GNU ABI 与 MSVC ABI 的二进制产物不可混链。LLVM-MinGW 编译的 .dll 无法被 MSVC 项目直接链接，反之亦然。

---

## 三、多架构支持

LLVM-MinGW 的杀手级特性：**一套工具链同时编译 4 个平台的 Windows 二进制**（GCC MinGW 每个架构需要独立工具链）。

| 架构 | Triple | 说明 | Windows 版本要求 |
|------|--------|------|-----------------|
| x86_64 | `x86_64-w64-mingw32` | 64 位 x86，主流 Windows PC | Windows 7+ |
| i686 | `i686-w64-mingw32` | 32 位 x86，老旧/嵌入式设备 | Windows 7+ |
| aarch64 | `aarch64-w64-mingw32` | 64 位 ARM（Windows on ARM） | Windows 10+ |
| armv7 | `armv7-w64-mingw32` | 32 位 ARM（Windows RT） | Windows RT / 10 IoT |

### 架构切换

LLVM-MinGW 提供**包装脚本**（wrapper scripts），通过可执行文件名自动判定目标架构：

```powershell
# 编译 x86_64
x86_64-w64-mingw32-clang  main.c -o main64.exe
x86_64-w64-mingw32-clang++ main.cpp -o main64.exe

# 编译 i686（32位）
i686-w64-mingw32-clang  main.c -o main32.exe

# 编译 ARM64
aarch64-w64-mingw32-clang  main.c -o main-arm64.exe

# 编译 ARM32
armv7-w64-mingw32-clang  main.c -o main-arm32.exe
```

包装脚本本质上是调用 `clang -target <triple> -rtlib=compiler-rt -unwindlib=libunwind -stdlib=libc++`。跨平台构建时，`*-gcc` / `*-g++` 别名也可用于兼容那些硬编码 GCC 的构建系统。

### CMake 多架构构建

```cmake
# 只需改 CMAKE_C_COMPILER_TARGET 一个变量
set(CMAKE_C_COMPILER_TARGET x86_64-w64-mingw32)  # 或 i686 / aarch64 / armv7
```

---

## 四、Windows 11 安装

### 方式一：官方 GitHub Releases（推荐）

```powershell
# 1. 下载最新版
# https://github.com/mstorsjo/llvm-mingw/releases
# 选择 llvm-mingw-YYYYMMDD-ucrt-x86_64.zip

# 2. 解压到无空格路径
# 推荐: C:\Dev\llvm-mingw

# 3. 添加 PATH
[Environment]::SetEnvironmentVariable(
 "Path",
 [Environment]::GetEnvironmentVariable("Path", "User") + ";C:\Dev\llvm-mingw\bin",
 "User"
)

# 4. 验证
clang++ --version
ld.lld --version
```

### 方式二：MSYS2

```bash
pacman -Syu
pacman -S mingw-w64-ucrt-x86_64-clang
pacman -S mingw-w64-ucrt-x86_64-lld
pacman -S mingw-w64-ucrt-x86_64-cmake
pacman -S mingw-w64-ucrt-x86_64-ninja
```

### 方式三：Scoop

```powershell
scoop install llvm-mingw
```

### 版本选择建议

- **UCRT 版本**（推荐）：现代 Windows 10+ 首选，与 MSVC 的 UCRT 一致
- **MSVCRT 版本**：仅用于兼容老旧 Windows 或特定遗留项目

---

## 五、跨平台交叉编译（Linux/macOS → Windows）

LLVM-MinGW 的真正杀手特性：在 Linux CI 或 macOS 上直接编译 Windows 原生二进制，无需虚拟机。一套工具链覆盖全部 4 个 Windows 架构。

### 5.1 获取交叉编译工具链

| 宿主平台 | 包格式 | 示例 |
|----------|--------|------|
| Linux (x86_64) | `.tar.xz` | `llvm-mingw-YYMMDD-ucrt-ubuntu-20.04-x86_64.tar.xz` |
| Linux (aarch64) | `.tar.xz` | `llvm-mingw-YYMMDD-ucrt-ubuntu-20.04-aarch64.tar.xz` |
| macOS (x86_64) | `.tar.xz` | `llvm-mingw-YYMMDD-ucrt-macosx-x86_64.tar.xz` |

```bash
# Linux 安装
wget https://github.com/mstorsjo/llvm-mingw/releases/download/20250325/llvm-mingw-20250325-ucrt-ubuntu-20.04-x86_64.tar.xz
tar xf llvm-mingw-20250325-ucrt-ubuntu-20.04-x86_64.tar.xz -C /opt/
export PATH="/opt/llvm-mingw/bin:$PATH"

# 验证（包装脚本自动设定 target 和运行时）
x86_64-w64-mingw32-clang++ --version
aarch64-w64-mingw32-clang++ --version  # 同一个 bin 目录，编译 ARM64！
```

### 5.2 Docker 方式（CI 首选）

Docker Hub 的 `mstorsjo/llvm-mingw` 镜像包含完整工具链：

```bash
# 一行编译
docker run --rm -v $(pwd):/src -w /src \
  mstorsjo/llvm-mingw:latest \
  x86_64-w64-mingw32-clang++ -O2 main.cpp -o main.exe
```

```dockerfile
# CI Dockerfile 示例
FROM mstorsjo/llvm-mingw:latest
RUN apt-get update && apt-get install -y cmake ninja-build
WORKDIR /project
COPY . .
RUN cmake -B build -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=cmake/toolchain-mingw-cross.cmake && \
  cmake --build build
```

### 5.3 交叉编译 CMake Toolchain

```cmake
# cmake/toolchain-mingw-cross.cmake
# 注意：包装脚本名中已含目标架构，无需额外 -target 参数
set(CMAKE_SYSTEM_NAME Windows)
set(CMAKE_SYSTEM_PROCESSOR x86_64)

set(CMAKE_C_COMPILER x86_64-w64-mingw32-clang)
set(CMAKE_CXX_COMPILER x86_64-w64-mingw32-clang++)
set(CMAKE_RC_COMPILER x86_64-w64-mingw32-windres)

set(CMAKE_EXE_LINKER_FLAGS_INIT "-fuse-ld=lld")
set(CMAKE_MODULE_LINKER_FLAGS_INIT "-fuse-ld=lld")
set(CMAKE_SHARED_LINKER_FLAGS_INIT "-fuse-ld=lld")

# 宿主程序（代码生成器等）用宿主编译器
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

### 5.4 处理第三方依赖

交叉编译最棘手的是依赖库——Linux 的 apt/devel 包不能直接链接到 Windows 二进制：

```bash
# 方案 A：vcpkg 交叉模式（推荐）
export VCPKG_TARGET_TRIPLET=x64-mingw-dynamic
vcpkg install fmt:x64-mingw-dynamic spdlog:x64-mingw-dynamic

# 方案 B：Conan 双 profile
conan install . -pr:h=mingw-cross -pr:b=default --build=missing
# -pr:h = host profile（目标 Windows），-pr:b = build profile（当前 Linux）

# 方案 C：手工构建 sysroot
PREFIX=/opt/win64-deps
./configure --host=x86_64-w64-mingw32 --prefix=$PREFIX
make && make install
```

### 5.5 Wine 冒烟测试

交叉编译后可用 Wine 在 Linux/macOS 上快速验证（**不能替代真机测试**）：

```bash
# 安装 Wine
sudo apt install wine       # Linux
brew install --cask wine     # macOS (需 Rosetta 2)

# 运行测试
wine ./myapp.exe
wine ./tests/myapp_test.exe && echo "PASS" || echo "FAIL"
```

> ⚠️ Wine 不支持 DirectX 12、复杂 COM 组件等。仅适合**无 GUI 单元测试**和基础冒烟。

### 5.6 Autotools 交叉编译

```bash
# 传统 ./configure 项目只需 --host 参数
./configure --host=x86_64-w64-mingw32 --prefix=/opt/win64-deps
make -j$(nproc)

# 包装脚本 x86_64-w64-mingw32-clang 的 *-gcc / *-g++ 别名
# 兼容硬编码 GCC 的构建系统
```

### 5.7 Meson 交叉编译

创建 `cross/llvm-mingw-x86_64.txt`：

```ini
[binaries]
c = 'x86_64-w64-mingw32-clang'
cpp = 'x86_64-w64-mingw32-clang++'
ar = 'llvm-ar'
strip = 'llvm-strip'
windres = 'x86_64-w64-mingw32-windres'
pkgconfig = 'x86_64-w64-mingw32-pkg-config'

[host_machine]
system = 'windows'
cpu_family = 'x86_64'
cpu = 'x86_64'
endian = 'little'
```

使用：

```bash
meson setup build --cross-file cross/llvm-mingw-x86_64.txt
meson compile -C build
```

---

## 六、CMake + Ninja 配置

### Toolchain 文件（Windows 原生）

创建 `cmake/toolchain-llvm-mingw.cmake`：

```cmake
set(CMAKE_SYSTEM_NAME Windows)
set(CMAKE_SYSTEM_PROCESSOR x86_64)

# 编译器
set(CMAKE_C_COMPILER clang)
set(CMAKE_CXX_COMPILER clang++)
set(CMAKE_C_COMPILER_TARGET x86_64-pc-windows-gnu)
set(CMAKE_CXX_COMPILER_TARGET x86_64-pc-windows-gnu)

# 链接器强制使用 lld
set(CMAKE_LINKER lld)
set(CMAKE_EXE_LINKER_FLAGS_INIT "-fuse-ld=lld")
set(CMAKE_MODULE_LINKER_FLAGS_INIT "-fuse-ld=lld")
set(CMAKE_SHARED_LINKER_FLAGS_INIT "-fuse-ld=lld")

# 搜索路径限制
set(MINGW_ROOT "C:/Dev/llvm-mingw")
set(CMAKE_SYSROOT ${MINGW_ROOT})
set(CMAKE_FIND_ROOT_PATH ${MINGW_ROOT})

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

### CMakePresets.json

```json
{
 "version": 6,
 "configurePresets": [
 {
 "name": "llvm-mingw-debug",
 "generator": "Ninja",
 "toolchainFile": "${sourceDir}/cmake/toolchain-llvm-mingw.cmake",
 "cacheVariables": {
 "CMAKE_BUILD_TYPE": "Debug"
 }
 },
 {
 "name": "llvm-mingw-release",
 "generator": "Ninja",
 "toolchainFile": "${sourceDir}/cmake/toolchain-llvm-mingw.cmake",
 "cacheVariables": {
 "CMAKE_BUILD_TYPE": "Release"
 }
 }
 ]
}
```

使用：

```powershell
cmake --preset llvm-mingw-release
cmake --build --preset llvm-mingw-release
```

---

## 七、Qt6 配合

### 方案 A：官方预编译包

Qt 6.5+ 提供 `qt6-llvm-mingw` 预编译包，直接下载配置 Kit 即可。

### 方案 B：从源码编译 Qt6

```powershell
# 克隆 Qt 源码
git clone https://github.com/qt/qt5.git qt6
cd qt6
git checkout v6.7.0

# 配置
cmake -S . -B build -G Ninja `
 -DCMAKE_C_COMPILER=clang `
 -DCMAKE_CXX_COMPILER=clang++ `
 -DCMAKE_PREFIX_PATH=C:/Dev/llvm-mingw `
 -DCMAKE_INSTALL_PREFIX=C:/Dev/Qt6-llvm-mingw `
 -DQT_BUILD_EXAMPLES=OFF `
 -DQT_BUILD_TESTS=OFF

# 编译（约 30-60 分钟）
cmake --build build --parallel
cmake --install build
```

### 部署 DLL

使用 `windeployqt` 后，手动补充 LLVM-MinGW 运行时 DLL：

```
libstdc++-6.dll
libwinpthread-1.dll
libgcc_s_seh-1.dll
libssp-0.dll （如果启用栈保护）
```

---

## 八、IDE 配置

### VSCode

**插件**：C/C++、clangd、CodeLLDB

**settings.json**：

```json
{
 "clangd.path": "C:/Dev/llvm-mingw/bin/clangd.exe",
 "clangd.arguments": [
 "--compile-commands-dir=${workspaceFolder}/build"
 ]
}
```

**launch.json (CodeLLDB)**：

```json
{
 "type": "lldb",
 "request": "launch",
 "name": "Debug",
 "program": "${workspaceFolder}/build/myapp.exe",
 "args": [],
 "cwd": "${workspaceFolder}",
 "sourceMap": { "/": "${workspaceFolder}" }
}
```

**tasks.json**：

```json
{
 "type": "cmake",
 "label": "CMake: Build",
 "command": "build",
 "preset": "llvm-mingw-debug"
}
```

> 如果 lldb 断点不命中，尝试添加 `"initCommands": ["settings set target.debug-file-search-paths ."]`

### CLion

File → Settings → Build, Execution, Deployment → Toolchains → 添加：

| 字段 | 值 |
|------|-----|
| Name | LLVM-MinGW |
| C Compiler | C:\Dev\llvm-mingw\bin\clang.exe |
| C++ Compiler | C:\Dev\llvm-mingw\bin\clang++.exe |
| Debugger | C:\Dev\llvm-mingw\bin\lldb.exe |

**注意**：ARM64 版本 CLion 调用 lldb 时会传入 GDB 特有 `--interpreter=mi2` 参数，导致调试失败。x86_64 CLion 无此问题。

---

## 九、Sanitizers

### ASan (地址消毒)

```powershell
clang++ -g -O1 -fsanitize=address -fno-omit-frame-pointer main.cpp -o main.exe
```

### UBSan (未定义行为)

```powershell
clang++ -g -O1 -fsanitize=undefined main.cpp -o main.exe
```

### 组合使用

```powershell
clang++ -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer main.cpp -o main.exe
```

### CMake 集成

```cmake
option(ENABLE_ASAN "Enable AddressSanitizer" OFF)
if(ENABLE_ASAN)
 add_compile_options(-fsanitize=address -fno-omit-frame-pointer)
 add_link_options(-fsanitize=address)
endif()
```

### Windows 下限制

| Sanitizer | 支持状态 | 备注 |
|-----------|---------|------|
| ASan | 完整支持 | 性能开销约 2x；需 lld 链接 |
| UBSan | 完整支持 | 建议与 ASan 搭配 |
| TSan | 实验性 | 不推荐生产使用 |
| MSan | 不支持 | Windows 无 MSan 支持 |
| LSan | 内置于 ASan | 随 ASan 自动启用 |

---

## 十、软件优化指南

本章涵盖 LLVM-MinGW (Clang) 下从编译期到链接后阶段的完整优化策略。

---

### 8.1 优化级别选型

| 级别 | 适用场景 | 编译速度 | 运行速度 | 二进制体积 |
|------|---------|---------|---------|-----------|
| `-O0` | 调试开发 | 最快 | 最慢 | 最大 |
| `-O1` | 轻度优化调试 | 快 | 中等 | 中等 |
| `-O2` | **推荐发布默认** | 中等 | 快 | 适中 |
| `-Og` | 调试友好优化 | 较快 | 接近 O1 | 适中 |
| `-O3` | 极致性能 | 慢 | 最快 | **可能显著增大** |
| `-Os` | 体积优先 | 中等 | 接近 O2 | 较小 |
| `-Oz` | **极致体积**（Clang 独有） | 中等 | 略低于 O2 | 最小 |
| `-Ofast` | 数值计算极致 | 慢 | 最快 | 类似 O3 |

**推荐**：GUI 应用用 `-O2`，CLI 工具用 `-Oz`，数值密集/游戏用 `-O3`，科学计算可用 `-Ofast`（需充分测试精度）。

---

### 8.2 CPU 架构调优

#### `-march` vs `-mtune`

| 选项 | 作用 | 兼容性 |
|------|------|--------|
| `-march=native` | 针对本机 CPU 启用所有可用指令集（AVX2、BMI2 等） | **仅本机可运行** |
| `-march=x86-64-v3` | 覆盖 Haswell/Skylake 级别（AVX2 + BMI2 + FMA） | 2013 年后 CPU |
| `-march=x86-64-v2` | 覆盖 Nehalem/Sandy Bridge（SSE4.2 + POPCNT） | 2008 年后 CPU |
| `-mtune=generic` | 不限定指令集，仅调优调度模型 | 最广兼容 |

```cmake
# 本地开发
target_compile_options(myapp PRIVATE -march=native)

# CI/CD 发布构建（兼容性优先）
target_compile_options(myapp PRIVATE -march=x86-64-v2 -mtune=generic)
```

> `-march=native` 编译的产物在旧 CPU 上会直接 `Illegal instruction` 崩溃，发布包必须避免。

---

### 8.3 LTO（链接时优化）

| 模式 | 标志 | 编译时间 | 内存消耗 | 优化效果 |
|------|------|---------|---------|---------|
| ThinLTO | `-flto=thin` | 基准 1x | 低 | 接近 Full LTO |
| Full LTO | `-flto` | 3-5x | 高 | 最优（边际提升） |

**ThinLTO 是压倒性推荐**：

```cmake
# Release 构建
set(CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE} -flto=thin")
set(CMAKE_EXE_LINKER_FLAGS_RELEASE "${CMAKE_EXE_LINKER_FLAGS_RELEASE} -flto=thin -fuse-ld=lld")

# 启用链接器 ICF（合并相同函数体）
target_link_options(myapp PRIVATE -Wl,--icf=all -Wl,-O2)
```

---

### 8.4 PGO（配置文件引导优化）

PGO 分三步走：① 编译插桩版本 → ② 运行采集性能数据 → ③ 用数据重新编译优化版。

实测数据（来自 LLVM-MinGW 作者 mstorsjo）：PGO + ThinLTO 组合可将 Clang 编译器自身性能提升 **35%-49%**。

#### 三步流程

```powershell
# 第 1 步：编译插桩版本
clang++ -O2 -fprofile-instr-generate main.cpp -o main-instrumented.exe

# 第 2 步：用典型负载运行采集数据
.\main-instrumented.exe
# 生成 default.profraw

# 第 3 步：转换数据 + 重新编译优化版
llvm-profdata merge -output=default.profdata default.profraw
clang++ -O2 -fprofile-instr-use=default.profdata -flto=thin main.cpp -o main-optimized.exe
```

#### CMake 集成

```cmake
option(ENABLE_PGO "Enable Profile Guided Optimization" OFF)
if(ENABLE_PGO)
 # 使用已有的 .profdata 文件
 target_compile_options(myapp PRIVATE -fprofile-instr-use=${CMAKE_SOURCE_DIR}/pgo/default.profdata)
 target_link_options(myapp PRIVATE -fprofile-instr-use=${CMAKE_SOURCE_DIR}/pgo/default.profdata)
endif()
```

#### PGO 效果基准

| 优化组合 | 性能提升 |
|----------|---------|
| 仅 LTO | ~10% |
| 仅 PGO (Frontend) | ~25-30% |
| 仅 PGO (IR) | ~15-36% |
| LTO + PGO (Frontend) | **~35-40%** |
| LTO + PGO (IR) | **~23-49%** |

**建议**：对最终发布版本使用 PGO(Frontend) + ThinLTO 组合，性价比最高。

---

### 8.5 BOLT（链接后二进制优化）

BOLT 在链接完成后对二进制进行布局重排，进一步优化指令缓存命中率。LLVM 19+ 已内置 BOLT。

```powershell
# 1. 编译时保留重定位信息
clang++ -O2 -flto=thin -Wl,--emit-relocs main.cpp -o main.exe

# 2. 用 perf 采集运行时性能数据（需 Linux/WSL）
perf record -e cycles:u -j any,u -o perf.data -- ./main.exe

# 3. 转换 perf 数据
perf2bolt -p perf.data -o perf.fdata main.exe

# 4. BOLT 优化
llvm-bolt main.exe -o main-bolt.exe -data=perf.fdata -reorder-blocks=ext-tsp -reorder-functions=hfsort+ -split-functions -split-all-cold
```

**限制**：BOLT 主要依赖 Linux perf，Windows 原生环境受限。建议在 WSL2 中采集性能数据，交叉应用到 Windows 二进制。

---

### 8.6 二进制体积优化

从大到小的缩减策略：

```cmake
# === 编译选项 ===
target_compile_options(myapp PRIVATE
 -Oz # Clang 独有极致体积优化
 -flto=thin # 跨模块死代码消除
 -fno-exceptions # 去掉异常栈展开表（减 10-30%）
 -fno-rtti # 去掉 typeinfo 和 vtable 中的 RTTI 指针
 -fomit-frame-pointer # 省略帧指针
 -fvisibility=hidden # 默认隐藏符号
 -fdata-sections # 每个数据对象独立 section
 -ffunction-sections # 每个函数独立 section
)

# === 链接选项 ===
target_link_options(myapp PRIVATE
 -fuse-ld=lld
 -Wl,--gc-sections # 移除未引用的 section
 -Wl,--icf=all # 合并相同函数
 -Wl,--strip-all # 去除所有符号
 -Wl,-O2 # 链接器优化
 -Wl,--lto-O2 # LTO 阶段的 O2 优化
)
```

#### 体积优化效果估算

| 优化手段 | 额外缩减 | 代价 |
|----------|---------|------|
| `-Oz` vs `-O2` | ~5-15% | 性能略降 |
| `-fno-exceptions` | 10-30% | 不能用 try/catch，`std::vector::at()` 变为 abort |
| `-fno-rtti` | 3-8% | 不能用 `dynamic_cast` / `typeid` |
| `-fvisibility=hidden` | 5-15% | 需手动标注导出符号 |
| `--gc-sections` | 5-30% | 无副作用 |
| `--icf=all` | 3-10% | 函数地址可能相同（通常无影响） |
| `--strip-all` | 10-25% | 无法调试 |

> `-fno-exceptions` 要求项目及所有依赖统一禁用，否则链接报 `undefined reference to __cxa_throw`。

---

### 8.7 数学与浮点优化

```cmake
# 数值密集型应用（游戏物理、科学计算）
target_compile_options(myapp PRIVATE
 -ffast-math # 放宽 IEEE 754 标准（允许重排、倒数近似）
 -fno-signed-zeros # 忽略正负零差异
 -freciprocal-math # 用倒数代替除法
 -funsafe-math-optimizations
)
```

| 选项 | 效果 | 风险 |
|------|------|------|
| `-ffast-math` | 启用所有非标准数学优化 | **NaN/Inf 行为改变，精度降低** |
| `-freciprocal-math` | `x/y` → `x*(1/y)` | 精度损失 |
| `-funsafe-math-optimizations` | 重排浮点运算 | 结果可能不同 |

**建议**：仅在充分测试后对特定模块启用，不要全局使用。

---

### 8.8 预编译头 (PCH)

```cmake
# CMake 3.16+ 原生支持，自动处理依赖关系
target_precompile_headers(myapp PRIVATE
 <string>
 <vector>
 <memory>
 <unordered_map>
 "pch/common.h"
)
```

**效果**：大型项目（100+ 源文件）编译时间可缩减 30-60%。优先预编译 STL 头文件和项目基础头文件。

---

### 8.9 高级链接器技巧

```cmake
target_link_options(myapp PRIVATE
 -fuse-ld=lld
 -Wl,--icf=all # Identical Code Folding：合并相同函数体
 -Wl,-O2 # 链接器优化级别
 -Wl,--gc-sections # 垃圾回收未引用 section
 -Wl,--build-id=sha1 # 嵌入构建 ID 用于版本追踪
 -Wl,--compress-debug-sections=zstd # 压缩调试信息
)
```

---

### 8.10 按场景推荐组合

#### 场景 1：桌面 GUI 应用（平衡）

```cmake
target_compile_options(myapp PRIVATE
 -O2 -flto=thin
 -fomit-frame-pointer
 -fvisibility=hidden
 -fdata-sections -ffunction-sections
)
target_link_options(myapp PRIVATE
 -flto=thin -fuse-ld=lld
 -Wl,--gc-sections -Wl,--icf=all -Wl,-O2
)
```

#### 场景 2：CLI 工具/小体积发布

```cmake
target_compile_options(myapp PRIVATE
 -Oz -flto=thin
 -fno-exceptions -fno-rtti
 -fomit-frame-pointer
 -fvisibility=hidden
 -fdata-sections -ffunction-sections
)
target_link_options(myapp PRIVATE
 -flto=thin -fuse-ld=lld
 -Wl,--gc-sections -Wl,--icf=all -Wl,--strip-all -Wl,-O2
)
```

#### 场景 3：游戏/数值密集（极致速度）

```cmake
target_compile_options(myapp PRIVATE
 -O3 -march=x86-64-v3
 -flto=thin
 -ffast-math
 -fomit-frame-pointer
 -fdata-sections -ffunction-sections
)
target_link_options(myapp PRIVATE
 -flto=thin -fuse-ld=lld
 -Wl,--icf=all -Wl,-O2 -Wl,--gc-sections
)
```

#### 场景 4：最终发布（PGO + LTO，最大性能）

```cmake
target_compile_options(myapp PRIVATE
 -O3 -march=x86-64-v2
 -flto=thin
 -fomit-frame-pointer
 -fprofile-instr-use=${CMAKE_SOURCE_DIR}/pgo/default.profdata
)
target_link_options(myapp PRIVATE
 -flto=thin -fuse-ld=lld
 -fprofile-instr-use=${CMAKE_SOURCE_DIR}/pgo/default.profdata
 -Wl,--icf=all -Wl,-O2
)
```

---

### 8.11 优化验证工具

```powershell
# 查看二进制体积分布（Top 10 最大的 section）
llvm-size -A myapp.exe | sort -k2 -n -r | Select-Object -First 10

# 查看符号体积排行
llvm-nm --print-size --size-sort --radix=d myapp.exe | Select-Object -Last 20

# 查看链接时优化统计（ ThinLTO 摘要）
clang++ -O2 -flto=thin -fuse-ld=lld -Wl,--thinlto-index-only=summary.txt main.cpp

# 检查二进制是否包含不必要的导出符号
llvm-nm -g myapp.dll | Select-String " T "

# 对比两个版本的体积差异
Get-Item old.exe, new.exe | Select-Object Name, Length
```

---

## 十一、vcpkg / Conan 集成

### vcpkg

```powershell
# 安装 vcpkg（使用 LLVM-MinGW 编译）
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg
./bootstrap-vcpkg.bat

# 指定 MinGW 目标平台
vcpkg install fmt:x64-mingw-dynamic
vcpkg install spdlog:x64-mingw-dynamic
```

CMakeLists.txt 中需设置 triplet：

```cmake
set(VCPKG_TARGET_TRIPLET "x64-mingw-dynamic")
```

### Conan

创建 profile `llvm-mingw`：

```
[settings]
os=Windows
arch=x86_64
compiler=clang
compiler.version=18
compiler.libcxx=libstdc++11
compiler.cppstd=23
build_type=Release

[buildenv]
CC=clang
CXX=clang++

[conf]
tools.cmake.cmaketoolchain:generator=Ninja
```

使用：

```powershell
conan install . -pr=llvm-mingw --build=missing
```

---

## 十二、静态与动态链接

### 默认行为

LLVM-MinGW 默认**动态链接** libstdc++ 和运行时库（libgcc_s_seh、libwinpthread），发布时需要携带这些 DLL。

### 静态链接方案

```powershell
# 静态链接 libstdc++ 和 libgcc（推荐发布方式）
clang++ -static-libstdc++ -static-libgcc main.cpp -o main.exe

# 完全静态链接（包括 CRT）
clang++ -static -static-libstdc++ -static-libgcc main.cpp -o main.exe
```

### CMake 集成

```cmake
# 静态链接标准库（发布推荐）
target_link_options(myapp PRIVATE
  -static-libstdc++
  -static-libgcc
)

# 如果还需要消除 pthread 依赖
target_link_options(myapp PRIVATE
  -static
  -static-libstdc++
  -static-libgcc
  -Wl,-Bstatic
  -lwinpthread
  -Wl,-Bdynamic
)
```

### 决策指南

| 场景 | 链接方式 | 产物 | 部署 |
|------|---------|------|------|
| 开发调试 | 动态（默认） | 小 exe + 3-5 个 DLL | 需 PATH 或同目录放 DLL |
| 单文件发布 | 静态 | 大 exe（10-30 MB） | 复制即用 |
| DLL 插件 | 动态 | exe + DLL 共享运行时 | 确保版本一致 |
| CI 构建 | 静态 | 单一输出 | 方便 artifact 上传 |

> ⚠️ 完全静态链接（`-static`）可能增大 5-15 MB。对 GUI 应用建议至少保留 `-static-libstdc++ -static-libgcc`。

---

## 十三、DLL 导出与符号管理

### 声明导出

```cpp
// 传统方式：__declspec
#ifdef BUILDING_MYLIB
  #define MYLIB_API __declspec(dllexport)
#else
  #define MYLIB_API __declspec(dllimport)
#endif

class MYLIB_API MyClass { /* ... */ };
```

### CMake 自动导出所有符号

```cmake
# CMake 3.13+ 的 WINDOWS_EXPORT_ALL_SYMBOLS
set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS ON)
add_library(mylib SHARED mylib.cpp)
# 自动生成 .def 文件，导出所有函数和类
```

### 符号可见性控制

```cmake
# 默认隐藏所有符号，仅导出 dll_export 标注的
target_compile_options(mylib PRIVATE -fvisibility=hidden)
set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS OFF)
```

### 生成导入库

```powershell
# 从现有 DLL 生成 MinGW 兼容的 .a 导入库
# 用于链接第三方 MSVC DLL
gendef thirdparty.dll                # 生成 .def
dlltool -d thirdparty.def -l libthirdparty.a  # 生成 .a
```

### 查看 DLL 导出符号

```powershell
llvm-nm -g mylib.dll | Select-String " T "
objdump -p mylib.dll | Select-String "\[.*\]"
```

---

## 十四、资源文件编译（.rc）

LLVM-MinGW 提供两种资源编译器：

| 工具 | 成熟度 | 推荐场景 |
|------|--------|---------|
| `windres`（GNU binutils） | 成熟 | **推荐**，兼容性好 |
| `llvm-rc`（LLVM） | 开发中 | 轻量场景，部分高级语法不支持 |

```cmake
# CMake 中自动处理 .rc 文件
add_executable(myapp WIN32 main.cpp resources.rc)
# WIN32 标志确保无控制台窗口的 GUI 应用

# 交叉编译时指定 windres
set(CMAKE_RC_COMPILER x86_64-w64-mingw32-windres)
```

> llvm-rc 不支持某些 GNU windres 扩展语法（如 `#include` 嵌套、复杂预处理），遇到编译错误时切换为 windres。

---

## 十五、OpenMP 支持

```powershell
# 编译时启用 OpenMP
clang++ -fopenmp -O2 parallel.cpp -o parallel.exe

# 需要 libomp.dll 在 PATH 或同目录
copy C:\Dev\llvm-mingw\bin\libomp.dll .
```

CMake 集成：

```cmake
find_package(OpenMP REQUIRED)
if(OpenMP_CXX_FOUND)
  target_link_libraries(myapp PRIVATE OpenMP::OpenMP_CXX)
endif()
```

> LLVM-MinGW 使用 LLVM 的 libomp，而非 GNU libgomp。API 兼容，部署时需携带 `libomp.dll`。

---

## 十六、Control Flow Guard (CFG)

自 LLVM 16 起，LLVM-MinGW 支持 Windows 原生 CFG 防护：

```cmake
# 编译 + 链接同时启用
add_compile_options(-mguard=cf)
add_link_options(-mguard=cf)

# CFG 会在间接调用前插入检查，防止 ROP/JOP 攻击
```

> CFG 需要 Windows 8.1+ 运行环境，且运行时开销约为 1-3%。

---

## 十七、构建加速

### ccache

```bash
# 安装
sudo apt install ccache     # Linux
brew install ccache          # macOS
scoop install ccache         # Windows

# CMake 集成（自动检测 ccache，无需改 CMakeLists.txt）
cmake -B build -DCMAKE_C_COMPILER_LAUNCHER=ccache \
  -DCMAKE_CXX_COMPILER_LAUNCHER=ccache
```

### sccache（支持远程/云缓存）

```bash
cargo install sccache

# 本地缓存
cmake -B build \
  -DCMAKE_C_COMPILER_LAUNCHER=sccache \
  -DCMAKE_CXX_COMPILER_LAUNCHER=sccache

# S3 远程缓存（CI 多节点共享）
export SCCACHE_BUCKET=my-build-cache
export SCCACHE_REGION=us-east-1
export SCCACHE_S3_USE_SSL=true
```

### 效果基准

| 场景 | ccache 命中率 | 编译时间缩减 |
|------|-------------|------------|
| 全量重编译 | 0% | 无变化 |
| 增量编译（改 1 个文件） | 85-95% | 60-80% |
| CI 重复构建（相同 commit） | 95-99% | 90%+ |
| 切换分支后重编译 | 40-70% | 30-50% |

---

## 十八、GitHub Actions CI 模板

### Windows 原生构建

```yaml
# .github/workflows/build-windows.yml
name: Build Windows
on: [push, pull_request]
jobs:
  build:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup LLVM-MinGW
        run: |
          curl -L -o llvm-mingw.zip https://github.com/mstorsjo/llvm-mingw/releases/download/20250325/llvm-mingw-20250325-ucrt-x86_64.zip
          Expand-Archive llvm-mingw.zip -DestinationPath C:\
          echo "C:\llvm-mingw\bin" >> $env:GITHUB_PATH

      - name: Setup Ninja
        run: choco install ninja

      - name: Configure
        run: cmake --preset llvm-mingw-release

      - name: Build
        run: cmake --build --preset llvm-mingw-release

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: myapp-windows-x64
          path: build/myapp.exe
```

### Linux 交叉编译（多架构矩阵）

```yaml
# .github/workflows/build-cross.yml
name: Cross-compile Windows
on: [push, pull_request]
jobs:
  build:
    strategy:
      matrix:
        arch: [x86_64, i686, aarch64]
    runs-on: ubuntu-latest
    container: mstorsjo/llvm-mingw:latest
    steps:
      - uses: actions/checkout@v4

      - name: Install CMake + Ninja
        run: |
          apt-get update && apt-get install -y cmake ninja-build

      - name: Configure
        run: |
          cmake -B build -G Ninja \
            -DCMAKE_TOOLCHAIN_FILE=cmake/toolchain-mingw-cross.cmake \
            -DCMAKE_C_COMPILER=${{ matrix.arch }}-w64-mingw32-clang \
            -DCMAKE_CXX_COMPILER=${{ matrix.arch }}-w64-mingw32-clang++ \
            -DCMAKE_BUILD_TYPE=Release

      - name: Build
        run: cmake --build build

      - name: Upload
        uses: actions/upload-artifact@v4
        with:
          name: myapp-windows-${{ matrix.arch }}
          path: build/myapp.exe
```

### 跨平台全矩阵（Windows + Linux 交叉 + macOS 交叉）

```yaml
name: Build All Platforms
on: [push]
jobs:
  windows-native:
    runs-on: windows-latest
    # ...（同上 Windows 原生）

  windows-cross:
    strategy:
      matrix:
        arch: [x86_64, aarch64]
        host: [ubuntu-latest, macos-latest]
    runs-on: ${{ matrix.host }}
    steps:
      - uses: actions/checkout@v4
      - name: Download LLVM-MinGW
        run: |
          # 下载对应宿主平台的交叉编译包
          wget https://github.com/mstorsjo/llvm-mingw/releases/download/20250325/llvm-mingw-20250325-ucrt-${{ matrix.host == 'ubuntu-latest' && 'ubuntu-20.04' || 'macosx' }}-x86_64.tar.xz
          tar xf llvm-mingw-*.tar.xz -C /opt/
          echo "/opt/llvm-mingw/bin" >> $GITHUB_PATH
      # ...（后续配置同交叉编译模板）
```

> CI 构建推荐**静态链接**（`-static-libstdc++ -static-libgcc`），避免 artifact 缺少 DLL。

---

## 十九、版本对照表

| LLVM-MinGW 版本 | LLVM/Clang 版本 | 亮点 |
|----------------|----------------|------|
| 20250325 | LLVM 20.x | 最新稳定版 |
| 20241001 | LLVM 19.x | BOLT 内置支持 |
| 20240609 | LLVM 18.x | C++23 完善、CFG 稳定 |
| 20231023 | LLVM 17.x | ThinLTO 大幅改进 |
| 20230320 | LLVM 16.x | **CFG 支持**、C++20 完善 |

> [Nightly builds](https://github.com/mstorsjo/llvm-mingw/releases/tag/nightly) 跟随 LLVM main 分支每日更新。

### 查版本命令

```powershell
clang++ --version                     # 编译器版本
ld.lld --version                      # 链接器版本
x86_64-w64-mingw32-clang++ --version  # 交叉编译器版本
```

---

## 二十、问题错误库 (Error Database)

本错误库按类别收录 LLVM-MinGW 开发中的常见错误，每条记录包含错误信息、触发条件、根因分析和解决方案。遇到新错误时请按末尾模板追加。

### 10.1 编译器错误 (Compiler Errors)

#### E-C001: `fatal error: 'iostream' file not found`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `fatal error: 'iostream' file not found` |
| **触发条件** | 编译任何包含标准库头文件的 C++ 源文件 |
| **根因** | clang 未以 GNU 模式运行，可能 PATH 中混入了 MSVC 版本的 clang，或缺少 `-target` 参数 |
| **解决方案** | ① 执行 `where.exe clang++` 确认来自 LLVM-MinGW 的 bin 目录；② 添加 `-target x86_64-pc-windows-gnu`；③ 检查 CMake toolchain 文件是否正确设置 `CMAKE_CXX_COMPILER_TARGET` |
| **关联错误** | E-L001 |
| **记录日期** | 2026-05-28 |

#### E-C002: `error: unknown argument: '-fuse-ld=lld'`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `clang: error: unknown argument: '-fuse-ld=lld'` |
| **触发条件** | 使用非 LLVM-MinGW 版本的 clang（如 MSVC 套件中的 clang-cl） |
| **根因** | `-fuse-ld` 是 GNU 驱动模式的参数，clang-cl 不识别 |
| **解决方案** | 确认使用的是 LLVM-MinGW 的 clang.exe 而非 clang-cl.exe；在 CMake 中检查 `CMAKE_CXX_COMPILER` 指向正确路径 |
| **关联错误** | E-C001 |
| **记录日期** | 2026-05-28 |

#### E-C003: `error: thread-local storage is not supported for the current target`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `error: thread-local storage is not supported for the current target` |
| **触发条件** | 代码中使用 `thread_local` 关键字，且目标为 i686（32位） |
| **根因** | 32 位 MinGW 目标不完全支持原生 TLS |
| **解决方案** | ① 改用 64 位目标 (`x86_64-pc-windows-gnu`)；② 或添加 `-femulated-tls` 使用模拟 TLS |
| **关联错误** | — |
| **记录日期** | 2026-05-28 |

#### E-C004: `error: cannot mangle this 'auto' type yet`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `error: cannot mangle this 'auto' type yet` |
| **触发条件** | 函数参数或返回类型使用了 `auto`（C++20 abbreviated function templates） |
| **根因** | 当前 Clang 版本对某些 C++20 特性的 name mangling 支持不完整 |
| **解决方案** | ① 升级到最新 LLVM-MinGW 版本；② 显式写出模板参数替代 `auto`；③ 降级到 C++17 (`-std=c++17`) |
| **关联错误** | — |
| **记录日期** | 2026-05-28 |

---

### 10.2 链接器错误 (Linker Errors)

#### E-L001: `undefined reference to std::__throw_bad_array_new_length()`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `undefined reference to 'std::__throw_bad_array_new_length()'` |
| **触发条件** | 链接阶段，使用了 `new` 操作符或标准库容器 |
| **根因** | 混链了 MSVC ABI 和 GNU ABI 的 .lib / .a 文件；或链接顺序错误 |
| **解决方案** | ① 所有依赖统一用 LLVM-MinGW 编译；② 检查 vcpkg triplet 是否为 `x64-mingw-dynamic`；③ 确保链接器使用 lld 而非 MSVC link.exe |
| **关联错误** | E-L002, E-L003 |
| **记录日期** | 2026-05-28 |

#### E-L002: `undefined reference to '__imp___CxxFrameHandler4'`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `undefined reference to '__imp___CxxFrameHandler4'` |
| **触发条件** | 链接时，尤其是链接预编译的 C++ DLL |
| **根因** | 链接了 MSVC 编译的 DLL 导入库（.lib），其异常处理依赖 MSVC 运行时 |
| **解决方案** | ① 用 `gendef xxx.dll` 生成 .def 文件，再用 `dlltool -d xxx.def -l libxxx.a` 转换为 MinGW 格式；② 或从源码用 LLVM-MinGW 重新编译该库 |
| **关联错误** | E-L001 |
| **记录日期** | 2026-05-28 |

#### E-L003: `lld-link: error: could not open 'xxx.lib': no such file or directory`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `lld-link: error: could not open 'xxx.lib': no such file or directory` |
| **触发条件** | CMake 中 `find_library` 找到了 MSVC 格式的 .lib 文件 |
| **根因** | lld 在 MinGW 模式下期望 .a 格式的静态库，但 CMake 搜索到了 MSVC 的 .lib |
| **解决方案** | ① 设置 `CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY` 限制搜索范围；② 手动指定库路径；③ 用 `dlltool` 转换或重新编译 |
| **关联错误** | E-L001, E-L002 |
| **记录日期** | 2026-05-28 |

#### E-L004: `duplicate symbol: std::__once_callable`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `duplicate symbol: std::__once_callable` 或 `multiple definition of 'std::__once_callable'` |
| **触发条件** | 链接多个静态库，且都包含了 libstdc++ 的某些符号 |
| **根因** | 静态链接 libstdc++ 时符号重复；或混用了静态/动态 libstdc++ |
| **解决方案** | ① 统一使用动态链接 libstdc++（默认行为）；② 添加 `-Wl,--allow-multiple-definition`（不推荐）；③ 检查所有依赖是否使用相同链接方式 |
| **关联错误** | — |
| **记录日期** | 2026-05-28 |

#### E-L005: `undefined reference to '__chkstk_ms'`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `undefined reference to '__chkstk_ms'` |
| **触发条件** | 链接 64 位程序时 |
| **根因** | 缺少 MinGW-w64 的 CRT 库链接，或链接顺序问题 |
| **解决方案** | ① 确保 `-lmingw32` 在最前面；② 添加 `-lgcc` 和 `-lgcc_eh`；③ 检查 toolchain 文件中 `CMAKE_SYSROOT` 是否正确 |
| **关联错误** | — |
| **记录日期** | 2026-05-28 |

---

### 10.3 运行时错误 (Runtime Errors)

#### E-R001: ASan 启动崩溃 `The application was unable to start correctly (0xc000007b)`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `The application was unable to start correctly (0xc000007b)` |
| **触发条件** | 使用 `-fsanitize=address` 编译后运行 exe |
| **根因** | 缺少 ASan 运行时 DLL：`clang_rt.asan_dynamic-x86_64.dll` |
| **解决方案** | ① 从 `C:\Dev\llvm-mingw\bin\` 复制 `clang_rt.asan_dynamic-x86_64.dll` 到 exe 同目录；② 或将 `C:\Dev\llvm-mingw\bin` 添加到系统 PATH |
| **关联错误** | E-R002 |
| **记录日期** | 2026-05-28 |

#### E-R002: ASan 报告 `AddressSanitizer: heap-buffer-overflow` 但调用栈无符号

| 字段 | 内容 |
|------|------|
| **完整错误信息** | ASan 报告内存错误但调用栈显示 `??` 而非函数名 |
| **触发条件** | 使用 ASan 且未正确配置调试符号 |
| **根因** | 缺少调试符号或符号文件未被 ASan 找到 |
| **解决方案** | ① 编译时添加 `-g` 和 `-fno-omit-frame-pointer`；② 设置环境变量 `set ASAN_SYMBOLIZER_PATH=C:\Dev\llvm-mingw\bin\llvm-symbolizer.exe`；③ 确保 exe 同目录有 .pdb 文件 |
| **关联错误** | E-R001 |
| **记录日期** | 2026-05-28 |

#### E-R003: Qt 应用启动报错 `The procedure entry point xxx could not be located in Qt6Core.dll`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `The procedure entry point xxx could not be located in the dynamic link library Qt6Core.dll` |
| **触发条件** | 部署 Qt 应用到其他机器或目录 |
| **根因** | PATH 中找到了不兼容版本的 Qt DLL（如 MSVC 版本 vs MinGW 版本） |
| **解决方案** | ① 确认 Qt DLL 来自 LLVM-MinGW 编译版本；② 将所有 Qt DLL 和运行时 DLL 放在 exe 同目录；③ 使用 `windeployqt` + 手动补充 MinGW 运行时 DLL |
| **关联错误** | — |
| **记录日期** | 2026-05-28 |

#### E-R004: `The application was unable to start correctly (0xc0000135)`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `The application was unable to start correctly (0xc0000135)` |
| **触发条件** | 双击运行编译好的 exe |
| **根因** | 缺少必需的 DLL（通常是 libstdc++-6.dll、libwinpthread-1.dll 等 MinGW 运行时） |
| **解决方案** | ① 用 `ntldd myapp.exe` 检查缺失的 DLL；② 从 `C:\Dev\llvm-mingw\bin\` 复制缺失 DLL 到 exe 同目录；③ 或将 `C:\Dev\llvm-mingw\bin` 添加到系统 PATH |
| **关联错误** | E-R001 |
| **记录日期** | 2026-05-28 |

---

### 10.4 CMake 构建系统错误 (Build System Errors)

#### E-B001: `CMake Error: Could not find a package configuration file provided by "Qt6"`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `Could not find a package configuration file provided by "Qt6" with any of the following names: Qt6Config.cmake` |
| **触发条件** | CMake 配置阶段，`find_package(Qt6 REQUIRED)` |
| **根因** | CMake 不知道 Qt6 的安装路径 |
| **解决方案** | ① 设置 `-DCMAKE_PREFIX_PATH=C:/Dev/Qt6-llvm-mingw`；② 或在 CMakePresets.json 的 `cacheVariables` 中添加 `CMAKE_PREFIX_PATH`；③ 设置环境变量 `Qt6_DIR=C:/Dev/Qt6-llvm-mingw/lib/cmake/Qt6` |
| **关联错误** | — |
| **记录日期** | 2026-05-28 |

#### E-B002: `Ninja: error: loading 'build.ninja': The system cannot find the file specified`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `ninja: error: loading 'build.ninja': The system cannot find the file specified` |
| **触发条件** | 执行 `cmake --build` 但未先执行 `cmake --preset` 配置 |
| **根因** | build 目录不存在或未生成 build.ninja |
| **解决方案** | ① 先执行 `cmake --preset llvm-mingw-release` 生成构建文件；② 检查 build 目录路径是否正确 |
| **关联错误** | — |
| **记录日期** | 2026-05-28 |

#### E-B003: `The CMAKE_CXX_COMPILER is not a full path to an existing compiler tool`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `The CMAKE_CXX_COMPILER: clang++ is not a full path to an existing compiler tool` |
| **触发条件** | CMake 配置阶段 |
| **根因** | CMake 在 PATH 中找不到 clang++，或 toolchain 文件中只写了 `clang++` 而非完整路径 |
| **解决方案** | ① 确认 LLVM-MinGW 的 bin 目录已加入 PATH；② 重启终端使 PATH 生效；③ 或在 toolchain 文件中使用完整路径 `C:/Dev/llvm-mingw/bin/clang++.exe` |
| **关联错误** | E-C001 |
| **记录日期** | 2026-05-28 |

---

### 10.5 调试器错误 (Debugger Errors)

#### E-D001: lldb 启动后立即退出 `error: process exited with status -1`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `error: process exited with status -1 (0xffffffff)` |
| **触发条件** | 在 VSCode 中用 CodeLLDB 启动调试 |
| **根因** | lldb 找不到 Python 或 Python 版本不兼容；或缺少 VC++ 调试运行时 |
| **解决方案** | ① 清除 `PYTHONHOME` 环境变量；② 安装 Visual C++ Redistributable；③ 尝试在 launch.json 中添加 `"initCommands": ["settings set target.debug-file-search-paths ."]` |
| **关联错误** | E-D002 |
| **记录日期** | 2026-05-28 |

#### E-D002: 断点不命中 (Breakpoint not hit)

| 字段 | 内容 |
|------|------|
| **完整错误信息** | 断点显示灰色圆圈，提示 "Breakpoint location could not be resolved" |
| **触发条件** | 在 VSCode 中设置断点后启动调试 |
| **根因** | 调试符号路径不匹配；或编译时未生成调试信息；或 sourceMap 配置错误 |
| **解决方案** | ① 确认编译时使用了 `-g` 参数；② 在 launch.json 中配置 `"sourceMap": { "/": "${workspaceFolder}" }`；③ 检查 `compile_commands.json` 中的路径与实际源文件路径一致 |
| **关联错误** | E-D001 |
| **记录日期** | 2026-05-28 |

---

### 10.6 包管理器错误 (Package Manager Errors)

#### E-P001: vcpkg `error: building xxx:x64-mingw-dynamic failed`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `error: building xxx:x64-mingw-dynamic failed with: BUILD_FAILED` |
| **触发条件** | `vcpkg install xxx:x64-mingw-dynamic` |
| **根因** | 该包不支持 MinGW 目标平台，或其依赖链中有不兼容项 |
| **解决方案** | ① 检查该包是否声明支持 MinGW triplet；② 尝试 `x64-mingw-static`；③ 查看 vcpkg issue 确认支持状态；④ 手动从源码用 LLVM-MinGW 编译 |
| **关联错误** | — |
| **记录日期** | 2026-05-28 |

#### E-P002: Conan `ERROR: Invalid setting 'clang' is not a valid 'settings.compiler' value`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `ERROR: Invalid setting 'clang' is not a valid 'settings.compiler' value` |
| **触发条件** | `conan install` 使用自定义 profile |
| **根因** | Conan 的 settings.yml 中 clang 编译器的版本列表不包含你指定的版本号 |
| **解决方案** | ① 检查 `compiler.version` 是否在 Conan 支持的列表中；② 升级 Conan 到最新版；③ 在 profile 中使用 `compiler.version=18` 等已支持的版本号 |
| **关联错误** | — |
| **记录日期** | 2026-05-28 |

---

### 10.7 交叉编译错误 (Cross-compilation Errors)

#### E-X001: `x86_64-w64-mingw32-clang: command not found`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `x86_64-w64-mingw32-clang: command not found` |
| **触发条件** | 在 Linux/macOS 上执行交叉编译 |
| **根因** | 交叉工具链的 bin 目录未加入 PATH 或未安装 |
| **解决方案** | ① 确认已下载解压交叉编译包（`.tar.xz`）；② `export PATH=/opt/llvm-mingw/bin:$PATH`；③ 验证 `ls /opt/llvm-mingw/bin/x86_64-w64-mingw32-*` |
| **关联错误** | E-B003 |
| **记录日期** | 2026-05-29 |

#### E-X002: `cannot find /usr/x86_64-w64-mingw32/lib/libstdc++.a`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `ld.lld: error: cannot find /usr/x86_64-w64-mingw32/lib/libstdc++.a` |
| **触发条件** | 交叉编译时链接，尤其是使用 `-static` 时 |
| **根因** | lld 搜索宿主 Linux 的 sysroot 路径而非 llvm-mingw 的内置路径 |
| **解决方案** | ① 使用 `x86_64-w64-mingw32-clang++` 包装脚本（自动处理路径）；② 不要在 CMake toolchain 中手动设置 `CMAKE_SYSROOT`；③ 不要直接调用裸 `clang` 做交叉编译 |
| **关联错误** | E-L001 |
| **记录日期** | 2026-05-29 |

#### E-X003: Wine 运行报错 `wine: could not load kernel32.dll`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `wine: could not load kernel32.dll, status c0000135` |
| **触发条件** | 在 Wine 中运行交叉编译的 exe |
| **根因** | Wine 或 WoW64 配置不完整；或 32/64 位 Wine prefix 不匹配 |
| **解决方案** | ① 执行 `winecfg` 初始化 Wine prefix；② 64 位 exe 需 `WINEARCH=win64`；③ 重新创建 Wine prefix: `rm -rf ~/.wine && winecfg` |
| **关联错误** | E-R004 |
| **记录日期** | 2026-05-29 |

---

### 10.8 CI/CD 错误 (CI/CD Errors)

#### E-I001: GitHub Actions `The CMAKE_CXX_COMPILER is not able to compile a simple test program`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `The C++ compiler "x86_64-w64-mingw32-clang++" is not able to compile a simple test program` |
| **触发条件** | GitHub Actions Ubuntu runner 上 CMake 配置交叉编译 |
| **根因** | LLVM-MinGW 交叉工具链路径未正确设置，或缺少 64 位运行时库 |
| **解决方案** | ① 确认下载的是 `-ubuntu-*.tar.xz` 包而非 `-msvcrt-*`；② 在 step 中 `echo "PATH=/opt/llvm-mingw/bin:$PATH" >> $GITHUB_ENV`；③ 使用 Docker 容器 `mstorsjo/llvm-mingw` 避免环境问题 |
| **关联错误** | E-B003, E-X001 |
| **记录日期** | 2026-05-29 |

#### E-I002: Docker 交叉编译 `fatal error: 'wchar.h' file not found`

| 字段 | 内容 |
|------|------|
| **完整错误信息** | `fatal error: 'wchar.h' file not found`（在 Docker 内交叉编译时） |
| **触发条件** | 在非 `mstorsjo/llvm-mingw` 镜像中手动安装 llvm-mingw 交叉编译 |
| **根因** | 缺少 MinGW-w64 头文件，或使用了裸 `clang` 而非包装脚本 |
| **解决方案** | ① 使用 `mstorsjo/llvm-mingw` 官方 Docker 镜像；② 或确保 `apt install mingw-w64` 后再配置 toolchain；③ 始终用 `x86_64-w64-mingw32-clang` 包装脚本 |
| **关联错误** | E-C001, E-X001 |
| **记录日期** | 2026-05-29 |

---

### 10.9 错误记录模板

遇到新错误时，按以下模板追加到对应分类：

```markdown
#### E-XNNN: 简短描述

| 字段 | 内容 |
|------|------|
| **完整错误信息** | （粘贴完整的错误输出） |
| **触发条件** | （什么操作/代码触发了这个错误） |
| **根因** | （为什么会发生） |
| **解决方案** | （步骤 1 / 2 / 3，按优先级排列） |
| **关联错误** | （关联的错误编号，如 E-L001，无则填 —） |
| **记录日期** | YYYY-MM-DD |
```

**编号规则**：
- `E-C` = Compiler（编译器错误）
- `E-L` = Linker（链接器错误）
- `E-R` = Runtime（运行时错误）
- `E-B` = Build System（构建系统错误）
- `E-D` = Debugger（调试器错误）
- `E-P` = Package Manager（包管理器错误）
- `E-X` = Cross-compilation（交叉编译错误）
- `E-I` = CI/CD（持续集成错误）
- 新增类别按字母顺序追加

---

## 二十一、目录结构建议

```
C:\Dev\
├── llvm-mingw\ # LLVM-MinGW 工具链
├── Qt6-llvm-mingw\ # Qt6 编译安装路径
├── vcpkg\ # vcpkg 包管理器
└── projects\ # 项目根目录
    └── myapp\
        ├── CMakeLists.txt
        ├── cmake\
        │   └── toolchain-llvm-mingw.cmake
        ├── CMakePresets.json
        └── src\
```

---

## 二十二、快速排障命令

```powershell
# 检查编译器来源
where.exe clang++

# 查看编译器默认搜索路径
clang++ -xc++ -v -E NUL

# 查看链接器搜索路径
ld.lld -verbose 2>&1 | Select-String "SEARCH_DIR"

# 查看 DLL 依赖
ntldd myapp.exe # 需安装 ntldd

# 检查编译产物 ABI
objdump -p myapp.dll | Select-String "DLL Name|FileFormat"

# === 交叉编译专用 ===
# 列举所有可用的目标架构包装脚本
ls /opt/llvm-mingw/bin/*-w64-mingw32-{clang,gcc} 2>/dev/null  # Linux/macOS
dir C:\Dev\llvm-mingw\bin\*-w64-mingw32-*                      # Windows

# 测试交叉编译是否正常（编译一个空文件）
echo 'int main(){}' | x86_64-w64-mingw32-clang -x c - -o /dev/null && echo "OK"

# 检查 Windows 二进制依赖（Linux 上用 mingw-ldd）
x86_64-w64-mingw32-objdump -p myapp.exe | grep "DLL Name"

# 验证 Wine 环境
wine --version && wine cmd /c ver
```
