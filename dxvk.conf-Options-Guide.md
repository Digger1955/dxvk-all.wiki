# `dxvk.conf` Options Guide

This guide aims to highlight the most frequently needed and most useful options available for configuration in `dxvk.conf` to customize DXVK for the needs of a specific end user and to provide the recommendations to achieve the best possible performance without significantly reducing image quality. Both upstream DXVK and DXVK-GPLALL options are presented here. If the option is not mentioned in this guide, then usually there is no need to change it, but still all options and their respective descriptions are specified in `dxvk.conf`. DXVK HUD options are specified in [README.md](https://github.com/Digger1955/dxvk-gplasync-lowlatency).

## Quick Start Guide

DXVK-GPLALL by default, i.e. no user actions needed, configured as:

```
 dxvk.enableGraphicsPipelineLibrary = False
 dxvk.enableAsync = True
 dxvk.gplAsyncCache = True
 dxvk.framePace = "max-frame-latency"
 dxvk.latencySleep = True
 dxvk.latencyTolerance = 1000
 dxvk.allowFse = True
 d3d9.maxFrameLatency = 1
 dxgi.maxFrameLatency = 1
```

Default `dxvk.framePace = "max-frame-latency"` option and related settings aim to provide stable frametimes, input latency and image smoothness combined with highest possible FPS with lowest CPU load. It is the configuration that is recommended for real-world usage. Default configuration works better than upstream DXVK, if user needs any FPS Limiter. As a side result of `dxvk.enableGraphicsPipelineLibrary = False` user may observe lower VRAM usage and lower GPU/CPU load than upstream DXVK.

If user requires to achieve even better input latency similar to NVIDIA Reflex/AMD Anti-Lag/Intel XeLL solutions, at the expense of higher CPU load than upstream DXVK, and, therefore, lower Max FPS., then `low-latency-vrr-x` mode should be manually activated by user. `"low-latency-vrr-x"` is a special option, which requires to specify display refresh rate, instead of `x`. For example, if user has 360 Hz display, then option must be `"low-latency-vrr-360"`:

```
dxvk.framePace = "low-latency-vrr-360"
```

This mode does not strictly require VRR display, but it is designed for VRR displays and works better than `low-latency` on such displays. This is the recommended mode for everyday usage. It works better than `low-latency` mode, if user needs any FPS Limiter.

In summary:

 - Set `dxvk.framePace = "max-frame-latency"`, to get the highest possible Min/Avg/Max FPS with stable frametimes, input latency, image smoothness and lowest CPU load.
 - Set `dxvk.framePace = "low-latency-vrr-x"`, where `x` - display's refresh rate, to get the best input delay.

More information on how to properly configure DXVK-GPLALL and tune it for user's system and use-case provided below.

### **Digger1955** `dxvk.conf` config addition

```
# Addition to the default set of DXVK-GPLALL config options,
# that is used by **Digger1955**, with options,
# which are safe to apply for the vast majority of applications,
# in order to improve application's performance/pacing/latency (Copy and UnComment to apply):

# dxvk.minSwapchainLatency = True
# d3d11.maxTessFactor = 8
# d3d11.relaxedGraphicsBarriers = True
# d3d11.relaxedBarriers = True
# d3d11.invariantPosition = False
# d3d11.cachedDynamicResources = "a"
# d3d9.invariantPosition = False
# d3d9.lenientClear = True
# d3d9.floatEmulation = True

# If you are using DXVK FPS Limiter:

# dxgi.maxFrameRate = Your FPS Limit Value
# d3d9.maxFrameRate = Your FPS Limit Value

# It is **STRONGLY RECOMMENDED** to disable any other in-game/third-party FPS Limiter
# and VSync for DXVK FPS Limiter to work properly. 
# Usually, FPS Limit values that are equal to display refresh rate, 
# 1/2 display refresh rate, 1/4 display refresh rate
# will provide the best experience, depending on end-user configuration and application.

# Example (Copy and UnComment to apply):

# dxgi.maxFrameRate = 60
# d3d9.maxFrameRate = 60

# In applications that do not provide Anisotropic Filtering options,
# you may set (Copy and UnComment to apply):

# d3d11.samplerAnisotropy = 4
# d3d9.samplerAnisotropy = 4 

# to get the best performance/quality ratio, 
# OR (Copy and UnComment to apply):

# d3d11.samplerAnisotropy = 16
# d3d9.samplerAnisotropy = 16

# to get the best image quality.
```

### `DXVK-GPLALL 2.6.6-1/2.6.7-1` Requirements

  - On devices that do not have `timestampValidBits = 64` (Adreno/Mail/PowerVR etc. mobile GPUs, Intel iGPUs, Intel ARC A GPU Series, possibly more) DXVK-GPLALL will crash applications randomly, if `dxvk.framePace` is set to `dxvk.framePace = "low-latency"` (default value in `DXVK-GPLALL 2.6.6-1/2.6.7-1`) or `dxvk.framePace = "low-latency-vrr-x"`. In order to use `DXVK-GPLALL 2.6.6-1/2.6.7-1` on such devices set `dxvk.framePace = "max-frame-latency"` or `dxvk.framePace = "min-latency"`. 
    - *Reason*: `timestampValidBits` check can't be implemented, due to DXVK 2.6.x codebase. 
    - In order to check, whether GPU has `timestampValidBits = 64`, use Vulkan GPUInfo website, section "Queue Families".  Example - [NVIDIA GeForce GT730M](https://vulkan.gpuinfo.org/displayreport.php?id=45485#queuefamilies).

## DXVK-GPLALL Options

### GPLAsync Options

#### `dxvk.enableAsync`

Originally started as hacky solution for shader compilation stutter in DXVK. Similar solution was later added to dxvk itself and promptly removed. This option allows to enable or disable that solution. Enabling this solution results in a lot less shader compilation stuttering by not blocking the main thread when compiling async pipelines and (not necessarily) miscellaneous graphical issues while shaders are compiling for the first time.

**Default** value: `dxvk.enableAsync = True`

Supported values: `True`, `False`

**Recommended** value: `dxvk.enableAsync = True`

#### `dxvk.gplAsyncCache` (DXVK-GPLALL 2.6.x and DXVK-GPLALL 2.7-3 and later)

This option enables or disables fixes for DXVK state cache that allow to use both Async and GPL together or separately. It is always useful for Async and it can be useful for GPL depending on game.

**Default** value: `dxvk.gplAsyncCache = True`

Supported values: `True`, `False`

**Recommended** value: `dxvk.gplAsyncCache = True`

### Low Latency Frame Pacing Options

#### `dxvk.framePace`

Frame pacing mode managing CPU-GPU synchronization.

 - `"max-frame-latency"` provides stable latency in the GPU-limit as long as GPU render times are stable. Latency generally is higher but offers great visual smoothness. 
`"max-frame-latency"` is the behaviour of upstream dxvk. Frame `i` won't start as long as frame `(i-1)-x` isn't finished, where `x` is the value of `dxgi.maxFrameLatency` / `d3d9.maxFrameLatency`. This pacing usually looks smooth, but has latency issues when GPU bound. Optimized for highest fps.

 - `"min-latency"` possibly provides the lowest latency (low-latency can be quicker in some situations), and offers less fps in the GPU-limit due to stalling the GPU between frames. Generally not recommended, but helpful to get insights to fine-tune the low-latency mode and possibly is useful for running games in the CPU-limit. 
`"min-latency"` is essential like `max-frame-latency-0` (not selectable for the mode above), which means the start of a frame will wait until the previous one is finished. CPU/GPU no longer overlap during the transition from one frame to another and thus a lot of fps are sacrificed for prioritizing low latency. This mode is generally not recommended, but might be useful to get insights.

 - `"low-latency"` provides lower latency in the GPU-limit and can be fine-tuned via `dxvk.lowLatencyOffset` and `dxvk.lowLatencyAllowCpuFramesOverlap`. 
`"low-latency"` is the default mode: it combines high fps throughput with excellent game responsiveness and low input lag. Looking at a scale of a few seconds, pacing is usually more accurate in time than `max-frame-latency` since latency variations are minimized, especially when moving in and out of the GPU limit and when GPU frametimes vary a lot while being GPU bound. Looking at the pacing frame by frame, this mode relies on the game providing stable frame times for smoothness. When the game generates occasional stutters, these are filtered out nicely such that they don't interfere with the presentation of the other frames.

- `"low-latency-vrr-x"` is a special option, which requires to specify display refresh rate, instead of `x`. For example, if user has 360 Hz display, then option must be `"low-latency-vrr-360"`. This mode does not strictly require VRR display, but it is designed for VRR displays and works better than `"low-latency"` on such displays. Selecting a refresh rate smaller than the monitor's refresh rate will lower the chance and/or lower the duration frames will go into V-Sync buffering. 
`"low-latency-vrr-x"` mode implicitly derives v-blanks based on render times and given refresh rate of `x` Hz. This mode works with x11-flip, Xwayland and native Wayland (can be enabled in Wine via `DISPLAY= `).
`"low-latency-vrr-x"` mode can also be fine-tuned via `dxvk.lowLatencyOffset` and `dxvk.lowLatencyAllowCpuFramesOverlap`.

`"low/min-latency"` also supports its own fps-limiting enabled via common variables. The difference of `"low-latency-vrr-x"` mode is that it performs the (predictive) limiting at the end of the frame, instead of the start.

**Default** value: `dxvk.framePace = "max-frame-latency"`

Supported values: `"max-frame-latency"`, `"min-latency"`, `"low-latency"` and `"low-latency-vrr-x"`, where `x` - display's refresh rate.

**Recommended** value: `dxvk.framePace = "max-frame-latency"`

Observations from **Digger1955**'s own testing:

1. [Benchmarks](https://github.com/Digger1955/dxvk-gplall/wiki/Benchmarks).

2. `"low-latency"`/`"low-latency-vrr-x"` modes **GREATLY** improve input delay.

3. Since [DXVK-GPLALL 2.6.5-1](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases/tag/DXVK-GPLALL-2.6.5-1)/[DXVK-GPLALL 2.7.1-2](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases/tag/DXVK-GPLALL-2.7.1-2) image smoothness (frame times, frame pacing) is more stable in `"low-latency-vrr-x"` mode in comparison to `low-latency` mode, even on non-VRR displays, and therefore it is the low-latency mode that is recommended to use. 

4. `"low-latency-vrr-x"` is properly working on Windows in Windowed, Borderless Windowed and Exclusive Fullscreen modes with and without Multi-Plane Overlays (MPO) and Full-Screen Optimizations (FSO).

5. Selecting a refresh rate smaller than the monitor's refresh rate for `"low-latency-vrr-x"` mode is not recommended, due to worse frame pacing.

Common recommendations are:

 - Set `dxvk.framePace = "max-frame-latency"`, to get the highest possible Min/Avg/Max FPS with stable frametimes, input latency, image smoothness and lowest CPU load.
 - Set `dxvk.framePace = "low-latency-vrr-x"`, where `x` - display's refresh rate, to get the best input delay.

#### `dxvk.lowLatencyOffset`

Allows fine-tuning `"low-latency"` and `"low-latency-vrr-x"` frame pacing modes. Positive value will make frames start later by the given amount (in microseconds), which make it less likely to run into buffering and thus may improve latency. Positive value might improve responsiveness, although only very slightly, but may be relevant for edge cases. Negative values will make frames start earlier by the given amount (in microseconds), and thus those frames will more likely run into buffering, which in turns may increase fps.

In other words, this option has an effect on the percentage of frames which go into GPU buffering and/or v-sync buffering. A value of zero will make 50% of frames go (mostly slightly) into buffering, since for most games, the prediction is so accurate that it will average out to 0 microseconds.

For 360 fps gameplay, you may want to experiment with values in the range of -100 to 100. For less fps, you may want to use larger values respectively.

The offset is applied after predictions have been made to align the frame, but doesn't affect fps limiting.

**Default** value: `dxvk.lowLatencyOffset = 0`

Supported values: `-10000 to 10000`

**Recommended** value: `dxvk.lowLatencyOffset = -10000`

Observations from **Digger1955**'s own testing:

1. It is **NOT RECOMMENDED** to set positive values for `dxvk.lowLatencyOffset` option, because setting such values significantly degrades performance and image smoothness for small (if any) improvement to input delay.

2. It is recommended to try negative values for `dxvk.lowLatencyOffset` option, because setting such values improves performance and image smoothness for small (if any) penalty to input delay. Usually for 60 Hz refresh rate display:

  - For best performance/delay ratio recommended value is `dxvk.lowLatencyOffset = 0`

  - For best performance and visual smoothness recommended value is `dxvk.lowLatencyOffset = -10000`

  - For GPU drivers that do not have `VK_KHR_present_id/id2` and `VK_KHR_present_wait/wait2` extensions recommended value is `dxvk.lowLatencyOffset = -10000`.

  - If you are using any kind of FPS Limiter recommended value is `dxvk.lowLatencyOffset = -10000`

**Additional Info** about `dxvk.lowLatencyOffset` from "Low-Latency" feature's developer netborg-afps: [GitHub Link](https://github.com/doitsujin/dxvk/pull/4654#issuecomment-3532547124)

#### `dxvk.lowLatencyAllowCpuFramesOverlap`

Determines whether a frame is allowed to begin before finishing processing the cpu-part of the previous one, when low-latency frame pacing is used. Snappiness may be improved when disallowing overlap. On the other hand, this might also decrease fps in certain cases.

In case a game is generating a very high load (or specific load) on dxvk's CS thread (see `DXVK_HUD=cs`), setting `dxvk.lowLatencyAllowCpuFramesOverlap = False` will prevent the CS thread queue from creating additional latency. 

By default, this option is set to `True`, because setting it to `False` can lead to certain type of stutters being magnified, for example from shader compiling, which can lead to strong fps loss in those cases.

**Default** value: `dxvk.lowLatencyAllowCpuFramesOverlap = True`

Supported values: `True`, `False`

**Recommended** value: `dxvk.lowLatencyAllowCpuFramesOverlap = False`

**Note:** Since DXVK-GPLALL has `dxvk.enableAsync = True` by default, it is recommended to try `dxvk.lowLatencyAllowCpuFramesOverlap = False`

Observations from **Digger1955**'s own testing:

1. If you have high-performance CPU or application is not CPU-bound - recommended value is `dxvk.lowLatencyAllowCpuFramesOverlap = False`. It leads to lower input delay with no decrease in performance.

2. If you are using any kind of FPS Limiter - recommended value is `dxvk.lowLatencyAllowCpuFramesOverlap = False`. It leads to lower input delay with no decrease in performance.

## Upstream DXVK Options

### Frame Pacing Options

#### `dxvk.latencySleep`

Controls latency sleep and Nvidia Reflex support.

**Default** value: `dxvk.latencySleep = True` 

This build defaults to `True` to enable upstream DXVK latency reduction based on internal timings for `max-frame-latency` mode.

Supported values:

 - Auto: By default, DXVK only supports latency sleep in D3D11 games that use Reflex if the graphics driver supports `VK_NV_low_latency2`, and if `dxvk-nvapi` is enabled in Proton.

 - True: Enables built-in latency reduction based on internal timings. This assumes that input sampling for any given frame happens after the D3D9 or DXGI Present call returns; games that render and present asynchronously will not behave as intended. Similarly, this will not have any effect in games with built-in frame rate limiters, or if an external limiter (such as MangoHud) is used. In some games, enabling this may reduce performance or lead to less consistent frame pacing. The implementation will either use `VK_NV_low_latency2` if supported by the driver, or a custom algorithm.

 - False: Disable Reflex support as well as built-in latency reduction. Set `dxvk.latencySleep = False` to enable `low-latency` `dxvk.framePace` modes.

**Recommended** value: `dxvk.latencySleep = True`

#### `dxvk.latencyTolerance`

Tolerance for the latency sleep heuristic, in microseconds. Higher values increase latency, but may lead to better frame pacing in some cases. Does not have any effect if NV_low_latency2 is used.

**Default** value: `dxvk.latencyTolerance = 1000`

Supported values: Any non-negative number

**Recommended** value: `dxvk.latencyTolerance = 1000`

#### `dxvk.disableNvLowLatency2`

Disables the use of `VK_NV_low_latency2`. This will make Reflex unavailable in games, and if `dxvk.latencySleep` is set to `True`, a custom algorithm will be used for latency control. By default, the extension will not be used in 32-bit applications due to driver issues.

**Default** value: `dxvk.disableNvLowLatency2 = Auto`

Supported values: `Auto`, `True`, `False`

**Recommended** value: `dxvk.disableNvLowLatency2 = Auto`. `VK_NV_low_latency2` extension only available on NVIDIA GPUs and is not used, if `dxvk.latencySleep = False`, which is default for this build.

### GPL and Pipeline Compilation Options

#### `dxvk.enableGraphicsPipelineLibrary`

Can be used to enable/disable `VK_EXT_graphics_pipeline_library` extension to compile Vulkan shaders at the time the game loads its D3D shaders, rather than at draw time. This reduces or eliminates shader compile stutter in many games when compared to the state cache system, if Async is not used.

**IMPORTANT:** When enabled, in games that load their shaders during loading screens or in the menu, can lead to prolonged periods of very high CPU utilization, especially on weaker CPUs. For affected games it is recommended to wait for shader compilation to finish before starting the game to avoid stutter and low performance.

**IMPORTANT:** Usage of `VK_EXT_graphics_pipeline_library` extension significantly increases VRAM usage, due to this if you are low on VRAM, it can be better to disable it. 

**Default** value: `dxvk.enableGraphicsPipelineLibrary = False`

Supported values:

 - Auto: Enable if supported, and compile optimized pipelines in the background

 - True: Enable if supported, but do not compile optimized pipelines

 - False: Always disable the feature

**STRONGLY RECOMMENDED** value: `dxvk.enableGraphicsPipelineLibrary = False`

*Reasons*:

1. This feature is replaced by Async, which does not require any specific driver/extension support and provides better performance than using DXVK with GPL or using DXVK only with state cache.

2. Use of GPL leads to prolonged periods of very high CPU utilization and [decreases GPU-bound performance in some cases](https://github.com/doitsujin/dxvk/issues/3821). 

3. Use of GPL [significantly increases VRAM/RAM usage](https://github.com/doitsujin/dxvk/issues/3813) and since many Vulkan Drivers on Linux [do not have effective memory management mechanisims](https://gitlab.freedesktop.org/mesa/mesa/-/issues/8763#note_2923931) and [do not implement `VK_EXT_pageable_device_local_memory`](https://gitlab.freedesktop.org/mesa/mesa/-/issues/9224#note_1972255), using GPL decreases GPU-bound performance in VRAM-limited and VRAM/PCIe bandwidth-limited situations.

4. Use of GPL requires proper implementation of `VK_EXT_graphics_pipeline_library` extension which is not available on all devices/drivers. - "*GPL broke on all RDNA GPUs sometimes during 2025, can't remember which drivers, could've been between May to August.*" - [Message Link at Guru3D forums](https://forums.guru3d.com/threads/dx9-dxvks-shader-compilation-seems-broken-in-rdna-4-gpus.459451/post-6399825). **Additional Info**: https://forums.guru3d.com/threads/dx9-dxvks-shader-compilation-seems-broken-in-rdna-4-gpus.459451/

#### `dxvk.numCompilerThreads`

Sets number of pipeline compiler threads that will be used for shader compilation. Some of these threads will be reserved for high-priority work, when GPL feature is enabled.

**Default** value: `dxvk.numCompilerThreads = 0`

Supported values:

 - 0 to use `(CPULogicalThreads - 2)` compiler threads

 - any positive number to enforce the thread count

**Recommended** value: `dxvk.numCompilerThreads = 0`

Default value provides the fastest shader compilation time and minimizes possible stutters. It already takes into account single, dual and triple core CPUs.

### Screen Mode, FPS Limiter, Frame Latency Options

#### `dxvk.allowFse`

Allows the Vulkan driver to opt-in to exclusive full-screen mode on Windows. Certain features, such as variable refresh rate or HDR, will not work without this setting, however enabling may break certain games that use additional GDI windows, and may also break `Alt+Tab`. This setting has no effect on non-Windows platforms.

**Default** value: `dxvk.allowFse = True`

Supported values: `True`, `False`

**Recommended** value: `dxvk.allowFse = True`

Starting from DXVK-GPLALL 2.6.9 Fullscreen Exclusive (FSE) is converted to an emulated Fullscreen Exclusive (eFSE) that uses Independent Flip (iFlip). As a result, enabling Fullscreen Exclusive should not break any functionality of application and provide the best latency and performance.

#### `dxgi.maxFrameRate`/`d3d9.maxFrameRate`

Enables frame rate limiter. The main purpose of this is to work around bugs in games that have physics or other simulation tied to their frame rate, but do not provide their own limiter.

Fps limiting is very helpful when used together with VRR to give the pacing enough space to not hit the v-sync buffering. For 240 Hz VRR, a limit of about 225 fps is recommended, and similarly for other refresh rates. Finding the best fps-limit for VRR will require some testing and also depends on the game and how much frametime variation it generates on the user's system. 

Fps limiting is also useful in other modes to improve consistency and/or to save power. FPS Limiting is tightly integrated into the frame pacing and is strongly recommended to be used in place of most ingame limiters. 

If setting an fps limit so low that it will bore your GPU, this may result in your driver's heuristic clocking down the GPU, which can cause the latency to quadruple if you are unlucky. So you may want to watch out for that and take appropriate measures if desired.

It is **STRONGLY RECOMMENDED** to disable any other in-game/third-party FPS Limiter and VSync for DXVK FPS Limiter to work properly.

**Default** value: `dxgi.maxFrameRate = -1` (for D3D11/D3D10 applications) and `d3d9.maxFrameRate = -1` (for D3D9/D3D8 applications)

Supported values:

 - -1: Always disables the limiter.

 -  n: Limit to n frames per second.

#### `dxgi.maxFrameLatency`/`d3d9.maxFrameLatency`

Enforce a stricter maximum frame latency. Overrides the application setting specified by calling IDXGIDevice::SetMaximumFrameLatency. Setting this to 0 will have no effect.

**Default** value: `dxgi.maxFrameLatency = 0` (for D3D11/D3D10 applications) and `d3d9.maxFrameLatency = 0` (for D3D9/D3D8 applications)

Supported values : 0 - 16

**Recommended** value: `dxgi.maxFrameLatency = 1` (for D3D11/D3D10 applications) and `d3d9.maxFrameLatency = 1` (for D3D9/D3D8 applications)

Observations from **Digger1955**'s own testing:

Recommended value allows to combine high performance `dxvk.framePace = "max-frame-latency"` mode and lower input latency similar to `dxvk.framePace = "low-latency"`. It may also improve frame time stability and, as a result, image smoothness in certain scenarios. 

For example, tests showed that `dxgi.maxFrameLatency=1`/`d3d9.maxFrameLatency=1` improves input latency, frame time stability and image smoothness on Windows on AMD GPUs in Exclusive Fullscreen/Borderless/Windowed modes without MPO.

#### `dxvk.minSwapchainLatency`

Minimizes swapchain latency by allocating only `minImageCount` (double-buffering) instead of the `minImageCount + 1` (triple-buffering). Reduces input-to-display latency by up to ~1 frame (16.67ms at 60fps).

**Default** value: `dxvk.minSwapchainLatency = False`

Supported values: 

 - `True`: `minImageCount` (double-buffering) for lowest latency;

 - `False`:`minImageCount + 1` (triple-buffering).

**Recommended** value: Depends on end-user configuration. 

`dxvk.minSwapchainLatency = True` may have positive effect on GPU-bound performance with VSync disabled. Default value is `dxvk.minSwapchainLatency = False`, due to possibly unstable frame pacing with VSync enabled in GPU-bound applications. **Additional Info:** https://www.4rknova.com/blog/2025/09/12/triple-buffering - https://docs.vulkan.org/samples/latest/samples/performance/hpp_swapchain_images/README.html

### Performance Tweaks

#### `dxvk.enableDescriptorUpdateTemplates`

Controls descriptor update templates. On 32-bit Wine, `vkUpdateDescriptorSets` has significant overhead due to struct conversion, so it is recommended to use descriptor update templates. For 64-bit applications, using templates may be slower on some drivers in some cases.

**Important**: It is not enabled by default in upstream DXVK, due to environments, where it can't be used. Such environments probably are:
 - VirGL / Mesa Venus (Vulkan Virtualization);
 - Layered API Translation (e.g., MoltenVK on macOS);
 - x86-to-ARM emulators - FEX-Emu/Box64 and the underlying Winlator or other similar software.

If you are using DXVK-GPLALL in such environments, be sure to check performance/stability effect of disabling this option.

**Default** value: `dxvk.enableDescriptorUpdateTemplates = True`

Supported values: `True`, `False`

**Recommended** value: `dxvk.enableDescriptorUpdateTemplates = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `dxvk.enableDescriptorUpdateTemplates = True` has improved CPU-bound performance without introducing any performance/stability issues on test system. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d11.maxTessFactor`

Overrides the maximum allowed tessellation factor. This can be used to improve performance in titles which overuse tessellation.

**Default** value: `d3d11.maxTessFactor = 0`

Supported values: Any number between 8 and 64

**Recommended** value: `d3d11.maxTessFactor = 8`

Observations from **Digger1955**'s own testing:

It is recommended to set `d3d11.maxTessFactor = 8`, to get the best performance/quality ratio, because there are many D3D11 applications that overuse tessellation. Most of them are NVIDIA-sponsored and using NVIDIA GameWorks. For example: Watch Dogs 2, Far Cry 4, Final Fantasy XV, etc.

#### `d3d11.relaxedBarriers`

Enables relaxed pipeline barriers around UAV writes.

Ignores write-after-write hazards in compute shaders, and all UAV hazards in graphics shaders. This may improve performance in some games, but may also introduce rendering issues. Please don't report bugs with the option enabled.

**Default** value: `d3d11.relaxedBarriers = False`

Supported values: `True`, `False`

**Recommended** value: `d3d11.relaxedBarriers = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `d3d11.relaxedBarriers = True` has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d11.relaxedGraphicsBarriers`

Enables relaxed UAV pipeline barriers in graphics shaders only.

Similar to the relaxedBarriers option, except it does not apply to compute UAVs. This may improve performance in some games, but may also introduce rendering issues. Please don't report bugs with the option enabled.

**Default** value: `d3d11.relaxedGraphicsBarriers = False`

Supported values: `True`, `False`

**Recommended** value: `d3d11.relaxedGraphicsBarriers = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `d3d11.relaxedGraphicsBarriers = True` has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d11.cachedDynamicResources`

Allocates dynamic resources with the given set of bind flags in cached system memory rather than uncached memory or host-visible VRAM, in order to allow fast readback from the CPU. This may reduce GPU-bound performance.

**Default** value: `d3d11.cachedDynamicResources = ""`

Supported values: Any combination of the following:
`v` - Vertex buffers
`i` - Index buffers
`c` - Constant buffers
`r` - Shader resources
`a` - All dynamic resources

**Recommended** value: Depends on end-user setup.

Observations from **Digger1955**'s own testing:

`d3d11.cachedDynamicResources = "a"` when used as a per-game performance tweak may help to get higher application performance in overuse (oversubscription) situations of Device-Local, Host-Visible VRAM-heap (`Vidmem heap 2` in DXVK HUD on AMD GPUs when ReBAR/SAM disabled) or VRAM-limited situations by allocating approximately 100-300 MB of memory (the exact value may be larger and depends on application) from VRAM to RAM, in addition to its main purpose. Additional Info:
 - https://asawicki.info/news_1740_vulkan_memory_types_on_pc_and_how_to_use_them
 - https://gpuopen.com/learn/video-memory-profiling-wpa/

`d3d11.cachedDynamicResources = "a"` usually improves CPU-bound performance and may (or may not) reduce GPU-bound performance. Additional Info:

 - https://github.com/doitsujin/dxvk/issues/5885#issuecomment-5567115755
 - https://github.com/doitsujin/dxvk/issues/5885#issuecomment-5568441813
 - https://github.com/doitsujin/dxvk/issues/5885#issuecomment-5574456193

`d3d11.cachedDynamicResources = "a"` is universally beneficial for performance on ARM System-on-Chips (SoCs) (Qualcomm/MediaTek/Rockchip etc.) and theirs GPUs (Adreno/Mali/PowerVR etc.), due to their underlying architecture. If ARM SoC is used - `d3d11.cachedDynamicResources = "a"` is the recommended value. Additional Info:
 - [e3d3f69](https://github.com/doitsujin/dxvk/commit/e3d3f69fe3707a6c0b6886262d404f5af92b4b33) - [dxvk] Always re-route mapped allocations to cached memory on tilers
 - https://docs.vulkan.org/samples/latest/samples/performance/constant_data/README.html

`d3d11.cachedDynamicResources = "a"` is also beneficial for performance on External GPUs (eGPU). If eGPU is used - `d3d11.cachedDynamicResources = "a"` is the recommended value. Additional Info: 
 - https://github.com/doitsujin/dxvk/issues/3694 
 - https://github.com/ewagner12/all-ways-egpu/wiki/AMD-Performance-Fixes

If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value, unless you are using ARM SoC or External GPU (eGPU). 

#### `d3d11.samplerAnisotropy`/`d3d9.samplerAnisotropy`

Overrides anisotropic filtering (AF) for all samplers. Set this to a positive value to enable AF for all samplers in the game, or to 0 in order to disable AF entirely. Negative values will have no effect.

**Default** value: `d3d11.samplerAnisotropy = -1`/`d3d9.samplerAnisotropy = -1`

Supported values: Any number between 0 and 16

**Recommended** value: Do not set, if you have any other ways to configure AF. Forcing anisotropy is known to break passes that rely on bilinear filtering, or in other situations when an application relies on fine grained control over samplers.

Observations from **Digger1955**'s own testing:

Forcing low AF factor or disabling AF can be used to improve performance in titles that have bugged AF implementation and/or do not provide ways for configuring AF.
Examples of applications with bugged AF implementatiton: [MechWarrior 5: Mercenaries](https://old.reddit.com/r/OutreachHPG/comments/ea4tf7/mechwarrior_5_anisotropy_quality_at_0x_big_fps/), [Tom Clancy's Ghost Recon Wildlands](https://old.reddit.com/r/GhostRecon/comments/ddjfzk/is_the_anisotropic_filtering_bugged/) [etc. Links](https://old.reddit.com/r/pcgaming/comments/b1denx/if_it_is_widely_known_that_anisotropic_filtering/).

Forcing high AF factor can be used to improve image quality in titles that do not provide settings for configuring AF.
Examples of applications without AF settings: Titan Quest Anniversary Edition, Star Wars: Battlefront II (2005).

Common recommendations are:

 - Set `d3d11.samplerAnisotropy = 4`/`d3d9.samplerAnisotropy = 4`, to get the best performance/quality ratio.
 - Set `d3d11.samplerAnisotropy = 16`/`d3d9.samplerAnisotropy = 16`, to get the best image quality.

#### `d3d11.invariantPosition`/`d3d9.invariantPosition`

Declares vertex positions as invariant in order to solve potential Z-fighting issues at a small performance cost.

**Default** values: `d3d11.invariantPosition = True`/`d3d9.invariantPosition = True`

Supported values: `True`, `False`

**Recommended** values: `d3d11.invariantPosition = False`/`d3d9.invariantPosition = False`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `d3d11.invariantPosition = False` (for D3D11/D3D10 applications) or `d3d9.invariantPosition = False` (for D3D9/D3D8 applications) has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d9.lenientClear`

Decides whether or not we fastpath clear anyway if we are close enough to clearing a full render target.

**Default** value: `d3d9.lenientClear = False`

Supported values: `True`, `False`

**Recommended** value: `d3d9.lenientClear = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `d3d9.lenientClear = True` (for D3D9/D3D8 applications) has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d9.floatEmulation`

Force toggle anything * 0 emulation. Setting it to `True` will use a faster but less accurate approach that works for most games.

**Default** value: `d3d9.floatEmulation = Auto`

Supported values:

 - `True`: Use a faster but less accurate approach. Good enough for most games

 - `False`: Disable float emulation completely

 - `Strict`: Use a slower but more correct approach. Necessary for some games

 - `Auto`: DXVK will pick automatically

**Recommended** value: `d3d9.floatEmulation = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `d3d9.floatEmulation = True` (for D3D9/D3D8 applications) has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d9.cachedDynamicBuffers` (up to DXVK-GPLALL 2.6.4 and up to DXVK-GPLALL 2.7.1)

Allocates dynamic resources in `D3DPOOL_DEFAULT` in cached system memory rather than uncached memory or host-visible VRAM, in order to allow fast readback from the CPU.
This may reduce GPU-bound performance.

**Default** value: `d3d9.cachedDynamicBuffers = False`

Supported values: `True`, `False`

**Recommended** value: Depends on end-user setup.

Observations from **Digger1955**'s own testing:

`d3d9.cachedDynamicBuffers = True` when used as a per-game performance tweak may help to get higher application performance in overuse (oversubscription) situations of Device-Local, Host-Visible VRAM-heap (`Vidmem heap 2` in DXVK HUD on AMD GCN GPUs when ReBAR/SAM disabled) or VRAM-limited situations by allocating approximately 100-300 MB of memory (the exact value may be larger and depends on application) from VRAM to RAM, in addition to its main purpose. Additional Info:
 - https://asawicki.info/news_1740_vulkan_memory_types_on_pc_and_how_to_use_them
 - https://gpuopen.com/learn/video-memory-profiling-wpa/

`d3d9.cachedDynamicResources = True` usually improves CPU-bound performance and may (or may not) reduce GPU-bound performance.

`d3d9.cachedDynamicBuffers = True` is universally beneficial for performance on ARM System-on-Chips (SoCs) (Qualcomm/MediaTek/Rockchip etc.) and theirs GPUs (Adreno/Mali/PowerVR etc.), due to their underlying architecture. If ARM SoC is used - `d3d9.cachedDynamicBuffers = True` is the recommended value. Additional Info:
 - [e3d3f69](https://github.com/doitsujin/dxvk/commit/e3d3f69fe3707a6c0b6886262d404f5af92b4b33) - [dxvk] Always re-route mapped allocations to cached memory on tilers
 - https://docs.vulkan.org/samples/latest/samples/performance/constant_data/README.html

`d3d9.cachedDynamicBuffers = True` is also beneficial for performance on External GPUs (eGPU). If eGPU is used - `d3d9.cachedDynamicBuffers = True` is the recommended value. Additional Info: 
 - https://github.com/doitsujin/dxvk/issues/3694 
 - https://github.com/ewagner12/all-ways-egpu/wiki/AMD-Performance-Fixes

If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value, unless you are using ARM SoC or External GPU (eGPU). 

#### `d3d9.cachedWriteOnlyBuffers` (DXVK-GPLALL 2.6.5 and later - replaces `d3d9.cachedDynamicBuffers`)

Allocates write-only resources in `D3DPOOL_DEFAULT` in cached system memory rather than uncached memory or host-visible VRAM, in order to allow fast readback from the CPU. Only useful for buggy applications. This may reduce GPU-bound performance.

**Default** value: `d3d9.cachedWriteOnlyBuffers = False`

Supported values: `True`, `False`

**Recommended** value: `d3d9.cachedWriteOnlyBuffers = False`