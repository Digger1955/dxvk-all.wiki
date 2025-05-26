## DXVK-GPLAsync-LowLatency 2.6.1-3 (DXVK-GPLALL 2.6.1-3)

Based on DXVK 2.6.1, DXVK GPLAsync 2.6.1, DXVK Low Latency 2.6.1. 

It consists of: 
 - DXVK-GPLALL-LinuxMac 2.6.1-3
 - DXVK-GPLALL-Windows 2.6.1-3 
 - DXVK-GPLALL-AVX2-Optimized-LinuxMac 2.6.1-3 
 - DXVK-GPLALL-AVX2-Optimized-Windows 2.6.1-3 
 - DXVK Native-GPLALL 2.6.1-3 
 - DXVK Native-GPLALL-AVX2-Optimized 2.6.1-3 
 - Source Code 
 - dxvk.conf

**Release Notes:**

- Providing Windows (MSVC) builds of DXVK-GPLALL. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Windows (MSVC) builds minimum requirements is support for SSE2 instructions (Note: for Linux/MacOS - SSE3). It is the recommended DXVK build for using on Windows - it works better in CPU-bound situations, compiles shaders a little faster and is smaller in size in comparison to DXVK build for Linux/MacOS. 
    - Note: PDBs are not provided.
  - **Important**: Update your Visual C++ 2015-2022 Runtime to the latest version before using DXVK for Windows. Link for Visual C++ Redistributable Runtimes - https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/

- Providing AVX2 (x86-64-v3) optimized builds of DXVK-GPLALL. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Enabled use of x86-64-v3 ISA by GCC compiler and AVX2 (/arch:AVX2) by MSVC compiler to increase performance in CPU-bound situations and decrease shader compilation stutter. 
     - **Important**: AVX2 (x86-64-v3) builds minimum requirements is support for AVX2 instructions. Best results will be observed on AMD processors starting from AMD Zen 3 generation. For Intel processors performance may degrade due to downclocking/throttling, so it is not recommended for them.
  - Enabled use of /O2 level of compiler optimization for Windows (MSVC) AVX2 builds to futher increase performance in CPU-bound situations and decrease shader compilation stutter.
     - **Important**: Builds with -O2 level of compiler optimization for Linux/MacOS (GCC) x86-64-v3 are crashing applications at launch, and therefore are not provided. Since builds are compiled using GitHub infrastructure there is nothing can be done to fix it for now.

- Implemented use of "VK_EXT_load_store_op_none" Vulkan extension instead of "VK_KHR_load_store_op_none". Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - They are identical, but "VK_EXT_load_store_op_none" available on a broader range of GPU drivers. This is especially important for mobile devices with Qualcomm Adreno GPUs, where it is not possible to change or update drivers.

- Changed default number of used CPU logical threads from all to (CPULogicalThreads - 2). Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - _Reason:_ It leads to less stuttering when compiling shaders while playing, in comparison to using all CPU logical threads.

- Reverted back upstream DXVK change to HUD format - `devinfo` now shows Device Name, Vulkan Headers version and Vulkan Driver version again. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - _Reason:_ Inconsitent behaviour of new `devinfo` HUD format on different drivers, because of driver vendors.

- Added fork tag to HUD - `version` now shows DXVK-GPLALL 2.6.1 on non-AVX2 builds and DXVK-GPLALL-AVX2-Optimized 2.6.1 on AVX2 builds. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)



## DXVK-GPLAsync-LowLatency 2.6.1-2

Inital release. 

Based on DXVK 2.6.1, DXVK GPLAsync 2.6.1, DXVK Low Latency 2.6.1.  

It consists of: 
 - DXVK-GPLAsync-LowLatency 2.6.1-2
 - DXVK Native-GPLAsync-LowLatency 2.6.1-2
 - Source Code
 - dxvk.conf

**Release Notes:**

 - Implemented Low Latency frame pacing mode that aims to greatly reduce latency with minimal impact in fps. Author - [netborg-afps](https://github.com/netborg-afps/dxvk/releases)
 - Implemented Asynchronous pipeline compilation (Async) that aims to greatly reduce shader compilation stutter by not blocking the main thread when compiling async pipelines. Authors - [jomihaka](https://github.com/jomihaka/dxvk-poe-hack) and [Sporif](https://github.com/Sporif/dxvk-async)
 - Implemented the ability to use both (together or separately) Graphics Pipeline Library (GPL) and Asynchronous pipeline compilation (Async) on DXVK 2.1 and later. Author - [Ph42oN](https://gitlab.com/Ph42oN/dxvk-gplasync/)
 - Implemented default location for global DXVK configuration file (dxvk.conf) on Windows, Linux and MacOS. Author - [Ph42oN](https://gitlab.com/Ph42oN/dxvk-gplasync/)
 - Implemented all of aforementioned in one DXVK package. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)