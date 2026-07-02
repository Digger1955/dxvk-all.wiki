## DXVK-GPLALL 2.6.7-1 (DXVK-GPLAsync-LowLatency 2.6.7-1)

Based on DXVK 2.6.2 and commits from DXVK 2.7, DXVK 2.7.1 and later, DXVK GPLAsync 2.6.2 and DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/6d61f53b8f17880cd28c49200ae28632c05abe6b/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7.1-[commit 9659672](https://github.com/netborg-afps/dxvk-low-latency/commit/96596727c97d7df016d7d3df87b36fe25afa9532).

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.6.7-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.6.7-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.6.7-1
 - DXVK-GPLALL-MSVC-Windows-SSE2-O1_Oi_Ob3-LTCG 2.6.7-1
 - DXVK-GPLALL-MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64 2.6.7-1
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64 2.6.7-1
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.6.7-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.6.7-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.6.7-1
 - Source Code
 - dxvk.conf

**DXVK-GPLALL Roadmap:**

 - After the release of DXVK 3.x, two separate DXVK-GPLALL branches will be maintained.
   - DXVK-GPLALL 3.x branch, which will consist of `upstream DXVK 3.x + GPLAsync-patch + Low Latency commits + GPLALL-specific commits`. It will be updated on every upstream DXVK 3.x release, but only after every aforementioned component is considered ready.
     - DXVK-GPLALL 3.x branch will be the most performant version of DXVK-GPLALL, due to DXVK 3.x improvements, such as new shader compiler, usage of `VK_EXT_descriptor_heap`, huge number of various improvements etc.
   - DXVK-GPLALL 2.x branch, specifically DXVK-GPLALL 2.6.x branch, which will consist of `upstream DXVK 2.6.2 + later commits + GPLAsync-patch + Low Latency commits + GPLALL-specific commits`. It will be maintained for GPUs/drivers that do not meet requirements for DXVK 2.7.x and later. It will be updated if/when there will be reasonable amount of changes to justify new release.
     - DXVK-GPLALL 2.6.x branch is chosen due to its broader compatibility, the fact that `DXVK-GPLALL 2.6.7-1` is the most performant variant of DXVK-GPLALL 2.x branch and because it incorporates huge number of fixes from upstream DXVK that are not present in DXVK-GPLALL 2.7.x branch.

 - DXVK-GPLALL 2.7.x branch will no longer be updated. This decision was made, because DXVK-GPLALL 2.6.x branch have accumulated huge number of fixes and improvements from upstream DXVK that are not present in DXVK-GPLALL 2.7.x branch. Due to this fact, it makes no sense to update DXVK-GPLALL 2.7.x branch.
   - `DXVK-GPLALL 2.7.1-4` users should update to `DXVK-GPLALL 2.6.7-1`. The only missing functionality from DXVK-GPLALL 2.6.x branch is `VK_EXT_descriptor_buffer`, which is already deperecated by upstream DXVK in favor of `VK_EXT_descriptor_heap` in DXVK 3.x.
     - **Note:** On devices that do not have `timestampValidBits = 64` (Adreno/Mail/PowerVR etc. mobile GPUs, Intel iGPUs, Intel ARC A GPU Series, possibly more) DXVK-GPLALL will crash applications randomly, if `dxvk.framePace` is set to `dxvk.framePace = "low-latency"` (default value) or `dxvk.framePace = "low-latency-vrr-x"`. In order to use `DXVK-GPLALL 2.6.7-1` on such devices set `dxvk.framePace = "max-frame-latency"` or `dxvk.framePace = "min-latency"`. Performance of these modes is improved in `DXVK-GPLALL 2.6.7-1` in comparison to both `DXVK-GPLALL 2.7.1-4` and `DXVK-GPLALL 2.6.6-1`.
       - *Reason*: `timestampValidBits` check can't be implemented, due to DXVK 2.6.x codebase. 
         - In order to check, whether GPU has `timestampValidBits = 64`, use Vulkan GPUInfo website, section "Queue Families".  Example - [NVIDIA GeForce GT730M](https://vulkan.gpuinfo.org/displayreport.php?id=45485#queuefamilies).

**Release Notes:**

Fifth maintenance release of DXVK-GPLALL 2.6.x branch.

 - **Significant changes**:
    - `DXVK`: [[d3d11] Fix deadlock when recursively destroying state objects](https://github.com/doitsujin/dxvk/pull/5586)
      - Allows correct functioning of [Luma Framework](https://github.com/Filoppi/Luma-Framework).
    - `DXVK`: [Make depth-stencil and depth bias state fully dynamic](https://github.com/doitsujin/dxvk/pull/4977)
      - Improves CPU-bound performance, allows to backport state cache improvements from `DXVK-GPLALL 2.7.1-4`.
    - `DXVK`: [Optimize pipeline look-up if there are many pipeline variants](https://github.com/doitsujin/dxvk/pull/5321)
      - Improves CPU-bound performance and shaders compilation time.
    - `DXVK`: [Implement centered sample locations](https://github.com/doitsujin/dxvk/pull/5364)
      - Implements `D3DRS_MULTISAMPLEANTIALIAS` in D3D9 and fixes rendering issues in some games with MSAA.
    - `DXVK`: [Fix parallel pipeline variant compiles](https://github.com/doitsujin/dxvk/pull/5673)
      - Improves CPU-bound performance and shaders compilation time, allows to use more performant version of `GPLAsync` patch.
    - `DXVK`: [eae7563](https://github.com/doitsujin/dxvk/commit/eae756358b52bed8399904010f676883e5b4af27) - [dxvk] Dirty-check input layouts in the backend
      - Improves CPU-bound performance.
 - **DXVK-GPLALL changes**:
    - `GPLALL`: Improved state cache functionality by removing duplicated depth-stencil states and using depth-stencil states synthesised at write time. Author - [Laitinlok](https://github.com/Digger1955/dxvk-gplasync-lowlatency/pull/81), backport - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/commit/7d75fc049783e42cf42dcd80fbb0eefb69506715)
      - Improves CPU-bound performance, fixes minor stuttering.
    - `GPLALL`: Switched to more performant version of `GPLAsync` patch. Author - [Britt Yazel](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/6d61f53b8f17880cd28c49200ae28632c05abe6b/patches/dxvk-gplasync-master.patch), backport - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/commit/6d430e7a3d9d32ae5e75ac24b50f3cdd8afc489f)
      - Improves CPU-bound performance and shaders compilation time.
    - `GPLALL`: Implemented Dynamic State-Aware Bind-Skip. Based on - [isygold](https://github.com/isygold/Star-Engine-DXVK-Releases), idea and initial implementation - [Laitinlok](https://github.com/Digger1955/dxvk-gplasync-lowlatency/pull/81), actual implementation and backport - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/commit/7d75fc049783e42cf42dcd80fbb0eefb69506715)
      - Improves CPU-bound performance and applications startup time.
    - `GCC`: [GitHub Actions](https://github.com/Digger1955/dxvk-gplasync-lowlatency/actions) infrastructure, which is used to provide releases, updated to GCC 16.1.
    - `MSVC`: [GitHub Actions](https://github.com/Digger1955/dxvk-gplasync-lowlatency/actions) infrastructure, which is used to provide releases, was forced to MSVC 2022, due to MSVC 2026 WIP-state.

Next maintenance releases will have less changes, due to more significant incompatibilities between DXVK 2.6.x and next DXVK versions.

**List of ported and adapted upstream DXVK commits**:

[a1abc9c](https://github.com/doitsujin/dxvk/commit/a1abc9c4a913aedc2a575a2ee8cc98011b4e5fa3) - [wsi] Don't treat SDL_SetWindowPosition failure as fatal

[b1b1d97](https://github.com/doitsujin/dxvk/commit/b1b1d97b03b05c1e5c7b76b17a530bc61fe4c2b8) - [d3d9] Fix weird 16-bit swapchain format mapping - [Port built-in shaders to dxbc-spv IR](https://github.com/doitsujin/dxvk/pull/5531)

[011706c](https://github.com/doitsujin/dxvk/commit/011706c611dbc34c31e0acd2eca249bc20542e48) - [d3d11] Fix deadlock when recursively destroying state objects

[89087e6](https://github.com/doitsujin/dxvk/commit/89087e6797284841efaaa795cd24cb7121ea1d26) - [dxgi] Update UMD version

[e3d3f69](https://github.com/doitsujin/dxvk/commit/e3d3f69fe3707a6c0b6886262d404f5af92b4b33) - [dxvk] Always re-route mapped allocations to cached memory on tilers

[817081a](https://github.com/doitsujin/dxvk/commit/817081a9d9610c544414e4bcb40e9073d11c2d69) - [d3d9] Add option to force draw time buffer uploads - [Add option to force draw time upload to work around game bug](https://github.com/doitsujin/dxvk/pull/5602)

[3174b66](https://github.com/doitsujin/dxvk/commit/3174b66ed9fae84c1c4f2c038b3121be4eb5526c) - [util] Enable draw time buffer uploads for CSGO and Insurgency - [Add option to force draw time upload to work around game bug](https://github.com/doitsujin/dxvk/pull/5602)

[1986a9c](https://github.com/doitsujin/dxvk/commit/1986a9c666f9dc928c791de0598d3e653c2829cf) - [dxvk] Correctly track "move" usage

[35eb7a2](https://github.com/doitsujin/dxvk/commit/35eb7a24abf0640a0c463b70289d17a6b48d5816) - [dxvk] Fix feature check when adding image usage flags

[c2308b6](https://github.com/doitsujin/dxvk/commit/c2308b6bf136231fee5b02c525653a754ca296b8) - [d3d9] Disable sRGB support for D3DFMT_L8

[bdda2cc](https://github.com/doitsujin/dxvk/commit/bdda2ccc0f8c0fd8646aea7b9c348fee51782a72) - [dxvk] Bump maximum number of dynamic states to 20 - [Make depth-stencil and depth bias state fully dynamic](https://github.com/doitsujin/dxvk/pull/4977)

[6f0e2f1](https://github.com/doitsujin/dxvk/commit/6f0e2f159ae37fbf2fc20d4e44c0c3dafdb3091b) - [dxvk] Make depth bias enable fully dynamic - [Make depth-stencil and depth bias state fully dynamic](https://github.com/doitsujin/dxvk/pull/4977)

[92d2145](https://github.com/doitsujin/dxvk/commit/92d2145172a08f8d38db92c1931992bcbd99f5d6) - [dxvk] Remove depth bias enable from rasterizer state - [Make depth-stencil and depth bias state fully dynamic](https://github.com/doitsujin/dxvk/pull/4977)

[ab32c6c](https://github.com/doitsujin/dxvk/commit/ab32c6c37ff70539f1ebacbe002a0d37fb4024ba) - [dxvk] Make depth bounds state fully dynamic - [Make depth-stencil and depth bias state fully dynamic](https://github.com/doitsujin/dxvk/pull/4977)

[e9708d1](https://github.com/doitsujin/dxvk/commit/e9708d135dc024ceb2b91b89ed5a424bb3a212f7) - [dxvk] Make depth-stencil state fully dynamic - [Make depth-stencil and depth bias state fully dynamic](https://github.com/doitsujin/dxvk/pull/4977)

[da33bdf](https://github.com/doitsujin/dxvk/commit/da33bdfa0b6918571732e0e091711d2436655597) - [dxvk] Only enable dynamic stencil test when using a stencil format - [Make depth-stencil and depth bias state fully dynamic](https://github.com/doitsujin/dxvk/pull/4977)

[94252d6](https://github.com/doitsujin/dxvk/commit/94252d6b632c0462335affc537062c089cbb024d) - [util] Add shared_mutex wrapper - [Add shader cache and enable dxbc-spirv by default](https://github.com/doitsujin/dxvk/pull/5207)

[01cfc8e](https://github.com/doitsujin/dxvk/commit/01cfc8e40d99af2044a93892547de8e96446dff0) - [util] Add FNV-1a implementation - [Add shader cache and enable dxbc-spirv by default](https://github.com/doitsujin/dxvk/pull/5207)

[48d25e6](https://github.com/doitsujin/dxvk/commit/48d25e69585e4dc2f3fe179ea43433bd8f31cc2b) - [util] Make fnv1a hash operate efficiently on byte arrays - [Optimize pipeline look-up if there are many pipeline variants](https://github.com/doitsujin/dxvk/pull/5321)

[9b1bb7b](https://github.com/doitsujin/dxvk/commit/9b1bb7be83dbbd7c8322069f206c2280b3e357a4) - [dxvk] Add hash functions to graphics and compute pipeline state - [Optimize pipeline look-up if there are many pipeline variants](https://github.com/doitsujin/dxvk/pull/5321)

[ceeb1d8](https://github.com/doitsujin/dxvk/commit/ceeb1d8b35817d42b147acc9893e79d4c3eced99) - [dxvk] Add efficient look-up table for pipeline variants - [Optimize pipeline look-up if there are many pipeline variants](https://github.com/doitsujin/dxvk/pull/5321)

[46ce92e](https://github.com/doitsujin/dxvk/commit/46ce92ec2f39c1d6ea07cf0da66aece66fd4c411) - [dxvk] Use new pipeline variant table for graphics pipelines - [Optimize pipeline look-up if there are many pipeline variants](https://github.com/doitsujin/dxvk/pull/5321)

[4412884](https://github.com/doitsujin/dxvk/commit/441288496c9fe998659f67fc69de2eced71bcfd0) - [dxvk] Use new pipeline variant table for compute pipelines - [Optimize pipeline look-up if there are many pipeline variants](https://github.com/doitsujin/dxvk/pull/5321)

[4057d3e](https://github.com/doitsujin/dxvk/commit/4057d3e313366ed5782a009c99baa43a0f8419c1) - [util] Remove thread-safe list - [Optimize pipeline look-up if there are many pipeline variants](https://github.com/doitsujin/dxvk/pull/5321)

[9380aaa](https://github.com/doitsujin/dxvk/commit/9380aaa532750f678f7bf4ca2cb32dfdb11f6686) - [dxvk] Bump spec constant count to 20 - [Optimize pipeline look-up if there are many pipeline variants](https://github.com/doitsujin/dxvk/pull/5321)

[f64cac5](https://github.com/doitsujin/dxvk/commit/f64cac5e2d9ebe7b903c656c4884acc77438b963) - [dxvk] Use fnv1a for DxvkHashState - [Optimize pipeline look-up if there are many pipeline variants](https://github.com/doitsujin/dxvk/pull/5321)

[1d4120a](https://github.com/doitsujin/dxvk/commit/1d4120aba2f3e7ddff07392973be5c5b899d631d) - [dxvk] Remove DxvkFramebufferKey - [Optimize pipeline look-up if there are many pipeline variants](https://github.com/doitsujin/dxvk/pull/5321)

[dcfb183](https://github.com/doitsujin/dxvk/commit/dcfb183e687c89b8434abf82d02a62bff71da88a) - [dxvk] Silence annoying gcc warnings

[85b10cc](https://github.com/doitsujin/dxvk/commit/85b10cc5a24dbbd94cacca3da15198b4fffd32fd) - [dxvk] Enable VK_EXT_sample_locations if supported - [Implement centered sample locations](https://github.com/doitsujin/dxvk/pull/5364)

[e8d6c2a](https://github.com/doitsujin/dxvk/commit/e8d6c2ac3a0c197e4085ae8de28672c5c01b2afe) - [dxvk] Use small_vector for dynamic states - [Implement centered sample locations](https://github.com/doitsujin/dxvk/pull/5364)

[deb71c8](https://github.com/doitsujin/dxvk/commit/deb71c829c691c0960bf839b09abd14364905211) - [dxvk] Set up dynamic sample locations as necessary - [Implement centered sample locations](https://github.com/doitsujin/dxvk/pull/5364)

[dbdcda9](https://github.com/doitsujin/dxvk/commit/dbdcda962958887c88ce51efc809fa713dabb891) - [dxvk] Recreate depth-stencil image with SAMPLE_COMPATIBLE_DEPTH_BIT - [Implement centered sample locations](https://github.com/doitsujin/dxvk/pull/5364)

[d7fb1a3](https://github.com/doitsujin/dxvk/commit/d7fb1a3b65576fd3a51a949aa5f17969307af224) - [d3d9] Implement D3DRS_MULTISAMPLEANTIALIAS - [Implement centered sample locations](https://github.com/doitsujin/dxvk/pull/5364)

[f082ec7](https://github.com/doitsujin/dxvk/commit/f082ec753fbabdfda79530c7d2d3c831aaf8fcbd) - [meta] Add VK_EXT_sample_locations to profile - [Implement centered sample locations](https://github.com/doitsujin/dxvk/pull/5364)

[1e4b86a](https://github.com/doitsujin/dxvk/commit/1e4b86a423421e5977c368d8d51a547c4ff5916d) - [meta] Add VK_EXT_extended_dynamic_state3 to profile - [Implement centered sample locations](https://github.com/doitsujin/dxvk/pull/5364)

[be4ac08](https://github.com/doitsujin/dxvk/commit/be4ac08faa1ba7546193995ac6e45ca8c07763d4) - [d3d9] Adjust fixed function shaders HUD element

[cc41851](https://github.com/doitsujin/dxvk/commit/cc418519e5392223c425c5b8fb9bbb39f9ec5cff) - [dxvk] Fix thread synchronization on pipeline compiles - [Fix parallel pipeline variant compiles](https://github.com/doitsujin/dxvk/pull/5673)

[602d7a8](https://github.com/doitsujin/dxvk/commit/602d7a89747234447450218edf6cc3e80ac0b194) - [dxvk] Adjust logic that assigns compile worker priorities - [Fix parallel pipeline variant compiles](https://github.com/doitsujin/dxvk/pull/5673)

[48d852b](https://github.com/doitsujin/dxvk/commit/48d852b081d8511bcd8c8f1a0f933dcdc0941db9) - [d3d9] Add a config option for cube texture depth format support

[d7b1a29](https://github.com/doitsujin/dxvk/commit/d7b1a29dcf931c2ddeeb4e26c9e6d32464e66306) - [util] Extend Fallout NV regex to include the GOG release

[4277b7e](https://github.com/doitsujin/dxvk/commit/4277b7e501692e698d9c20a9755b440f10ef9fa3) - [d3d11] Fail device creation for some cases unsupported on Windows

[80c80bf](https://github.com/doitsujin/dxvk/commit/80c80bf16022db039ef99582e7026e4cad73e2fd) - [d3d11] Include all planes in subresource layout DepthPitch calculation.

[2cae043](https://github.com/doitsujin/dxvk/commit/2cae043bdf767c8a7a2e0ee8d41537acfe773e8e) - [d3d9] Consolidate SWVP HUD

[3db36db](https://github.com/doitsujin/dxvk/commit/3db36db2e09523ddf04b21fd3205f00aa327c62e) - [d3d9,dxgi] Add unified dxvk.maxFrameRate option

[ab0940f](https://github.com/doitsujin/dxvk/commit/ab0940f92bcc29d4a78e73d0cd2d3cc6f0be5401) - [meta] Fix sample config derp

[eae7563](https://github.com/doitsujin/dxvk/commit/eae756358b52bed8399904010f676883e5b4af27) - [dxvk] Dirty-check input layouts in the backend - [Optimize D3D9 input layout binding](https://github.com/doitsujin/dxvk/pull/5696)

## DXVK-GPLALL 2.7.1-4 (DXVK-GPLAsync-LowLatency 2.7.1-4)

Based on DXVK 2.7.1, DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7.1-[commit 9659672](https://github.com/netborg-afps/dxvk-low-latency/commit/96596727c97d7df016d7d3df87b36fe25afa9532) without [upstream DXVK merge commit b687611](https://github.com/netborg-afps/dxvk-low-latency/commit/b687611f8e3f713c93c3df4953a80b0e69c7c85a).

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.7.1-4
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.7.1-4
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.7.1-4
 - DXVK-GPLALL-MSVC-Windows-SSE2-O1_Oi_Ob3-LTCG 2.7.1-4
 - DXVK-GPLALL-MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64 2.7.1-4
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64 2.7.1-4
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.7.1-4
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.7.1-4
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.7.1-4
 - Source Code
 - dxvk.conf

**Release Notes:**

- `GPLALL`: Improved state cache functionality by removing duplicated depth-stencil states and using depth-stencil states synthesised at write time. Author - [Laitinlok](https://github.com/Digger1955/dxvk-gplasync-lowlatency/pull/81).
  - Improves CPU-bound performance, fixes minor stuttering.
- `GCC`: [GitHub Actions](https://github.com/Digger1955/dxvk-gplasync-lowlatency/actions) infrastructure, which is used to provide releases, updated to GCC 16.1.
- `MSVC`: [GitHub Actions](https://github.com/Digger1955/dxvk-gplasync-lowlatency/actions) infrastructure, which is used to provide releases, was forced to MSVC 2022, due to MSVC 2026 WIP-state.

## DXVK-GPLALL 2.7.1-3 (DXVK-GPLAsync-LowLatency 2.7.1-3)

Based on DXVK 2.7.1, DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7.1-[commit 9659672](https://github.com/netborg-afps/dxvk-low-latency/commit/96596727c97d7df016d7d3df87b36fe25afa9532) without [upstream DXVK merge commit b687611](https://github.com/netborg-afps/dxvk-low-latency/commit/b687611f8e3f713c93c3df4953a80b0e69c7c85a).

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.7.1-3
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.7.1-3
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.7.1-3
 - DXVK-GPLALL-MSVC-Windows-SSE2-O1_Oi_Ob3-LTCG 2.7.1-3
 - DXVK-GPLALL-MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64 2.7.1-3
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64 2.7.1-3
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.7.1-3
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.7.1-3
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.7.1-3
 - Source Code
 - dxvk.conf

**Release Notes:**

**IMPORTANT:** Please refer to [Quick Start Guide](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/dxvk.conf-Options-Guide#quick-start-guide) to achieve the best results on the end-user system.

 - **DXVK-GPLALL changes**:
    - `GCC`: Added `-ffunction-sections`, `-fdata-sections`, `-Wl,--gc-sections` flags.
      - Has the same effect as `/Gw`, `/GF`, `/Gy`, `/OPT:REF,ICF` for `MSVC` - reduces DLLs size and potentially improves performance.
    - `GCC-SSE4.2-O3-LTO-INTEL`: Added `-mbmi`, `-mbmi2`, `-mmovbe` flags.
      - Allows compiler usage of BMI, BMI2 and MOVBE instructions, which improve CPU-bound performance. These instructions are non-AVX part of `x86-64-v3` set and do not change DXVK-GPLALL requirements specified in [Builds Reference Guide](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/Builds-Reference-Guide). 
        - **Note**: `MSVC-AVX2-O1_Oi_Ob3-LTCG-AMD64` build uses all of these instructions as a part of `/arch:AVX2`. `MSVC-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64` build does not use these instructions, due to `/arch:SSE4.2`, and there is no way to specify usage of separate instruction in `MSVC` compiler.
    - `GCC-SSE4.2-O3-LTO-GENERIC`: Added `-mbmi`, `-mmovbe` flags.
      - Allows compiler usage of BMI and MOVBE instructions, which improve CPU-bound performance. These instructions are non-AVX part of `x86-64-v3` set and do not change DXVK-GPLALL requirements specified in [Builds Reference Guide](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/Builds-Reference-Guide). 
        - **Note**: `-mbmi2` flag is not used, in order to avoid performance regression on AMD CPUs up to and including Zen2, due to usage of BMI2 `PDEP/PEXT` instructions.
    - `MSVC`: Changed optimization level from `/O2` to `/O1` with `/Oi`.
      - CPU-bound performance improvements. For DXVK-type workloads (DirectX-to-Vulkan translation layer) on out-of-order CPUs (all x86-64 CPUs) fitting a code segment into the instruction cache is preffered to fastest code. Older CPUs with slower and smaller cache will see the most significant performance improvements.
        - **Note**: For `GCC`, change from `-O3` to `-Os` leads to compilation failure, probably due to alignment issues.
    - `GCC`: Added `-Wno-deprecated` flag to silence not very useful compilation warnings about `-mtune=x86-64` usage.
    - `MSVC`: Set `/Qpar-report:1` and `/Qvec-report:1` flags to decrease compilation logs size.
    - `MSVC` and `MSVC-AVX2-O1_Oi_Ob3-LTCG-AMD64`: Additions of default `MSVC` flags, in order to have an explicit way to change `MSVC` defaults - no functional changes.
    - `Clang`: Added `-fwhole-program-vtables` compiler flag.
      - Requires FullLTO, enables single-implementation devirtualization and virtual constant propagation, improves CPU-bound performance.
    - `GCC/MSVC/Clang`: Added explanatory comments to compiler optimization flags.
 - Updated DXVK Low Latency-part of the source code to the latest state.
    - Improvements in DXVK Low Latency are significant enough to bulid a new DXVK-GPLALL release.
        - **Note**: Upstream DXVK commits, that are part of DXVK Low Latency 2.7.1-3-521, are not part of this release, due to upstream DXVK WIP-state.

**List of ported and adapted DXVK Low Latency commits**: 

[40e778a](https://github.com/netborg-afps/dxvk-low-latency/commit/40e778a42b914b204586ac275260f70b0798e92a) - [dxvk] Enable calibrated timestamps only for low-latency modes - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)

[159ff57](https://github.com/netborg-afps/dxvk-low-latency/commit/159ff57d54272e71def0a4203f3cf8a13ed41bb3) - [dxvk] Fix ringbuffer allocator bug - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)

[eeb9e83](https://github.com/netborg-afps/dxvk-low-latency/commit/eeb9e832c0f4c328ce65a071785fd1a81332ca27) - [dxvk] Reduce memory footprint of latency markers - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)

[e554b1b](https://github.com/netborg-afps/dxvk-low-latency/commit/e554b1b9b09ab524f31ce02fe99aae9f99fc7cca) - [dxvk] Optimize DxvkSharedAllocationCache::freeAllocation - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)

[c42092a](https://github.com/netborg-afps/dxvk-low-latency/commit/c42092abe4925a27188c9fe61a9a21b4a038bad1) - [dxvk] Optimize DxvkCsChunkPool - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)

[b81475c](https://github.com/netborg-afps/dxvk-low-latency/commit/b81475c3e3cc68dd4d50a2493ad6047a6d25e09e) - [dxvk] Optimize sync::Fence - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)

[96daf3c](https://github.com/netborg-afps/dxvk-low-latency/commit/96daf3cada90940460dcdc68d8aa5bdb29cfedfa) - [util] Add sync::AtomicSignal based on WaitOnAddress / futex - [Threaded sleep](https://github.com/netborg-afps/dxvk-low-latency/pull/16/)

[5311d42](https://github.com/netborg-afps/dxvk-low-latency/commit/5311d4261a1c8188b5b66faa065ba43d77535174) - [dxvk] Add ThreadedSleep - [Threaded sleep](https://github.com/netborg-afps/dxvk-low-latency/pull/16/)

[6ccd7b4](https://github.com/netborg-afps/dxvk-low-latency/commit/6ccd7b4958364c00137bf57c962fde2679c013af) - [dxvk] Add frame duration measurement for app-thread - [Jitter display](https://github.com/netborg-afps/dxvk-low-latency/pull/17)

[9b85b1e](https://github.com/netborg-afps/dxvk-low-latency/commit/9b85b1e6f41664ad51fcaed31ff75605881367f5) - [dxvk] Add jitter tracking - [Jitter display](https://github.com/netborg-afps/dxvk-low-latency/pull/17)

[07d5b3e](https://github.com/netborg-afps/dxvk-low-latency/commit/07d5b3e45f83c12e3fce27414ddc6fbfcfebb886) - [hud] Change initialization location of latency hud items - [Jitter display](https://github.com/netborg-afps/dxvk-low-latency/pull/17)

[9659672](https://github.com/netborg-afps/dxvk-low-latency/commit/96596727c97d7df016d7d3df87b36fe25afa9532) - [hud] Add jitter hud item - [Jitter display](https://github.com/netborg-afps/dxvk-low-latency/pull/17)

## DXVK-GPLALL 2.6.6-1 (DXVK-GPLAsync-LowLatency 2.6.6-1)

Based on DXVK 2.6.2 and commits from DXVK 2.7, DXVK 2.7.1 and later, DXVK GPLAsync 2.6.2 and DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7.1-[commit 9659672](https://github.com/netborg-afps/dxvk-low-latency/commit/96596727c97d7df016d7d3df87b36fe25afa9532).

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.6.6-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.6.6-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.6.6-1
 - DXVK-GPLALL-MSVC-Windows-SSE2-O1_Oi_Ob3-LTCG 2.6.6-1
 - DXVK-GPLALL-MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64 2.6.6-1
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64 2.6.6-1
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.6.6-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.6.6-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.6.6-1
 - Source Code
 - dxvk.conf

**Release Notes:**

**IMPORTANT:** DXVK-GPLALL 2.6.x version will be maintained for GPUs/drivers that do not have `VK_KHR_maintenance5` and/or `maxPushConstantsSize=256`. Commits from DXVK, DXVK GPLAsync, DXVK Low Latency will be ported to DXVK-GPLALL 2.6.x, if possible. Also, DXVK-GPLALL 2.6.x will be recompiled from time to time, when new compiler versions with significant improvements are out.

Fourth maintenance release of DXVK-GPLALL 2.6.x branch.

**IMPORTANT:** Please refer to [Quick Start Guide](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/dxvk.conf-Options-Guide#quick-start-guide) to achieve the best results on the end-user system.

 - **Significant changes**:
    - `DXVK`: [[dxvk] Throttle resource eviction](https://github.com/doitsujin/dxvk/pull/5499)
      - Improves performance under extreme memory pressure.
    - `DXVK Low Latency`: [Use calibrated device timestamps for each submit](https://github.com/netborg-afps/dxvk/pull/9)
      - Significant precision and smoothness improvements for GPU Drivers that support `VK_EXT_calibrated_timestamps`. **Note**: `VK_EXT_calibrated_timestamps` was used instead of `VK_KHR_calibrated_timestamps` due to larger coverage of devices and drivers.
      - **IMPORTANT**: `timestampValidBits` check can't be implemented, due to DXVK 2.6.x codebase. In order to check, whether GPU has `timestampValidBits = 64`, use Vulkan GPUInfo website, section "Queue Families".  Example - [NVIDIA GeForce GT730M](https://vulkan.gpuinfo.org/displayreport.php?id=45485#queuefamilies).
      - **IMPORTANT**: On devices that do not have `timestampValidBits = 64` (Adreno/Mail/PowerVR etc. mobile GPUs, Intel iGPUs, Intel ARC A GPU Series, possibly more) DXVK-GPLALL will crash applications randomly, if `dxvk.framePace` is set to `dxvk.framePace = "low-latency"` (default value) or `dxvk.framePace = "low-latency-vrr-x"`. In order to use DXVK-GPLALL 2.6.6-1 on such devices set `dxvk.framePace = "max-frame-latency"` or `dxvk.framePace = "min-latency"`.
    - `DXVK Low Latency`: [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)
      - CPU-bound performance improvements.
    - `DXVK Low Latency`: [Threaded sleep](https://github.com/netborg-afps/dxvk-low-latency/pull/16/)
      - Significant smoothness improvements, minor performance and latency improvement.
 - **DXVK-GPLALL changes**:
    - `GCC`: Added `-ffunction-sections`, `-fdata-sections`, `-Wl,--gc-sections` flags.
      - Has the same effect as `/Gw`, `/GF`, `/Gy`, `/OPT:REF,ICF` for `MSVC` - reduces DLLs size and potentially improves performance.
    - `GCC-SSE4.2-O3-LTO-INTEL`: Added `-mbmi`, `-mbmi2`, `-mmovbe` flags.
      - Allows compiler usage of BMI, BMI2 and MOVBE instructions, which improve CPU-bound performance. These instructions are non-AVX part of `x86-64-v3` set and do not change DXVK-GPLALL requirements specified in [Builds Reference Guide](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/Builds-Reference-Guide). 
        - **Note**: `MSVC-AVX2-O1_Oi_Ob3-LTCG-AMD64` build uses all of these instructions as a part of `/arch:AVX2`. `MSVC-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64` build does not use these instructions, due to `/arch:SSE4.2`, and there is no way to specify usage of separate instruction in `MSVC` compiler.
    - `GCC-SSE4.2-O3-LTO-GENERIC`: Added `-mbmi`, `-mmovbe` flags.
      - Allows compiler usage of BMI and MOVBE instructions, which improve CPU-bound performance. These instructions are non-AVX part of `x86-64-v3` set and do not change DXVK-GPLALL requirements specified in [Builds Reference Guide](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/Builds-Reference-Guide). 
        - **Note**: `-mbmi2` flag is not used, in order to avoid performance regression on AMD CPUs up to and including Zen2, due to usage of BMI2 `PDEP/PEXT` instructions.
    - `MSVC`: Changed optimization level from `/O2` to `/O1` with `/Oi`.
      - CPU-bound performance improvements. For DXVK-type workloads (DirectX-to-Vulkan translation layer) on out-of-order CPUs (all x86-64 CPUs) fitting a code segment into the instruction cache is preffered to fastest code. Older CPUs with slower and smaller cache will see the most significant performance improvements.
        - **Note**: For `GCC`, change from `-O3` to `-Os` leads to compilation failure, probably due to alignment issues.
    - `GCC`: Added `-Wno-deprecated` flag to silence not very useful compilation warnings about `-mtune=x86-64` usage.
    - `MSVC`: Set `/Qpar-report:1` and `/Qvec-report:1` flags to decrease compilation logs size.
    - `MSVC` and `MSVC-AVX2-O1_Oi_Ob3-LTCG-AMD64`: Additions of default `MSVC` flags, in order to have an explicit way to change `MSVC` defaults - no functional changes.
    - `Clang`: Added `-fwhole-program-vtables` compiler flag.
      - Requires FullLTO, enables single-implementation devirtualization and virtual constant propagation, improves CPU-bound performance.
    - `GCC/MSVC/Clang`: Added explanatory comments to compiler optimization flags.

Next maintenance releases will have less changes, due to more significant incompatibilities between DXVK 2.6.x and next DXVK versions.

**List of ported and adapted upstream DXVK commits**:

[584041f](https://github.com/doitsujin/dxvk/commit/584041f1422b49da590c5fe9024e9e9ab0180e76) - [util] Add a frame cap for The Evil Within 2

[c774d93](https://github.com/doitsujin/dxvk/commit/c774d93309ae5108f63c0051505c2eef79b00779) - [include] Fix Windows typedefs in native headers

[5c3437c](https://github.com/doitsujin/dxvk/commit/5c3437c354c16b4c8f09eeb13759183d6b0717d1) - [d3d11] Fix surface map flags check

[a26a504](https://github.com/doitsujin/dxvk/commit/a26a504cf5052fb1f1e52f420b9c14bc910554e6) - [d3d11] Add D3D11Device::RegisterDeviceRemovedEvent() stub

[b776f63](https://github.com/doitsujin/dxvk/commit/b776f636cd3cf8c64b8f8267e2fd517955acaa09) - [dxvk] Fix VVL error about vkGetPhysicalDeviceMultisamplePropertiesEXT

[c10c75e](https://github.com/doitsujin/dxvk/commit/c10c75ef36aa8029631d3172b21850325903958c) - [d3d8] Readjust ZBIAS factor

[aa7f779](https://github.com/doitsujin/dxvk/commit/aa7f7792335f0a98e72a1fa570af4cd0f6d5b6e9) - Support for MW:R HMW-Mod

[08925ba](https://github.com/doitsujin/dxvk/commit/08925bae466cce6b9441ca2a142619b94747d782) - Add comment for AMD AGS crash in HMW-Mod

[77d57f2](https://github.com/doitsujin/dxvk/commit/77d57f2dcf3d4df0c3904b3c47bd4d82a966d3a1) - [util] Add infinite warfare / iw7-mod support

[8710c80](https://github.com/doitsujin/dxvk/commit/8710c8079f5a400e51449756fba697f09fd85395) - [dxgi,dxvk] Add support for P010/P016 textures

[a5d2ded](https://github.com/doitsujin/dxvk/commit/a5d2ded433753102ed93cac62531c10f91eb57dd) - [d3d9] Allow cursor clears on hidden HW cursors

[9d5dd98](https://github.com/doitsujin/dxvk/commit/9d5dd98ac79e28ca975abbba64931e1c2ae3a798) - [d3d9] Add a tiny amount of padding to texture mapping data - [[d3d9] Add a tiny amount of padding to texture mapping data](https://github.com/doitsujin/dxvk/pull/5466)

[252bdd8](https://github.com/doitsujin/dxvk/commit/252bdd86c64e22775c2dd9ff0af432ef2501e5ef) - [util] Remove BlazBlue textureMemory workaround - [[d3d9] Add a tiny amount of padding to texture mapping data](https://github.com/doitsujin/dxvk/pull/5466)

[c27ef1c](https://github.com/doitsujin/dxvk/commit/c27ef1c43a93741ec1e8d1dc55b6bcf2444a471f) - [util] Spoof GPU for Sims 3

[fe277ae](https://github.com/doitsujin/dxvk/commit/fe277ae0f9ce39d1b143ed34e5d2ea7bc614d306) - Correct a few native API data types

[eab5145](https://github.com/doitsujin/dxvk/commit/eab514588a1bcd0039f60cc4d0c5b0aa8d5179b9) - [d3d11] Construct D3D11DXGISurface with only ID3D11Resource. - [[d3d11] Implement subresource surface support.](https://github.com/doitsujin/dxvk/pull/5466)

[0bf876e](https://github.com/doitsujin/dxvk/commit/0bf876eb96767b3548aff3b27985f08d819bcd99) - [d3d11] Implement subresource surface support. - [[d3d11] Implement subresource surface support.](https://github.com/doitsujin/dxvk/pull/5466)

[4bbe487](https://github.com/doitsujin/dxvk/commit/4bbe4879496714763c86c15b7875c3fd9333000c) - [util] Fix crash on resolution change in Pirates

[c8d5d8e](https://github.com/doitsujin/dxvk/commit/c8d5d8ea18cee1333ba9e377107633535cb83ff5) - [dxgi] Do not update target frame rate when PRESENT_TEST is set

[aadc4b4](https://github.com/doitsujin/dxvk/commit/aadc4b49804fce1ca404ed5f82136ece2ea4f16c) - meson: Fix glfw dependency request to use correct pkgconfig name

[9f97d4c](https://github.com/doitsujin/dxvk/commit/9f97d4c2336340bcc57b3bd53ae94f49395d824b) - native: Add define for DECLARE_INTERFACE_IID

[31c5433](https://github.com/doitsujin/dxvk/commit/31c543361ef469cedbd0c4f56dc8dcbc8e60c6be) - [dxvk] Throttle resource eviction

[d222d2c](https://github.com/doitsujin/dxvk/commit/d222d2c3354644f2e1db8ee4515f93f7667e2ccf) - [util] Disable direct image mapping for Total War Pharaoh Dynasties

[b02cac8](https://github.com/doitsujin/dxvk/commit/b02cac89fc12c11b33022524678201250624e2c8) - [meta] FIFA regex adjustment

[4357d63](https://github.com/doitsujin/dxvk/commit/4357d6382a9df453752d958e35dc8715241cc306) - [util] Enable zeroMappedMemory for Dawn of War DE

[fae3c43](https://github.com/doitsujin/dxvk/commit/fae3c43607742d1c118fd561ba5f4e9a7bb1540b) - [meta] Expand the W40K DoW DE regex

[6f3a758](https://github.com/doitsujin/dxvk/commit/6f3a758f7982fc51a5ddd41f316aef13c6dd1285) - [util] Enable zeroMappedMemory for Nioh 2

[1ebe643](https://github.com/doitsujin/dxvk/commit/1ebe643cc2a3144e172d2b7762412b0982a48f6c) - [CI] Run steamrt container with --user 1001

[1676dca](https://github.com/doitsujin/dxvk/commit/1676dcaf342a9b13af86c0464ad46235687727a6) - [dxvk] Fix build failure with Clang 22

**List of ported and adapted DXVK Low Latency commits**: 

[9b15fdc](https://github.com/netborg-afps/dxvk/commit/9b15fdc69defa7346c5eca3adfb5d3070046eaeb) - [dxvk] Switch to implicit VRR frame pacing - [Switch to implicit VRR pacing](https://github.com/netborg-afps/dxvk/pull/8/)
  - **Note**: No functional changes compared to [691cab5](https://github.com/netborg-afps/dxvk/pull/8/commits/691cab5a611dfd0949a4ee3a2808f4b38ec44df3)

[075d652](https://github.com/netborg-afps/dxvk/commit/075d6522e654d5653b2bd3818a6452647486c8d9) - [dxvk] Drop the V-Sync requirement for VRR pacing - [Switch to implicit VRR pacing](https://github.com/netborg-afps/dxvk/pull/8/)
  - **Note**: No functional changes compared to [b7e76e6](https://github.com/netborg-afps/dxvk/pull/8/commits/b7e76e6610bd1304213c81084244248ade757e50)

[1a928cd](https://github.com/netborg-afps/dxvk/commit/1a928cd30ffb021edf71b6ba6166cffb432cd3b3) - [dxvk] Disable V-Sync buffer tracking

[cf650d7](https://github.com/netborg-afps/dxvk/commit/cf650d72adcd51e959dfd8fc5b45690b52429003) - [dxvk] Add VK_KHR_calibrated_timestamps - [Use calibrated device timestamps for each submit](https://github.com/netborg-afps/dxvk/pull/9)
  - **Note**: `VK_EXT_calibrated_timestamps` was used instead of `VK_KHR_calibrated_timestamps` due to larger coverage of devices and drivers.

[ae4db00](https://github.com/netborg-afps/dxvk/commit/ae4db001b2d44fb7ed8c35147f8ae7feffbe9ef2) - [dxvk] Improve GPU runtime estimation - [Use calibrated device timestamps for each submit](https://github.com/netborg-afps/dxvk/pull/9)

[177919e](https://github.com/netborg-afps/dxvk/commit/177919e705152102d61aa5e2fef0667c76e4cb31) - [util] Add ringbuffer allocator - [Use calibrated device timestamps for each submit](https://github.com/netborg-afps/dxvk/pull/9)

[b10ff87](https://github.com/netborg-afps/dxvk/commit/b10ff874cb534a8ab7236b3a7226991c883be9f4) - [dxvk] Add query pools to the frame pacer - [Use calibrated device timestamps for each submit](https://github.com/netborg-afps/dxvk/pull/9)

[28a142e](https://github.com/netborg-afps/dxvk/commit/28a142e10ff0a1e7d0885fe25d17d5fb8ea43f88) - [dxvk] Write device timestamp at the end of each submit - [Use calibrated device timestamps for each submit](https://github.com/netborg-afps/dxvk/pull/9)

[76592cf](https://github.com/netborg-afps/dxvk/commit/76592cf6e7fb19f1286e231374fe68d39fef4f2c) - [dxvk] Use device timestamps for frame pacing - [Use calibrated device timestamps for each submit](https://github.com/netborg-afps/dxvk/pull/9)

[96f0acf](https://github.com/netborg-afps/dxvk/commit/96f0acf4969ba95390c6a292a67db523ea39b4da) - [dxvk] Check VK_KHR_calibrated_timestamps support for frame pacing - [Use calibrated device timestamps for each submit](https://github.com/netborg-afps/dxvk/pull/9)
  - **Note**: `VK_EXT_calibrated_timestamps` was used instead of `VK_KHR_calibrated_timestamps` due to larger coverage of devices and drivers.
  - **IMPORTANT**: `timestampValidBits` check can't be implemented, due to DXVK 2.6.x codebase. In order to check, whether GPU has `timestampValidBits = 64`, use Vulkan GPUInfo website, section "Queue Families".  Example - [NVIDIA GeForce GT730M](https://vulkan.gpuinfo.org/displayreport.php?id=45485#queuefamilies)
  - **IMPORTANT**: On devices that do not have `timestampValidBits = 64` (Adreno/Mail/PowerVR etc. mobile GPUs, Intel iGPUs, Intel ARC A GPU Series, possibly more) DXVK-GPLALL will crash applications randomly, if `dxvk.framePace` is set to `dxvk.framePace = "low-latency"` (default value) or `dxvk.framePace = "low-latency-vrr-x"`. In order to use DXVK-GPLALL 2.6.6-1 on such devices set `dxvk.framePace = "max-frame-latency"` or `dxvk.framePace = "min-latency"`.

[55558cb](https://github.com/netborg-afps/dxvk-low-latency/commit/55558cbb321cbea40acc76b242492e6b8cdd12ed) - [dxvk] Fix GPU runtime in GpuProgress

[330afbd](https://github.com/netborg-afps/dxvk-low-latency/commit/330afbdc89f55afbd46e7af4916b0153b82465d2) - [dxvk] Improve robustness to stutters

[40e778a](https://github.com/netborg-afps/dxvk-low-latency/commit/40e778a42b914b204586ac275260f70b0798e92a) - [dxvk] Enable calibrated timestamps only for low-latency modes - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)
  - **IMPORTANT**: This commit makes possible for DXVK-GPLALL to work on devices that do not have `timestampValidBits = 64` (Adreno/Mail/PowerVR etc. mobile GPUs, Intel iGPUs, Intel ARC A GPU Series, possibly more) in `dxvk.framePace = "max-frame-latency"` or `dxvk.framePace = "min-latency"` modes.

[159ff57](https://github.com/netborg-afps/dxvk-low-latency/commit/159ff57d54272e71def0a4203f3cf8a13ed41bb3) - [dxvk] Fix ringbuffer allocator bug - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)

[eeb9e83](https://github.com/netborg-afps/dxvk-low-latency/commit/eeb9e832c0f4c328ce65a071785fd1a81332ca27) - [dxvk] Reduce memory footprint of latency markers - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)

[e554b1b](https://github.com/netborg-afps/dxvk-low-latency/commit/e554b1b9b09ab524f31ce02fe99aae9f99fc7cca) - [dxvk] Optimize DxvkSharedAllocationCache::freeAllocation - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)

[c42092a](https://github.com/netborg-afps/dxvk-low-latency/commit/c42092abe4925a27188c9fe61a9a21b4a038bad1) - [dxvk] Optimize DxvkCsChunkPool - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)

[b81475c](https://github.com/netborg-afps/dxvk-low-latency/commit/b81475c3e3cc68dd4d50a2493ad6047a6d25e09e) - [dxvk] Optimize sync::Fence - [Minor optimizations](https://github.com/netborg-afps/dxvk-low-latency/pull/15)

[96daf3c](https://github.com/netborg-afps/dxvk-low-latency/commit/96daf3cada90940460dcdc68d8aa5bdb29cfedfa) - [util] Add sync::AtomicSignal based on WaitOnAddress / futex - [Threaded sleep](https://github.com/netborg-afps/dxvk-low-latency/pull/16/)

[5311d42](https://github.com/netborg-afps/dxvk-low-latency/commit/5311d4261a1c8188b5b66faa065ba43d77535174) - [dxvk] Add ThreadedSleep - [Threaded sleep](https://github.com/netborg-afps/dxvk-low-latency/pull/16/)

[6ccd7b4](https://github.com/netborg-afps/dxvk-low-latency/commit/6ccd7b4958364c00137bf57c962fde2679c013af) - [dxvk] Add frame duration measurement for app-thread - [Jitter display](https://github.com/netborg-afps/dxvk-low-latency/pull/17)

[9b85b1e](https://github.com/netborg-afps/dxvk-low-latency/commit/9b85b1e6f41664ad51fcaed31ff75605881367f5) - [dxvk] Add jitter tracking - [Jitter display](https://github.com/netborg-afps/dxvk-low-latency/pull/17)

[07d5b3e](https://github.com/netborg-afps/dxvk-low-latency/commit/07d5b3e45f83c12e3fce27414ddc6fbfcfebb886) - [hud] Change initialization location of latency hud items - [Jitter display](https://github.com/netborg-afps/dxvk-low-latency/pull/17)

[9659672](https://github.com/netborg-afps/dxvk-low-latency/commit/96596727c97d7df016d7d3df87b36fe25afa9532) - [hud] Add jitter hud item - [Jitter display](https://github.com/netborg-afps/dxvk-low-latency/pull/17)

## DXVK-GPLALL 2.7.1-2 (DXVK-GPLAsync-LowLatency 2.7.1-2)

Based on DXVK 2.7.1, DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7.1-3.

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.7.1-2
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.7.1-2
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.7.1-2
 - DXVK-GPLALL-MSVC-Windows-SSE2-O2-LTCG 2.7.1-2
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG-AMD64 2.7.1-2
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 2.7.1-2
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.7.1-2
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.7.1-2
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.7.1-2
 - Source Code
 - dxvk.conf

**Release Notes:**

**IMPORTANT:** Please refer to [DXVK-GPLALL Wiki](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/dxvk.conf-Options-Guide#low-latency-frame-pacing-options) for information about changes to the recommended configuration of [Low Latency Frame Pacing Options](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/dxvk.conf-Options-Guide#low-latency-frame-pacing-options).

- Updated DXVK Low Latency to 2.7.1-3.
  - Improvements in DXVK Low Latency are significant enough to bulid a new DXVK-GPLALL release: 
    - [DXVK Low Latency 2.7.1-2 Release Notes](https://github.com/netborg-afps/dxvk-low-latency/releases/tag/low-latency-framepacing-2.7.1-2)
    - [DXVK Low Latency 2.7.1-3 Release Notes](https://github.com/netborg-afps/dxvk-low-latency/releases/tag/low-latency-framepacing-2.7.1-3)
- [GitHub Actions](https://github.com/Digger1955/dxvk-gplasync-lowlatency/actions) infrastructure, which is used to provide releases, updated to GCC 15.2.

## DXVK-GPLALL 2.6.5-1 (DXVK-GPLAsync-LowLatency 2.6.5-1)

Based on DXVK 2.6.2 and commits from DXVK 2.7, DXVK 2.7.1 and later, DXVK GPLAsync 2.6.2 and DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7.1-[commit b7e76e6](https://github.com/netborg-afps/dxvk/pull/8/commits/b7e76e6610bd1304213c81084244248ade757e50).

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.6.5-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.6.5-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.6.5-1
 - DXVK-GPLALL-MSVC-Windows-SSE2-O2-LTCG 2.6.5-1
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG-AMD64 2.6.5-1
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 2.6.5-1
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.6.5-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.6.5-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.6.5-1
 - Source Code
 - dxvk.conf

**Release Notes:**

**IMPORTANT:** DXVK-GPLALL 2.6.x version will be maintained for GPUs/drivers that do not have `VK_KHR_maintenance5` and/or `maxPushConstantsSize=256`. Commits from DXVK, DXVK GPLAsync, DXVK Low Latency will be ported to DXVK-GPLALL 2.6.x, if possible. Also, DXVK-GPLALL 2.6.x will be recompiled from time to time, when new compiler versions with significant improvements are out.

Third maintenance release of DXVK-GPLALL 2.6.x branch.

**IMPORTANT:** Please refer to [DXVK-GPLALL Wiki](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/dxvk.conf-Options-Guide#low-latency-frame-pacing-options) for information about changes to the recommended configuration of [Low Latency Frame Pacing Options](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/dxvk.conf-Options-Guide#low-latency-frame-pacing-options).

 - **Significant changes**:
    - `D3D9`: [[d3d9] Do sequence number tracking for directly mapped buffer](https://github.com/doitsujin/dxvk/pull/5220/) and [Change Buffer mapping strategy](https://github.com/doitsujin/dxvk/pull/5350/). Ported and adapted by [sTc2201](https://github.com/sTc2201/dxvk-gplasync-lowlatency/commits/GPLALL-2.6.5-test-gta4/)
      - Significantly improves performance of GTA IV and other affected applications. Please refer to [DXVK-GPLALL Wiki](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/dxvk.conf-Options-Guide#d3d9cachedwriteonlybuffers-dxvk-gplall-265-and-later---replaces-d3d9cacheddynamicbuffers) for information about changes in `dxvk.conf` options.
    - `D3D11`: [Properly track D3D11 state object lifetime](https://github.com/doitsujin/dxvk/pull/5376/)
      - Significantly improves performance of Bioshock Infinite and other affected applications.
    - `DXVK`: [Update to VK_KHR_present_id2/wait2](https://github.com/doitsujin/dxvk/pull/5352)
      - Frame pacing improvements for newer GPU Drivers on Windows that support `VK_KHR_present_id2` and `VK_KHR_present_wait2` Vulkan extensions, but can't run DXVK 2.7 and later in specific games.
    - `DXVK`: [[dxvk] Optimize load/store ops for single-aspect depth-stencil clears](https://github.com/doitsujin/dxvk/pull/5386)
    - `DXVK`: [Implement border color swizzle](https://github.com/doitsujin/dxvk/pull/5390)
      - **Note:** D3D9-part of [PR#5390 - Implement border color swizzle](https://github.com/doitsujin/dxvk/commit/f618e58bc6abcc99d54faff5cb6d121b37a11a46) was not implemented due to incompatibility with DXVK-GPLALL 2.6.x codebase.

Next maintenance releases will have less changes, due to more significant incompatibilities between DXVK 2.6.x and next DXVK versions.

**List of ported and adapted upstream DXVK commits**:

[71ed2e6](https://github.com/doitsujin/dxvk/commit/71ed2e6d18d6bca010017c4b658c82b6325933a2) - [d3d8/9] Adjust invalid viewport handling - [[d3d8/9] Adjust invalid viewport handling](https://github.com/doitsujin/dxvk/pull/5179)

[07084e1](https://github.com/doitsujin/dxvk/commit/07084e1220f06fc61e2f47ffe742eee1cd7b2a9a) - [d3d9] Only D3D_OK D3DMULTISAMPLE_NONE checks for NULL format - [[d3d8/9] Adjust invalid viewport handling](https://github.com/doitsujin/dxvk/pull/5179)

[87f809d](https://github.com/doitsujin/dxvk/commit/87f809d8a02d1771e52db2b38768c33f57f06b53) - [d3d9] Relax UpdateTexture size validations for single mip textures

[66ac77a](https://github.com/doitsujin/dxvk/commit/66ac77a79b0cf03fa021dd8080de138ed7a140c6) - [d3d9] Clean up cursor logic

[c9feb0d](https://github.com/doitsujin/dxvk/commit/c9feb0d66d9beca72468a4c236ee895a720d9faf) - [d3d9] Advertise multisample NULL format checks - [[d3d9] Advertise multisample NULL format checks](https://github.com/doitsujin/dxvk/pull/5212)

[554b4e1](https://github.com/doitsujin/dxvk/commit/554b4e193efc09d736143aff93c7b1d6f275e1ab) - [d3d8] Log d3d9 bridge exceptions and handle them gracefully - [[d3d9] Advertise multisample NULL format checks](https://github.com/doitsujin/dxvk/pull/5212)

[f963433](https://github.com/doitsujin/dxvk/commit/f96343355fa85b26480ab7e4c0e4af4502fe5e0a) - [util] Rename custom device name for Crazy Machines 3

[7216d72](https://github.com/doitsujin/dxvk/commit/7216d72a9ac61f5903cb43ba95aebb8dc15c6540) - [util] Set custom device name for World of Final Fantasy

[dfa52b6](https://github.com/doitsujin/dxvk/commit/dfa52b6cd879da58f8d2b0535d9de0694cc3882d) - [d3d9] Fast skip DrawIndexedPrimitive(UP) calls with 0 NumVertices

[e37ab16](https://github.com/doitsujin/dxvk/commit/e37ab162f89c7cfb06189548b2f643af17d26042) - [util] Hide nvidia in RaceRoom Racing Experience

[9a80ae6](https://github.com/doitsujin/dxvk/commit/9a80ae60e7d7c5fe5132ff3c2218e807a1e03a85) - [util] Disable direct buffer mapping for Lego Racers 2

[49ab4b9](https://github.com/doitsujin/dxvk/commit/49ab4b9546ddb5948c94d473d754a763ed111232) - [util] Disable direct buffer mapping for Smash Up Derby

[8bd72bb](https://github.com/doitsujin/dxvk/commit/8bd72bb2be83d2974c097cfa978b0aade474769d) - [d3d9] Relax lock dimension checks on SYSTEMMEM surfaces

[5819a1a](https://github.com/doitsujin/dxvk/commit/5819a1a5e5a3a83a424f2e5b1fcb8192dcc8993a) - [util] Correct naming of scaleDref option in example config

[43db11f](https://github.com/doitsujin/dxvk/commit/43db11fb55ae5c1dcca036dca0ad16bdaac7fe58) - [d3d9] Lock the device when applying or capturing state blocks - [[d3d8/9] State block refactoring and fixes](https://github.com/doitsujin/dxvk/pull/5223)

[49d928f](https://github.com/doitsujin/dxvk/commit/49d928f5e7551691ba3c6413769e0c6e5e795109) - [d3d8] Refactor d3d8 state blocks - [[d3d8/9] State block refactoring and fixes](https://github.com/doitsujin/dxvk/pull/5223)

[55ca713](https://github.com/doitsujin/dxvk/commit/55ca713b36f02dcab391df3f847d8713e6150d3e) - [d3d8/9] Validate state block types on creation - [[d3d8/9] State block refactoring and fixes](https://github.com/doitsujin/dxvk/pull/5223)

[53eee4b](https://github.com/doitsujin/dxvk/commit/53eee4b7cf811f21c1cdee7022c8e1b5ba4eefcc) - [util] Splinter a Steam profile for Pandora Tomorrow

[b3da810](https://github.com/doitsujin/dxvk/commit/b3da810451d07e5c9e7f2c7a09932755d5eef516) - [util] Enable memoryTrackTest for Blitzkrieg 2

[f33133a](https://github.com/doitsujin/dxvk/commit/f33133ac3c3fb983b1b4f69fae9b7ffb41060542) - [util] Disable counting losables for Core Awaken series & Mine Dungeon 2

[2f93097](https://github.com/doitsujin/dxvk/commit/2f9309786e2565ad8a56197627c6c5a408c16c0e) - [dxgi] Return S_OK from DxgiSwapChain::SetRotation() for identity rotation.

[faae3ed](https://github.com/doitsujin/dxvk/commit/faae3ed1246b3d1daa035bc3f38507062f427fb4) - [wsi] Introduce separate methods to save and restore window state

[e5ca79b](https://github.com/doitsujin/dxvk/commit/e5ca79b0099a1a418760972bb55fa6d5f1fd188a) - [dxgi] Update saved window state on ResizeTarget

[eb1e375](https://github.com/doitsujin/dxvk/commit/eb1e3757dbd6ba94188208c5d26234606716633b) - [util] Fix D3DKMT_DESTROYDCFROMMEMORY hDc member name - [[util] Link with gdi32 before dxgi and link D3DKMT functions directly on Win32 platform](https://github.com/doitsujin/dxvk/pull/5272)

[f5ad1aa](https://github.com/doitsujin/dxvk/commit/f5ad1aaf5efccc70113b10f29689281f31cfff19) - [util] Move initializers out of D3DKMT_DESTROYDCFROMMEMORY - [[util] Link with gdi32 before dxgi and link D3DKMT functions directly on Win32 platform](https://github.com/doitsujin/dxvk/pull/5272)

[847f7fd](https://github.com/doitsujin/dxvk/commit/847f7fdbe86cabc0b599c6beadb9dd8f39eb4318) - [d3d11] Link with gdi32 before dxgi - [[util] Link with gdi32 before dxgi and link D3DKMT functions directly on Win32 platform](https://github.com/doitsujin/dxvk/pull/5272)

[0ad714f](https://github.com/doitsujin/dxvk/commit/0ad714f7d46cba6c3724e083375250b37608581f) - [util] Import D3DKMT functions directly - [[util] Link with gdi32 before dxgi and link D3DKMT functions directly on Win32 platform](https://github.com/doitsujin/dxvk/pull/5272)

[66ad437](https://github.com/doitsujin/dxvk/commit/66ad437d7bc6dfeabaf63e7fbe460539fe2c1a51) - [util] enable zeroMappedMemory for Ridge Racer Unbounded

[47b4817](https://github.com/sTc2201/dxvk-gplasync-lowlatency/commit/47b4817cce409b7d4b82da4b67c2cc73bd9636f0) - [[d3d9] Do sequence number tracking for directly mapped buffer](https://github.com/doitsujin/dxvk/pull/5220/) - Ported and adapted by [sTc2201](https://github.com/sTc2201/dxvk-gplasync-lowlatency/commits/GPLALL-2.6.5-test-gta4/)

[4463b5e](https://github.com/doitsujin/dxvk/commit/4463b5e68a949bc84c6f4e0dc6f20177f0e2fa38) - [d3d8] General casting and init cleanup - [[d3d8] ZBIAS factor adjustment and general cleanup](https://github.com/doitsujin/dxvk/pull/5312)

[2cb1816](https://github.com/doitsujin/dxvk/commit/2cb1816f7b2bd8ba2df2f1d08108193706b2ba1a) - [d3d8] ZBIAS factor adjustment - [[d3d8] ZBIAS factor adjustment and general cleanup](https://github.com/doitsujin/dxvk/pull/5312)

[1925f04](https://github.com/doitsujin/dxvk/commit/1925f04435062fa64689e782b481275227914820) - [d3d9] Disable depth bounds test if min > max

[f0abc47](https://github.com/doitsujin/dxvk/commit/f0abc47a00d94f6bf1079427fe6542ac533e8b8c) - [include] Update Vulkan headers - [Update to VK_KHR_present_id2/wait2](https://github.com/doitsujin/dxvk/pull/5352)

[492afc5](https://github.com/doitsujin/dxvk/commit/492afc5c66c546961b7b38fc6dc453515ada275c) - [dxvk] Enable VK_KHR_present_id2 and VK_KHR_present_wait2 if supported - [Update to VK_KHR_present_id2/wait2](https://github.com/doitsujin/dxvk/pull/5352)

[39863ab](https://github.com/doitsujin/dxvk/commit/39863aba15030e94e83dee8e902c07d9e12d69b0) - [dxvk] Use present_wait2 and present_id2 functionality if present - [Update to VK_KHR_present_id2/wait2](https://github.com/doitsujin/dxvk/pull/5352)

[df15de2](https://github.com/doitsujin/dxvk/commit/df15de2a47089d823415b923828c4d9fd85e48d9) - [dxvk] Enable KHR_surface_maintenance1 instance extension - [Update to VK_KHR_present_id2/wait2](https://github.com/doitsujin/dxvk/pull/5352)

[50e4f92](https://github.com/doitsujin/dxvk/commit/50e4f92aa7e771d40c2a55a8f6d6618b173f588d) - [dxvk] Enable KHR_swapchain_maintenance1 if supported - [Update to VK_KHR_present_id2/wait2](https://github.com/doitsujin/dxvk/pull/5352)

[8b2f6b9](https://github.com/doitsujin/dxvk/commit/8b2f6b9a649f5a44bfeea83033ea9bdf8c8fa3ac) - [meta] Update Vulkan profile - [Update to VK_KHR_present_id2/wait2](https://github.com/doitsujin/dxvk/pull/5352)

[7e1573d](https://github.com/sTc2201/dxvk-gplasync-lowlatency/commit/7e1573d0991f4144511b157ca54a22f4aa11885b) - [Change Buffer mapping strategy](https://github.com/doitsujin/dxvk/pull/5350/) - Ported and adapted by [sTc2201](https://github.com/sTc2201/dxvk-gplasync-lowlatency/commits/GPLALL-2.6.5-test-gta4/)

[7ec502f](https://github.com/sTc2201/dxvk-gplasync-lowlatency/commit/7ec502f4b6ea62211d4b9872f70a2068bbb27383) - [Change Buffer mapping strategy](https://github.com/doitsujin/dxvk/pull/5350/) - Ported and adapted by [sTc2201](https://github.com/sTc2201/dxvk-gplasync-lowlatency/commits/GPLALL-2.6.5-test-gta4/)

[a0358f8](https://github.com/doitsujin/dxvk/commit/a0358f8589b03acdc955b856d8959fd4c6b60a3a) - [util] Remove unnecessary configs - [Change Buffer mapping strategy](https://github.com/doitsujin/dxvk/pull/5350/)

[3972f88](https://github.com/doitsujin/dxvk/commit/3972f883151a67d5da268b4b744672117bec2119) - [d3d9] Ignore buffer lock range for static D3DPOOL_DEFAULT buffers - [Change Buffer mapping strategy](https://github.com/doitsujin/dxvk/pull/5350/)

[32b79cd](https://github.com/doitsujin/dxvk/commit/32b79cd69084c19d7057f327c70638e09bc43392) - [dxvk] Fix external fence validation error

[1855e5e](https://github.com/doitsujin/dxvk/commit/1855e5e5209abdac3f5d33a1fc50981f6ae709f4) - [d3d9] Add ID3D9VkExtInterface

[0118eaf](https://github.com/doitsujin/dxvk/commit/0118eaff27d0d9637e4f4b53e114cdab381b480c) - [d3d9] Deprecate ID3D9VkExtSwapchain::UnlockAdditionalFormats

[c926f7f](https://github.com/doitsujin/dxvk/commit/c926f7f1a458d6718ddcaaeb023836e051b27574) - [d3d8] Refactor d3d9 includes

[6cec53d](https://github.com/doitsujin/dxvk/commit/6cec53d975a79ababe4b8965ce04e7b96903dd1b) - [util] Remove redundant cachedWriteOnlyBuffers config options

[b51ae83](https://github.com/doitsujin/dxvk/commit/b51ae838133e7d2d052422bbfbd5106032fef704) - [util] Support bool operator for com pointers - [Properly track D3D11 state object lifetime](https://github.com/doitsujin/dxvk/pull/5376/)

[9058367](https://github.com/doitsujin/dxvk/commit/9058367af8e318c021918d45e6f81002777876ee) - [d3d11] Initialize context after state objects - [Properly track D3D11 state object lifetime](https://github.com/doitsujin/dxvk/pull/5376/)

[c767530](https://github.com/doitsujin/dxvk/commit/c767530b8569626cc8760f64532721974a34953b) - [d3d11] Privately reference state objects - [Properly track D3D11 state object lifetime](https://github.com/doitsujin/dxvk/pull/5376/)

[5c68150](https://github.com/doitsujin/dxvk/commit/5c68150ff75e2f3d44fd3695d8efa6f738d56b0c) - [d3d11] Destroy state objects at the end of their lifetime - [Properly track D3D11 state object lifetime](https://github.com/doitsujin/dxvk/pull/5376/)

[21eb344](https://github.com/doitsujin/dxvk/commit/21eb344f2fd38a2e999706bcdcb0b3cc38cfd752) - [d3d9] Activate focus window when creating fullscreen device

[89212a3](https://github.com/doitsujin/dxvk/commit/89212a3890ec41f5c8f84337e4f2eeabbd45d726) - [dxvk] Optimize load/store ops for single-aspect depth-stencil clears - [[dxvk] Optimize load/store ops for single-aspect depth-stencil clears](https://github.com/doitsujin/dxvk/pull/5386)

[0f76f9a](https://github.com/doitsujin/dxvk/commit/0f76f9a62f164dd311679953694dead671fed07f) - [dxvk] Clamp implicit scissor to viewport area - [[dxvk] Optimize load/store ops for single-aspect depth-stencil clears](https://github.com/doitsujin/dxvk/pull/5386)

[8b7b609](https://github.com/doitsujin/dxvk/commit/8b7b609cb0a5fd8ed96b6393b8079a7d060cbf94) - [dxvk] Adjust render area based on used scissor rects - [[dxvk] Optimize load/store ops for single-aspect depth-stencil clears](https://github.com/doitsujin/dxvk/pull/5386)

[900779d](https://github.com/doitsujin/dxvk/commit/900779d8eb0eed701fd7b5b610f46666dd7c106e) - [dxvk] Also use secondaries for single color attachment passes - [[dxvk] Optimize load/store ops for single-aspect depth-stencil clears](https://github.com/doitsujin/dxvk/pull/5386)

[29fe1cd](https://github.com/doitsujin/dxvk/commit/29fe1cd3f0da7769b5090744a546a917ba788815) - [dxvk] Fix render area calculation for clears

[7e42357](https://github.com/doitsujin/dxvk/commit/7e423575bb45e9210d82bcec8913417506d143d7) - [dxvk] Enable VK_EXT_border_color_swizzle if supported - [Implement border color swizzle](https://github.com/doitsujin/dxvk/pull/5390)

[5ff9b05](https://github.com/doitsujin/dxvk/commit/5ff9b05baa64d492f2032764ead8878bc102c2c0) - [dxvk] Add view info to sampler fields - [Implement border color swizzle](https://github.com/doitsujin/dxvk/pull/5390)

[12cc324](https://github.com/doitsujin/dxvk/commit/12cc324ee49037b74d2bded0e0c10b4c203ec36a) - [dxvk] Implement border color swizzle - [Implement border color swizzle](https://github.com/doitsujin/dxvk/pull/5390)

[777730d](https://github.com/doitsujin/dxvk/commit/777730dff3d42bed2a25e16fc8fd8b8bc2dce469) - [dxvk] Always use view swizzle for swizzled border colors

[b650fae](https://github.com/doitsujin/dxvk/commit/b650faef2604bbb55c769ed5cb0dbff9a5e449fb) - [d3d9] Bump allowed amount of staging/discard memory in flight

**List of ported and adapted DXVK Low Latency commits**: 

[d75b504](https://github.com/netborg-afps/dxvk/commit/d75b504ec1949f4ba67855b5adb365e7629eb62f) - [dxvk] Refactor frame sync for frame pacing

[691cab5](https://github.com/netborg-afps/dxvk/pull/8/commits/691cab5a611dfd0949a4ee3a2808f4b38ec44df3) - [dxvk] Switch to implicit VRR frame pacing - [Switch to implicit VRR pacing](https://github.com/netborg-afps/dxvk/pull/8/)

[b7e76e6](https://github.com/netborg-afps/dxvk/pull/8/commits/b7e76e6610bd1304213c81084244248ade757e50) - [dxvk] Drop the V-Sync requirement for VRR pacing - [Switch to implicit VRR pacing](https://github.com/netborg-afps/dxvk/pull/8/)

## DXVK-GPLALL 2.7.1-1 (DXVK-GPLAsync-LowLatency 2.7.1-1)

Based on DXVK 2.7.1, DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7.1.

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.7.1-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.7.1-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.7.1-1
 - DXVK-GPLALL-MSVC-Windows-SSE2-O2-LTCG 2.7.1-1
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG-AMD64 2.7.1-1
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 2.7.1-1
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.7.1-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.7.1-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.7.1-1
 - Source Code
 - dxvk.conf

**Release Notes:**

- Reverted [upstream DXVK 2.7 change](https://github.com/doitsujin/dxvk/releases/tag/v2.7) which removes state cache starting from DXVK 2.7. Author - [Laitinlok](https://github.com/Digger1955/dxvk-gplasync-lowlatency/pull/46).
  - Upstream DXVK state cache and DXVK GPLAsync state cache fixes for Async and GPL were ported in full, including options controls in `dxvk.conf` and environment variables. 
    - State cache would be useful when used with Async without GPL to reduce stuttering in cases where shaders aren't compiling fast enough without GPL. Having state cache enabled should improve frame pacing which might benefit the latency of the application.

## DXVK-GPLALL 2.6.4-1 (DXVK-GPLAsync-LowLatency 2.6.4-1)

Based on DXVK 2.6.2 and commits from DXVK 2.7, DXVK 2.7.1, DXVK GPLAsync 2.6.2 and DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7.1-[commit d9d9c8f](https://github.com/netborg-afps/dxvk/commit/d9d9c8fea3750648a7810d0904c4b47bf5445a8e)

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.6.4-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.6.4-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.6.4-1
 - DXVK-GPLALL-MSVC-Windows-SSE2-O2-LTCG 2.6.4-1
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG-AMD64 2.6.4-1
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 2.6.4-1
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.6.4-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.6.4-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.6.4-1
 - Source Code
 - dxvk.conf

**Release Notes:**

**IMPORTANT:** DXVK-GPLALL 2.6.x version will be maintained for GPUs/drivers that do not have `VK_KHR_maintenance5` and/or `maxPushConstantsSize=256`. Commits from DXVK, DXVK GPLAsync and DXVK Low Latency will be ported to DXVK-GPLALL 2.6.x, if possible. Also, DXVK-GPLALL 2.6.x will be recompiled from time to time, when new compiler versions with significant improvements are out.

Second maintenance release of DXVK-GPLALL 2.6.x branch. Next maintenance releases will have less changes, due to more significant incompatibilities between DXVK 2.6.x and next DXVK versions.

**List of ported and adapted upstream DXVK commits**:

[3265e4a](https://github.com/doitsujin/dxvk/commit/3265e4aa43b9d3893c82b6157fafb7fa45388cb9) - [util] Remove Crysis 3 vendor override

[070a0a6](https://github.com/doitsujin/dxvk/commit/070a0a668135dc308a30d7f5f3c53df0f11551d0) - [d3d9] Adjust texture memory reporting - [d3d8/9] [Assorted fixes and nits](https://github.com/doitsujin/dxvk/pull/5114)

[9738d6c](https://github.com/doitsujin/dxvk/commit/9738d6c3f504ea19cf169ea561d44c1250fd48aa) - [util] Atempt to align most config profiles - [d3d8/9] [Assorted fixes and nits](https://github.com/doitsujin/dxvk/pull/5114)

[1b213e8](https://github.com/doitsujin/dxvk/commit/1b213e8eb24f61c3e7628631bfb0f66df5f3ccb9) - [d3d9] Adjust DrawRect/TriPatch returns - [d3d8/9] [Assorted fixes and nits](https://github.com/doitsujin/dxvk/pull/5114)

[5743ae9](https://github.com/doitsujin/dxvk/commit/5743ae96b4ff422fed8ae60855b2435e4f156084) - [d3d9] Silence GetPresentStats warn loggers - [d3d8/9] [Assorted fixes and nits](https://github.com/doitsujin/dxvk/pull/5114)

[842b812](https://github.com/doitsujin/dxvk/commit/842b8128ac95f763b2096a0a784c08143fd67803) - [util] Add a custom device ID for Comanche 4 - [d3d8/9] [Assorted fixes and nits](https://github.com/doitsujin/dxvk/pull/5114)

[07f0d8e](https://github.com/doitsujin/dxvk/commit/07f0d8ebab18033cbcf1aa973256d30edc3efa83) - [d3d9] Validate present parameters on calls to ResetEx - [d3d9] [Fix several Wine 9Ex tests](https://github.com/doitsujin/dxvk/pull/5103)

[65f9c3e](https://github.com/doitsujin/dxvk/commit/65f9c3e3428ff203e5fcd67db5f6589ce2637f18) - [d3d9] Validate SetMaximumFrameLatency MaxLatency values - [d3d9] [Fix several Wine 9Ex tests](https://github.com/doitsujin/dxvk/pull/5103)

[df0f17c](https://github.com/doitsujin/dxvk/commit/df0f17c4f073fc7aa4835d552c98e58bcf0c4f1b) - [d3d9] Don't allow D3DPOOL_MANAGED use on extended devices - [d3d9] [Fix several Wine 9Ex tests](https://github.com/doitsujin/dxvk/pull/5103)

[0286e99](https://github.com/doitsujin/dxvk/commit/0286e994ee329c6a3b67d75e6f71d360984741fa) - [d3d9] Validate shader constant register count - [d3d9] [Fix several Wine 9Ex tests](https://github.com/doitsujin/dxvk/pull/5103)

[61eec75](https://github.com/doitsujin/dxvk/commit/61eec75325947d3c867ff5ad7893a34c45ca9c8a) - [d3d9] Add a modeCountCompatibility config option - [d3d9] [Add a modeCountCompatibility config option](https://github.com/doitsujin/dxvk/pull/4998)

[2476135](https://github.com/doitsujin/dxvk/commit/247613563d4fdcafa40033543b5a57475538dbaa) - [util] Add modeCountCompatibility for the first 2 AquaNox games - [d3d9] [Add a modeCountCompatibility config option](https://github.com/doitsujin/dxvk/pull/4998)

[08c98f6](https://github.com/doitsujin/dxvk/commit/08c98f6145f88e56bf816e64a49a4165b2db9940) - [d3d11] Slience video related log spam in Overcooked AYCE

[15dd702](https://github.com/doitsujin/dxvk/commit/15dd7028c26444ac08cdfc2816696e0f13579791) - [d3d9] Add some missing texture validation - [d3d9] [Texture creation cleanup + missing D3D9Ex texture creation validations](https://github.com/doitsujin/dxvk/pull/5111)

[e915668](https://github.com/doitsujin/dxvk/commit/e9156681fd02fbea7806dbbad181f5c64b51514e) - [d3d9] Don't add RT usage for every offscreen surface - [d3d9] [Texture creation cleanup + missing D3D9Ex texture creation validations](https://github.com/doitsujin/dxvk/pull/5111)

[835e98c](https://github.com/doitsujin/dxvk/commit/835e98cf27d39fcff3cafa6bcddd53cb8a771389) - [d3d9] Improve naming in StretchRect - [d3d9] [Texture creation cleanup + missing D3D9Ex texture creation validations](https://github.com/doitsujin/dxvk/pull/5111)

[c3125fe](https://github.com/doitsujin/dxvk/commit/c3125fe454c3f29bca150decbb07565687c86c28) - [util] Hide Nvidia in Fallout New Vegas

[5ef9412](https://github.com/doitsujin/dxvk/commit/5ef9412cc889a503ae838551ee69c194edd2c726) - [util] Cap Witcher 1 at 300 fps

[9f39fef](https://github.com/doitsujin/dxvk/commit/9f39fef2c65142868afb68e41b238655a4a84bbf) - [util] Cap Guilty Gear at 60 fps

[3425b1c](https://github.com/doitsujin/dxvk/commit/3425b1c51b3dd45b9b27457a263b5415c30fe252) - [util] Add a frame rate cap for Psi-Ops

[2014db4](https://github.com/doitsujin/dxvk/commit/2014db4c181b6af2cf6539dfb3faf768eee02df5) - [d3d9] Allow using StretchRect for simple copies on 9Ex devices - [v.2.6.x Backport: TF2 fixes](https://github.com/doitsujin/dxvk/pull/5146)

[8ec25ef](https://github.com/doitsujin/dxvk/commit/8ec25ef8ad5b5856ecfc8c531772a216b057401c) - [d3d9] Properly set alpha test dirty flag when changing RT - [v.2.6.x Backport: TF2 fixes](https://github.com/doitsujin/dxvk/pull/5146)

[120fa71](https://github.com/doitsujin/dxvk/commit/120fa71fada4b70008b8d6476b6e9e82bf901ffc) - [d3d9] Address several d3d9Ex specific behaviors - [[d3d9] Additional d3d9Ex Wine test fixes](https://github.com/doitsujin/dxvk/pull/5146)

[bb2a46c](https://github.com/doitsujin/dxvk/commit/bb2a46c6e744ca05a955c6caf5a97a8cbefdc7fe) - [d3d9] Restrict ATI2 format use - [[d3d9] Additional d3d9Ex Wine test fixes](https://github.com/doitsujin/dxvk/pull/5146)

[097c1a5](https://github.com/doitsujin/dxvk/commit/097c1a5ad27d08ea435ddc6bf39ed4e3d8238bd4) - [d3d8] Don't ref D3D9 state blocks in D3D8Device::CreateStateBlock - [[d3d8] Top Spin fixes](https://github.com/doitsujin/dxvk/pull/5155)

[3485312](https://github.com/doitsujin/dxvk/commit/348531223bcd6134c0d0b88e395876dc27463f86) - [util] Enforce legacy DISCARD behavior for Top Spin - [[d3d8] Top Spin fixes](https://github.com/doitsujin/dxvk/pull/5155)

[d0c3cde](https://github.com/doitsujin/dxvk/commit/d0c3cdee4eca229074a9708a2ed8b3ac32d4c6c3) - [d3d9] Handle setting/getting texture palettes - [[d3d9] Handling more state-related setters/getters](https://github.com/doitsujin/dxvk/pull/5153)

[ba88d0c](https://github.com/doitsujin/dxvk/commit/ba88d0cd1c71dcffa9352d15c9c4fc69e1e25b50) - [d3d9] Handle setting/getting NPatchMode - [[d3d9] Handling more state-related setters/getters](https://github.com/doitsujin/dxvk/pull/5153)

[dee6649](https://github.com/doitsujin/dxvk/commit/dee664963a1c640def119ee397353e5d79358fd2) - [d3d9] Return 0 on calls to GetGPUThreadPriority - [[d3d9] Handling more state-related setters/getters](https://github.com/doitsujin/dxvk/pull/5153)

[46488ce](https://github.com/doitsujin/dxvk/commit/46488ce22c9b0d6839b6c88dbf12528fcae16be9) - [d3d8] Use Set/GetNPatchMode for D3DRS_PATCHSEGMENTS - [[d3d9] Handling more state-related setters/getters](https://github.com/doitsujin/dxvk/pull/5153)

[448fd8f](https://github.com/doitsujin/dxvk/commit/448fd8fa081e14b2241c723e9226e61c8899f0a6) - [util] Track memory use for Alone in the Dark

[bcb0abd](https://github.com/doitsujin/dxvk/commit/bcb0abde99af4c86b9662309b40f6d6e98b72cae) - [util] Set cachedDynamicResources for Everybody's Gone to the Rapture

[1e1551e](https://github.com/doitsujin/dxvk/commit/1e1551e562abf4195bdac73bd9dfcf0011381caa) - [d3d9] Fix crash in GetVulkanImageInfo for SYSMEM or NULL textures

[84c233b](https://github.com/doitsujin/dxvk/commit/84c233b6c7e0d845e81f00c7fb89c2325691488e) - [d3d9] Validate the cursor bitmap against adapter mode dimensions - [[d3d8/9] Yet another motley crew of fixes](https://github.com/doitsujin/dxvk/pull/5164)

[fdf0d9d](https://github.com/doitsujin/dxvk/commit/fdf0d9d4fd97a1fc750097dd6e8d6665d46ad556) - [d3d8] Consolidate the present param validations - [[d3d8/9] Yet another motley crew of fixes](https://github.com/doitsujin/dxvk/pull/5164)

[97b220d](https://github.com/doitsujin/dxvk/commit/97b220d91753d7a5532268cc30b225acc8fe1d2b) - [d3d9] Allow the creation of D3DDEVTYPE_REF devices - [[d3d8/9] Yet another motley crew of fixes](https://github.com/doitsujin/dxvk/pull/5164)

[f0b9a1c](https://github.com/doitsujin/dxvk/commit/f0b9a1c1ef88cc691dd40c9888fd0fd73e059cfd) - [util] Add a cautionary note on samplerAnisotropy - [[d3d8/9] Yet another motley crew of fixes](https://github.com/doitsujin/dxvk/pull/5164)

[5bf84f3](https://github.com/doitsujin/dxvk/commit/5bf84f39ee4e9947946ace28153f70a143378700) - [d3d9] Bring back allowDiscard hack - [[d3d9] Bring back allowDiscard hack](https://github.com/doitsujin/dxvk/pull/5159)

[5621bd0](https://github.com/doitsujin/dxvk/commit/5621bd01c191cee459130d664ac2f2b2baea9580) - [util] Disable allowDiscard for Scarface - [[d3d9] Bring back allowDiscard hack](https://github.com/doitsujin/dxvk/pull/5159)

[1ed752a](https://github.com/doitsujin/dxvk/commit/1ed752a19e5bc57a4a6a4a42cb1fb768adb76dde) - [util] Fix annoying config warning

[5346de7](https://github.com/doitsujin/dxvk/commit/5346de72a9d850e48637f57aea64275cf0d82341) - [dxvk] Flush overlapping clears in clearImageView

[ac59b1d](https://github.com/doitsujin/dxvk/commit/ac59b1d3ee49d9e40512fa2504b29fbae55ba877) - [dxvk] Consider inactive render pass when clearing image views

[6450041](https://github.com/doitsujin/dxvk/commit/6450041b7ae949ee63ab75cc4b20131e2170eb6c) - [util] Add a frame cap for HoAE

[465b5b7](https://github.com/doitsujin/dxvk/commit/465b5b7e83bae26a0112d73b38c7294afbd3b010) - [util] Enable dummy composition for Anno 117

**List of ported and adapted DXVK Low Latency commits**: 

[32d1d41](https://github.com/netborg-afps/dxvk/commit/32d1d41fd8a1cc6e33749f5a71db4d8aa7849586) - [dxvk] Add GpuProgress to track GPU submits in realtime to improve low-latency frame pacing - [Tracking GPU progress in real-time](https://github.com/netborg-afps/dxvk/pull/5)

[5aa86b4](https://github.com/netborg-afps/dxvk/commit/5aa86b47852235f24aad6205b235e4e8af750511) - [dxvk] Integrate GpuProgress into FramePacer - [Tracking GPU progress in real-time](https://github.com/netborg-afps/dxvk/pull/5)

[c8c26f9](https://github.com/netborg-afps/dxvk/commit/c8c26f9afdf37c6a6fd64755bed41354159d385c) - [dxvk] Store firstFrameId for frame pacing - [Tracking GPU progress in real-time](https://github.com/netborg-afps/dxvk/pull/5)

[ec04dc0](https://github.com/netborg-afps/dxvk/commit/ec04dc09ce30ec2c16334d967944eb30f57fea73) - [dxvk] Integrate GpuProgress into low-latency frame pacing - [Tracking GPU progress in real-time](https://github.com/netborg-afps/dxvk/pull/5)

[d56ed70](https://github.com/netborg-afps/dxvk/commit/d56ed7051c94c9e9f4e0b85bc9576f0a076c4fc9) - [dxvk] Change outlier detection for low-latency frame pacing - [Tracking GPU progress in real-time](https://github.com/netborg-afps/dxvk/pull/5)

[a3503cc](https://github.com/netborg-afps/dxvk/commit/a3503cc67b9dd48674bbd005cd69a4dff781b417) - [dxvk] Revert to calling vkWaitForPresentKHR only with V-Sync on

[d9d9c8f](https://github.com/netborg-afps/dxvk/commit/d9d9c8fea3750648a7810d0904c4b47bf5445a8e) - [hud] Remove presentlatency

## DXVK-GPLALL 2.7-3 (DXVK-GPLAsync-LowLatency 2.7-3)

Based on DXVK 2.7, DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7-[commit cd329aa](https://github.com/netborg-afps/dxvk/commit/cd329aab98d9f109d7d5c5be7dbc9029e9eb2247).

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.7-3
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.7-3
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.7-3
 - DXVK-GPLALL-MSVC-Windows-SSE2-O2-LTCG 2.7-3
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG-AMD64 2.7-3
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 2.7-3
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.7-3
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.7-3
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.7-3
 - Source Code
 - dxvk.conf

**Release Notes:**

- Reverted [upstream DXVK 2.7 change](https://github.com/doitsujin/dxvk/releases/tag/v2.7) which removes state cache starting from DXVK 2.7. Author - [Laitinlok](https://github.com/Digger1955/dxvk-gplasync-lowlatency/pull/29).
  - Upstream DXVK state cache and DXVK GPLAsync state cache fixes for Async and GPL were ported in full, including options controls in `dxvk.conf` and environment variables. 
    - State cache would be useful when used with Async without GPL to reduce stuttering in cases where shaders aren't compiling fast enough without GPL. Having state cache enabled should improve frame pacing which might benefit the latency of the application.

- Enabled additional optimization (`/Qpar`) for MSVC SSE2-optimized (`/arch:SSE2`) builds of DXVK-GPLALL to futher increase performance in CPU-bound situations, speed ​​up shader compilation. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Note: `/Qpar-report:2` and `/Qvec-report:2` for MSVC builds are enabled for logging purposes and do not affect runtime performance in any way.

## DXVK-GPLALL 2.6.3-1 (DXVK-GPLAsync-LowLatency 2.6.3-1)

Based on DXVK 2.6.2 and commits from DXVK 2.7, DXVK GPLAsync 2.6.2 and DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7-[commit cd329aa](https://github.com/netborg-afps/dxvk/commit/cd329aab98d9f109d7d5c5be7dbc9029e9eb2247).

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.6.3-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.6.3-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.6.3-1
 - DXVK-GPLALL-MSVC-Windows-SSE2-O2-LTCG 2.6.3-1
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG-AMD64 2.6.3-1
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 2.6.3-1
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.6.3-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.6.3-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.6.3-1
 - Source Code
 - dxvk.conf

**Release Notes:**

**IMPORTANT:** DXVK-GPLALL 2.6.x version will be maintained for GPUs/drivers that do not have `VK_KHR_maintenance5` and/or `maxPushConstantsSize=256`. Commits from DXVK, DXVK GPLAsync and DXVK Low Latency will be ported to DXVK-GPLALL 2.6.x, if possible. Also, DXVK-GPLALL 2.6.x will be recompiled from time to time, when new compiler versions with significant improvements are out.

First maintenance release of DXVK-GPLALL 2.6.x branch. Next maintenance releases will have less changes, due to more significant incompatibilities between DXVK 2.6.x and next DXVK versions.

- Enabled additional optimization (`/Qpar`) for MSVC SSE2-optimized (`/arch:SSE2`) builds of DXVK-GPLALL to futher increase performance in CPU-bound situations, speed ​​up shader compilation. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Note: `/Qpar-report:2` and `/Qvec-report:2` for MSVC builds are enabled for logging purposes and do not affect runtime performance in any way.

**List of ported and adapted upstream DXVK commits**:
  - Note: The most significant and important change is [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989) PR with all fixes for it and defragmentation for Intel Battlemage GPUs

[9afa095](https://github.com/doitsujin/dxvk/commit/9afa095c1212335bceaf5f82eaa7eb4d3863af72) - [d3d9] Fix GetAvailableTextureMem

[06e5081](https://github.com/doitsujin/dxvk/commit/06e5081f32d26abba50f6590af6f5271fceb7a05) - [d3d9] Clarify vendor hack support

[f4e67e5](https://github.com/doitsujin/dxvk/commit/f4e67e53611dc72c39f5a29ac5a7af368d4db720) - [d3d9] Don't change offset when skipping binding null VB

[fe6a45e](https://github.com/doitsujin/dxvk/commit/fe6a45e43fe7dbd24b4626dac32cd9fa6cf6e7fe) - [d3d9] Only show unsupported vendor hack warnings once

[0038671](https://github.com/doitsujin/dxvk/commit/0038671753f083d03a152a2da6250f48cac42a6b) - [dxvk] Fall back to system memory when exceeding vram budget - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[d10abad](https://github.com/doitsujin/dxvk/commit/d10abadb68e7039c24e9dcdea94e58f00065150e) - [dxvk] Move resource allocator pointer to base class - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[4ecaa93](https://github.com/doitsujin/dxvk/commit/4ecaa932052b7cff8a2ad522080805df54068f35) - [dxvk] Allow passing null storage to relocation list - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[d7251f9](https://github.com/doitsujin/dxvk/commit/d7251f9b2ef3b749a0c191d8ea6b98567f151d31) - [dxvk] Migrate resources from system memory to VRAM on use - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[1cf8bb0](https://github.com/doitsujin/dxvk/commit/1cf8bb0bd82cafb981c5883312f4f592b9f6a420) - [dxvk] Periodically evict resources when under memory pressure - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[8c32bef](https://github.com/doitsujin/dxvk/commit/8c32befb20c9c966a5d113f3cdc0058b93b159e0) - [dxvk] Do not try to reclaim chunks from other memory pools - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[cb92aee](https://github.com/doitsujin/dxvk/commit/cb92aee3c4b9a0b12aacbe2b881b00655b38e5a1) - [dxvk] Introduce new "move" access type - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[6a78506](https://github.com/doitsujin/dxvk/commit/6a785068f4299c6f84fd350a1289b6400d32a7ab) - [dxvk] Add config option to override memory budget - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[9640b39](https://github.com/doitsujin/dxvk/commit/9640b3943f21972d112a8adeb343c57617671545) - [dxvk] Also defrag fallback memory types - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[7668000](https://github.com/doitsujin/dxvk/commit/76680001a1208ca4d0f0621267caa13d28beda09) - [dxvk] Add proper heap property to enforce memory budget - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[8ea8093](https://github.com/doitsujin/dxvk/commit/8ea8093dd12f5468719901056b0cf58dea51b8ec) - [dxvk] Also defrag chunks that resources get evicted from - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[39ccbc1](https://github.com/doitsujin/dxvk/commit/39ccbc16fcfa80b8266faa280c1950a58bcd3462) - [hud] Separate fallback chunks from mapped chunks - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[680bf24](https://github.com/doitsujin/dxvk/commit/680bf24ffd9ab20a32e23cc1098aead04221ec78) - [dxvk] Only consider one heap for device-local memory allocations - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[d51422e](https://github.com/doitsujin/dxvk/commit/d51422e0b0ca832768153ce71c1a572b25df1677) - [dxvk] Be less aggressive about defragmenting fallback memory - [Resource eviction](https://github.com/doitsujin/dxvk/pull/4989)

[dedeee1](https://github.com/doitsujin/dxvk/commit/dedeee19498c796746bc11480975ea0084476e3c) - [d3d9/dxgi] Add a force refresh rate config option - [[d3d9/dxgi] Add a force refresh rate config option](https://github.com/doitsujin/dxvk/pull/4991)

[78eded8](https://github.com/doitsujin/dxvk/commit/78eded8459d343acdc7215f1ac43a992ed725eec) - [d3d8] Optimize D3D8 adapter format caching - [[d3d9/dxgi] Add a force refresh rate config option](https://github.com/doitsujin/dxvk/pull/4991)

[2316680](https://github.com/doitsujin/dxvk/commit/23166803a479def92b9bb55f263b037a33e7f823) - [util] Disable direct image mapping for LEGO City Undercover

[21e1d92](https://github.com/doitsujin/dxvk/commit/21e1d92c969872e3d40b2d836fec18f8ed664d78) - [dxvk] Fix layers crashing when passing null swapchain to vkDestroySwapchainKHR

[f1b60fd](https://github.com/doitsujin/dxvk/commit/f1b60fd9228fd97cea666deadf4c705f12def47f) - [dxvk] Keep roughly 1% of device-local memory heaps unused

[cb44610](https://github.com/doitsujin/dxvk/commit/cb446100e7945c964437a26c25f0424fc44fd0f5) - [util] Don't error out for otherwise unknown CPU architectures

[d2c8e54](https://github.com/doitsujin/dxvk/commit/d2c8e54d04b970342293e565377b8431b0bbe3fa) - [dxvk] Error out at build time if AVX is enabled

[d2ee3ff](https://github.com/doitsujin/dxvk/commit/d2ee3ffea0485b5ca282a9a38c47262a40d2c6e7) - [d3d9] Remove support for d3d9ex specific depth formats

[389702c](https://github.com/doitsujin/dxvk/commit/389702c0997c6587538c6ed9963a0756fcdb0f54) - [dxvk] Enable memory defragmentation on Intel Battlemage GPUs

[f6d790e](https://github.com/doitsujin/dxvk/commit/f6d790eac2aec2211add89d36b51620b643686d1) - [util] Fix black screen on return from the A.I.M. options window

[5270f64](https://github.com/doitsujin/dxvk/commit/5270f64d5af7b731ef6deb79b198b27d399aaf2c) - [spirv] Exclude unique types from type look-up

[e668e33](https://github.com/doitsujin/dxvk/commit/e668e335e4f92abef277e98311bb16fc27ca6c4d) - [d3d9] Remove the forceSwapchainMSAA option

[9c5c310](https://github.com/doitsujin/dxvk/commit/9c5c310a40bb4cb9546d2e73cc9ec4a2a3364d80) - [util] Don't count losable resources for Astebreed

[dd46e48](https://github.com/doitsujin/dxvk/commit/dd46e48bb572a240754656036d1f772aa3f9624f) - [util] disable d3d9.textureMemory for Dungeon Lords

[fae0af9](https://github.com/doitsujin/dxvk/commit/fae0af9c484a28ed30ff0d6fe0d78d24e56a282f) - [util] Disable losable resource tracking for SFC3

[c2d59b0](https://github.com/doitsujin/dxvk/commit/c2d59b066021e729922f56d73cce9e8bf1c4686a) - [util] Hide Nvidia GPU for Wargame: European Escalation

[24fcf38](https://github.com/doitsujin/dxvk/commit/24fcf3817ed5dd815f2e4d28c2f3cdc24238e60a) - [util] Splinter Cell config option tweaks

[5c40598](https://github.com/doitsujin/dxvk/commit/5c40598972219d5476f6d45dec1060d8f5820328) - [util] Add configs for GTR - FIA GT Racing Game

[2ac295f](https://github.com/doitsujin/dxvk/commit/2ac295f7df43e9e85f838f04d91a131cf7fe6d73) - [util] Enable deviceLossOnFocusLoss for Test Drive Unlimited 2

[e940893](https://github.com/doitsujin/dxvk/commit/e940893bdc00c3f76529bd05df4616d90ddb2444) - [util] Explicitly flush log stream

[b8db71b](https://github.com/doitsujin/dxvk/commit/b8db71be68f0392c867a670b8b6713df91330317) - [dxgi] Support presenting swap chains without a window

[35aa75e](https://github.com/doitsujin/dxvk/commit/35aa75e68af0927ad5860eb69a5411a08adc20dd) - [d3d9] Only fail on DISCARD|READONLY locks of D3DPOOL_DEFAULT resources

[629a5f0](https://github.com/doitsujin/dxvk/commit/629a5f0d2bb8f7d7241833cfcd1a9d9032c3bfe0) - [util] Enable d3d9.hideNvidiaGpu for Perilous Warp

[6a5544f](https://github.com/doitsujin/dxvk/commit/6a5544f03419689e23df4fe79a6fd649f48a3902) - [dxvk] Fix isoline tessellation enum order

**Ported D3D8 part and `d3d9_bridge` of upstream DXVK commits**:

[118094c](https://github.com/doitsujin/dxvk/commit/118094c0b3e8507868f8c1e30c0b59fb16130c35) - [d3d8/9] General and format helpers cleanup

[6847d00](https://github.com/doitsujin/dxvk/commit/6847d00387f4618f0ef06ff47b0988c59914dbed) - [d3d8/9] Clean up CheckDeviceFormat and CreateImageSurface formats

**List of ported and adapted DXVK Low Latency commits**: 

[c29abbe](https://github.com/netborg-afps/dxvk/commit/c29abbed7b756432d307aae6429f013b989d6c59) - [dxvk] Collect GPU and V-Sync buffer stats - [[hud] Latency Details: Show GPU buffer, V-Sync buffer, etc.](https://github.com/netborg-afps/dxvk/pull/4)

[6d40102](https://github.com/netborg-afps/dxvk/commit/6d40102b5605755e2581244a46b06d09158e1e56) - [hud] Add latency details - [[hud] Latency Details: Show GPU buffer, V-Sync buffer, etc.](https://github.com/netborg-afps/dxvk/pull/4)

[cd329aa](https://github.com/netborg-afps/dxvk/commit/cd329aab98d9f109d7d5c5be7dbc9029e9eb2247) - [dxvk] Track frame pacing buffer stats only on demand - [[hud] Latency Details: Show GPU buffer, V-Sync buffer, etc.](https://github.com/netborg-afps/dxvk/pull/4)


## DXVK-GPLALL 2.7-2 (DXVK-GPLAsync-LowLatency 2.7-2)

Based on DXVK 2.7, DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7-[commit 1b5f3ac](https://github.com/netborg-afps/dxvk/commit/1b5f3ac6b451ec405722ea6e52988cd22bb74b19).

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.7-2
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.7-2
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.7-2
 - DXVK-GPLALL-MSVC-Windows-SSE2-O2-LTCG 2.7-2
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG-AMD64 2.7-2
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 2.7-2
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.7-2
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.7-2
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.7-2
 - Source Code
 - dxvk.conf

**Release Notes:**

- Lowered number of required draw calls for render target, after which asynchronous pipeline compilation for corresponding shader will be enabled, which leads to lower peak CPU load during shader compilation process, which leads to less stutters in both amount and longevity. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases), scientific info - [Britt Yazel](https://gitlab.com/Ph42oN/dxvk-gplasync/-/merge_requests/12#note_2632543876)
  - Based on tests results `m_rtBindingFrameCount` was changed from `m_rtBindingFrameCount >= 5` to `m_rtBindingFrameCount >= 2`.
    - Note: Async graphical side effects are lessened, because of more shaders getting to use higher priority asynchronous pipeline compilation. 

## DXVK-GPLALL 2.6.2-1 (DXVK-GPLAsync-LowLatency 2.6.2-1)

Based on DXVK 2.6.2, DXVK GPLAsync 2.6.2 and DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7-[commit 1b5f3ac](https://github.com/netborg-afps/dxvk/commit/1b5f3ac6b451ec405722ea6e52988cd22bb74b19).

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.6.2-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.6.2-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.6.2-1
 - DXVK-GPLALL-MSVC-Windows-SSE2-O2-LTCG 2.6.2-1
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG-AMD64 2.6.2-1
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 2.6.2-1
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.6.2-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.6.2-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.6.2-1
 - Source Code
 - dxvk.conf

**Release Notes:**

**IMPORTANT:** DXVK-GPLALL 2.6.x version will be maintained for GPUs/drivers that do not have `VK_KHR_maintenance5` and/or `maxPushConstantsSize=256`. Commits from DXVK, DXVK GPLAsync and DXVK Low Latency will be ported to DXVK-GPLALL 2.6.x, if possible. Also, DXVK-GPLALL 2.6.x will be recompiled from time to time, when new compiler versions with significant improvements are out.

- Lowered number of required draw calls for render target, after which asynchronous pipeline compilation for corresponding shader will be enabled, which leads to lower peak CPU load during shader compilation process, which leads to less stutters in both amount and longevity. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases), scientific info - [Britt Yazel](https://gitlab.com/Ph42oN/dxvk-gplasync/-/merge_requests/12#note_2632543876)
  - Based on tests results `m_rtBindingFrameCount` was changed from `m_rtBindingFrameCount >= 5` to `m_rtBindingFrameCount >= 2`.
    - Note: Async graphical side effects are lessened, because of more shaders getting to use higher priority asynchronous pipeline compilation. 

## DXVK-GPLALL 2.7-1 (DXVK-GPLAsync-LowLatency 2.7-1)

Based on DXVK 2.7, DXVK GPLAsync 2.7-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/55d883c7f75ccd3368cad160fc4b3c6ed8e39af6/patches/dxvk-gplasync-master.patch), DXVK Low Latency 2.7.

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.7-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.7-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.7-1
 - DXVK-GPLALL-MSVC-Windows-SSE2-O2-LTCG 2.7-1
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG-AMD64 2.7-1
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 2.7-1
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.7-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.7-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.7-1
 - Source Code
 - dxvk.conf

**Release Notes:**

- Adjusted and implemented upstream DXVK change to HUD `devinfo` format. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - _Reason:_ Backporting old `devinfo` format is problematic. New `devinfo` format is better for Linux/MacOS and tolerable on Windows with adjustments that have been made.

## DXVK-GPLALL 2.6.1-6 (DXVK-GPLAsync-LowLatency 2.6.1-6)

Based on DXVK 2.6.1, DXVK GPLAsync 2.6.1, DXVK Low Latency 2.6.1.

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.6.1-6
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.6.1-6
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.6.1-6
 - DXVK-GPLALL-MSVC-Windows-SSE2-O2-LTCG 2.6.1-6
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG-AMD64 2.6.1-6
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 2.6.1-6
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.6.1-6
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.6.1-6
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.6.1-6
 - Source Code
 - dxvk.conf

**Release Notes:**

GCC builds fixes only, MSVC builds users can ignore this release. 

- Fixed regression in GCC x86 builds, which led to use of `387` floating-point arithmetic instructions instead of `sse` instructions. Reported - [ViNi-Arco](https://github.com/ViNi-Arco), fixed - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases).
  - Added `-msse` and `-msse2` to `compiler_args`. GCC requires either of them to be explicitly set in order to make `-mfpmath=sse` effective.

- Enabled multi-threaded Link-Time Optimization (`-flto=auto`) for GCC builds. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Does not affect compiler/linker output, speeds up LTO process. GCC requires `-flto=auto` to be explicitly set in order to activate multi-threading for LTO.

- Provided GCC SSE4.2-optimized (`-march=x86-64-v2`) builds of DXVK-GPLALL with Link-Time Optimization (`-flto=auto`), `-O3` optimization level, optimizations for Intel CPUs (`-mtune=intel`) and additional optimizations. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Enabled optimizations for Intel CPUs (`-mtune=intel`) to futher increase performance in CPU-bound situations and to speed ​​up shader compilation on Intel CPUs.
    - Note: For any other CPU in GCC SSE4.2-optimized builds `-mtune=generic` is used, because GCC does not have tuning options for AMD CPUs.

- Provided GCC SSE4.2-optimized (`-march=x86-64-v2`) builds of DXVK-GPLALL with Link-Time Optimization (`-flto=auto`), `-O3` optimization level, optimizations for up-to-date CPUs (`-mtune=generic`) and additional optimizations. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Explicitly set `-mtune=generic`to enable optimizations for any up-to-date CPUs. Up-to-date CPUs in GCC 15.1 are: AMD Zen and Intel Haswell or newer.
    - Note: It was already active, due to GCC behaviour, which does set `-mtune=generic`, if you specify `-mtune=x86-64-v2`.

## DXVK-GPLALL 2.6.1-5 (DXVK-GPLAsync-LowLatency 2.6.1-5)

Based on DXVK 2.6.1, DXVK GPLAsync 2.6.1, DXVK Low Latency 2.6.1.

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.6.1-5
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO 2.6.1-5
 - DXVK-GPLALL-MSVC-Windows-SSE2-O2-LTCG 2.6.1-5
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG-AMD64 2.6.1-5
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 2.6.1-5
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.6.1-5
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO 2.6.1-5
 - Source Code
 - dxvk.conf

**Release Notes:**

- Provided GCC SSE2-optimized (`-march=x86-64, -mtune=x86-64`) builds of DXVK-GPLALL with Link-Time Optimization (`-flto`) and `-O3` optimization level. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Enabled use of Link-Time Optimization (`-flto`) by GCC linker with additional optimizations and enabled `-O3` optimization level to futher increase performance in CPU-bound situations, speed ​​up shader compilation.

- Provided GCC SSE4.2-optimized (`-march=x86-64-v2, -mtune=x86-64-v2`) builds of DXVK-GPLALL with Link-Time Optimization (`-flto`) and `-O3` optimization level. They are replacing GCC AVX2-optimized builds. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Use of `-march=x86-64-v2, -mtune=x86-64-v2` allows to use GCC optimizations, such as `-O3` optimization level and `-flto`, which results in higher performance and broader compatibility than `-march=x86-64-v3, -mtune=x86-64-v3`. GCC AVX2-optimized builds (`-march=x86-64-v3, -mtune=x86-64-v3`) crashed at application launch (known compiler toolchain bug).

- Provided MSVC SSE2-optimized (`/arch:SSE2`) builds of DXVK-GPLALL with Link-Time Optimization (`LTO`, a.k.a. `/LTCG`), `/O2` optimization level and additional optimizations. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Enabled use of Link-Time Optimization (`LTO`, a.k.a. `/LTCG`) by MSVC linker with additional optimizations and enabled `/O2` optimization level to futher increase performance in CPU-bound situations, speed ​​up shader compilation. Enabled additional optimizations (`/Ob3` and `/Qpar`) to futher increase performance in CPU-bound situations, speed ​​up shader compilation.

- Provided MSVC AVX2-optimized (`/arch:AVX2`) builds of DXVK-GPLALL with Link-Time Optimization (`LTO`, a.k.a. `/LTCG`), `/O2` optimization level, optimizations for AMD CPUs in x64 DLLs (`/favor:AMD64`) and additional optimizations. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Enabled use of specific optimizations for AMD CPUs (`/favor:AMD64` and `'/d2vzeroupper'`) by MSVC compiler to get higher performance in CPU-bound situations on AMD CPUs in x64 applications. Enabled additional optimizations (`/Ob3` and `/Qpar`) to futher increase performance in CPU-bound situations, speed ​​up shader compilation.

- Provided MSVC SSE4.2-optimized (`/arch:SSE4.2`) builds of DXVK-GPLALL with Link-Time Optimization (`LTO`, a.k.a. `/LTCG`), `/O2` optimization level, optimizations for Intel CPUs in x64 DLLs (`/favor:INTEL64`, a.k.a. `/favor:EM64T`) and additional optimizations. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Enabled use of specific optimizations for Intel CPUs (`/favor:INTEL64` a.k.a. `/favor:EM64T`) by MSVC compiler to get higher performance in CPU-bound situations on Intel CPUs in x64 applications. Enabled additional optimizations (`/Ob3` and `/Qpar`) to futher increase performance in CPU-bound situations, speed ​​up shader compilation.
     - Note: MSVC AVX2-optimized builds for Intel CPUs will not be provided. GCC/MSVC AVX2-optimized builds used with Intel CPUs exhibit degraded performance in power/temperature-limited cases due to downclocking/throttling. GCC/MSVC SSE4.2-optimized builds are providing the best possible performance for Intel CPUs.
  - **Important**: Update your Visual C++ 2015-2022 Runtime to the latest version before using DXVK for Windows. Link for Visual C++ Redistributable Runtimes - https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/

## DXVK-GPLALL 2.6.1-4 (DXVK-GPLAsync-LowLatency 2.6.1-4)

Based on DXVK 2.6.1, DXVK GPLAsync 2.6.1, DXVK Low Latency 2.6.1.

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux 2.6.1-4
 - DXVK-GPLALL-GCC-WinMacLinux-AVX2 2.6.1-4
 - DXVK-GPLALL-MSVC-Windows 2.6.1-4
 - DXVK-GPLALL-MSVC-Windows-AVX2-O2-LTCG 2.6.1-4
 - DXVK Native-GPLALL-GCC 2.6.1-4
 - DXVK Native-GPLALL-GCC-AVX2 2.6.1-4
 - Source Code
 - dxvk.conf

**Release Notes:**

- Changed minimal CPU requirements of GCC build from SSE3 to SSE2 (`-march=x86-64, -mtune=x86-64`). Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - GCC build is tuned for SSE2 by default in [upstream DXVK](https://github.com/doitsujin/dxvk/blob/master/meson.build). Use of SSE3 instructions alone does not bring much benefit to DXVK and will have a negligible effect when CPU-bound (even at the fixed clock speed), and no effect whatsoever when GPU-bound. 
     - Note: [Upstream DXVK](https://github.com/doitsujin/dxvk/blob/master/meson.build) implies `-march=x86-64` and `-msse3`, but `-mtune=x86-64`. This combination does not produce the most optimal result. 

- Disabled GPL by default. GPL still can be enabled by setting `dxvk.enableGraphicsPipelineLibrary = Auto` in `dxvk.conf`. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - _Reason:_ [Wiki](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/dxvk.conf-Options-Guide#dxvkenablegraphicspipelinelibrary)

- Restructured and tuned `meson.build` to guarantee proper output by various compilers. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Enabled use `-march=x86-64, -mtune=x86-64` and `-march=x86-64-v3, -mtune=x86-64-v3` instead of separate instruction sets, corrected `link_args` structure. 

- Provided MSVC AVX2-optimized (`/arch:AVX2`) builds of DXVK-GPLALL with Link-Time Optimization (`LTO`, a.k.a `/LTCG`). Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Enabled use of Link-Time Optimization (`LTO`, a.k.a `/LTCG`) by MSVC linker with additional optimizations to futher increase performance in CPU-bound situations, decrease shader compilation stutter. DLLs size increased by 5-10% due to LTO.
     - **Important**: AVX2-optimized (`/arch:AVX2`) builds minimum requirements is support for AVX2 instructions. Best results will be observed on AMD CPUs starting from AMD Zen 3 generation. For Intel CPUs performance may degrade in some power/temperature-limited cases due to downclocking/throttling, but it depends on end-user configuration.
  - **Important**: Update your Visual C++ 2015-2022 Runtime to the latest version before using DXVK for Windows. Link for Visual C++ Redistributable Runtimes - https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/

## DXVK-GPLALL 2.6.1-3 (DXVK-GPLAsync-LowLatency 2.6.1-3)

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

- Provided Windows (MSVC) builds of DXVK-GPLALL. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Windows (MSVC) builds minimum requirements is support for SSE2 instructions (Note: for Linux/MacOS - SSE3). It is the recommended DXVK build for using on Windows - it works better in CPU-bound situations, compiles shaders a little faster and is smaller in size in comparison to DXVK build for Linux/MacOS. 
    - Note: PDBs are not provided.
  - **Important**: Update your Visual C++ 2015-2022 Runtime to the latest version before using DXVK for Windows. Link for Visual C++ Redistributable Runtimes - https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/

- Provided AVX2 (x86-64-v3) optimized builds of DXVK-GPLALL. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Enabled use of x86-64-v3 ISA by GCC compiler and AVX2 (`/arch:AVX2`) by MSVC compiler to increase performance in CPU-bound situations and decrease shader compilation stutter. 
     - **Important**: AVX2 (x86-64-v3) builds minimum requirements is support for AVX2 instructions. Best results will be observed on AMD processors starting from AMD Zen 3 generation. For Intel processors performance may degrade due to downclocking/throttling, so it is not recommended for them.
  - Enabled use of `/O2` level of compiler optimization for Windows (MSVC) AVX2 builds to futher increase performance in CPU-bound situations and decrease shader compilation stutter.
     - **Important**: Builds with `-O2` level of compiler optimization for Linux/MacOS (GCC) x86-64-v3 are crashing applications at launch, and therefore are not provided. Since builds are compiled using GitHub infrastructure there is nothing can be done to fix it for now.

- Implemented use of `"VK_EXT_load_store_op_none"` Vulkan extension instead of `"VK_KHR_load_store_op_none"`. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - They are identical, but `"VK_EXT_load_store_op_none"` available on a broader range of GPU drivers. This is especially important for mobile devices with Qualcomm Adreno GPUs, where it is not possible to change or update drivers.

- Changed default number of used CPU logical threads from all to `(CPULogicalThreads - 2)`. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - _Reason:_ It leads to less stuttering when compiling shaders while playing, in comparison to using all CPU logical threads.

- Reverted back upstream DXVK change to HUD format - `devinfo` now shows Device Name, Vulkan Headers version and Vulkan Driver version again. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - _Reason:_ Inconsitent behaviour of new `devinfo` HUD format on different drivers, because of driver vendors.

- Added fork tag to HUD - `version` now shows DXVK-GPLALL 2.6.1 on non-AVX2 builds and DXVK-GPLALL-AVX2-Optimized 2.6.1 on AVX2 builds. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)



## DXVK-GPLALL 2.6.1-2 (DXVK-GPLAsync-LowLatency 2.6.1-2)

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
 - Implemented default location for global DXVK configuration file (`dxvk.conf`) on Windows, Linux and MacOS. Author - [Ph42oN](https://gitlab.com/Ph42oN/dxvk-gplasync/)
 - Implemented all of aforementioned in one DXVK package. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)