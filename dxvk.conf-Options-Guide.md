# `dxvk.conf` Options Guide

This guide aims to highlight the most frequently needed and most useful options available for configuration in `dxvk.conf` to customize DXVK for the needs of a specific end user and to provide the recommendations to achieve the best possible performance without significantly reducing image quality. Both upstream DXVK and DXVK-ALL options are presented here. If the option is not mentioned in this guide, then usually there is no need to change it, but still all options and their respective descriptions are specified in `dxvk.conf`. DXVK HUD options are specified in [README.md](https://github.com/Digger1955/dxvk-all).

## Quick Start Guide

DXVK-ALL by default, i.e. no user actions needed, configured as:

```
 dxvk.enableAsync = True
 dxvk.asyncCompileThreshold = 2
 dxvk.framePace = "max-frame-latency"
 dxvk.latencySleep = True
 dxvk.latencyTolerance = 1000
 dxvk.allowFse = True
 d3d9.maxFrameLatency = 1
 dxgi.maxFrameLatency = 1
```

`dxvk.enableAsync = True` enables asynchronous pipeline compilation (Async). `dxvk.asyncCompileThreshold = 2` - lowest possible safe value for any application, with which there is no any startup failures or critical rendering issues.

Default `dxvk.framePace = "max-frame-latency"` option and related settings aim to provide stable frametimes, input latency and image smoothness combined with highest possible FPS with lowest CPU load. It is the configuration that is recommended for real-world usage. Default configuration works better than upstream DXVK, if user needs any FPS Limiter. 

If user requires to achieve even better input latency similar to NVIDIA Reflex/AMD Anti-Lag/Intel XeLL solutions, at the expense of higher CPU load than upstream DXVK, and, therefore, lower Max FPS., then `low-latency-vrr-x` mode should be manually activated by user. `"low-latency-vrr-x"` is a special option, which requires to specify display refresh rate, instead of `x`. For example, if user has 360 Hz display, then option must be `"low-latency-vrr-360"`:

```
dxvk.framePace = "low-latency-vrr-360"
```

This mode does not strictly require VRR display, but it is designed for VRR displays and works better than `low-latency` on such displays. This is the recommended mode for everyday usage. It works better than `low-latency` mode, if user needs any FPS Limiter.

In summary:

 - Set `dxvk.framePace = "max-frame-latency"`, to get the highest possible Min/Avg/Max FPS with stable frametimes, input latency, image smoothness and lowest CPU load.
 - Set `dxvk.framePace = "low-latency-vrr-x"`, where `x` - display's refresh rate, to get the best input delay.

More information on how to properly configure DXVK-ALL and tune it for user's system and use-case provided below.

### **Digger1955** `dxvk.conf` config addition

```
# **Digger1955** dxvk.conf config addition

# Addition to the default set of DXVK-ALL config options,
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
# d3d9.cachedWriteOnlyBuffers = True

# If you are using DXVK FPS Limiter:

# dxgi.maxFrameRate = Your FPS Limit Value
# d3d9.maxFrameRate = Your FPS Limit Value

# It is **STRONGLY RECOMMENDED** to disable any other in-game/third-party FPS Limiter
# and VSync for DXVK FPS Limiter to work properly.
#
# FPS Limit calculation for VRR/FreeSync/G-Sync displays:
# RefreshRate-(RefreshRate*(RefreshRate/3600)) = FPS Limit
#
# Examples: 
# - 60-(60*(60/3600)) = 59; 
# - 90-(90*(90/3600)) = 87.75 = 88 (apporx.);
# - 120-(120*(120/3600)) = 116; 
# - 144-(144*(144/3600)) = 138.24 = 138 (approx.); etc.
#
# Common recommendations for FPS Limit values, depending on target, end-user configuration and application:
# 
# - Equal to or slightly higher(non-VRR)/lower(VRR) (+- 5-10%) than display refresh rate; 
# - Equal to or slightly higher(non-VRR)/lower(VRR) (+- 5-10%) than 1/2 display refresh rate;
# - Equal to or slightly higher(non-VRR)/lower(VRR) (+- 5-10%) than 1/4 display refresh rate.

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

## Async Options

#### `dxvk.enableAsync`

```
# Originally started as hacky solution for shader compilation stutter in dxvk.
# Similar solution was later added to dxvk itself and promptly removed.
# This option allows to enable or disable that solution.
# Enabling this solution results in a lot less shader compilation stuttering
# by preparing pipelines asynchronously, which means not blocking the main thread.
# Miscellaneous graphical issues (not necessarily) may occur, while shaders are compiling for the first time.
```

**Default** value: `dxvk.enableAsync = True`

Supported values: `True`, `False`

**Recommended** value: `dxvk.enableAsync = True`

#### `dxvk.asyncCompileThreshold`

```
# Controls the amount of pipelines, which will be compiled asynchronously.
# Value specifies required number of previous frames, 
# in which there were draw calls to the render target, 
# to trigger asynchronous pipeline compilation.
#
# The lower this value is, the more pipelines will be compiled asynchronously,
# the less amount of stutters from pipeline compilation will be happening, but
# the more graphical issues (not necessarily) may occur.
#
# Common rule is: the older the game - the lower the value can be set, 
# in order to get the best performance, without any critical issues.
#
# Based on testing, for the vast majority of applications:
#
# D3D8/D3D9-applications: `dxvk.asyncCompileThreshold = 0`
# D3D10/D3D11-applications: `dxvk.asyncCompileThreshold = 2`, sometimes `dxvk.asyncCompileThreshold = 1` is possible without any startup failures or critical rendering issues.
#
# DO NOT report any issues with this option set to 0 or 1.
#
# In order to minimize the drawbacks of Async, the recommended course of actions is:
#
# 1. On first launch and during first gameplay session - 
# use the lowest possible value of dxvk.asyncCompileThreshold 
# for specific application to let the GPU Driver compile Shader Cache.
# 2. On subsequent sessions use the value of dxvk.asyncCompileThreshold,
# with which there are no graphical issues and minimal amount of stuttering.
```

**Default** value: `dxvk.asyncCompileThreshold = 2`

Supported values: from `0` to `6`

**Recommended** value: Depends on application.

## Low Latency Frame Pacing Options

#### `dxvk.framePace`

```
# Frame pacing mode managing CPU-GPU synchronization.
#
# "max-frame-latency" provides stable latency in the GPU-limit as long as GPU render times are stable. 
# Latency generally is higher but offers great visual smoothness. 
# "max-frame-latency" is the behaviour of upstream dxvk. 
# Frame i won't start as long as frame (i-1)-x isn't finished, 
# where x is the value of dxgi.maxFrameLatency / d3d9.maxFrameLatency. 
# This pacing usually looks smooth, but has latency issues when GPU bound. Optimized for highest fps.
# "max-frame-latency" is the default frame pacing mode, due to improvements,
# such as improved Sleep, which provides precise and efficient FPS limiting,
# removed refresh rate heuristics, which interfered with FPS limiter, etc.
# It has advantages in games that provide inconsistent CPU frametimes.
# Also, it does not sacrifice performance or energy efficiency.
#
# "min-latency" possibly provides the lowest latency (low-latency can be quicker in some situations), 
# and offers less fps in the GPU-limit due to stalling the GPU between frames. 
# Generally not recommended, but helpful to get insights to fine-tune the low-latency mode 
# and possibly is useful for running games in the CPU-limit. 
# "min-latency" is essential like max-frame-latency-0 (not selectable for the mode above), 
# which means the start of a frame will wait until the previous one is finished. 
# CPU/GPU no longer overlap during the transition from one frame to another 
# and thus a lot of fps are sacrificed for prioritizing low latency. 
# This mode is generally not recommended, but might be useful to get insights.
#
# "low-latency"  provides lower latency in the GPU-limit
# and can be fine-tuned via dxvk.lowLatencyOffset and dxvk.lowLatencyAllowCpuFramesOverlap.
#`"low-latency" is the default mode: 
# it combines high fps throughput with excellent game responsiveness and low input lag. 
# Looking at a scale of a few seconds, pacing is usually more accurate in time than max-frame-latency
# since latency variations are minimized, especially when moving in and out of the GPU limit 
# and when GPU frametimes vary a lot while being GPU bound. 
# Looking at the pacing frame by frame, this mode relies on the game providing stable frame times for smoothness. 
# When the game generates occasional stutters, 
# these are filtered out nicely such that they don't interfere with the presentation of the other frames.
#
# "low-latency-vrr-x" is a special option, which requires to specify display refresh rate, instead of x. 
# For example, if user has 360 Hz display, then option must be "low-latency-vrr-360". 
# This mode does not strictly require VRR display, 
# but it is designed for VRR displays and works better than "low-latency" on such displays. 
# It is the recommended low-latency mode for any display.
# Selecting a refresh rate smaller than the monitor's refresh rate will lower the chance and/or lower the duration frames will go into V-Sync buffering. 
# "low-latency-vrr-x" mode implicitly derives v-blanks based on render times and given refresh rate of x Hz. 
# This mode works with x11-flip, Xwayland and native Wayland (can be enabled in Wine via DISPLAY= ). 
# "low-latency-vrr-x" mode can also be fine-tuned via dxvk.lowLatencyOffset and dxvk.lowLatencyAllowCpuFramesOverlap.
#
# "low/min-latency" also supports its own fps-limiting enabled via common variables. 
# The difference of "low-latency-vrr-x" mode is that it performs the (predictive) limiting at the end of the frame, instead of the start.
#
# Supported values: "max-frame-latency", "min-latency", "low-latency" and "low-latency-vrr-x", where `x` - display's refresh rate.
```

**Default** value: `dxvk.framePace = "max-frame-latency"`

Supported values: `"max-frame-latency"`, `"min-latency"`, `"low-latency"` and `"low-latency-vrr-x"`, where `x` - display's refresh rate.

**Recommended** value: `dxvk.framePace = "max-frame-latency"`

Observations from **Digger1955**'s own testing:

1. [Benchmarks](https://github.com/Digger1955/dxvk-all/wiki/Benchmarks).

2. `"low-latency"`/`"low-latency-vrr-x"` modes **GREATLY** improve input delay.

3. Since [2.6.5-1](https://github.com/Digger1955/dxvk-all/releases/tag/DXVK-GPLALL-2.6.5-1)/[2.7.1-2](https://github.com/Digger1955/dxvk-all/releases/tag/DXVK-GPLALL-2.7.1-2) image smoothness (frame times, frame pacing) is more stable in `"low-latency-vrr-x"` mode in comparison to `low-latency` mode, even on non-VRR displays, and therefore it is the low-latency mode that is recommended to use. 

4. `"low-latency-vrr-x"` is properly working on Windows in Windowed, Borderless Windowed and Exclusive Fullscreen modes with and without Multi-Plane Overlays (MPO) and Full-Screen Optimizations (FSO).

5. Selecting a refresh rate smaller than the monitor's refresh rate for `"low-latency-vrr-x"` mode is not recommended, due to worse frame pacing.

Common recommendations are:

 - Set `dxvk.framePace = "max-frame-latency"`, to get the highest possible Min/Avg/Max FPS with stable frametimes, input latency, image smoothness and lowest CPU load.
 - Set `dxvk.framePace = "low-latency-vrr-x"`, where `x` - display's refresh rate, to get the best input delay.

### Upstream DXVK Low Latency Frame Pacing Options

#### `dxvk.latencySleep`

```
# Controls latency sleep and Nvidia Reflex support.
#
# Supported values:
# - Auto: By default, DXVK only supports latency sleep in D3D11 games that
#         use Reflex if the graphics driver supports VK_NV_low_latency2,
#         and if dxvk-nvapi is enabled in Proton.
# - True: Enables built-in latency reduction based on internal timings 
#         for `max-frame-latency` mode - default value. 
#         This assumes that input sampling for any given frame happens after
#         the D3D9 or DXGI Present call returns; games that render and present
#         asynchronously will not behave as intended.
#         Similarly, this will not have any effect in games with built-in frame
#         rate limiters, or if an external limiter (such as MangoHud) is used.
#         In some games, enabling this may reduce performance or lead to less
#         consistent frame pacing.
#         The implementation will either use VK_NV_low_latency2 if supported
#         by the driver, or a custom algorithm.
# - False: Disable Reflex support as well as built-in latency reduction.
#         Set dxvk.latencySleep = False to enable netborg-afps Low Latency Frame Pacing dxvk.framePace modes.
```

**Default** value: `dxvk.latencySleep = True`

**Recommended** value: Depends on end-user configuration:

 - `dxvk.latencySleep = True` for `max-frame-latency` mode;
 - `dxvk.latencySleep = False` to disable Upstream DXVK Low Latency Frame Pacing for `max-frame-latency` mode;
 - `dxvk.latencySleep = False` for netborg-afps Low Latency Frame Pacing.

#### `dxvk.latencyTolerance`

```
# Tolerance for the latency sleep heuristic, in microseconds. Higher values
# increase latency, but may lead to better frame pacing in some cases. Does
# not have any effect if NV_low_latency2 is used.
```

**Default** value: `dxvk.latencyTolerance = 1000`

Supported values: Any non-negative number

**Recommended** value: `dxvk.latencyTolerance = 1000`

#### `dxvk.disableNvLowLatency2`

```
# Disables the use of VK_NV_low_latency2. This will make Reflex unavailable
# in games, and if dxvk.latencySleep is set to True, a custom algorithm will
# be used for latency control. By default, the extension will not be used in
# 32-bit applications due to driver issues.
```

**Default** value: `dxvk.disableNvLowLatency2 = Auto`

Supported values: `Auto`, `True`, `False`

**Recommended** value: `dxvk.disableNvLowLatency2 = Auto`.

### netborg-afps Low Latency Frame Pacing Options

#### `dxvk.lowLatencyOffset`

```
# Allows fine-tuning the "low-latency" frame pacing mode. 
#
# Positive value will make frames start later by the given amount (in microseconds), 
# which make it less likely to run into buffering and thus may improve latency. 
# Positive value might improve responsiveness, although only very slightly, but may be relevant for edge cases. 
# Negative values will make frames start earlier by the given amount (in microseconds), 
# and thus those frames will more likely run into buffering, which in turns may increase fps.
# In other words, this option has an effect on the percentage of frames which go into GPU buffering and/or v-sync buffering. 
# A value of zero will make 50% of frames go (mostly slightly) into buffering, since for most games, 
# the prediction is so accurate that it will average out to 0 microseconds.
# For 360 fps gameplay, you may want to experiment with values in the range of -100 to 100. 
# For less fps, you may want to use larger values respectively.
# The offset is applied after predictions have been made to align the frame, but doesn't affect fps limiting.
```

**Default** value: `dxvk.lowLatencyOffset = 0`

Supported values: from `-10000` to `10000`

**Recommended** value: `dxvk.lowLatencyOffset = -10000`

Observations from **Digger1955**'s own testing:

1. It is **NOT RECOMMENDED** to set positive values for `dxvk.lowLatencyOffset` option, because setting such values significantly degrades performance and image smoothness for small (if any) improvement to input delay.

2. It is recommended to try negative values for `dxvk.lowLatencyOffset` option, because setting such values improves performance and image smoothness for small (if any) penalty to input delay. Usually for 60 Hz refresh rate display:

  - For best performance/delay ratio recommended value is `dxvk.lowLatencyOffset = 0`

  - For best performance and visual smoothness recommended value is `dxvk.lowLatencyOffset = -10000`

  - For GPU drivers that do not have `VK_KHR_present_id/id2` and `VK_KHR_present_wait/wait2` extensions recommended value is `dxvk.lowLatencyOffset = -10000`.

  - If you are using any kind of FPS Limiter recommended value is `dxvk.lowLatencyOffset = -10000`

**Additional Info:** [GitHub Link](https://github.com/doitsujin/dxvk/pull/4654#issuecomment-3532547124)

#### `dxvk.lowLatencyAllowCpuFramesOverlap`

```
# Determines whether a frame is allowed to begin 
# before finishing processing the cpu-part of the previous one, 
# when low-latency frame pacing is used. 
# Snappiness may be improved when disallowing overlap. 
# On the other hand, this might also decrease fps in certain cases.
# In case a game is generating a very high load (or specific load) on dxvk's CS thread (see DXVK_HUD=cs), 
# setting dxvk.lowLatencyAllowCpuFramesOverlap = False 
# will prevent the CS thread queue from creating additional latency. 
# By default, this option is set to True, because setting it to False 
# can lead to certain type of stutters being magnified, for example from shader compiling, 
# which can lead to strong fps loss in those cases.
```

**Default** value: `dxvk.lowLatencyAllowCpuFramesOverlap = True`

Supported values: `True`, `False`

**Recommended** value: `dxvk.lowLatencyAllowCpuFramesOverlap = False`

Observations from **Digger1955**'s own testing:

1. If you have high-performance CPU or application is not CPU-bound - recommended value is `dxvk.lowLatencyAllowCpuFramesOverlap = False`. It leads to lower input delay with no decrease in performance.

2. If you are using any kind of FPS Limiter - recommended value is `dxvk.lowLatencyAllowCpuFramesOverlap = False`. It leads to lower input delay with no decrease in performance.

## Screen Mode, FPS Limiter, Frame Latency Options

#### `dxvk.allowFse`

```
# Allows the Vulkan driver to opt-in to exclusive full-screen mode on
# Windows. Certain features, such as variable refresh rate or HDR, will
# not work without this setting, however enabling may break certain
# games that use additional GDI windows, and it may also break alt+tab.
#
# This setting has no effect on non-Windows platforms.
```

**Note:** Starting from 2.6.9-1 Fullscreen Exclusive (FSE) is converted to an emulated Fullscreen Exclusive (eFSE) that uses Independent Flip (iFlip). As a result, enabling Fullscreen Exclusive should not break any functionality of application and provide the best latency and performance.

**Default** value: `dxvk.allowFse = True`

Supported values: `True`, `False`

**Recommended** value: `dxvk.allowFse = True`

#### `dxgi.maxFrameRate`/`d3d9.maxFrameRate`

```
# Enables frame rate limiter. The main purpose of this is to work around
# bugs in games that have physics or other simulation tied to their frame
# rate, but do not provide their own limiter.
#
# It is **STRONGLY RECOMMENDED** to disable any other in-game/third-party 
# FPS Limiter and VSync for DXVK FPS Limiter to work properly.
#
# FPS Limit calculation for VRR/FreeSync/G-Sync displays:
# RefreshRate-(RefreshRate*(RefreshRate/3600)) = FPS Limit
#
# Examples: 
# - 60-(60*(60/3600)) = 59; 
# - 90-(90*(90/3600)) = 87.75 = 88 (apporx.);
# - 120-(120*(120/3600)) = 116; 
# - 144-(144*(144/3600)) = 138.24 = 138 (approx.); etc.
#
# Common recommendations for FPS Limit values, depending on target, end-user configuration and application:
# 
# - Equal to or slightly higher(non-VRR)/lower(VRR) (+- 5-10%) than display refresh rate; 
# - Equal to or slightly higher(non-VRR)/lower(VRR) (+- 5-10%) than 1/2 display refresh rate;
# - Equal to or slightly higher(non-VRR)/lower(VRR) (+- 5-10%) than 1/4 display refresh rate.
```

**Default** value: `dxgi.maxFrameRate = -1` (for D3D11/D3D10 applications) and `d3d9.maxFrameRate = -1` (for D3D9/D3D8 applications)

Supported values:

 - `-1`: Always disables the limiter;

 - `n`: Limit to n frames per second.

**Recommended** value: Depends on end-user configuration.

#### `dxgi.maxFrameLatency`/`d3d9.maxFrameLatency`

```
# Enforce a stricter maximum frame latency. Overrides the application
# setting specified by calling IDXGIDevice::SetMaximumFrameLatency.
# Setting this to 0 will have no effect.
```

**Default** value: `dxgi.maxFrameLatency = 1` (for D3D11/D3D10 applications) and `d3d9.maxFrameLatency = 1` (for D3D9/D3D8 applications)

Supported values : from `0` to `16`

**Recommended** value: `dxgi.maxFrameLatency = 1` (for D3D11/D3D10 applications) and `d3d9.maxFrameLatency = 1` (for D3D9/D3D8 applications)

Observations from **Digger1955**'s own testing:

Recommended value allows to combine high performance `dxvk.framePace = "max-frame-latency"` mode and lower input latency similar to `dxvk.framePace = "low-latency"`. It may also improve frame time stability and, as a result, image smoothness in certain scenarios. 

For example, tests showed that `dxgi.maxFrameLatency=1`/`d3d9.maxFrameLatency=1` improves input latency, frame time stability and image smoothness on Windows on AMD GPUs in Exclusive Fullscreen/Borderless/Windowed modes without MPO.

#### `dxvk.minSwapchainLatency`

```
# Minimizes swapchain latency by allocating only minImageCount (double-buffering)
# instead of the minImageCount + 1 (triple-buffering).
# Reduces input-to-display latency by up to ~1 frame (16.67ms at 60fps).
```

**Default** value: `dxvk.minSwapchainLatency = False`

Supported values: 

 - `True`: `minImageCount` (double-buffering) for lowest latency;

 - `False`:`minImageCount + 1` (triple-buffering).

**Recommended** value: Depends on end-user configuration.

Observations from **Digger1955**'s own testing:

`dxvk.minSwapchainLatency = True` may have positive effect on GPU-bound performance with VSync disabled. Default value is `dxvk.minSwapchainLatency = False`, due to possibly unstable frame pacing with VSync enabled in GPU-bound applications. **Additional Info:**

 - https://www.4rknova.com/blog/2025/09/12/triple-buffering 
 - https://docs.vulkan.org/samples/latest/samples/performance/hpp_swapchain_images/README.html

## Performance Tweaks

#### `dxvk.enableDescriptorUpdateTemplates`

```
# Controls descriptor update templates
#
# On 32-bit wine, vkUpdateDescriptorSets has significant overhead due
# to struct conversion, so we should use descriptor update templates.
# For 64-bit applications, using templates is slower on some drivers.
# Important: It is not enabled by default in upstream DXVK, due to environments,
# where it can't be used. Such environments probably are:
# 1) VirGL / Mesa Venus (Vulkan Virtualization);
# 2) Layered API Translation (e.g., MoltenVK on macOS);
# 3) x86-to-ARM emulators - FEX-Emu/Box64 and the underlying Winlator or other similar software.
# If you are using DXVK in such environments,
# be sure to check performance/stability effect of disabling this option.
```

**Default** value: `dxvk.enableDescriptorUpdateTemplates = True`

Supported values: `True`, `False`

**Recommended** value: `dxvk.enableDescriptorUpdateTemplates = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `dxvk.enableDescriptorUpdateTemplates = True` has improved CPU-bound performance without introducing any performance/stability issues on test system. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d11.maxTessFactor`

```
# Overrides the maximum allowed tessellation factor. This can be used to
# improve performance in titles which overuse tessellation.
```

**Default** value: `d3d11.maxTessFactor = 0`

Supported values: from `8` to `64`

**Recommended** value: `d3d11.maxTessFactor = 8`

Observations from **Digger1955**'s own testing:

It is recommended to set `d3d11.maxTessFactor = 8`, to get the best performance/quality ratio, because there are many D3D11 applications that overuse tessellation. Most of them are NVIDIA-sponsored and using NVIDIA GameWorks. For example: Watch Dogs 2, Far Cry 4, Final Fantasy XV, etc.

#### `d3d11.relaxedBarriers`

```
# Enables relaxed pipeline barriers around UAV writes.
#
# Ignores write-after-write hazards in compute shaders, and all UAV
# hazards in graphics shaders. This may improve performance in some
# games, but may also introduce rendering issues. Please don't report
# bugs with the option enabled.
```

**Default** value: `d3d11.relaxedBarriers = False`

Supported values: `True`, `False`

**Recommended** value: `d3d11.relaxedBarriers = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `d3d11.relaxedBarriers = True` has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d11.relaxedGraphicsBarriers`

```
# Enables relaxed UAV pipeline barriers in graphics shaders only.
#
# Similar to the relaxedBarriers option, except it does not apply to
# compute UAVs. Please do not report bugs with this option enabled.
```

**Default** value: `d3d11.relaxedGraphicsBarriers = False`

Supported values: `True`, `False`

**Recommended** value: `d3d11.relaxedGraphicsBarriers = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `d3d11.relaxedGraphicsBarriers = True` has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d11.cachedDynamicResources`

```
# Allocates dynamic resources with the given set of bind flags in
# cached system memory rather than uncached memory or host-visible
# VRAM, in order to allow fast readback from the CPU. This is only
# useful for buggy applications, and may reduce GPU-bound performance.
```

**Default** value: `d3d11.cachedDynamicResources = ""`

Supported values: Any combination of the following:

 - `v` - Vertex buffers
 - `i` - Index buffers
 - `c` - Constant buffers
 - `r` - Shader resources
 - `a` - All dynamic resources

**Recommended** value: Depends on end-user configuration and application.

Observations from **Digger1955**'s own testing:

`d3d11.cachedDynamicResources = "a"` when used as a per-game performance tweak may help to get higher application performance in overuse (oversubscription) situations of Device-Local, Host-Visible VRAM-heap (`Vidmem heap 2` in DXVK HUD on AMD GPUs when ReBAR/SAM disabled) or VRAM-limited situations by allocating approximately 100-300 MB of memory (the exact value may be larger and depends on application) from VRAM to RAM, in addition to its main purpose. **Additional Info:**

 - https://asawicki.info/news_1740_vulkan_memory_types_on_pc_and_how_to_use_them
 - https://gpuopen.com/learn/video-memory-profiling-wpa/

`d3d11.cachedDynamicResources = "a"` usually improves CPU-bound performance and may (or may not) reduce GPU-bound performance. **Additional Info:**

 - https://github.com/doitsujin/dxvk/issues/5885#issuecomment-5567115755
 - https://github.com/doitsujin/dxvk/issues/5885#issuecomment-5568441813
 - https://github.com/doitsujin/dxvk/issues/5885#issuecomment-5574456193

`d3d11.cachedDynamicResources = "a"` is universally beneficial for performance on ARM System-on-Chips (SoCs) (Qualcomm/MediaTek/Rockchip etc.) and theirs GPUs (Adreno/Mali/PowerVR etc.), due to their underlying architecture. If ARM SoC is used - `d3d11.cachedDynamicResources = "a"` is the recommended value. **Additional Info:**

 - [e3d3f69](https://github.com/doitsujin/dxvk/commit/e3d3f69fe3707a6c0b6886262d404f5af92b4b33) - [dxvk] Always re-route mapped allocations to cached memory on tilers
 - https://docs.vulkan.org/samples/latest/samples/performance/constant_data/README.html

`d3d11.cachedDynamicResources = "a"` is also beneficial for performance on External GPUs (eGPU). If eGPU is used - `d3d11.cachedDynamicResources = "a"` is the recommended value. **Additional Info:**

 - https://github.com/doitsujin/dxvk/issues/3694 
 - https://github.com/ewagner12/all-ways-egpu/wiki/AMD-Performance-Fixes

If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value, unless you are using ARM SoC or External GPU (eGPU). 

#### `d3d11.samplerAnisotropy`/`d3d9.samplerAnisotropy`

```
# Overrides anisotropic filtering for all samplers. Set this to a positive
# value to enable AF for all samplers in the game, or to 0 in order to
# disable AF entirely. Negative values will have no effect.
#
# Forcing anisotropy is known to break passes that rely on
# bilinear filtering, or in other situations when an application
# relies on fine grained control over samplers. Please do not report
# bugs with this option enabled.
```

**Default** value: `d3d11.samplerAnisotropy = -1`/`d3d9.samplerAnisotropy = -1`

Supported values: from `0` to `16`

**Recommended** value: Do not set, if you have any other ways to configure AF.

Observations from **Digger1955**'s own testing:

Forcing low AF factor or disabling AF can be used to improve performance in titles that have bugged AF implementation and/or do not provide ways for configuring AF.

Examples of applications with bugged AF implementatiton: 

 - [MechWarrior 5: Mercenaries](https://old.reddit.com/r/OutreachHPG/comments/ea4tf7/mechwarrior_5_anisotropy_quality_at_0x_big_fps/); 
 - [Tom Clancy's Ghost Recon Wildlands](https://old.reddit.com/r/GhostRecon/comments/ddjfzk/is_the_anisotropic_filtering_bugged/);
 - [etc. Links](https://old.reddit.com/r/pcgaming/comments/b1denx/if_it_is_widely_known_that_anisotropic_filtering/).

Forcing high AF factor can be used to improve image quality in titles that do not provide settings for configuring AF.

Examples of applications without AF settings: 

 - Titan Quest Anniversary Edition; 
 - Star Wars: Battlefront II (2005).

Common recommendations are:

 - Set `d3d11.samplerAnisotropy = 4`/`d3d9.samplerAnisotropy = 4`, to get the best performance/quality ratio.
 - Set `d3d11.samplerAnisotropy = 16`/`d3d9.samplerAnisotropy = 16`, to get the best image quality.

#### `d3d11.invariantPosition`/`d3d9.invariantPosition`

```
# Declares vertex positions as invariant in order to solve
# potential Z-fighting issues at a small performance cost.
```

**Default** values: `d3d11.invariantPosition = True`/`d3d9.invariantPosition = True`

Supported values: `True`, `False`

**Recommended** values: `d3d11.invariantPosition = False`/`d3d9.invariantPosition = False`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `d3d11.invariantPosition = False` (for D3D11/D3D10 applications) or `d3d9.invariantPosition = False` (for D3D9/D3D8 applications) has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d9.lenientClear`

```
# Decides whether or not we fastpath clear anyway if we are close enough to
# clearing a full render target.
```

**Default** value: `d3d9.lenientClear = False`

Supported values: `True`, `False`

**Recommended** value: `d3d9.lenientClear = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `d3d9.lenientClear = True` (for D3D9/D3D8 applications) has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d9.floatEmulation`

```
# Force enable/disable floating point quirk emulation
#
# Force toggle anything * 0 emulation
# Setting it to True will use a faster but less accurate approach that works for most games.
```

**Default** value: `d3d9.floatEmulation = Auto`

Supported values:

 - `True`: Use a faster but less accurate approach. Good enough for most games

 - `False`: Disable float emulation completely

 - `Strict`: Use a slower but more correct approach. Necessary for some games

 - `Auto`: DXVK will pick automatically

**Recommended** value: `d3d9.floatEmulation = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by **Digger1955** setting option `d3d9.floatEmulation = True` (for D3D9/D3D8 applications) has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d9.cachedWriteOnlyBuffers`

```
# Cached write-only Buffers
#
# Allocates write-only resources in D3DPOOL_DEFAULT in
# cached system memory rather than uncached memory or host-visible
# VRAM, in order to allow fast readback from the CPU. This is only
# useful for buggy applications, and may reduce GPU-bound performance.
```

**Default** value: `d3d9.cachedWriteOnlyBuffers = False`

Supported values: `True`, `False`

**Recommended** value: Depends on end-user configuration and application.

Observations from **Digger1955**'s own testing:

`d3d9.cachedWriteOnlyBuffers = True` when used as a per-game performance tweak may help to get higher application performance in overuse (oversubscription) situations of Device-Local, Host-Visible VRAM-heap (`Vidmem heap 2` in DXVK HUD on AMD GCN GPUs when ReBAR/SAM disabled) or VRAM-limited situations by allocating approximately 100-300 MB of memory (the exact value may be larger and depends on application) from VRAM to RAM, in addition to its main purpose. **Additional Info:**

 - https://asawicki.info/news_1740_vulkan_memory_types_on_pc_and_how_to_use_them
 - https://gpuopen.com/learn/video-memory-profiling-wpa/

`d3d9.cachedWriteOnlyBuffers = True` usually improves CPU-bound performance and may (or may not) reduce GPU-bound performance.

`d3d9.cachedWriteOnlyBuffers = True` is universally beneficial for performance on ARM System-on-Chips (SoCs) (Qualcomm/MediaTek/Rockchip etc.) and theirs GPUs (Adreno/Mali/PowerVR etc.), due to their underlying architecture. If ARM SoC is used - `d3d9.cachedWriteOnlyBuffers = True` is the recommended value. **Additional Info:**

 - [e3d3f69](https://github.com/doitsujin/dxvk/commit/e3d3f69fe3707a6c0b6886262d404f5af92b4b33) - [dxvk] Always re-route mapped allocations to cached memory on tilers
 - https://docs.vulkan.org/samples/latest/samples/performance/constant_data/README.html

`d3d9.cachedWriteOnlyBuffers = True` is also beneficial for performance on External GPUs (eGPU). If eGPU is used - `d3d9.cachedWriteOnlyBuffers = True` is the recommended value. **Additional Info:**

 - https://github.com/doitsujin/dxvk/issues/3694 
 - https://github.com/ewagner12/all-ways-egpu/wiki/AMD-Performance-Fixes

If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value, unless you are using ARM SoC or External GPU (eGPU). 