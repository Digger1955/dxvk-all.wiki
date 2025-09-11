## DXVK-GPLAsync-LowLatency 2.7.1-1 (DXVK-GPLALL 2.7.1-1)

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

## DXVK-GPLAsync-LowLatency 2.6.4-1 (DXVK-GPLALL 2.6.4-1)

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

## DXVK-GPLAsync-LowLatency 2.7-3 (DXVK-GPLALL 2.7-3)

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

## DXVK-GPLAsync-LowLatency 2.6.3-1 (DXVK-GPLALL 2.6.3-1)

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


## DXVK-GPLAsync-LowLatency 2.7-2 (DXVK-GPLALL 2.7-2)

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

## DXVK-GPLAsync-LowLatency 2.6.2-1 (DXVK-GPLALL 2.6.2-1)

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

## DXVK-GPLAsync-LowLatency 2.7-1 (DXVK-GPLALL 2.7-1)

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

## DXVK-GPLAsync-LowLatency 2.6.1-6 (DXVK-GPLALL 2.6.1-6)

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

## DXVK-GPLAsync-LowLatency 2.6.1-5 (DXVK-GPLALL 2.6.1-5)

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

## DXVK-GPLAsync-LowLatency 2.6.1-4 (DXVK-GPLALL 2.6.1-4)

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

- Disabled GPL by default. GPL still can be enabled by setting `dxvk.enableGraphicsPipelineLibrary = True` in `dxvk.conf`. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - _Reason:_ [Wiki](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/dxvk.conf-Options-Guide#dxvkenablegraphicspipelinelibrary)

- Restructured and tuned `meson.build` to guarantee proper output by various compilers. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Enabled use `-march=x86-64, -mtune=x86-64` and `-march=x86-64-v3, -mtune=x86-64-v3` instead of separate instruction sets, corrected `link_args` structure. 

- Provided MSVC AVX2-optimized (`/arch:AVX2`) builds of DXVK-GPLALL with Link-Time Optimization (`LTO`, a.k.a `/LTCG`). Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)
  - Enabled use of Link-Time Optimization (`LTO`, a.k.a `/LTCG`) by MSVC linker with additional optimizations to futher increase performance in CPU-bound situations, decrease shader compilation stutter. DLLs size increased by 5-10% due to LTO.
     - **Important**: AVX2-optimized (`/arch:AVX2`) builds minimum requirements is support for AVX2 instructions. Best results will be observed on AMD CPUs starting from AMD Zen 3 generation. For Intel CPUs performance may degrade in some power/temperature-limited cases due to downclocking/throttling, but it depends on end-user configuration.
  - **Important**: Update your Visual C++ 2015-2022 Runtime to the latest version before using DXVK for Windows. Link for Visual C++ Redistributable Runtimes - https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/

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
 - Implemented default location for global DXVK configuration file (`dxvk.conf`) on Windows, Linux and MacOS. Author - [Ph42oN](https://gitlab.com/Ph42oN/dxvk-gplasync/)
 - Implemented all of aforementioned in one DXVK package. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases)