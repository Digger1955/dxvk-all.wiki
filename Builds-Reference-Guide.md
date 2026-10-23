# Builds Reference Guide

The purpose of this guide is to explain difference between various builds of `DXVK-GPLALL` and to provide recommendations on which build type to use depending on use case, OS and CPU.

Builds that are provided are the most efficient (highest perormance with lowest power draw) for every target Compiler+OS+CPU.

### **Useful Links**:

[CPU Database](https://www.techpowerup.com/cpu-specs/) - to check CPU instructions support.

[MSVC Redistributable Runtimes](https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/) - to update MSVC to the latest version.

## `DXVK-GPLALL`

  - Compiler: `MSVC`

    - Operating System: `Windows` - [**IMPORTANT NOTE**](https://github.com/Digger1955/dxvk-gplall/wiki/Builds-Reference-Guide#important-note-about-msvc-builds)

      - Recommended build, if you have: 

        a) Any CPU older than AMD Zen 3 or Intel Skylake: `SSE2-O2-LTCG`/`SSE2-O1_Oi_Ob3-LTCG`

        b) AMD CPU, such as AMD Zen 3 and newer: `AVX2-O2-LTCG-AMD64`/`AVX2-O1_Oi_Ob3-LTCG-AMD64`

        c) Intel CPU, such as Intel Skylake and newer: `SSE4.2-O2-LTCG-INTEL64`/`SSE4.2-O1_Oi_Ob3-LTCG-INTEL64`

  - Compiler: `GCC`

    - Operating System - Any - `WinMacLinux`

      - Recommended build, if you have: 

        a) Any CPU older than AMD Zen 3 or Intel Skylake: `SSE2-O3-LTO`

        b) AMD CPU, such as AMD Zen 3 and newer: `SSE4.2-O3-LTO-GENERIC`/`SSE4.2-O3-LTO-ZEN3`

        c) Intel CPU, such as Intel Skylake and newer: `SSE4.2-O3-LTO-INTEL`/`SSE4.2-O3-LTO-SKYLAKE`

### **IMPORTANT NOTE ABOUT `MSVC` BUILDS:**

It is possible to use `MSVC` builds of `DXVK` on `Linux` systems with `Wine` and they might be more performant than `GCC` builds - [Proof](https://flightlessmango.com/games/25831/logs/681). But in order to use `MSVC` builds of `DXVK-GPLALL` on `Linux` systems the user must have latest [MSVCRT](https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/) in their `Wine` prefix.

## `DXVK Native-GPLALL`

Use case - Development of native or port application.

  - Compiler: `GCC`

    - Operating System - depends on target of native or port application.

      - Recommended build, if you target:

        a) Any CPU older than AMD Zen 3 or Intel Skylake: `SSE2-O3-LTO`

        b) AMD CPU, such as AMD Zen 3 and newer: `SSE4.2-O3-LTO-GENERIC`/`SSE4.2-O3-LTO-ZEN3`

        c) Intel CPU, such as Intel Skylake and newer: `SSE4.2-O3-LTO-INTEL`/`SSE4.2-O3-LTO-SKYLAKE`