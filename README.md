# LLVM-MinGW Development Environment Skill

OpenClaw AI agent skill for LLVM-MinGW (Clang) development on Windows and cross-compilation from Linux/macOS.

## Coverage

- **22 sections**, 1,444 lines, 48 KB
- Windows 11 native build with CMake + Ninja
- Cross-compilation from Linux/macOS to Windows
- Multi-architecture: x86_64, i686, ARM64 (aarch64), ARM32 (armv7)
- Qt6 integration (prebuilt + source build)
- VSCode / CLion IDE configuration
- Sanitizers (ASan, UBSan)
- Software optimization guide (O2/O3/Oz, ThinLTO, PGO, BOLT, binary size)
- Static vs dynamic linking
- DLL export management
- Resource compilation (.rc)
- OpenMP support
- Control Flow Guard (CFG)
- Build acceleration (ccache, sccache)
- GitHub Actions CI templates
- **26-entry error database** with root cause analysis
- Meson / Autotools / vcpkg / Conan integration

## Quick Start

Load this skill in OpenClaw, then ask questions like:
- "How to cross-compile Windows binary from Linux?"
- "What's the best optimization combo for a GUI app?"
- "lld-link: could not open xxx.lib - how to fix?"
- "Set up GitHub Actions with LLVM-MinGW"

## File

- `SKILL.md` — the full skill definition
