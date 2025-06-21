# Frequently Asked Questions (FAQ)

## Q: Why GPL is disabled by default?

### A: *Reasons:*

1. This feature is replaced by Async, which does not require any specific driver/extension support and provides better performance than using DXVK with GPL or using DXVK only with state cache.

2. Use of GPL leads to prolonged periods of very high CPU utilization and [decreases GPU-bound performance in some cases](https://github.com/doitsujin/dxvk/issues/3821). 

3. Use of GPL [significantly increases VRAM/RAM usage](https://github.com/doitsujin/dxvk/issues/3813) and since many Vulkan Drivers on Linux [do not have effective memory management mechanisims](https://gitlab.freedesktop.org/mesa/mesa/-/issues/8763#note_2923931) and [do not implement `VK_EXT_pageable_device_local_memory`](https://gitlab.freedesktop.org/mesa/mesa/-/issues/9224#note_1972255), using GPL decreases GPU-bound performance in VRAM-limited and VRAM/PCIe bandwidth-limited situations.

4. Use of GPL requires proper implementation of `VK_EXT_graphics_pipeline_library` extension which is not available on all devices/drivers.

**Note**: GPL is disabled by default since 2.6.1-4. GPL still can be enabled by setting `dxvk.enableGraphicsPipelineLibrary = True` in `dxvk.conf`.

## Q: Why there is no `AVX512` (`x86-64-v4`) build?

### A: *Reasons:*

1. DXVK code is hard to vectorize for any C/C++ compiler. `DXVK-GPLALL-AVX2-AMD64` branch, ver. 2.6.1-5, MSVC build log:

```
src\util\util_string.h(113) : info C5002: loop not vectorized due to reason '500'
src\util\util_string.h(113) : info C5012: loop not parallelized due to reason '500'

src\d3d8\d3d8_state_block.cpp : info C5002: loop not vectorized due to reason '1301'
src\d3d8\d3d8_state_block.cpp : info C5012: loop not parallelized due to reason '1007'

src\dxvk\dxvk_context.cpp(6982) : info C5002: loop not vectorized due to reason '504'
src\dxvk\dxvk_context.cpp(6982) : info C5012: loop not parallelized due to reason '504'

src\d3d11\d3d11_context.cpp(4880) : info C5002: loop not vectorized due to reason '502'
src\d3d11\d3d11_context.cpp(4880) : info C5012: loop not parallelized due to reason '502'
```
and etc... Log size is 22 MB. 

2. `AVX512` instruction set works best only on CPUs with 512 bit datapath. The only such consumer CPUs are AMD Zen 5. And even on them any use of `AVX512` instructions leads to [severe downclocking](https://www.numberworld.org/blogs/2024_8_7_zen5_avx512_teardown/#power_transitions), which will lead to lower in-game performance, especially in stock.

3. DXVK-GPLALL developers do not have CPUs with `AVX512` support, so they cannot test such builds. Untested builds will not be provided.

4. GCC-MinGW toolchain has a known bug, which leads to crashes in applications, when DXVK is compiled with `AVX2` with more than 128 bit datapath and optimizations. It is [acknowledged](https://github.com/doitsujin/dxvk/commit/d2c8e54d04b970342293e565377b8431b0bbe3fa) by upstream DXVK developers.