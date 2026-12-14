## DXVK-ALL 2.6.10-1 (DXVK-Async-LowLatency 2.6.10-1)

Based on DXVK 2.6.2 and commits from DXVK 2.7 and later, DXVK-Async 1.10.3 and DXVK GPLAsync 2.7.1-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/main/patches/dxvk-gplasync-2.7.1-1.patch?ref_type=heads), DXVK Low Latency 2.7.1-[commit cfc119b](https://github.com/netborg-afps/dxvk-low-latency/commit/cfc119b67d07b9691ea7ee24f4f83808a6a05529).

It consists of:
 - DXVK-ALL-GCC-WinMacLinux-SSE2-O3-LTO 2.6.10-1
 - DXVK-ALL-GCC-WinMacLinux-SSE4.2-O3-LTO-ZEN3 2.6.10-1
 - DXVK-ALL-GCC-WinMacLinux-SSE4.2-O3-LTO-SKYLAKE 2.6.10-1
 - DXVK-ALL-MSVC-Windows-SSE2-O1_Oi_Ob3-LTCG 2.6.10-1
 - DXVK-ALL-MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64 2.6.10-1
 - DXVK-ALL-MSVC-Windows-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64 2.6.10-1
 - DXVK Native-ALL-GCC-SSE2-O3-LTO 2.6.10-1
 - DXVK Native-ALL-GCC-SSE4.2-O3-LTO-ZEN3 2.6.10-1
 - DXVK Native-ALL-GCC-SSE4.2-O3-LTO-SKYLAKE 2.6.10-1
 - Source Code
 - dxvk.conf

**Release Notes:**

### **!!! ATTENTION !!!** **GPU Shader Cache created on previous 2.6.x versions is incompatible with this release. Clear Vulkan GPU Shader Cache before using this release, in order to avoid GPU hangs on applications startup. DO NOT TRY TO RUN DXVK-ALL WITH OLD DXVK-GPLALL VULKAN SHADER CACHE.**

Eighth maintenance release of 2.6.x branch.

**IMPORTANT:** Project's [Wiki](https://github.com/Digger1955/dxvk-all/wiki/dxvk.conf-Options-Guide) has been globally updated. 
 - Please refer to [Quick Start Guide](https://github.com/Digger1955/dxvk-all/wiki/dxvk.conf-Options-Guide#quick-start-guide) and [Builds Reference Guide](https://github.com/Digger1955/dxvk-all/wiki/Builds-Reference-Guide) to achieve the best results on the end-user system.

**DXVK-GPLALL becomes DXVK-ALL - DXVK-Async-LowLatency**

 - This release replaces Graphics Pipeline Library (GPL) and State Cache features, with the `DXVK-Async 1.10.3-like` asynchronous pipeline compilation (Async) for the DXVK 2.6.x codebase.
   - *Reasons*:
     - https://github.com/Sporif/dxvk-async/issues/55 - State Cache never functioned properly with Async and did not allow to use GPU Shader Cache.
     - GPL was blocking the ability to properly implement Async, and since GPL feature has its own [issues on different devices](https://github.com/Digger1955/dxvk-all/wiki/Frequently-Asked-Questions-(FAQ)#q-why-gpl-is-not-used) - it was removed and there are no plans to re-implement it.
 - Since GPL is no longer implemented in this project, it was renamed to **DXVK-ALL** - **DXVK-Async-LowLatency**.
   - It is **HIGHLY RECOMMENDED** to read [`dxvk.conf` Options Guide](https://github.com/Digger1955/dxvk-all/wiki/dxvk.conf-Options-Guide#dxvkasynccompilethreshold) to find out how to properly configure Async (which is now configurable) for each application.

### **!!! ATTENTION !!!** **GPU Shader Cache created on previous 2.6.x versions is incompatible with this release. Clear Vulkan GPU Shader Cache before using this release, in order to avoid GPU hangs on applications startup. DO NOT TRY TO RUN DXVK-ALL WITH OLD DXVK-GPLALL VULKAN SHADER CACHE.**

 - **Significant changes**:
    - `ALL`: Implemented `DXVK-Async 1.10.3-like` asynchronous pipeline compilation (Async) for the DXVK 2.6.x codebase, which replaces upstream DXVK's Graphics Pipeline Library (GPL) and State Cache implementations.
      - GPL and State Cache features and their related options are removed.
      - Both Synchronous and Asynchronous pipeline compilation implementations were rewritten, simplified and improved as much as possible. GPL removal allowed to have different, specififcally tuned implementations of Synchronous and Asynchronous pipeline compilation, in order to get the best possible performance.
      - Number of CPU logical threads, that are used for pipeline compilation cannot be configured now - `dxvk.numCompilerThreads` option is removed. Instead, number of compiler threads is:
         - 2 for Synchronous Pipeline Compilation - due to the fact, that this process by nature does not get any benefit from higher amount of threads;
         - `coreCount > 8 ? std::clamp(coreCount - 6, 2u, 8u) : 2u;` for Asynchronous Pipeline Compilation, which means that:
           - Any system, that has more than 8 CPU logical threads, will have 6 threads unused (in order not to degrade OS/Application runtime performance), and will use from 2 to 8 CPU logical threads (depending on the number of available CPU logical threads);
           - Any system, that has 8 or less CPU logical threads will use 2 CPU logical threads.
         - This automatic configuration is focused on providing the best user experience by balancing out application performance vs pipeline compilation performance. Calculated number of compiler threads is the most efficient amount of threads for both Synchronous and Asynchronous pipeline compilation.
      - `dxvk.asyncCompileThreshold` config option is introduced, which controls the amount of pipelines, which will be compiled asynchronously. This option allows to tune `Async` per-application in order to get the best possible pipeline compilation times for any end-user system. **Default** value is: `dxvk.asyncCompileThreshold = 2`. **Additional Info**: [`dxvk.conf` Options Guide](https://github.com/Digger1955/dxvk-all/wiki/dxvk.conf-Options-Guide#dxvkasynccompilethreshold).
      - `DXVK_ASYNC` environment variable is removed; `dxvk.enableAsync` config option is not affected and is fully functional.
      - Improves pipeline compilation times, reduces overhead of pipeline compilation, **SIGNIFICANTLY** simplifies code and reduces DLLs size.
    - `DXVK`: [Eviction rework](https://github.com/doitsujin/dxvk/pull/6006) - [Avoid duplicate resource relocation requests](https://github.com/doitsujin/dxvk/pull/6043) - [Also evict dedicated allocations](https://github.com/doitsujin/dxvk/pull/6097) - [More memory management memes](https://github.com/doitsujin/dxvk/pull/6104)
      - Significantly improves performance under severe VRAM pressure.
    - `DXVK`: [Throttle CS chunks and command submissions](https://github.com/doitsujin/dxvk/pull/6016)
      - Improves CPU-bound performance, reduces RAM usage, improves `Alt+Tab` behaviour under stressful conditions.
    - `ALL`:  Impelemented Relative Frame Time FPS Limiter with EWMA-correction algorithm.
      - Replaces Deadline FPS Limiter, which has a problem of maintaing stable frame times on GPUs that dynamically change GPU Clock. Also, new implementation allows to further simpify and optimize FPS limiter logic - so it has lower overhead.
      - **SIGNIFICANTLY** improves frame pacing, image smoothness, precision, robustness, when FPS limiter is used. Works properly under stress conditions, `d3d9/d3d11.maxFrameLatency = 1` and `dxvk.minimizeSwapchainLatency = True`.

Next maintenance releases will have less changes, due to more significant incompatibilities between DXVK 2.6.x and next DXVK versions.

**List of ported and adapted upstream DXVK commits**:

[57d5a1e](https://github.com/doitsujin/dxvk/commit/57d5a1e48eb1776ed8aa0d91bc256b7b4735aa79) - [dxvk] Remove state cache

[822a7fc](https://github.com/doitsujin/dxvk/commit/822a7fca2830a8e2e72f3e90d2bf6274eff454f9) - [dxvk] Use COM instead of dynamic_cast for D3D11 Views

[434e2ce](https://github.com/doitsujin/dxvk/commit/434e2ce744ad70c00643da3365e718cf64dbba61) - [d3d8] Properly handle X1R5G5B5 in CheckDeviceType - [Another batch of D3D8 cleaning (with some D3D9 stuff)](https://github.com/doitsujin/dxvk/pull/5947)

[b2c2622](https://github.com/doitsujin/dxvk/commit/b2c2622c4f512af18bd5d7b0867ff807e8e5d8d5) - [d3d9] Fix window handle device resets in fullscreen mode - [Another batch of D3D8 cleaning (with some D3D9 stuff)](https://github.com/doitsujin/dxvk/pull/5947)

[496d635](https://github.com/doitsujin/dxvk/commit/496d635a82ac0148ceb2fab5eafd9cb4e4b59820) - [d3d8] Use static casts for DWORD backed enum conversions - [Another batch of D3D8 cleaning (with some D3D9 stuff)](https://github.com/doitsujin/dxvk/pull/5947)

[3c9e4c3](https://github.com/doitsujin/dxvk/commit/3c9e4c3c7846c23765e41f8ff4070f5ea035e75b) - [d3d8] Use switch statements in all format helpers - [Another batch of D3D8 cleaning (with some D3D9 stuff)](https://github.com/doitsujin/dxvk/pull/5947) with D3D9-part of [118094c](https://github.com/doitsujin/dxvk/commit/118094c0b3e8507868f8c1e30c0b59fb16130c35) - [d3d8/9] General and format helpers cleanup

[17a85e6](https://github.com/doitsujin/dxvk/commit/17a85e6b9f5a2addb867d43aa05f4e4f3979fd66) - [d3d9] Fix POSTBLENDSRGBCONVERT cap reporting and RS placement - [Another batch of D3D8 cleaning (with some D3D9 stuff)](https://github.com/doitsujin/dxvk/pull/5947)

[a57923a](https://github.com/doitsujin/dxvk/commit/a57923a956c46f2273e26d21b8636e402430fd9f) - [d3d9] Leave device in a not reset state on validation failure - [Another batch of D3D8 cleaning (with some D3D9 stuff)](https://github.com/doitsujin/dxvk/pull/5947)

[098e41a](https://github.com/doitsujin/dxvk/commit/098e41a323d4e212f1b485ad010dd005027fe5b2) - [d3d9] Ignore SetLOD calls on non-MANAGED textures - [Another batch of D3D8 cleaning (with some D3D9 stuff)](https://github.com/doitsujin/dxvk/pull/5947)

[66f252f](https://github.com/doitsujin/dxvk/commit/66f252f0ce298200bb3975b53704e6d35b2a3025) - [d3d9] Report full constant set when in SWVP mode - [Another batch of D3D8 cleaning (with some D3D9 stuff)](https://github.com/doitsujin/dxvk/pull/5947)

[6753e0c](https://github.com/doitsujin/dxvk/commit/6753e0c4bac285accfb76bffadd96c147bf7c02a) - [d3d9] Slightly clean StretchRect - [Another batch of D3D9 cleaning](https://github.com/doitsujin/dxvk/pull/5945)

[44d1e38](https://github.com/doitsujin/dxvk/commit/44d1e38d8b1e4df70af46c245fa5daacd5f3a97d) - [d3d9] Remove automatic resolving in LockImage - [Another batch of D3D9 cleaning](https://github.com/doitsujin/dxvk/pull/5945)

[d263e09](https://github.com/doitsujin/dxvk/commit/d263e09059025aebc647fb86138a95facbafe050) - [d3d9] Stretch rect merge fast path EmitCs calls - [Another batch of D3D9 cleaning](https://github.com/doitsujin/dxvk/pull/5945)

[2ebe9a6](https://github.com/doitsujin/dxvk/commit/2ebe9a6fb5a1f643a7f6662d6bfe425ac613a55b) - [d3d9] Improve GetMipSize naming - [Another batch of D3D9 cleaning](https://github.com/doitsujin/dxvk/pull/5945)

[9692a69](https://github.com/doitsujin/dxvk/commit/9692a69ef016b3534a4c1bb658d57d2ba4d6ed83) - [d3d9] Move size padding to Getter - [Another batch of D3D9 cleaning](https://github.com/doitsujin/dxvk/pull/5945)

[39e5367](https://github.com/doitsujin/dxvk/commit/39e5367f2f669228f5c32c6857f6cdd07943b06e) - [d3d9] Improve naming of late mapping buffer creation function - [Another batch of D3D9 cleaning](https://github.com/doitsujin/dxvk/pull/5945)

[7bcd023](https://github.com/doitsujin/dxvk/commit/7bcd0231a26caad5f9c38eaa6aeab6eb00575925) - [d3d9] Prevent creation of MANAGED surfaces - [Another batch of D3D9 cleaning](https://github.com/doitsujin/dxvk/pull/5945)

[67fc6eb](https://github.com/doitsujin/dxvk/commit/67fc6eb25e4eb7f5def888135d8562a9b2b248de) - [d3d9] Correct typo - [Another batch of D3D9 cleaning](https://github.com/doitsujin/dxvk/pull/5945)

[40b2ed2](https://github.com/doitsujin/dxvk/commit/40b2ed20ee637c3b20b91042bb43fc762ae85b93) - [d3d9] Validate texture dimensions - [Another batch of D3D9 cleaning](https://github.com/doitsujin/dxvk/pull/5945)

[89e9eca](https://github.com/doitsujin/dxvk/commit/89e9eca935f6b05d7775a56186a2d1b937f66bc9) - [d3d9] Align cubemap face mapping data to 16 bytes - [Another batch of D3D9 cleaning](https://github.com/doitsujin/dxvk/pull/5945)

[649c4bc](https://github.com/doitsujin/dxvk/commit/649c4bc0f0e303fcf9e21fad1c36e30ebce79b02) - [meta] Workaround a crash in EA anti cheat code signing checks.

[a78a467](https://github.com/doitsujin/dxvk/commit/a78a467cadb22bee928904290cf8e7921b121851) - [dxvk] Avoid requiring "" Vulkan extension in VR interop for empty extension string

[0847af3](https://github.com/doitsujin/dxvk/commit/0847af33b77bf4006667530d0929b04a69864bdf) - [dxvk] Lock allocator when creating imported and sparse allocations

[89b5490](https://github.com/doitsujin/dxvk/commit/89b5490ff970b1a3a0aa9a9d81a40144f14d9816) - [d3d9] Mark texture as uploaded in FlushImage - [CopyRects 2.0](https://github.com/doitsujin/dxvk/pull/5969)

[6cd3cbc](https://github.com/doitsujin/dxvk/commit/6cd3cbc99bdc1df82578c89398c9ed47e5ac525b) - [d3d9] Add warning for stalls in UpdateTextureFromBuffer - [CopyRects 2.0](https://github.com/doitsujin/dxvk/pull/5969)

[3a71f3c](https://github.com/doitsujin/dxvk/commit/3a71f3cc74ba2d7976a95184cbaccc7caa8dca85) - [d3d9] Switch texture map data to buffers early - [CopyRects 2.0](https://github.com/doitsujin/dxvk/pull/5969)

[2d0499f](https://github.com/doitsujin/dxvk/commit/2d0499f5602c42463f13f041fb7b587986c2f8ae) - [util] Fix building memory mapped file code for 64bit - [CopyRects 2.0](https://github.com/doitsujin/dxvk/pull/5969)

[227b83b](https://github.com/doitsujin/dxvk/commit/227b83b3af7b7efe85d6d1352ca12c4fbb1df366) - [d3d8] Reimplement CopyRects in the d3d8<->d3d9 bridge directly - [CopyRects 2.0](https://github.com/doitsujin/dxvk/pull/5969)

[2f0a0f6](https://github.com/doitsujin/dxvk/commit/2f0a0f6216b0384590af870fbdb3782f96781f28?w=1) - [d3d8] Clean up CopyRects related helpers

[e2d619f](https://github.com/doitsujin/dxvk/commit/e2d619fb107d705e809cd6ed9f5b217c8556a131) - [dxvk] Rename method to create allocation for sparse page table - [Shader cache race memes](https://github.com/doitsujin/dxvk/pull/5983)

[c8679a5](https://github.com/doitsujin/dxvk/commit/c8679a55c37b67a8e97b09958801f2371786dc25) - [dxvk] Pass null timeout to D3DKMTAcquireKeyedMutex on INFINITE wait

[d744290](https://github.com/doitsujin/dxvk/commit/d744290a405ec542f7b59b91ed11128be797104f) - [dxvk] Fix native build issues

[1de51b9](https://github.com/doitsujin/dxvk/commit/1de51b9d854ab0d037f6f44553ed010b28093ee7) - [dxvk] Pop smallest item from fence queue first instead of largest - [Variety of mini fixes](https://github.com/doitsujin/dxvk/pull/5991)

[7e03c54](https://github.com/doitsujin/dxvk/commit/7e03c5493e39a556e4581b59c40e0af3adde4d9e) - [dxvk] Notify all threads waiting for the CS thread - [Variety of mini fixes](https://github.com/doitsujin/dxvk/pull/5991)

[224969e](https://github.com/doitsujin/dxvk/commit/224969e29300876ba6fba7449b970b9c97484d0e) - D3D11Device::SetExceptionMode fake success.

[2cb4018](https://github.com/doitsujin/dxvk/commit/2cb40186c43d617b5bd349a3756721aa4bd24b6d) - [util] Allow AVX builds with clang

[ef3ef87](https://github.com/doitsujin/dxvk/commit/ef3ef8712ecfd619775662ee8d2778bf7db89af4) - [d3d11] Fix losing D3D11_RASTERIZER_DESC1 ForcedSampleCount

[c640935](https://github.com/doitsujin/dxvk/commit/c640935915b87c59170daff0f106348a18e06819) - [util] Revive ticket lock implementation - [More present timing fixes](https://github.com/doitsujin/dxvk/pull/5997)

[cb253e0](https://github.com/doitsujin/dxvk/commit/cb253e0c2ecb78471624622097b36a36cf39c2d3) - [dxvk] Fix command buffer splitting

[29dd21b](https://github.com/doitsujin/dxvk/commit/29dd21b37a1e97f2341850c1b02c1a2975ed58ae) - [dxvk] Don't use 0.0 memory priority for HVV allocations

[02e2028](https://github.com/doitsujin/dxvk/commit/02e2028c3fe954c8913b1f39bce2f581739f0c41) - [dxgi] Advertize fake nonlocal heap on integrated graphics

[ed73f1f](https://github.com/doitsujin/dxvk/commit/ed73f1f2945fc6bbf10d53d4747179ab66582568) - [util] Remove textureMemory config from Dark Sector

[cbd2206](https://github.com/doitsujin/dxvk/commit/cbd2206d72d3d9dd9941d5d868bb03a858e85f9b) - [native] Find the executable and the Vulkan loader on macOS

[9c51dd8](https://github.com/doitsujin/dxvk/commit/9c51dd8b5d67ee3236b7839e6e8827b1f78075c9) - [dxvk] Change eviction strategy to keep one chunk free - [Eviction rework](https://github.com/doitsujin/dxvk/pull/6006)

[884835c](https://github.com/doitsujin/dxvk/commit/884835c556480c588243274cf2d8909da55b5cdb) - [dxvk] Deprioritize HVV when freeing unused memory chunks - [Eviction rework](https://github.com/doitsujin/dxvk/pull/6006)

[534f0a1](https://github.com/doitsujin/dxvk/commit/534f0a126f83427b099c14fd9acce8fe347c7d79) - [dxvk] Only free small chunks when actually allocating memory - [Eviction rework](https://github.com/doitsujin/dxvk/pull/6006)

[f4c7433](https://github.com/doitsujin/dxvk/commit/f4c7433927b2923034974e54129e8b71e224bac4) - [dxvk] Introduce "promoted" residency status for resources - [Eviction rework](https://github.com/doitsujin/dxvk/pull/6006)

[e197a8a](https://github.com/doitsujin/dxvk/commit/e197a8a576de2748e40dcdbfd7a4a81a326115ce) - [dxvk] Traverse relocation list in order - [Eviction rework](https://github.com/doitsujin/dxvk/pull/6006)

[bd395bf](https://github.com/doitsujin/dxvk/commit/bd395bf055e69943e74f869581301ed24cf16b53) - [dxvk] Also consider dead chunks for eviction - [Eviction rework](https://github.com/doitsujin/dxvk/pull/6006)

[9c5551c](https://github.com/doitsujin/dxvk/commit/9c5551cbefa8a6782d1b94554e254a2ff483e254) - [d3d9] Fix integer divisions in YUV conversion

[0cfe089](https://github.com/doitsujin/dxvk/commit/0cfe0898289fb11e3d8d0e1c62cd344b825b7d57) - [dxvk] Fix DxvkGraphicsPipelineVertexInputState::eq

[c555cc9](https://github.com/doitsujin/dxvk/commit/c555cc9c87f5a55ede36092870c88c59c8ffc8ca) - [dxvk] Simplify command list ring buffer - [Throttle CS chunks and command submissions](https://github.com/doitsujin/dxvk/pull/6016)

[508ad04](https://github.com/doitsujin/dxvk/commit/508ad04fa3adde978df64a4c9c88a48edf1e227c) - [dxvk] Throttle CS chunk submission - [Throttle CS chunks and command submissions](https://github.com/doitsujin/dxvk/pull/6016)

[cf0a0d9](https://github.com/doitsujin/dxvk/commit/cf0a0d90f8965147741ad17dcd0b263817572ab3) - [dxvk] Don't pass shared handle type for images that aren't shared

[60f8ee0](https://github.com/doitsujin/dxvk/commit/60f8ee09ce33a1ed91ec379a012fe44d194125f5) - [dxvk] Give out no shared handle for a fence that cannot be exported

[7aead30](https://github.com/doitsujin/dxvk/commit/7aead30b39ad89a9d47f9c725a29af4fff41831e) - [wsi] Handle attached but not drawn menus in getWindowSize

[d148404](https://github.com/doitsujin/dxvk/commit/d148404a913eff6fe9a694b4ec08d9fb583a4fb0) - [dxvk] Avoid duplicate resource relocation requests - [Avoid duplicate resource relocation requests](https://github.com/doitsujin/dxvk/pull/6043)

[d490533](https://github.com/doitsujin/dxvk/commit/d4905331f323374ecf550f130e5c9d5a352635e2) - [dxvk] Properly lock resource LUT in evictResources - [Avoid duplicate resource relocation requests](https://github.com/doitsujin/dxvk/pull/6043)

[3e65fd3](https://github.com/doitsujin/dxvk/commit/3e65fd34fd7890a510ee2639a41a4eb14c4b4113) - [dxvk] Fix broken loop over layers during resource relocation - [Avoid duplicate resource relocation requests](https://github.com/doitsujin/dxvk/pull/6043)

[71bf4ba](https://github.com/doitsujin/dxvk/commit/71bf4bad427dd6a6a338d6768812110c61bb4503) - [dxvk] Update allocation resource index on assignment

[0115a52](https://github.com/doitsujin/dxvk/commit/0115a52e04f38f7157f7d1471955626360f340ca) - [d3d9] Tweak reported D3D9/9Ex caps - [[d3d9] Tweak reported D3D9/9Ex caps](https://github.com/doitsujin/dxvk/pull/6003)

[d7541a6](https://github.com/doitsujin/dxvk/commit/d7541a63e682a463185963f7d039256266bcb197) - [d3d9] Validate volume textures against MaxVolumeExtent - [[d3d9] Tweak reported D3D9/9Ex caps](https://github.com/doitsujin/dxvk/pull/6003)

[c6f453f](https://github.com/doitsujin/dxvk/commit/c6f453f710a6be3246e893068b44ec5136929d8e) - [dxgi] Add DXVK_HOTPATCHABLE to swapchain dispatcher (Round #2)

[ad73cfe](https://github.com/doitsujin/dxvk/commit/ad73cfe0480be1b95fd2992e5f418ca2d0483cdb) - [dxgi] Rework Intel XeSS workaround

[d9af364](https://github.com/doitsujin/dxvk/commit/d9af36496fef7a5b24f0b916bfd578b9f875d9b1) - [util] Add Package Installer and catch all to Sims 2 pile

[ef894ad](https://github.com/doitsujin/dxvk/commit/ef894ad2f58e787da841fec81a65678c41e51dcb) - [wsi] Add external configuration for xlib. xcb, wayland - [[wsi] Add external configuration for xlib. xcb, wayland](https://github.com/doitsujin/dxvk/pull/5927)

[aabbf00](https://github.com/doitsujin/dxvk/commit/aabbf004b397edb18867fd5f4a1d641cbc73e9a2) - [wsi] Split external into xcb/wayland, remove xlib - [[wsi] Add external configuration for xlib. xcb, wayland](https://github.com/doitsujin/dxvk/pull/5927)

[ae66aac](https://github.com/doitsujin/dxvk/commit/ae66aacb12a8b70638ff77bec8d9358e77f243ec) - [d3d11] Release the device DC used to create GDI surfaces

[e9524e7](https://github.com/doitsujin/dxvk/commit/e9524e7b45d519be8e481c0345208a31f3a08d60) - [dxvk] Use VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT for HUD buffers

[9fff8ae](https://github.com/doitsujin/dxvk/commit/9fff8aee35c0030bd16e677d29621395281e4e2d) - [dxvk] Use minimnal render area in render passes without rasterization

[2fd91e3](https://github.com/doitsujin/dxvk/commit/2fd91e368db893c9fdb62f797129ccf76ed0469c) - [d3d8] Drop selective draw call batching

[6c737a0](https://github.com/doitsujin/dxvk/commit/6c737a0ca437984eeb69e0a2c6dae8106c4a926e) - [d3d9] Only warn once about invalid gamma ramps

[c5a1e63](https://github.com/doitsujin/dxvk/commit/c5a1e6355114b03cea7782f9eb14abd129e218e3) - [d3d9] Tighten up StretchRect conditions

[736e80b](https://github.com/doitsujin/dxvk/commit/736e80bedeb48a74c882fef0f96745eacd694b4e) - [dxvk] Defer queue thread initialization

[edd9e3f](https://github.com/doitsujin/dxvk/commit/edd9e3f418f893eb618fd3a583fe7ff31c3bc425) - [d3d9] Compare texture formats before releasing the old texture (#6094)

[04891d8](https://github.com/doitsujin/dxvk/commit/04891d8a9206b57c35c5549860289453289ff135) - [d3d8] Allow surfaces with different sizes in CopyRects

[069a0ce](https://github.com/doitsujin/dxvk/commit/069a0ce158b54319d29efdf89d847346624755d4) - [d3d11] Also allow newer interfaces in CreateDeviceContextState

[71d98f3](https://github.com/doitsujin/dxvk/commit/71d98f3199069b9f553e7c4e7c25a359b07e65a7) - [dxvk] Factor out allocation list - [Also evict dedicated allocations](https://github.com/doitsujin/dxvk/pull/6097)

[bf7cb2e](https://github.com/doitsujin/dxvk/commit/bf7cb2e621da76e628a873d3d4419c383a833373) - [dxvk] Introduce list of dedicated allocations - [Also evict dedicated allocations](https://github.com/doitsujin/dxvk/pull/6097)

[06ecdaa](https://github.com/doitsujin/dxvk/commit/06ecdaa28da8ba07f7853d397040f7cc00207caa) - [dxvk] Also try evicting dedicated allocations - [Also evict dedicated allocations](https://github.com/doitsujin/dxvk/pull/6097)

[036edb1](https://github.com/doitsujin/dxvk/commit/036edb125c8102a18c60583b0746b9d3a17b7c84) - [util] Replace small_vector implementation with that of dxbc_spirv - [Implement dxbc-spirv shader compilation](https://github.com/doitsujin/dxvk/pull/5184)

[ac01fce](https://github.com/doitsujin/dxvk/commit/ac01fcec0d7d0ecd526694bcf6bbe1dd51f4e7b6) - vkd3d: Avoid evicting huge resources.

[6497e09](https://github.com/doitsujin/dxvk/commit/6497e09c9cd44e39bf3d9741ccb6b17163e1395b) - [d3d9] Mirror to imported pointer at sync points - [D3D9: Sync data to imported pointer](https://github.com/doitsujin/dxvk/pull/5972)

[f3e3c26](https://github.com/doitsujin/dxvk/commit/f3e3c260760428bd398d08586a336de3f40afc72) - [d3d9] Sync imported pointer when writing offscreen surface - [D3D9: Sync data to imported pointer](https://github.com/doitsujin/dxvk/pull/5972)

[b29e492](https://github.com/doitsujin/dxvk/commit/b29e49201543c872a4d9c53ec5b862c4df7ae0ae) - [dxvk] Clean up extension detection for architecture-specific hacks

[4e89ac3](https://github.com/doitsujin/dxvk/commit/4e89ac3885be2362e8a4b5721487e63050b15d38) - [hud] Properly display fallback allocation in grey even on cached memory type

[011cf71](https://github.com/doitsujin/dxvk/commit/011cf712f039b92e27dc91a5db354d2d4d38029f) - [dxvk] Reuse driver memory budget for 10ms in getMemoryHeapInfo - **Note**: Changed from 10 ms to 500 ms - same as timer precision.

[3c7f396](https://github.com/doitsujin/dxvk/commit/3c7f396e22cab5a010ae1baf8c851081833c03fa) - [dxvk] Also enforce budget for non-shared dedicated allocations - [More memory management memes](https://github.com/doitsujin/dxvk/pull/6104)

[9c0e276](https://github.com/doitsujin/dxvk/commit/9c0e276a3bf53c6d95fde3f759fa75c16a390466) - [dxvk] Add flag to explicitly mark fallback allocations - [More memory management memes](https://github.com/doitsujin/dxvk/pull/6104)

[0c666c9](https://github.com/doitsujin/dxvk/commit/0c666c9d083ed4933aacad08eb5c4930ad8d70e8) - [dxvk] Add allocation mode to enforce dedicated allocations - [More memory management memes](https://github.com/doitsujin/dxvk/pull/6104)

[a05ef14](https://github.com/doitsujin/dxvk/commit/a05ef14d88c9153350e6c9be3c7e071565b1d7a5) - [dxvk] Introduce suboptimal residency states - [More memory management memes](https://github.com/doitsujin/dxvk/pull/6104)

[4d3dc57](https://github.com/doitsujin/dxvk/commit/4d3dc578a658d2601fc0b464faba5c1932ca21bf) - [dxvk] Use new residency and allocation states - [More memory management memes](https://github.com/doitsujin/dxvk/pull/6104)

[167f9de](https://github.com/doitsujin/dxvk/commit/167f9de161a4f1b71a5e53f6202ac3d241952ae1) - [dxvk] Fix DxvkEq return type derp

[c125318](https://github.com/doitsujin/dxvk/commit/c125318187e75279870cbffea1541974bddf9924) - [d3d9] Pessimize several swapchain validations

**List of reverted upstream DXVK commits**:

[af05265](https://github.com/Digger1955/dxvk-gplall/commit/af05265cb62e663e97f81e1ece1fed3f87ae3d53) - [dxvk] Set thread priority for background workers - Reverted

[3a84838](https://github.com/Digger1955/dxvk-gplall/commit/3a84838ac40bd24da64f76ad76ed65f4ec8aadcd) - [hud] Display approximate progress when compiling shaders - Reverted

[c978e62](https://github.com/Digger1955/dxvk-gplall/commit/c978e62ec8616031a028f2ffa2b5bf3a6b3662cc) - [dxvk] Implement better priority system for background shader compiles - Reverted

[1752910](https://github.com/Digger1955/dxvk-gplall/commit/17529101d55bcfecd951611f2c24bd182b607a9d) - [dxvk] Allow creating pipeline libraries with more than one shader - Reverted

[f9ff96d](https://github.com/Digger1955/dxvk-gplall/commit/f9ff96d727fc36b684d073db587fe0de11fbe891) - [dxvk] Implement checks for pre-raster pipeline library compatibility - Reverted

[4869b0d](https://github.com/Digger1955/dxvk-gplall/commit/4869b0defacc7806cc76d490252b941263294c03) - [dxvk] Fix race condition requestCompileShader - Reverted

[673797c](https://github.com/Digger1955/dxvk-gplall/commit/673797c36af91037ea2f16750c8d55dcdf8b6686) - [dxvk] Fix hang on exit with high priority queue - Reverted

[c3a5312](https://github.com/Digger1955/dxvk-gplall/commit/c3a53127d746a597d2cfab68d833d134976d6fbd) - [dxvk] Add high-priority queue for shader compiles - Reverted

[ab1d629](https://github.com/Digger1955/dxvk-gplall/commit/ab1d629961c7902d1171f6c6fc08ad275b47058d) - [dxvk] Implement lifetime tracking for graphics pipelines - Reverted

[6537379](https://github.com/Digger1955/dxvk-gplall/commit/65373792d2918fc7ce81d30d4da0b77cc6ceb527) - [dxvk] Forward link flags when using shader identifiers - Reverted

[f09f11a](https://github.com/Digger1955/dxvk-gplall/commit/f09f11aad04f2bad15d3305ccf3581fa536e6b80) - [dxvk] Track pipeline library compile for each shader - Reverted

[764de6f](https://github.com/doitsujin/dxvk/commit/764de6ff82d187362d9b4964111662f76d4eadb5) - [dxvk] Add use counter to pipeline libraries - Reverted

[4bc2d71](https://github.com/doitsujin/dxvk/commit/4bc2d713fbbba2950af81105e7e07602f0bf67a4) - [dxvk] Destroy shader pipeline libraries after initial compile on 32-bit - Reverted

[915b03b](https://github.com/doitsujin/dxvk/commit/915b03ba7b0ec1a99c24a2493dfbcf1ff6b5f1d7) - [dxvk] Add option to control pipeline lifetime tracking - Reverted

[a1c3df7](https://github.com/Digger1955/dxvk-gplall/commit/a1c3df7750854c633d540a5f508dcfedffcf76f4) - [dxvk] Always pre-compile compute shaders - Reverted

[2832083](https://github.com/doitsujin/dxvk/commit/2832083fe569b5ba380099cb27b32dcd1af74fcd) - [dxvk] Properly log pipeline state on error - Reverted

[52cc0a3](https://github.com/doitsujin/dxvk/commit/52cc0a366e6d00b4937c8e1690c52218a0b9cc3b) - [dxvk] Query shader module identifiers from shader pipeline libraries - Reverted

[645886d](https://github.com/doitsujin/dxvk/commit/645886db8d977e73dbe12e62caa90814d99e9c04) - [hud] Display pipeline library count in HUD - Reverted

[3552983](https://github.com/doitsujin/dxvk/commit/35529830842ec4657460ce03deb6512ec0b70e07) - [dxvk] Add stat counter for pipeline libraries - Reverted

[4535fdc](https://github.com/doitsujin/dxvk/commit/4535fdc336aacd42d837fba1ef8640eb4c9b7b3c) - [dxvk] Pass pipeline manager to pipeline library constructor - Reverted

[498444f](https://github.com/doitsujin/dxvk/commit/498444f1a8926f44f0bd8a94272f815f720524dc) - [dxvk] Reuse linked base pipelines if possible - Reverted

[5e15695](https://github.com/doitsujin/dxvk/commit/5e1569593aee57afac34a1090ad2dda0bb19ee1f) - [dxvk] Create full pipeline layout with INDEPENDENT_SETS_BIT - Partially Reverted

[6256ab2](https://github.com/doitsujin/dxvk/commit/6256ab2a191c447ac95cafae0f54fc3986bad643) - [dxvk] Use pipeline libraries to link base pipelines if possible - Partially Reverted

[00eaec1](https://github.com/Digger1955/dxvk-gplall/commit/00eaec1619ca734ad76a802339d89df187f8a487) - [dxvk] Use normalized state to look up optimized graphics pipelines - Reverted

[7f9a04f](https://github.com/doitsujin/dxvk/commit/7f9a04fd59627c0ce6c6b3c9887c22def834c10c) - [dxvk] Don't keep pipeline locked when building optimized variant - Reverted

[cc1575e](https://github.com/doitsujin/dxvk/commit/cc1575e8b7dab0f25a8b89b86704b490dd06e6e5) - [dxvk] Compile optimized graphics pipelines on worker threads if necessary - Reverted

[b50ed2c](https://github.com/doitsujin/dxvk/commit/b50ed2ceca7232089130125caf719b53f8df50c7) - [dxvk] Deal with multiple pipeline handles for graphics pipeline instances - Reverted

[4cab5fb](https://github.com/Digger1955/dxvk-gplall/commit/4cab5fb578ff55f1b70f415ae7b69c40c1a01570) - [dxvk] Introduce DxvkGraphicsPipelineHandle - Reverted

[9045443](https://github.com/doitsujin/dxvk/commit/90454438b2fb2392ba0686e64f79bb70b858bb17) - [dxvk] Introduce distinction between base and optimized pipelines - Reverted

[a683ecd](https://github.com/doitsujin/dxvk/commit/a683ecd525a119a88b8e5971245e0e606f255a8a) - [dxvk] Create pipeline library for null shader - Reverted

[a0d1ef7](https://github.com/doitsujin/dxvk/commit/a0d1ef7f619a330ea2807fb0eb6c5e55c438b470) - [dxvk] Handle null shader in DxvkShaderPipelineLibrary - Reverted

[a72bf02](https://github.com/doitsujin/dxvk/commit/a72bf023741de5d8c57253a848ec12aa3c4c2508) - [dxvk] Pass VS and FS libraries to graphics pipelines - Reverted

[cb56e16](https://github.com/doitsujin/dxvk/commit/cb56e16a4b6743e43e1c2ed783e4a58830b5caf6) - [dxvk] Use precompiled compute pipelines whenever possible - Reverted

[5019ce4](https://github.com/doitsujin/dxvk/commit/5019ce4b9c92390541f738d348a8fbb4fb4f65cf) - [dxvk] Compile pipeline libraries in registerShader if supported - Reverted

[a6b0783](https://github.com/doitsujin/dxvk/commit/a6b0783a5108aca10b54908d6a76e9d0649d9d61) - [dxvk] Add config option for graphics pipeline library enablement - Reverted

[f2f1f86](https://github.com/doitsujin/dxvk/commit/f2f1f86500b1dd85ec8ef46806f8bfea1d845be9) - [dxvk] Use new worker thread system in state cache - Reverted

[02e6a21](https://github.com/doitsujin/dxvk/commit/02e6a212bbb85825afe1ce9c2c3e9c5a4554954b) - [dxvk] Introduce new pipeline manager worker thread system - Reverted

[a22d70e](https://github.com/Digger1955/dxvk-gplall/commit/a22d70e184b2ef930fee55f9b7e2be1d161d6ade) - [dxvk] Remove unused compileComputePipeline function - Reverted

[dbcd033](https://github.com/doitsujin/dxvk/commit/dbcd0333d9a6c2f4a2a8b6eb7118d814a5d73c38) - [dxvk] Implement shader-based pipeline libraries - Reverted

[3b10efb](https://github.com/doitsujin/dxvk/commit/3b10efbc3034da8dbd8ef2f476093c8a6b004682) - [dxvk] Implement fragment output pipeline libraries - Partially Reverted

[578c136](https://github.com/doitsujin/dxvk/commit/578c136239b86e3f3cb6bdc40188346898df266f) - [dxvk] Implement vertex input pipeline libraries - Reverted

[6c756c2](https://github.com/doitsujin/dxvk/commit/6c756c2dbee0f46ff1d7f13a5c994ce5e2ba9a31) - [dxvk] Add check whether graphics pipeline libraries can be used - Reverted

[d6afe36](https://github.com/doitsujin/dxvk/commit/d6afe365921e53f67cd6eafedaabde9f02109f72) - [dxvk] Enable VK_EXT_graphics_pipeline_library if supported - Reverted

## DXVK-GPLALL 2.6.9-1 (DXVK-GPLAsync-LowLatency 2.6.9-1)

Based on DXVK 2.6.2 and commits from DXVK 2.7 and later, DXVK GPLAsync 2.6.2 and DXVK GPLAsync 2.7.1-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/main/patches/dxvk-gplasync-2.7.1-1.patch?ref_type=heads), DXVK Low Latency 2.7.1-[commit cfc119b](https://github.com/netborg-afps/dxvk-low-latency/commit/cfc119b67d07b9691ea7ee24f4f83808a6a05529).

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.6.9-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-ZEN3 2.6.9-1
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-SKYLAKE 2.6.9-1
 - DXVK-GPLALL-MSVC-Windows-SSE2-O1_Oi_Ob3-LTCG 2.6.9-1
 - DXVK-GPLALL-MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64 2.6.9-1
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64 2.6.9-1
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.6.9-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-ZEN3 2.6.9-1
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-SKYLAKE 2.6.9-1
 - Source Code
 - dxvk.conf

**Release Notes:**

Seventh maintenance release of DXVK-GPLALL 2.6.x branch.

**IMPORTANT:** Please refer to [Quick Start Guide](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/dxvk.conf-Options-Guide#quick-start-guide) and [Builds Reference Guide](https://github.com/Digger1955/dxvk-gplall/wiki/Builds-Reference-Guide) to achieve the best results on the end-user system.

 - **Significant changes**:
    - `DXVK`: [8b751b0](https://github.com/doitsujin/dxvk/commit/8b751b0b6204196656dd843f4a4d9642dd6d6e33) - [dxvk] Disable secondary command buffers on desktop
      - Improves stability and performance on drivers that do not have proper support for usage of secondary command buffers.
         - Specifically fixes bugs on AMD Windows Vulkan Driver on RDNA GPUs in Assassin's Creed Origins - https://github.com/Digger1955/dxvk-gplall/issues/109 - https://github.com/doitsujin/dxvk/issues/5813 - https://github.com/doitsujin/dxvk/issues/5356
           - Thanks to [chaosophy](https://github.com/chaosophy) for reporting the issue and helping to identify the cause quickly.
    - `GPLALL`: Reduced amount of `Logger` calls, by commenting them out.
      - Lowers logging overhead, slightly reduces DLLs size.
    - `MSVC`: Added a group of optimization compiler flags.
      - Slightly improves CPU-bound performances in some applications.
    - `GCC`: Adjusted tuning settings for each type of GCC build.
      - Set `-mtune=amdfam10` for `SSE2` build, `-mtune=znver3` for `SSE4.2-O3-LTO-ZEN3` build, `-mtune=skylake` for `SSE4.2-O3-LTO-SKYLAKE` build, which results in better CPU-bound perfomance for all CPUs that may actually run DXVK. Please refer to [Builds Reference Guide](https://github.com/Digger1955/dxvk-gplall/wiki/Builds-Reference-Guide) for details.
    - `GCC`: Added a group of safeguard compiler flags, which were already default for MSVC.
      - Ensures consistent behavior across different build types.
    - `GCC`: Added a group of optimization compiler flags, with a focus on getting all benefits of `-O3` and more, with reduced size from `-Os` - similar to what was done for MSVC previously.
      - As a result, `GCC` builds are now at least as fast as `MSVC` builds, and at most are faster than `MSVC`, even on Windows. Since `GCC` builds are the most performant, they are the recommended ones to use.
    - `Native`: Changed GitHub Action build container for `DXVK Native` builds from `SteamRT3-Sniper` to `SteamRT4`.
      - Changes `GCC` version used to build DXVK-GPLALL from GCC 10 to GCC 14.2.0.
        - Improves CPU-bound performance of `DXVK Native` builds, due to the compiler improvements and support of new CPUs and compiler flags.
    - `GPLALL`: Implemented `SSE2` SIMD intrinsics in appropriate functions, where applicable and possible. 
      - Scalar fallbacks for non-x86 are present. Unaligned operations are used due to inherent problems with alignment in DXVK. `AVX` is not used because of inherent problems with `AVX` in DXVK and questionable efficiency.
        - Improves CPU-bound performance and energy efficiency in D3D8/D3D9 applications.
    - `DXVK`: [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4969) and [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)
      - Allows to backport further improvements from upstream DXVK.
        - Thanks to [EPOCHvoyager](https://github.com/EPOCHvoyager) for testing these significant changes.
    - `DXVK`: [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)
      - Allows Windows applications on Linux to use the new Shared Resources implementation in Proton 11/Wine 11 and later.
        - Thanks to [Laitinlok](https://github.com/Laitinlok) for testing these significant changes.
    - `GPLALL`: Optimized existing sleep logic, increased amount of time between wake-up checks in busy-wait phase, set timer resolution (`sleepGranularity`) to 500 us (0.5 ms, 2000 Hz).
      - Significantly improves power efficiency and precision, when using DXVK FPS Limiter.
    - `GPLALL`: Changed FPS Limiter algorithm to deadline-based, which is based on upstream [DXVK Deadline FPS Limiter](https://github.com/doitsujin/dxvk/commit/51f2e246fac2ecdfd05960a336c4b73b3f7a0621) with some improvements.
      - *Reason:* Deadline-based FPS Limiter is the only one, that does work properly under heavy stress, and specific situations, such as usage of `d3d9.maxFrameLatency=1`. It is not as smooth as the alternatives, but it is compensated by improvements to the sleep logic as much as possible.
    - `GPLALL`: Implemented various improvements to the DXVK-GPLALL's implementation of MSAA shader.
      - Significantly improves GPU-bound performance in applications that use MSAA.
        - Fully hand-written paths for every mask and 1x/2x/4x/8x sample count, optimized and simplified logic in every possible place. As a result, shader's size increased, but it actually compiles faster than the previous, and shows significant performance improvements, which are higher for higher sample counts. Basically: MSAA 2x - as fast as possible in performance; MSAA 4x - similar to previous MSAA 2x in performance; MSAA 8x - similar to previous MSAA 4x in performance. And all of that without quality loss.
          - **Note:** Non-standard sample counts, i.e. not MSAA 1x/2x/4x/8x, are using generic paths, so they will be slower, and are not recommended to use.
    - `GPLALL`: Implemented changes that improve Fullscreen Exclusive (FSE) behaviour on Windows. Author - [KaitouJoker](https://github.com/KaitouJoker/dxvk-gplall), backport - [Digger1955](https://github.com/Digger1955).
      - Fullscreen Exclusive (FSE) is converted to an emulated Fullscreen Exclusive (eFSE) that uses Independent Flip (iFlip). As a result, enabling Fullscreen Exclusive should not break any functionality of application and provide the best latency and performance.
        - **Important:** Unity Engine have broken FSE implementation. Do not enable FSE in Unity Engine applications.
    - `DXVK`: [Deduplicate D3D8/D3D9 device lock](https://github.com/doitsujin/dxvk/pull/5903)
      - Improves CPU-bound performance in D3D8/D3D9 applications.
    - `DXVK`: [Rework staging buffer logic for D3D11 resource initialization](https://github.com/doitsujin/dxvk/pull/5936) + Part of [Rework D3D9 shader constant management](https://github.com/doitsujin/dxvk/pull/5686)
      - Improves CPU-bound performance.
    - `DXVK Low Latency`: [cfc119b](https://github.com/netborg-afps/dxvk-low-latency/commit/cfc119b67d07b9691ea7ee24f4f83808a6a05529) - [dxvk] Drop 64-bit requirement for GPU timestamps
      - Any GPU may now use `dxvk.framePace = "low-latency"` or `dxvk.framePace = "low-latency-vrr-x"` modes.
    - `GPLALL`: Implemented various improvements from [DXVK-Salkim](https://github.com/nanomatters/dxvk-salkim/). Author - [nanomatters](https://github.com/nanomatters), backport - [Digger1955](https://github.com/Digger1955).
      - Signifcant improvements to HDR and Nvidia Reflex behaviour and changes that improve CPU-bound performance.
    - `GPLALL`: Implemented various improvements from [DXVK-Skyrim Community Shaders](https://github.com/community-shaders/dxvk/). Author - [doodlum](https://github.com/doodlum), backport - [Digger1955](https://github.com/Digger1955).
      - Improves CPU-bound performance across various applications, with the most signficant improvements in D3D11 applications. 
        - **Note:** Slightly increases VRAM usage.
    - `GPLALL`: Changed default DXVK-GPLALL settings in order to provide low latency in `dxvk.framePace = "max-frame-latency"` mode.
      - `dxvk.latencySleep = True` - enables upstream DXVK latency reduction algorithm, which works well enough without performance regressions; `dxvk.allowFse = True` - after porting [KaitouJoker](https://github.com/KaitouJoker/dxvk-gplall) improvements, it is safe to enable by default; `d3d9.maxFrameLatency = 1`/`dxgi.maxFrameLatency = 1` - improves input latency without performance regressions.
    - `GPLALL`: Added `dxvk.minSwapchainLatency` option to prevent forced triple-buffering. Author - [KaitouJoker](https://github.com/KaitouJoker/dxvk-gplall), backport - [Digger1955](https://github.com/Digger1955).
      - Minimizes swapchain latency by allocating only `minImageCount` (double-buffering) instead of the `minImageCount + 1` (triple-buffering). Reduces input-to-display latency by up to ~1 frame (16.67ms at 60fps).
        - May have positive effect on GPU-bound performance with VSync disabled. Default is `dxvk.minSwapchainLatency = False`, due to possibly unstable frame pacing with VSync enabled in GPU-bound applications. Please refer to [dxvk.conf Options Guide](https://github.com/Digger1955/dxvk-gplall/wiki/dxvk.conf-Options-Guide) for details. **Additional Info:** https://www.4rknova.com/blog/2025/09/12/triple-buffering - https://docs.vulkan.org/samples/latest/samples/performance/hpp_swapchain_images/README.html
    - `GPLALL`: Added set of non-default config options to `dxvk.conf`, which are safe to apply for the vast majority of applications, in order to improve application's performance/pacing/latency . Author - [Digger1955](https://github.com/Digger1955).

Next maintenance releases will have less changes, due to more significant incompatibilities between DXVK 2.6.x and next DXVK versions.

**List of ported and adapted upstream DXVK commits**:

[8b751b0](https://github.com/doitsujin/dxvk/commit/8b751b0b6204196656dd843f4a4d9642dd6d6e33) - [dxvk] Disable secondary command buffers on desktop

[7fedbb7](https://github.com/doitsujin/dxvk/commit/7fedbb7f837d77d0aa032558c8a43c0e5b43a64f) - [d3d8] Properly handle W11V11U10 support

[6c7162f](https://github.com/doitsujin/dxvk/commit/6c7162fb10e1efb6e31e8cc3eb09a4afd6954e88) - [d3d8] Rework legacy D3D compatibility mode handling

[eab8045](https://github.com/doitsujin/dxvk/commit/eab80451253174e2ee16c9ceeaaffd933253b7b2) - [d3d8] Clean up CopyRects logging - [[d3d8] Assorted debug loggers cleanup](https://github.com/doitsujin/dxvk/pull/5817)

[6227b63](https://github.com/doitsujin/dxvk/commit/6227b633e8d528952873c4c146773663964fcb31) - [d3d8] Warn on unhandled tokens in TranslateVertexShader8 - [[d3d8] Assorted debug loggers cleanup](https://github.com/doitsujin/dxvk/pull/5817)

[bee7816](https://github.com/doitsujin/dxvk/commit/bee7816e5cbd07e843799c9a684af2a5fd0c4b76) - [d3d9] Handle D3D9Ex checks with the D3D compatibility flags

[87803a3](https://github.com/doitsujin/dxvk/commit/87803a3b321297c4388d72a9a84f3034af1ba7b4) - [meta] Switch CI Arch builder image

[adeda66](https://github.com/doitsujin/dxvk/commit/adeda6639a09ad1b6a1b7c4158a781ffaf68947d) - [meta] Use Arch container directly in CI

[c68b929](https://github.com/doitsujin/dxvk/commit/c68b929010984f91691a04bfab5403cc863eafa4) - [dxvk] Add new device capability class for device creation - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4969)

[10f14b5](https://github.com/doitsujin/dxvk/commit/10f14b52bee8b39104c1e62ba5e6fb44bfc75452) - [dxvk] Add device capability info to adapter - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4969)

[b01a7ae](https://github.com/doitsujin/dxvk/commit/b01a7aeffea3fd8151bb5b3bae9e7be0c8e17490) - [dxvk] Read adatper info from new device capability class - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4969)

[ad8f984](https://github.com/doitsujin/dxvk/commit/ad8f9848293a9ff23bd9ff21a45e5b3ee0b57fee) - [dxvk] Use new capability class for device creation - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4969)

[e4eb72d](https://github.com/doitsujin/dxvk/commit/e4eb72dda630048bb068a8acab7fcd64bbd6b4f5) - [d3d11] Remove now unused GetDeviceFeatures method - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4969)

[21832ae](https://github.com/doitsujin/dxvk/commit/21832aeaabd72f5df577b68c73db3ed8ef99c32b) - [d3d9] Remove GetDeviceFeatures method - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4969)

[00a361c](https://github.com/doitsujin/dxvk/commit/00a361c03f8c01bc719b9f9f58361a35234cc363) - [dxvk] Use proper extension list for extension providers - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4969)

[65b3292](https://github.com/doitsujin/dxvk/commit/65b329244f388ce243e7fa1e6e1ecc40e6919dba) - [dxvk] Rework instance creation and device filtering - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4969)

[f530591](https://github.com/doitsujin/dxvk/commit/f530591f3ef83efb643ca3101e1c0101b737056e) - [dxvk] Remove old extension enablement code - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4969)

[ca1aa20](https://github.com/doitsujin/dxvk/commit/ca1aa2061f6bfce83d777e6124028df0511e3749) - [dxvk] Fix device creation issues on devices without sparse queue

[10c9ef0](https://github.com/doitsujin/dxvk/commit/10c9ef05e08ca28af18366c7f163bf838828300c) - [dxvk] Call providers' initDeviceExtensions with initialized adapters

[b9b5ca5](https://github.com/doitsujin/dxvk/commit/b9b5ca5c12ae9cdbbb3d3d67cda76da3fb43ee59) - Fix usage of copyFeature

[9cba329](https://github.com/doitsujin/dxvk/commit/9cba32973d9eae7c35d0a042e42f11c6a6e32ca0) - [dxvk] Fix device typo

[60978eb](https://github.com/doitsujin/dxvk/commit/60978eb94c9ae51609b155f4f7e4c7f6f2fb6105) - [dxvk] Re-add workaround for failed device creation with NVX extensions

[e664345](https://github.com/doitsujin/dxvk/commit/e664345c51c793bde05875f4eae1149ce9588e70) - [dxvk] Query queue ownership transfer properties - [Misc opts](https://github.com/doitsujin/dxvk/pull/5508)

[9157dcc](https://github.com/doitsujin/dxvk/commit/9157dcc0910073ee5097b6295359784318954092) - [dxvk] Expose queue ownership transfer properties in device - [Misc opts](https://github.com/doitsujin/dxvk/pull/5508)

[c42bd32](https://github.com/doitsujin/dxvk/commit/c42bd323e164862fccfc84ac8ea436dc9a957379) - [dxvk] Fix OOB indexing by queue.family when queue type is absent

[b6dd5d1](https://github.com/doitsujin/dxvk/commit/b6dd5d1960be102f9e905b6c659f55dfb53da8e1) - [dxvk] Re-query device properties on device creation - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[c5ae0c3](https://github.com/doitsujin/dxvk/commit/c5ae0c3ca1e404b9f91cc8fcbb08294157340b89) - [d3d9,d3d11] Always query properties from device when possible - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[a607990](https://github.com/doitsujin/dxvk/commit/a607990ed1599a25901355c846e24283b0cc7e9c) - [d3d9] Take format into account when checking MSAA compatibility - [[d3d9] Take format into account when checking MSAA compatibility](https://github.com/doitsujin/dxvk/pull/5434)

[53c8df7](https://github.com/doitsujin/dxvk/commit/53c8df7a47fb8e699bcc83303259b01aed693401) - [d3d9] Overhaul sample count validation when creating textures - [[d3d9] Take format into account when checking MSAA compatibility](https://github.com/doitsujin/dxvk/pull/5434)

[bf8f0cf](https://github.com/doitsujin/dxvk/commit/bf8f0cf113bbc1eafe808382431de69b44db65ff) - [d3d9] Only check hardware sample support if we create vulkan image - [Fix black squares in Medieval: Total War 2.](https://github.com/doitsujin/dxvk/pull/5464)

[cad8bad](https://github.com/doitsujin/dxvk/commit/cad8bad681f30f04c36fdeacceb1d9512c009501) - [d3d9] Query adapter capabilities separately - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[1945226](https://github.com/doitsujin/dxvk/commit/1945226e4897af6dacb2efacd93a4619537ba858) - [d3d11] Query device features and properties from actual Vulkan device - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[26a8268](https://github.com/doitsujin/dxvk/commit/26a8268914b0ee9ec1bf7f290cc2ee7aecdda029) - [dxvk] Introduce limite adapter properties - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[9e2de40](https://github.com/doitsujin/dxvk/commit/9e2de40fa64558b0b5ed0c7f832a4950f098afab) - [dxvk] Use limited adapter info in OpenVR interop - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[caadb5c](https://github.com/doitsujin/dxvk/commit/caadb5c19852b7392747d35e25ef87136c7eab3a) - [dxvk] Use limited adapter info for device enumeration - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[9d521a4](https://github.com/doitsujin/dxvk/commit/9d521a4d80481a2f6b0bf1d0d81630bad9894efe) - [dxgi] Use limited adapter info for device enumeration - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[90a6daf](https://github.com/doitsujin/dxvk/commit/90a6dafdc361a722687cea91bbbffa30a5e807d5) - [dxgi] Use limited adapter info for monitor enumeration - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[27bf88b](https://github.com/doitsujin/dxvk/commit/27bf88b606da242af49b53b7d19e62f116ceeac6) - [d3d9] Use limited adapter info for 9on12 device selection - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[0978983](https://github.com/doitsujin/dxvk/commit/097898336acefa2d4143f9d0bb334808576f9939) - [d3d9] Use limited adapter info to get texture memory - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[f591b89](https://github.com/doitsujin/dxvk/commit/f591b89b6acb3059d3499db8dcbe6fc3d4dc3115) - [dxvk] Do not expose features and properties in DxvkAdapter - [Rework the way device properties are accessed](https://github.com/doitsujin/dxvk/pull/5563)

[7ffd67a](https://github.com/doitsujin/dxvk/commit/7ffd67af7495cf0b86e4d45dfad772cd6348561e) - [dxvk] Add config option to disable unified layout support - [Implement unified image layouts](https://github.com/doitsujin/dxvk/pull/5453)

[9e89133](https://github.com/doitsujin/dxvk/commit/9e89133745463bfb5339902d747b60f51aed743d) - [dxvk] Add option to disable NV_raw_access_chains - [Disable raw access chains for Granblue Relink](https://github.com/doitsujin/dxvk/pull/5788)

[3408045](https://github.com/doitsujin/dxvk/commit/3408045bd49935e80ba0a9091c5f0a804ce554c6) - [dxvk] Allow querying enabled instance extensions - [Update to VK_KHR_present_id2/wait2](https://github.com/doitsujin/dxvk/pull/5352)

[df15de2](https://github.com/doitsujin/dxvk/commit/df15de2a47089d823415b923828c4d9fd85e48d9) - [dxvk] Enable KHR_surface_maintenance1 instance extension - [Update to VK_KHR_present_id2/wait2](https://github.com/doitsujin/dxvk/pull/5352)

[1e599e9](https://github.com/doitsujin/dxvk/commit/1e599e911963b7b5461465892a5373ab35082c15) - [dxvk] Enable KHR_swapchain_maintenance1 if supported - [Update to VK_KHR_present_id2/wait2](https://github.com/doitsujin/dxvk/pull/5352)

[3fac2fa](https://github.com/doitsujin/dxvk/commit/3fac2fae19d6b83fcf2d91f353afc3d2d0db8b14) - [dxvk] Open adapter D3DKMT handle from the device LUID - [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)

[c2ca319](https://github.com/doitsujin/dxvk/commit/c2ca3190f9f0ac1935ec4cd60869528325c7c525) - [dxvk] Try creating D3DKMT device handles from their adapter - [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)

[e3a85e5](https://github.com/doitsujin/dxvk/commit/e3a85e57af67bf42e27f43791d8107c24251b5de) - [dxvk] Open the D3DKMT semaphore local handle on creation - [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)

[482f2ce](https://github.com/doitsujin/dxvk/commit/482f2ce788cbe0a773bf568c759b0c3aeb1a503b) - [dxvk] Open the D3DKMT resource local handle on allocation - [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)

[5e425a2](https://github.com/doitsujin/dxvk/commit/5e425a2a447ed5f958b5a88c3dba0135c8aba055) - [d3d11] Use the D3DKMT local handles to allocate shared handles - [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)

[2c2d1bf](https://github.com/doitsujin/dxvk/commit/2c2d1bf944d3b21c69b8cf6747b21c9d23a1313d) - [d3d9] Use D3DKMTEscape to set shared resource metadata - [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)

[a26bf9e](https://github.com/doitsujin/dxvk/commit/a26bf9efd036ff03ff57c1e05c4cc48dc8dc6e1b) - [d3d9] Validate shared handle D3DKMT descriptor on import - [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)

[38d61a0](https://github.com/doitsujin/dxvk/commit/38d61a015349b74154719d17eeac3cc316844f15) - [d3d11] Use D3DKMTEscape to set shared resource metadata - [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)

[df2cc56](https://github.com/doitsujin/dxvk/commit/df2cc56647411ec102b2311009a999bf8f04a468) - [d3d11] Use the D3DKMT API to open shared resources - [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)

[e3f0efd](https://github.com/doitsujin/dxvk/commit/e3f0efd9ff8a0fea82f05a54c5567e47b3f71630) - [d3d11] Move mutex support checks into AcquireSync / ReleaseSync - [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)

[38c5d6a](https://github.com/doitsujin/dxvk/commit/38c5d6a59c800d3e35300a0878f35184ebc72751) - [d3d11] Implement keyed mutexes with the D3DKMT API - [Implement shared resources using the D3DKMT API](https://github.com/doitsujin/dxvk/pull/5257)

[796208b](https://github.com/doitsujin/dxvk/commit/796208b9c48ee5356d94ff3192f0882890065d0a) - [d3d11] Avoid accessing keyed mutex pointer if not available

[326aff0](https://github.com/doitsujin/dxvk/commit/326aff08c79261b5dab3a983b89210243a19fd99) - [include] Add E_ABORT, DXGI_ERROR_ALREADY_EXISTS and use last one - [Add E_ABORT, DXGI_ERROR_ALREADY_EXISTS and use last one](https://github.com/doitsujin/dxvk/pull/5403)

[8833f14](https://github.com/doitsujin/dxvk/commit/8833f14ef5e0ce1a949ab026a5978f85c3ac16d3) - [include] remove redefinition of 3 typedefs: UINT64, LPWSTR, LPCSTR - [Add E_ABORT, DXGI_ERROR_ALREADY_EXISTS and use last one](https://github.com/doitsujin/dxvk/pull/5403)

[83f167d](https://github.com/doitsujin/dxvk/commit/83f167d2739a7e34d364a00e176731d2d75a2c59) - [d3d11] Load Intel vendor hack DLL

[0f939f3](https://github.com/doitsujin/dxvk/commit/0f939f31dda934b5d30f16a54198e9ff4abab5d4) - [d3d9] Rename FormatColor to Format - [D3D9: Small cleanup to format code + mini fix](https://github.com/doitsujin/dxvk/pull/5822)

[19dd2bb](https://github.com/doitsujin/dxvk/commit/19dd2bb4510757739bf35e73d7154fae4be85e1b) - [d3d9] Use fixed-up format for fine-grained MSAA support check - [D3D9: Small cleanup to format code + mini fix](https://github.com/doitsujin/dxvk/pull/5822)

[d276233](https://github.com/doitsujin/dxvk/commit/d2762330fbc0d7921ed30a7f5069eca60f79456b) - [d3d9] Ignore zero extent stretch rect

[1aecb5d](https://github.com/doitsujin/dxvk/commit/1aecb5d9f5ea1fad4aabcd598b8a84db45ac243b) - [dxvk] Add Kosmickrisp to tilers

[b07a478](https://github.com/doitsujin/dxvk/commit/b07a4783e94c1adfb9d1a761027622e3945a4e6c) - [d3d9] Set non-empty sampler LOD range for single-mip textures - [[d3d9] Set non-empty sampler LOD range for single-mip textures](https://github.com/doitsujin/dxvk/pull/5840)

[9370ef1](https://github.com/doitsujin/dxvk/commit/9370ef157ebfcc1515a9fd0e006b3beb1c672f4e) - [dxgi] Reserve a hot-patchable entry on the DXGI entry points overlays hook - [[dxgi] Reserve a hot-patchable entry on the DXGI entry points overlays hook](https://github.com/doitsujin/dxvk/pull/5832)

[fd666da](https://github.com/doitsujin/dxvk/commit/fd666dae991eee8e3af17edb3fe1594f437e8825) - [dxgi] Fix DXVK_HOTPATCHABLE definition - [[dxgi] Fix DXVK_HOTPATCHABLE definition](https://github.com/doitsujin/dxvk/pull/5846)

[0e117c3](https://github.com/doitsujin/dxvk/commit/0e117c34e8331e75529ddb3bd1d875930651ce50) - [util] Add missing includes - [[util] Use hybrid_patchable attribute for DXVK_HOTPATCHABLE on ARM64EC](https://github.com/doitsujin/dxvk/pull/5847)

[b749c26](https://github.com/doitsujin/dxvk/commit/b749c2685f21d686832529b81f18e73fc4721b16) - [dxvk] Explicitly cast this to void * to silence -Wnontrivial-memcall warnings - [[util] Use hybrid_patchable attribute for DXVK_HOTPATCHABLE on ARM64EC](https://github.com/doitsujin/dxvk/pull/5847)

[5bbce04](https://github.com/doitsujin/dxvk/commit/5bbce04912204bde9110ea4cd4621913bee46864) - [util] Use hybrid_patchable attribute for DXVK_HOTPATCHABLE on ARM64EC - [[util] Use hybrid_patchable attribute for DXVK_HOTPATCHABLE on ARM64EC](https://github.com/doitsujin/dxvk/pull/5847)

[6c70fd8](https://github.com/doitsujin/dxvk/commit/6c70fd8f34379b92eb18fe73fb8029a620f3a5c2) - Annotate ResizeTarget(), ResizeBuffers1() as hybrid_patchable - [Annotate ResizeTarget() as __declspec(hybrid_patchable)](https://github.com/doitsujin/dxvk/pull/5851)

[1ac57a0](https://github.com/doitsujin/dxvk/commit/1ac57a06acfd3845d776a7865f60ecbc52744bdb) - Fix whitespace - [Annotate ResizeTarget() as __declspec(hybrid_patchable)](https://github.com/doitsujin/dxvk/pull/5851)

[375c522](https://github.com/doitsujin/dxvk/commit/375c522159bfef26d42203775eeb6d1c02f50287) - [dxvk] Fix dynamic multisample state not getting applied in some cases

[fe8a4b5](https://github.com/doitsujin/dxvk/commit/fe8a4b5799032a4568776c8b56c452e574b51f65) - [d3d11] Guard against failed video image relocation

[28a3211](https://github.com/doitsujin/dxvk/commit/28a321141951003782c60d1846122df35aaf5b8a) - [d3d11] Guard against failed image relocation in ClearUAV

[5502fe6](https://github.com/doitsujin/dxvk/commit/5502fe6a83e0dcffdf7d747ba7d97b41c318d211) - [dxvk] Guard against failed image relocation in copyImageToBufferCs

[708fd7d](https://github.com/doitsujin/dxvk/commit/708fd7dc071d46ad24b1a028626a0279ec928c1e) - [dxvk] Do not always print error messages if image relocation fails

[75ecd6e](https://github.com/doitsujin/dxvk/commit/75ecd6e39e0f5a9f43bbdad5e38a7046822981ca) - [dxvk] Properly check device support for sample locations

[9cd6755](https://github.com/doitsujin/dxvk/commit/9cd6755b1d8416ac7d4b13542a72465d64c6b967) - [dxvk] Add config option to disable CUDA interop extensions - [More CUDA interop workarounds](https://github.com/doitsujin/dxvk/pull/5860)

[d647fdf](https://github.com/doitsujin/dxvk/commit/d647fdf3c554ba917f88e01374602e06f664491d) - [d3d9] Pass validation for imported D3D11 textures.

[d7ac258](https://github.com/doitsujin/dxvk/commit/d7ac2580aa274a14a500e74edbe4ec6aae250e4a) - [d3d9] Ensure to always submit if ThrottleAllocation hits threshold

[c833ea7](https://github.com/doitsujin/dxvk/commit/c833ea7e9af2a22ea6c88a202f95517f100ed945) - [d3d8] Extend legacy discard handling to handle legacy buffer mapping

[6bc6d9e](https://github.com/doitsujin/dxvk/commit/6bc6d9ecd007391657ddc907d2efb37df1ce26ce) - [d3d9] Update window handle during swapchain reset

[6bbca91](https://github.com/doitsujin/dxvk/commit/6bbca91973ac81caf94be28aaf1fbdf5d275bb25) - [util] Add common code implementation of D3D9 device lock - [Deduplicate D3D8/D3D9 device lock](https://github.com/doitsujin/dxvk/pull/5903)

[e5bf902](https://github.com/doitsujin/dxvk/commit/e5bf902d628d46f8a1284e56fb91325443eb3f03) - [d3d9] Use new ScopedDeviceLock for device lock - [Deduplicate D3D8/D3D9 device lock](https://github.com/doitsujin/dxvk/pull/5903)

[624635c](https://github.com/doitsujin/dxvk/commit/624635c6a75e65daec38a81f6cf4c45c84d26e4d) - [d3d8] Use new ScopedDeviceLock for device lock - [Deduplicate D3D8/D3D9 device lock](https://github.com/doitsujin/dxvk/pull/5903)

[878473b](https://github.com/doitsujin/dxvk/commit/878473bafd6e0595ffd71eff0e6b2d9e45f00a20) - [util] Enable cached dynamic resources for Skyrim SE

[911f1dc](https://github.com/doitsujin/dxvk/commit/911f1dc74d59642fb72c7a9f6400479377f97235) - [meta] Set working directory as safe for git in CI

[260237c](https://github.com/doitsujin/dxvk/commit/260237cdce4dd9cd6c7d266de57aa31cf5997ef4) - [util] Use one-arg pthread_setname_np on macOS

[dc7f97d](https://github.com/doitsujin/dxvk/commit/dc7f97df8a52656d24e286fe3ccde3049445a5bb) - [d3d9] Return -1 from D3DPERF_BeginEvent/EndEvent when not annotating

[3dbf33c](https://github.com/doitsujin/dxvk/commit/3dbf33cb2205dd0d573cbc7a65e3855d97a4800b) - [d3d11] Fix incorrect swapchain resize dimensions

[efeb15e](https://github.com/doitsujin/dxvk/commit/efeb15edbd6dc913030f0846cbc1b587f6fb7c5d) - [dxvk] Fix lack of forward progress guarantee in presenter - [Fix possible presenter deadlock (hopefully)](https://github.com/doitsujin/dxvk/pull/4682)

[b128f9f](https://github.com/doitsujin/dxvk/commit/b128f9f44b60bb2d5ae19733df02c569474641e7) - [dxvk] Work around gamescope bug w.r.t. present fence signaling

[d495b30](https://github.com/doitsujin/dxvk/commit/d495b308461f833aaebd68fe6d47bbe3681fd929) - [dxvk] Replace frame queue with fixed-size ring buffer - [Present timing](https://github.com/doitsujin/dxvk/pull/5869)

[3b40b91](https://github.com/doitsujin/dxvk/commit/3b40b914913b2ef8f340a6ea193ac9d3eec7ccdf) - [dxvk] Use GetSurfaceCapabilities2 functionality if available - [Present timing](https://github.com/doitsujin/dxvk/pull/5869)

[40e0164](https://github.com/doitsujin/dxvk/commit/40e01640396d03f9fddeb697f5ee00ae893ecb75) - [dxvk] End render pass before recording frame capture markers

[b419e80](https://github.com/doitsujin/dxvk/commit/b419e808552c2f666ec1f17e50096317407aff28) - [d3d9] Initialize the device child device pointer - [[d3d8] Cleanup of shader declaration/function translation](https://github.com/doitsujin/dxvk/pull/5926)

[96dfda2](https://github.com/doitsujin/dxvk/commit/96dfda2eaa9348dc6b07672b6516f2e2755d0032) - [d3d8] Use standard masks and shifts in encodeDestRegister - [[d3d8] Cleanup of shader declaration/function translation](https://github.com/doitsujin/dxvk/pull/5926)

[0abbe8a](https://github.com/doitsujin/dxvk/commit/0abbe8a466dbf22af00054d99cb0fa63f0933095) - [d3d8] Encode float constant destination registers as D3DSPR_CONST - [[d3d8] Cleanup of shader declaration/function translation](https://github.com/doitsujin/dxvk/pull/5926)

[3c40ca1](https://github.com/doitsujin/dxvk/commit/3c40ca1b946b293078f55dcd780100073f7ab75c) - [dxvk] Move EXT_swapchain_colorspace to instance extensions

[5cbf108](https://github.com/doitsujin/dxvk/commit/5cbf10835ec21e23d6aaeccfa4cffc5630276dc4) - [dxvk] Disable dual-source blending if fragment shader only has one export

[271ad46](https://github.com/doitsujin/dxvk/commit/271ad46d4b3edede876d56a017de47199a6003c2) - [d3d9] Clean up repeated 9Ex usage checks - [Misc. mini changes for D3D9](https://github.com/doitsujin/dxvk/pull/5937)

[a25e33e](https://github.com/doitsujin/dxvk/commit/a25e33e95be59f7522cbab1e7b0f5e5876e24abb) - [d3d9] Improve GetRenderTargetData validation - [Misc. mini changes for D3D9](https://github.com/doitsujin/dxvk/pull/5937)

[e2c890c](https://github.com/doitsujin/dxvk/commit/e2c890ca4bdaf11f1440b6ad4fbb3ea865aae51b) - [d3d9] Don't clear imported textures - [Misc. mini changes for D3D9](https://github.com/doitsujin/dxvk/pull/5937)

[c51f443](https://github.com/doitsujin/dxvk/commit/c51f443f9645d6bb90fe84cabc14afcae998ec56) - [dxvk] Remove tryInvalidateDeviceLocalBuffer - [Misc. mini changes for D3D9](https://github.com/doitsujin/dxvk/pull/5937)

[ec93112](https://github.com/doitsujin/dxvk/commit/ec93112f33244ef060151e02717eb2c1a5895255) - [d3d9] Fix oversight with systemmem surfaces - [[d3d9] Fix oversight with systemmem surfaces](https://github.com/doitsujin/dxvk/pull/5938)

[6853015](https://github.com/doitsujin/dxvk/commit/685301564ea3486a7098bd37194020da84299617) - [d3d9] Check the correct surface for multisampling in GetRTData - [[d3d9] Fix oversight with systemmem surfaces](https://github.com/doitsujin/dxvk/pull/5938)

[4bdfb9a](https://github.com/doitsujin/dxvk/commit/4bdfb9a17a7dcee2ab0e367aefe4714fd6266708) - [util] Enable more workarounds for Total War Pharaoh

[9b6cdd1](https://github.com/doitsujin/dxvk/commit/9b6cdd17f1df00ad994a17d257121e2c738fc909) - [dxvk] Handle duplicate signals in signal tracker - [Rework staging buffer logic for D3D11 resource initialization](https://github.com/doitsujin/dxvk/pull/5936)

[35f1123](https://github.com/doitsujin/dxvk/commit/35f1123f3e3045dd372f9f5c7851ffd7a2c5813e) - [d3d9] Always align constant buffer slices to full cache lines - [Rework D3D9 shader constant management](https://github.com/doitsujin/dxvk/pull/5686)

[9d0f002](https://github.com/doitsujin/dxvk/commit/9d0f0023aa04eb9475ca93c5a15ed34ce0e60f1f) - [d3d9] Add fast path for recursive device lock - [Rework D3D9 shader constant management](https://github.com/doitsujin/dxvk/pull/5686)

[ba2b59c](https://github.com/doitsujin/dxvk/commit/ba2b59c8315cf128d04af75485a9fdd6b4ab2138) - [d3d9] Explicitly call ExecuteFlush from locked contexts - [Rework D3D9 shader constant management](https://github.com/doitsujin/dxvk/pull/5686)

[94967a3](https://github.com/doitsujin/dxvk/commit/94967a3c355467e1804bcc3467d852a6ee3ea73c) - [dxvk] Add support for partial asynchronous buffer uploads - [Rework D3D9 shader constant management](https://github.com/doitsujin/dxvk/pull/5686) - [Rework D3D9 constant buffers](https://github.com/doitsujin/dxvk/pull/5689)

[850a013](https://github.com/doitsujin/dxvk/commit/850a013cd3686f4d52cf526d67ad2d941e9e337b) - [d3d11] Revise locking logic in device initializer - [Rework staging buffer logic for D3D11 resource initialization](https://github.com/doitsujin/dxvk/pull/5936)

[97a2061](https://github.com/doitsujin/dxvk/commit/97a20610abc79b56acdeae13991be6acede023f4) - [d3d11] Bump limits for staging memory in flight - [Rework staging buffer logic for D3D11 resource initialization](https://github.com/doitsujin/dxvk/pull/5936)

[d6e0e94](https://github.com/doitsujin/dxvk/commit/d6e0e94742c53715c076dd08dba3f7d0ed09db05) - [d3d11] Serialize staging buffer allocation requests in initializer - [Rework staging buffer logic for D3D11 resource initialization](https://github.com/doitsujin/dxvk/pull/5936)

[3200bb1](https://github.com/doitsujin/dxvk/commit/3200bb10771bb0a88ce3a3700ce467ff90190a02) - [d3d11] Fix infinite loop in AllocStagingBuffer

[984bc31](https://github.com/doitsujin/dxvk/commit/984bc316f97ed177ae77a5ade0104282cd9925ac) - [d3d11] Fix submission synchronization with VR interop interfaces - [Frame memes](https://github.com/doitsujin/dxvk/pull/5954)

[f20f363](https://github.com/doitsujin/dxvk/commit/f20f363191c019cbf0d792e4e8f660d46ebecb6c) - [dxvk] Avoid recreating resolve image on first use - [Frame memes](https://github.com/doitsujin/dxvk/pull/5954)

[ac912ba](https://github.com/doitsujin/dxvk/commit/ac912ba4a2075cd09fef10ace0cd29a3f89cd2cc) - [dxvk] Also allocate reflex frame ID on rendersubmit start - [Reflex memes](https://github.com/doitsujin/dxvk/pull/5955)

[5b94142](https://github.com/doitsujin/dxvk/commit/5b94142f68c775fab1e35c45154aac91ceaa2b06) - [dxvk] Handle TRIGGER_FLASH reflex marker - [Reflex memes](https://github.com/doitsujin/dxvk/pull/5955)

[0e10259](https://github.com/doitsujin/dxvk/commit/0e10259b225934aa7be6558adde718f7b0e2fdff) - [d3d11] Support converting d3d12 texture info in D3D11Device::ConvertRuntimeDescriptor().

[852d454](https://github.com/doitsujin/dxvk/commit/852d454f6a023f04453a164e0981785fd5802cc9) - [dxvk] Improve hang detection

[71ec7b5](https://github.com/doitsujin/dxvk/commit/71ec7b5be6c517db39bcca4d38f38a63f6ddbc56) - [dxvk] Fix broken negative timeout for keyed mutex

[2c94c5f](https://github.com/doitsujin/dxvk/commit/2c94c5f25cf75c313ef2a55b2e0c9276d67c28d6) - [util] Only spoof vendor id in New Vegas

**List of ported and adapted upstream DXVK Low Latency commits**:

[7f35548](https://github.com/netborg-afps/dxvk-low-latency/commit/7f35548c732dcf456f8660c0efd29003c1f7220f) - [dxvk] Fix edge case in ringbuffer allocator

[e394d0c](https://github.com/netborg-afps/dxvk-low-latency/commit/e394d0c644327056902730cee143b03f2485f47c) - Revert "[dxvk] Optimize DxvkCsChunkPool"

[cfc119b](https://github.com/netborg-afps/dxvk-low-latency/commit/cfc119b67d07b9691ea7ee24f4f83808a6a05529) - [dxvk] Drop 64-bit requirement for GPU timestamps

**List of ported and adapted DXVK-GPLALL fork commits**:

[791fd08](https://github.com/KaitouJoker/dxvk-gplall/commit/791fd0828b3751879a6492bc8f3da7ccbc743351) - [perf] util: Optimize timer resolution to 0.5ms and reduce sleep threshold for Windows

[4661d2e](https://github.com/KaitouJoker/dxvk-gplall/commit/4661d2ed4efd8e58d6bb08bab66f3dbfa24a2fbe) - [wsi] Conditionally exclude non-Win32 WSI sources on Windows builds

[aed8771](https://github.com/KaitouJoker/dxvk-gplall/commit/aed8771b6b384c2419b4914df593e28351e872cb) - [wsi] win32: Add WS_EX_NOREDIRECTIONBITMAP to bypass DWM composition in fullscreen/borderless

[ddc5004](https://github.com/KaitouJoker/dxvk-gplall/commit/ddc500420a4ed103e7a56e40c7685c1ec0bc0ea2) - [presenter] Default allowFse to true and apply WS_POPUP for Windows Independent Flip (iFlip)

[d48768b](https://github.com/KaitouJoker/dxvk-gplall/commit/d48768bd2853596a4ef04b0daa7e31de4c359fe1) - [dxvk] presenter: Add dxvk.minSwapchainLatency option to prevent forced triple-buffering

**List of ported and adapted upstream DXVK's forks commits**:

[a08a24d](https://github.com/nanomatters/dxvk-salkim/commit/a08a24dc6a71164261e6d489a28e25c8664be01a) - [wsi] Query monitor advanced color state.

[90c221f](https://github.com/nanomatters/dxvk-salkim/commit/90c221fb3162164735c3cdd1e1670a8cb48654cf) - [wsi] Select monitors from the client area.

[4d2e22b](https://github.com/nanomatters/dxvk-salkim/commit/4d2e22bf29b336b4c50f2e48016fdb6b283cd6f8) - [dxgi] Detect HDR state per monitor.

[9a72818](https://github.com/nanomatters/dxvk-salkim/commit/9a7281889329ca4dae8fc03e149cf2e7e103d76c) - [d3d11] Align Reflex latency reports

[8a4b12b](https://github.com/nanomatters/dxvk-salkim/commit/8a4b12b3e6411c6158882e1ced0b9103c66ba3e8) - [wsi] Read HDR metadata from all CTA extensions

[fc32e39](https://github.com/nanomatters/dxvk-salkim/commit/fc32e395d56c0ecda16791b3ace80e6a655bfe69) - [dxgi] Export CompatValue with no compatibility overrides

[d36d8aa](https://github.com/nanomatters/dxvk-salkim/commit/d36d8aa92130aa35d4b0d5550e1e43fd42001aa2) - [dxvk] Avoid worker self-waits during queue error recovery

[6c7ca87](https://github.com/nanomatters/dxvk-salkim/commit/6c7ca877ab20afbf574228abb918f8a403fe3bcd) - [dxvk] Check Reflex sleep and semaphore wait results

[990267a](https://github.com/nanomatters/dxvk-salkim/commit/990267a87b11cab21f592779753c43bc6ed4106b) - [dxvk] Preserve Reflex frame mappings when reusing ring slots

[abb7b7b](https://github.com/nanomatters/dxvk-salkim/commit/abb7b7bdcbe689dce982772523079875a6aa3edc) - [dxvk] Preserve unavailable Reflex timestamps

[3f240ba](https://github.com/nanomatters/dxvk-salkim/commit/3f240ba6d09a11696ba8724136e6a64b93382985) - [util] Handle long environment variable values

[596df02](https://github.com/nanomatters/dxvk-salkim/commit/596df023dd37908f62fbfb518bcfbdca6cf12f27) - [presenter] Skip unchanged HDR metadata

[3b8cbfe](https://github.com/nanomatters/dxvk-salkim/commit/3b8cbfebbe926be9a4fda600d3ac4ca257e0173d) - [dxvk] Acquire swapchain images on the application thread

[4488d28](https://github.com/nanomatters/dxvk-salkim/commit/4488d28c8032bda8e59df27ccb17a6592257f6e0) - [dxvk] Restore early swapchain image acquisition

[f3673ea](https://github.com/community-shaders/dxvk/commit/f3673ea9e6c2f6218ee246eaa0c94bf0f9c5ff8b) - perf(d3d11): cut Skyrim render-thread translation cost

[6f9fa87](https://github.com/community-shaders/dxvk/commit/6f9fa8729303109609fcdc7066af8350d7d9073c) - wip(perf): session-4 exterior optimizations (keep-alive, array-batch cache, adopt) - **Note**: Reverted - [dxvk] Port DXVK Low Latency changes - [dxvk] Optimize DxvkSharedAllocationCache::freeAllocation - https://github.com/Digger1955/dxvk-gplall/commit/9e07b8626d59bb036c75f9b4b00b01c8196ba7e4

[0b50e2a](https://github.com/community-shaders/dxvk/commit/0b50e2ade100dc3545e0f0f1ed559f0de61578e7) - fix(d3d11): use-after-free crash during cell streaming (heap corruption)

[42ea6b7](https://github.com/community-shaders/dxvk/commit/42ea6b7bce02327ce9039b0657ed9eef416c6d71) - perf(d3d11): non-owning bindings, made safe via deferred wrapper destruction

[d7f4cc0](https://github.com/community-shaders/dxvk/commit/d7f4cc0344db9e4dc5e6430c31de74aa65ca6638) - refactor(dxvk): production cleanup + minimize FSE divergence - **Note**: Ported part of commit

[24440bb](https://github.com/community-shaders/dxvk/commit/24440bbcd8a7520c7e7da019417d3df4f2d5bd47) - docs(dxvk): genericize comments for standalone use - **Note**: Ported part of commit

[44539f9](https://github.com/community-shaders/dxvk/commit/44539f933e920a696aad37962411774180b7613d) - perf(memory): deepen small dynamic-alloc recycling (BatchCapacity 64->256)

[f089c5f](https://github.com/community-shaders/dxvk/commit/f089c5fa042c849e44e9c4688e00b7e13503c358) - perf(cs): tune DxvkCsChunkSize to the swept sweet spot (64K->32K)

[8f7153a](https://github.com/chen121207/l4d2-dxvk-optimize/commit/8f7153a80df5ae86bf644c9784a49b69319a72f6) - [d3d9] Fix Left 4 Dead 2 dynamic buffer uploads

## DXVK-GPLALL 2.6.8-2 (DXVK-GPLAsync-LowLatency 2.6.8-2)

Based on DXVK 2.6.2 and commits from DXVK 2.7, DXVK 2.7.1 and later, DXVK GPLAsync 2.6.2 and DXVK GPLAsync 2.7.1-[patch](https://gitlab.com/Ph42oN/dxvk-gplasync/-/blob/main/patches/dxvk-gplasync-2.7.1-1.patch?ref_type=heads), DXVK Low Latency 2.7.1-[commit 9659672](https://github.com/netborg-afps/dxvk-low-latency/commit/96596727c97d7df016d7d3df87b36fe25afa9532).

It consists of:
 - DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO 2.6.8-2
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.6.8-2
 - DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 2.6.8-2
 - DXVK-GPLALL-MSVC-Windows-SSE2-O1_Oi_Ob3-LTCG 2.6.8-2
 - DXVK-GPLALL-MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64 2.6.8-2
 - DXVK-GPLALL-MSVC-Windows-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64 2.6.8-2
 - DXVK Native-GPLALL-GCC-SSE2-O3-LTO 2.6.8-2
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-GENERIC 2.6.8-2
 - DXVK Native-GPLALL-GCC-SSE4.2-O3-LTO-INTEL 2.6.8-2
 - Source Code
 - dxvk.conf

**DXVK-GPLALL 2.6.8-2 Hotfix Release Notes:**

 - `GPLALL`: Fixed a [regression](https://github.com/Digger1955/dxvk-gplall/issues/105) in DXVK-GPLALL 2.6.8-1, that was causing rendering issues in different applications.
    - Unfortunately, issue wasn't reproductible on developer's test system in wide variety of [tested applications](https://github.com/Digger1955/dxvk-gplall/wiki/List-of-Tested-Applications-(Updateable)).
    - Thanks to [JaegerFox](https://github.com/JaegerFox) and [EPOCHvoyager](https://github.com/EPOCHvoyager) for reporting the issue and helping to identify the cause quickly.

**DXVK-GPLALL Roadmap Update:**

 - DXVK-GPLALL 3.x branch is cancelled and will not be released.
   - *Reasons*:
     - DXVK 3.x introduced a large amount of performance/stability/rendering issues on different OSes/GPUs/Drivers.
       - For the first time from the moment I started to use DXVK, DXVK 3.x with and without GPL usage failed to run **Borderlands 2 Remastered (D3D9 x32)** on my test system. That alone shows that DXVK targets only a specific set of OSes/GPUs/Drivers. Not to mention, AMD RDNA 1/2 Windows performance, Intel Xe issues and etc.
     - Continuation of unjustified increase in Vulkan requirements to the ridiculous point in order to run applicaitons that were released from 2000s to 2010s.
         - Vulkan 1.4 should not be a requirement to play WarCraft 3 - I have played it on [SiS Mirage 2 M760GX](https://www.notebookcheck.net/SIS-Mirage-2-M760.23282.0.html) integrated graphics.
     - DXVK's development team questionable development decisions: 
         - [Removal of DXVK_FRAME_RATE env var and latency tracker](https://github.com/doitsujin/dxvk/pull/5331);
         - [No interest in any kind of present timing support](https://github.com/doitsujin/dxvk/issues/5340#issuecomment-4520031923); 
         - [No interest in improving FPS Limiter](https://github.com/doitsujin/dxvk/issues/5802);
         - [Removal of State Cache](https://github.com/doitsujin/dxvk/commit/57d5a1e48eb1776ed8aa0d91bc256b7b4735aa79);
         - .... and etc.
   - As a result, I don't see any practical reason to spend my limited time resources on DXVK-GPLALL 3.x. After all, DXVK-GPLALL is a hobby project, which I develop in my free time. I would rather spend it on a software that works across wide range of devices and does what it was designed to do well. Sorry for any inconvenience.
 - DXVK-GPLALL 2.x branch development, specifically DXVK-GPLALL 2.6.x, will procceed as planned. 
    - **Note**: Actually, amount of changes in this release more than justfies naming `DXVK-GPLALL 2.8.0-1`. But, in order not to break existing naming scheme and show that this release does have same requirements as DXVK 2.6, it has been decided to keep 2.6.x naming for current and future releases.

**DXVK-GPLALL 2.6.8-1 Release Notes:**

Sixth maintenance release of DXVK-GPLALL 2.6.x branch.

 - **Significant changes**:
    - `DXVK`: [[d3d9] Improve SetRenderState state tracking](https://github.com/doitsujin/dxvk/pull/4939)
      - Improves CPU-bound performance in D3D9 applications.
    - `DXVK`: [D3D9 Tracking mask cleanup](https://github.com/doitsujin/dxvk/pull/4980)
      - Improves CPU-bound performance in D3D9 applications.
    - `DXVK`: [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)
      - Improves CPU-bound performance and shaders compilation time, reduces the amount of memory used for Push Constants from 128 to 64 bytes.
        - Interestingly, this PR lowers one of key Vulkan requirements - `maxPushConstantSize` - and since upstream DXVK raised this requirement to 256 bytes, this makes DXVK-GPLALL somewhat unique, as it is the only DXVK fork that has such low `maxPushConstantSize` requirement.
    - `DXVK`: [[d3d11] Support planar outputs in video processor](https://github.com/doitsujin/dxvk/pull/4872)
      - Implements video playback in some applications.
    - `DXVK`: [7e55c2d](https://github.com/doitsujin/dxvk/commit/7e55c2d169e682280341b033480a80af69459a6c) - [d3d11] Use existing MD5 hash to look up shader objects
      - Significantly speeds up D3D11 shaders compilation.
    - `DXVK`: [Render target binding fix](https://github.com/doitsujin/dxvk/pull/4993)
      - Improves CPU-bound performance, allows to use `GPLAsync-2.7.1` patch.
    - `DXVK`: [de4d685](https://github.com/doitsujin/dxvk/commit/de4d685e88b835e351ba69b1b66d1e4739f6b6d3) - [dxvk] Use smaller global sampler set
      - Fixes performance issues on NVIDIA GPUs, lowers max VRAM usage.
    - `DXVK`: [69b57e8](https://github.com/doitsujin/dxvk/commit/69b57e84f7b992e7cf74ae1fc49fdbc2febc597b) - [dxvk] Don't needlessly destroy samplers if there is space
      - Improves CPU-bound performance.
    - `DXVK`: [[d3d9] Rework render target binding logic](https://github.com/doitsujin/dxvk/pull/5010)
      - Improves CPU-bound performance in D3D9 applications.
    - `DXVK`: [[d3d9] Optimize StretchRect stretching resolves](https://github.com/doitsujin/dxvk/pull/5023) + [D3D9 blit + resolve rework](https://github.com/doitsujin/dxvk/pull/5046) + [6d48513](https://github.com/doitsujin/dxvk/commit/6d4851368871ac6d836374744b996f8e080503f9) - [dxvk] Support average resolve in blit shader
      - Improves GPU-bound performance in D3D9 applications that use MSAA.
        - Upstream DXVK MSAA shader was rewritten to keep same GPU requirements - it uses the to GLSL 450 and does not require `shaderInt64`. In the process of rewriting MSAA shader was optimized - its performance now scales with MSAA count and a few performance tweaks were applied. As a result, it should be faster than upstream DXVK MSAA shader at 2x MSAA and 4x MSAA and should be equal at 8x MSAA.
    - `DXVK`: [[d3d9] Bind framebuffer rework](https://github.com/doitsujin/dxvk/pull/5112)
      - Improves CPU-bound performance in D3D9 applications.
    - `DXVK`: [Optimize D3D9 vertex buffer binding](https://github.com/doitsujin/dxvk/pull/5704)
      - Improves CPU-bound performance in D3D9 applications.
    - `DXVK`: [660d382](https://github.com/doitsujin/dxvk/commit/660d382288ac9d09c55d71e905cf50feee2c5772) - [dxvk] Limit shader compiler threads to 8 on 32-bit
      - Set to 12 in DXVK-GPLALL. Due to all `DXVK-GPLALL 2.6.8-1` improvements does not affect shaders compilation time in 32-bit applications, but lower address space usage, which is useful for different applications, like Fallout New Vegas, Borderlands 2, World of Warcraft 3.3.5a etc.
    - `DXVK`: [Some rasterizer discard optimizations](https://github.com/doitsujin/dxvk/pull/5737)
      - Improves GPU-bound performance in some cases.
    - `DXVK`: [5c45928](https://github.com/doitsujin/dxvk/commit/5c45928bdd7162a0094302cdbde513c955f872f3) - [d3d9] Pass view format and swizzle to samplers - [Implement border color swizzle](https://github.com/doitsujin/dxvk/pull/5390) - 
      - Previously unimplemented part of PR#5390 - now fully operational.
    - `DXVK`: [Only enable CUDA interop extensions on winevulkan](https://github.com/doitsujin/dxvk/pull/5745)
      - Fixes address space issues on NVIDIA GPUs.
    - `GPLALL`: Adjusted descriptor set allocation, changed `MaxDesiredPoolCount`.
      - Rebalanced to be more optimal for usage without GPL (i.e. when there is no severe address space issues) to improve RAM usage, CPU-bound and GPU-bound performance, should improve frametime consistency.
    - `DXVK`: [Rewrite unmaped memory allocator](https://github.com/doitsujin/dxvk/pull/5773)
      - Improves CPU-bound performance and lowers RAM usage in D3D9 applications.
    - `DXVK`: [a137f78](https://github.com/doitsujin/dxvk/commit/a137f78453239ae1e71c421770d7a4fe4f6c28aa) - [dxvk] Add option to enable descriptor update templates on legacy
      - Enabled by default for x32 and x64-applications in DXVK-GPLALL. Improves CPU-bound performance in traditional x86-64-native and ARM32-aarch64-native environment.
        - **Important:** It is not enabled by default in upstream DXVK, due to [environments, where it can't be used](https://github.com/doitsujin/dxvk/commit/c96835baa0cca4f425113a3f5715edc8d58e3984). Such environments probably are: 1) VirGL / Mesa Venus (Vulkan Virtualization); 2) Layered API Translation (e.g., MoltenVK on macOS); 3) x86-to-ARM emulators - FEX-Emu/Box64 and the underlying Winlator or other similar software. If you are using DXVK-GPLALL in such environments, be sure to check performance/stability effect of disabling this option.
    - `GPLALL`: Reverted [51f2e24](https://github.com/doitsujin/dxvk/commit/51f2e246fac2ecdfd05960a336c4b73b3f7a0621) - [util,dxvk] Limit frame rate based on deadline + [d819ec2](https://github.com/doitsujin/dxvk/commit/d819ec2691b321e16f15d3b0aec8d56705ee9821) - [util] Implement refresh rate heuristic for frame rate limiter. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplall/releases).
      - Resolves frame pacing issues in `dxvk.framePace = max-frame-latency` with and without enabled DXVK FPS Limiter. 
        - Heuristic logic was the main culprit of the observed frame pacing issues in `dxvk.framePace = max-frame-latency` mode. Due to upstream DXVK's defaults, heuristic logic was always enabled, to check whether FPS Limiter needs to be enabled.  More info at the respective upstream DXVK issue: https://github.com/doitsujin/dxvk/issues/5802
        - As a result, default state for DXVK FPS Limiter is now -1 - always disabled by default.
    - `GPLALL`: Raised number of required draw calls for render target, after which asynchronous pipeline compilation for corresponding shader will be enabled. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplall/commit/562d633a1e7719ae04abbcc1671b9efbd5a95e2d).
       - Improves CPU-bound performance, slightly speeds up shaders compilation time, due to more balanced Sync/Async compilation usage, and Async graphical side effects are lessened, because of more shaders getting synchronous pipeline compilation.
       - CPU-bound performance improvements and shader compilation time improvements in DXVK-GPLALL 2.6.8-1 made current number of draw calls inefficient - there is now no need to send so many shaders to the `Async` compilation in order to avoid stutter. 
       - Based on tests results `m_rtBindingFrameCount` was changed from `m_rtBindingFrameCount >= 2` to `m_rtBindingFrameCount >= 6`.
    - `GPLALL`: Implemented significant improvements to upstream DXVK FPS Limiter, such as constant timer inteval - 1 ms, which is now does not depend on CPU or OS capabilities, implemented per-CPU-architecture specifc pause macros to save energy during busy-waiting, improved overall sleep logic. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplall/commit/55e81a95071847da0c021133a684b4cef2716f92)
      - I was advised to debug DXVK FPS Limiter issues myself by DXVK's development team - https://github.com/doitsujin/dxvk/issues/5802#issuecomment-5023787838 - and that is what I did.
      - DXVK FPS Limiter in `dxvk.framePace = max-frame-latency` in DXVK-GPLALL 2.6.8-1 uses signifcantly less CPU time (higher efficiency), while having better frame pacing (due to stable logic and higher precision), compared to DXVK-GPLALL 2.6.7-1 and DXVK 3.0.2.
    - `GPLALL`: Changed default `dxvk.framePace` mode from `dxvk.framePace = "low-latency"` to `dxvk.framePace = "max-frame-latency"`. Author - [Digger1955](https://github.com/Digger1955/dxvk-gplall/commit/90a0728f97798435efc2424c4820b22056792068)
      - *Reasons*:
         - Benchmarks. [Link to Benchmarks in DXVK-GPLALL Wiki](https://github.com/Digger1955/dxvk-gplall/wiki/Benchmarks).
         - Broader compatibility, due to workarounding `DXVK-GPLALL 2.6.7-1` known issue - now on devices that do not have `timestampValidBits = 64` (Adreno/Mail/PowerVR etc. mobile GPUs, Intel iGPUs, Intel ARC A GPU Series, possibly more) DXVK-GPLALL by default works properly out of the box, no user intervention is needed.
           - **Note**: The cause of the issue is not yet fixed. So do not set `dxvk.framePace = "low-latency"` or `dxvk.framePace = "low-latency-vrr-x"` modes on aforementioned devices. 
         - Unfortunately, there is still no way to automatically set refresh rate for `dxvk.framePace = "low-latency-vrr-x"` mode, which is the best low latency mode. And since user in any case will have to tweak DXVK-GPLALL config to get the best result for his specific needs, if user wants to use `Low Latency` feature, there is no reason to set worse low latency mode (`dxvk.framePace = "low-latency"`) by default.

Next maintenance releases will have less changes, due to more significant incompatibilities between DXVK 2.6.x and next DXVK versions.

**Benchmarks:**

In order to showcase the progress between different DXVK-GPLALL versions, improvements that were made to upstream DXVK's default FPS Limiter and the reason why DXVK-GPLALL 2.6.8-1 default mode was changed from `dxvk.framePace = "low-latency"` to `dxvk.framePace = "max-frame-latency"`, it has been decided to provide some benchmarks. Also, benchmarks show the direction of improvements in both upstream DXVK and DXVK-GPLALL.

[Link to Benchmarks in DXVK-GPLALL Wiki](https://github.com/Digger1955/dxvk-gplall/wiki/Benchmarks).

**List of ported and adapted upstream DXVK commits**:

[2bb8900](https://github.com/doitsujin/dxvk/commit/2bb890072902b1524a3e47073bdcac9b7033839b) - [d3d9] Improve SetRenderState state tracking - [[d3d9] Improve SetRenderState state tracking](https://github.com/doitsujin/dxvk/pull/4939)

[37d9930](https://github.com/doitsujin/dxvk/commit/37d993013e60a8d8b17c865a1fdd1a70497303be) - [d3d9] Remove stored shader masks - [D3D9 Tracking mask cleanup](https://github.com/doitsujin/dxvk/pull/4980)

[84e125d](https://github.com/doitsujin/dxvk/commit/84e125d21786a0c31e66b4ad9723329a29a432da) - [d3d9] Remove unused IsDMAPSampler - [D3D9 Tracking mask cleanup](https://github.com/doitsujin/dxvk/pull/4980)

[e83f48e](https://github.com/doitsujin/dxvk/commit/e83f48eeef5906470eb39f58b24a65a5d93c8ca5) - [d3d9] Add dref clamp bits for VS textures - [D3D9 Tracking mask cleanup](https://github.com/doitsujin/dxvk/pull/4980)

[a39414c](https://github.com/doitsujin/dxvk/commit/a39414c1dda0f199767a5c8c521d27dcd7eaf06b) - [d3d9] Move texture type bitmask update into UpdateTextureBitmasks - [D3D9 Tracking mask cleanup](https://github.com/doitsujin/dxvk/pull/4980)

[54c2776](https://github.com/doitsujin/dxvk/commit/54c27767fea6c4cf192d31c8acfa2a5c59dbaab3) - [d3d9] Remove cubemap tracking mask - [D3D9 Tracking mask cleanup](https://github.com/doitsujin/dxvk/pull/4980)

[f2706fb](https://github.com/doitsujin/dxvk/commit/f2706fb6edf4280617b471dd12ad90df2f51ea90) - [d3d9] Remove lastSamplerType - [D3D9 Tracking mask cleanup](https://github.com/doitsujin/dxvk/pull/4980)

[c3755a5](https://github.com/doitsujin/dxvk/commit/c3755a5bf7a9947c8bd6e8b923eb12bf5c1b0b43) - [d3d9] Move texture tracking masks to struct - [D3D9 Tracking mask cleanup](https://github.com/doitsujin/dxvk/pull/4980)

[b992dd8](https://github.com/doitsujin/dxvk/commit/b992dd8ec167ad76c9acfd0ad103cfebf2787e7a) - [d3d9] Move render target tracking masks to struct - [D3D9 Tracking mask cleanup](https://github.com/doitsujin/dxvk/pull/4980)

[a0ecae3](https://github.com/doitsujin/dxvk/commit/a0ecae303a8f490ea602a78a201ee7ddc7a5e557) - [d3d9] Move vertex buffer tracking masks to struct - [D3D9 Tracking mask cleanup](https://github.com/doitsujin/dxvk/pull/4980)

[51f7a36](https://github.com/doitsujin/dxvk/commit/51f7a364fa10a3f26e8f61d876d4177a9e8c4516) - [dxvk] Add new pipeline layout and binding map abstractions - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[9a37b63](https://github.com/doitsujin/dxvk/commit/9a37b63c35fd9eb012b7b6099d1f20084d66ffc2) - [dxvk] Add new pipeline layout objects to shader pipelines - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[4c05f0e](https://github.com/doitsujin/dxvk/commit/4c05f0e5e56b287111f6fcd147e4bb544214f54e) - [dxvk] Ensure compatibility between old and new pipeline layouts - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[4efbc94](https://github.com/doitsujin/dxvk/commit/4efbc9402602011e1702e4b4cdab30db22d9521b) - [dxvk] Use new pipeline layouts for pipelines and resource updates - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[2db1ac8](https://github.com/doitsujin/dxvk/commit/2db1ac8a25ed6ea7d3688e56b0ab5dd149bc957b) - [dxvk] Use new pipeline layouts for descriptor set allocation - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[63d8b00](https://github.com/doitsujin/dxvk/commit/63d8b00c7a2a7c82c804958232097c0f0e104dc7) - [dxvk] Use new pipeline layouts for resource updates - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[373e62e](https://github.com/doitsujin/dxvk/commit/373e62e500f9dc34db82ff66147f87a0c1518665) - [dxvk] Use new pipeline layouts for hazard checking - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[1ae6050](https://github.com/doitsujin/dxvk/commit/1ae6050a69c020410361165ddd5fa1670464b1f2) - [dxvk] Special-case uniform buffers in descriptor updates - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[dcce371](https://github.com/doitsujin/dxvk/commit/dcce3719111232865f1bee7efadda4273572a7db) - [dxvk] Do not set buffer slice when binding buffer views - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[91a4146](https://github.com/doitsujin/dxvk/commit/91a41467d3e3c8f3904b982b32d22c7d69f4784c) - [dxvk] Use separate arrays for different resource types - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[788f984](https://github.com/doitsujin/dxvk/commit/788f9849d9e949af273dbd599ab6dab8b09e4324) - [dxvk] Remove old pipeline layout code - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[2ff3e2e](https://github.com/doitsujin/dxvk/commit/2ff3e2e7983eb2be33cd5c6b0e94ab31c031e3af) - [dxvk] Restore push constant trimming - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[00561c1](https://github.com/doitsujin/dxvk/commit/00561c1cfb590623dc5e22fd5a569b6cfea21c04) - [dxvk] Rework push constant tracking - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[2f6f1f3](https://github.com/doitsujin/dxvk/commit/2f6f1f3b768bd2910010662a8c3b8653c7b7699d) - [dxbc] Don't declare rasterizer push constant for compute shaders - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[d9955a6](https://github.com/doitsujin/dxvk/commit/d9955a6d67da367e32835a4821a30882fab0e820) - [dxvk] Rework DxvkBindingInfo - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[50b989e](https://github.com/doitsujin/dxvk/commit/50b989ec1aad2840bc7a26eeb35aedc71c37f0f3) - [dxbc] Use unique set and binding numbers for shader resources - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[adaf53c](https://github.com/doitsujin/dxvk/commit/adaf53c2a8de99dcca8f8b8495dac38f9150c745) - [dxbc] Treat different resource types as their own namespace - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[a6c6a3b](https://github.com/doitsujin/dxvk/commit/a6c6a3bcca11aba611f790583ea94427e4ea3d0b) - [dxvk] Reduce number of resource slots - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[5730271](https://github.com/doitsujin/dxvk/commit/57302718bb6545fe9a10778a4f6e00f63a1f6de8) - [dxvk] Add convenience method to create pipeline layout - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[a643e0a](https://github.com/doitsujin/dxvk/commit/a643e0a5e5902ac612cc27fe752cc48c1313d5ad) - [dxvk] Add method to create built-in compute pipelines - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[b5bd391](https://github.com/doitsujin/dxvk/commit/b5bd3919e8425cc2721c127f4c7a4c1a2bbb087f) - [dxvk] Add helper to manage built-in shaders - [Require maintenance4 and maintenance5](https://github.com/doitsujin/dxvk/pull/4795)

[0214c54](https://github.com/doitsujin/dxvk/commit/0214c54838020d407ec72b9fe02e31ff95796b31) - [dxvk] Add method to create built-in graphics pipeline - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[1dbe53c](https://github.com/doitsujin/dxvk/commit/1dbe53c52779e692a6c5330c35741b3a68f74989) - [hud] Use new built-in functions for pipeline creation - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[42958e7](https://github.com/doitsujin/dxvk/commit/42958e76701738ff7b2d96611a4050a860be9357) - [dxvk] Use new built-in pipeline creation for swapchain blitter - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[9e9bb81](https://github.com/doitsujin/dxvk/commit/9e9bb813cd5af11ff729c71280f0fd6452fc7185) - [dxvk] Use new built-in pipeline creation for clear pipelines - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[2b9741d](https://github.com/doitsujin/dxvk/commit/2b9741daf08d83c11c6c39d2e0a1639514a39fa1) - [dxvk] Don't create shader modules for internal clear pipelines - [Require maintenance4 and maintenance5](https://github.com/doitsujin/dxvk/pull/4795)

[02b91e1](https://github.com/doitsujin/dxvk/commit/02b91e1b8d94aea1325019e13cd25e4c3f2d8a59) - [dxvk] Use new built-in pipeline creation for blit pipelines - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[fcb55fc](https://github.com/doitsujin/dxvk/commit/fcb55fcfd72d2979f0cfc4ac71cb0442cec2feba) - [dxvk] Don't create shader modules for internal blit pipelines - [Require maintenance4 and maintenance5](https://github.com/doitsujin/dxvk/pull/4795)

[b6de022](https://github.com/doitsujin/dxvk/commit/b6de022131118dc3c4d62e73611359a2f65ef047) - [dxvk] Use new built-in pipeline creation for copy pipelines - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[a2738e0](https://github.com/doitsujin/dxvk/commit/a2738e01f3308e1c24f8824337c1815498ffb9ec) - [dxvk] Don't create shader modules for internal copy pipelines - [Require maintenance4 and maintenance5](https://github.com/doitsujin/dxvk/pull/4795)

[daddabc](https://github.com/doitsujin/dxvk/commit/daddabc7c4648c3c7441865820942342af49e97f) - [dxvk] Use new built-in pipeline creation for resolve pipelines - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[8080bb7](https://github.com/doitsujin/dxvk/commit/8080bb7c3464ffbb13c47b76efaa06577224dd63) - [dxvk] Don't create shader modules for internal resolve pipelines - [Require maintenance4 and maintenance5](https://github.com/doitsujin/dxvk/pull/4795)

[431f37f](https://github.com/doitsujin/dxvk/commit/431f37ffc4f3f2f9be4c67a2a5689bdcd83ab913) - [d3d9] Use new built-in pipeline creation for format conversion - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[03e7123](https://github.com/doitsujin/dxvk/commit/03e71232a570fa01467d8008d52f1e79da7315df) - [d3d9] Don't create shader module for format helper pipelines - [Require maintenance4 and maintenance5](https://github.com/doitsujin/dxvk/pull/4795)

[1a0cb45](https://github.com/doitsujin/dxvk/commit/1a0cb456395844aa988d625503769a426cabb801) - [dxvk] Reduce push constant size to 64 Bytes - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[0cdebaf](https://github.com/doitsujin/dxvk/commit/0cdebaf8562c7957f71b9b8fed0cd23c0fe988f5) - [dxvk] Use generic push constant layout for linked pipelines - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[3c5a371](https://github.com/doitsujin/dxvk/commit/3c5a371d5b98e3c53a5c1c75fc2a429bb4a46373) - [d3d9] Bind output for ProcessVertices as raw buffer view - [Refactor pipeline layouts](https://github.com/doitsujin/dxvk/pull/4905)

[e9eff9c](https://github.com/doitsujin/dxvk/commit/e9eff9c617888dec7bd8479a27c67b55c0c437e2) - [dxvk] Use internal descriptor set layout pointer for set look-up

[1085ccb](https://github.com/doitsujin/dxvk/commit/1085ccb1d4e38abffd435ed827c4d31aef8a5a70) - [dxvk] Rename dxvk_descriptor.*

[0f4bf3b](https://github.com/doitsujin/dxvk/commit/0f4bf3bf77e665370bd78377d1cc97c72e13a5f9) - [util] Add functionality to query rejected submission request type - [Rework tiler submission heuristic (again)](https://github.com/doitsujin/dxvk/pull/4841)

[a169933](https://github.com/doitsujin/dxvk/commit/a1699333a634aa2eaeb357a98bfee920ba7fd958) - [d3d11] Rework render pass boundary submission heuristic for tilers - [Rework tiler submission heuristic (again)](https://github.com/doitsujin/dxvk/pull/4841)

[5d09231](https://github.com/doitsujin/dxvk/commit/5d0923195cb63f80c7ce8fd19421b5e268145102) - [util] Remove medium hint for submission heuristic - [Rework tiler submission heuristic (again)](https://github.com/doitsujin/dxvk/pull/4841)

[4751079](https://github.com/doitsujin/dxvk/commit/4751079ed2a7de60d9d8b87bc7a199db87ba751f) - [util] Add D3DDestructionNotifier implementation - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4846)

[6647394](https://github.com/doitsujin/dxvk/commit/6647394990d34596838f5cc267454eeb2688ac79) - [d3d11] Add D3DDestructionNotifier to all relevant interfaces - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4846)

[2e0d0fe](https://github.com/doitsujin/dxvk/commit/2e0d0fe335212152cfbed81139dbe1e83480bd28) - [dxgi] Add D3DDestructionNotifier to swap chain - [Clean up device and instance creation](https://github.com/doitsujin/dxvk/pull/4846)

[e73b324](https://github.com/doitsujin/dxvk/commit/e73b3241d6894109b5f874cfeea51daeb6c57481) - [d3d11] Remove unused image subresources from D3D11VideoProcessorInputView - [[d3d11] Support planar outputs in video processor](https://github.com/doitsujin/dxvk/pull/4872)

[218360b](https://github.com/doitsujin/dxvk/commit/218360b033c98b1d2adf144fc0e0a1ce56e0eb5d) - [d3d11] Add VideoProcessorView class - [[d3d11] Support planar outputs in video processor](https://github.com/doitsujin/dxvk/pull/4872)

[d677a4c](https://github.com/doitsujin/dxvk/commit/d677a4cbbf08a250108623fa809ed78654492bdd) - [d3d11] Use VideoProcessorView in D3D11VideoProcessorInputView - [[d3d11] Support planar outputs in video processor](https://github.com/doitsujin/dxvk/pull/4872)

[c39233a](https://github.com/doitsujin/dxvk/commit/c39233a7d6b7487198bfe63149c50174d8d76b15) - [d3d11] Use VideoProcessorView in D3D11VideoProcessorOutputView - [[d3d11] Support planar outputs in video processor](https://github.com/doitsujin/dxvk/pull/4872)

[c78dc47](https://github.com/doitsujin/dxvk/commit/c78dc47ad0d306915dfeed214255954166b3dcac) - [d3d11] Allow video blit shader to handle planar and YCbCr outputs - [[d3d11] Support planar outputs in video processor](https://github.com/doitsujin/dxvk/pull/4872)

[7d9faaa](https://github.com/doitsujin/dxvk/commit/7d9faaa0ab7b554a091e585ee9c26491ec48a4b2) - [d3d11] Use multiple passes to render planar video output - [[d3d11] Support planar outputs in video processor](https://github.com/doitsujin/dxvk/pull/4872)

[9c69d21](https://github.com/doitsujin/dxvk/commit/9c69d2166f5980fb0aea090bf07544d424f9748b) - [d3d11] Refactor ClearView method - [Rework ClearView](https://github.com/doitsujin/dxvk/pull/4878)

[4a988d3](https://github.com/doitsujin/dxvk/commit/4a988d361d8d3d803ee6ff45e3a77e37a6cf15ed) - [d3d11] Support clearing planar video output views - [Rework ClearView](https://github.com/doitsujin/dxvk/pull/4878)

[d44370e](https://github.com/doitsujin/dxvk/commit/d44370e7c1be899acc586de1fe63fb6a85dc2ec4) - [dxvk] Fix broken aspect check in clearImageView - [Rework ClearView](https://github.com/doitsujin/dxvk/pull/4878)

[3494386](https://github.com/doitsujin/dxvk/commit/34943867185ddb1f02bf60b37e4915bc7f260eda) - [d3d11] Remove unused GetView method from D3D11VideoProcessorOutputView - [Rework ClearView](https://github.com/doitsujin/dxvk/pull/4878)

[cbd8253](https://github.com/doitsujin/dxvk/commit/cbd82536b37615444b34f8f9bfc414adc85da67e) - [d3d11] Store image directly in video output view

[2e2d6e7](https://github.com/doitsujin/dxvk/commit/2e2d6e766d4deefd1b1913ad61ce9313a491e5f9) - [d3d11] Reintroduce shadow image path for video processor views

[e93c4fc](https://github.com/doitsujin/dxvk/commit/e93c4fcab03931e1fb866c4dac708a3eec7e250f) - [d3d11] Fix planar video output when dst rect is enabled

[7e55c2d](https://github.com/doitsujin/dxvk/commit/7e55c2d169e682280341b033480a80af69459a6c) - [d3d11] Use existing MD5 hash to look up shader objects

[0b4a79d](https://github.com/doitsujin/dxvk/commit/0b4a79dd649830e11ca3335d09c13ba6a95b15c4) - [dxvk] Rename some more descriptor structures - [Descriptor management rework](https://github.com/doitsujin/dxvk/pull/4923)

[a532b6d](https://github.com/doitsujin/dxvk/commit/a532b6d8d61d25ab2525b71e79aa5850db835fe6) - [dxvk] Only allow one image usage bit per view - [Descriptor management rework](https://github.com/doitsujin/dxvk/pull/4923)

[7ffa281](https://github.com/doitsujin/dxvk/commit/7ffa281d3b6c248ae9e4ff5ea939ebcff5aad5d6) - [dxvk] Add image layout property to image view key - [Descriptor management rework](https://github.com/doitsujin/dxvk/pull/4923)

[51dfd04](https://github.com/doitsujin/dxvk/commit/51dfd04e4de30dd8ec7ff4a67d1d4708c50bc537) - [d3d11] Set explicit view layout for RTVs, DSVs and UAVs - [Descriptor management rework](https://github.com/doitsujin/dxvk/pull/4923)

[57abc54](https://github.com/doitsujin/dxvk/commit/57abc542568519dbc30d61ce1d62ce654b58f8ab) - [d3d9] Set explicit view layout for RTVs and DSV - [Descriptor management rework](https://github.com/doitsujin/dxvk/pull/4923)

[6d97353](https://github.com/doitsujin/dxvk/commit/6d973535061f593f4b9c06768ff0e45a0a392287) - [dxvk] Remove render target layout from attachment info - [Descriptor management rework](https://github.com/doitsujin/dxvk/pull/4923)

[677f670](https://github.com/doitsujin/dxvk/commit/677f670301214d1ea1d8a7de50feff3ce334af6f) - [d3d11] Validate buffer size for UpdateSubresource - [Descriptor management rework](https://github.com/doitsujin/dxvk/pull/4923)

[53c495e](https://github.com/doitsujin/dxvk/commit/53c495e88e844c72a0f0644de07d325646248281) - [dxvk] Use plain image view descriptor info for resource updates - [Descriptor management rework](https://github.com/doitsujin/dxvk/pull/4923)

[a7dce4f](https://github.com/doitsujin/dxvk/commit/a7dce4f932a7cfb840fd4017bf081be26d707aca) - [dxvk] Implement equality checks for render target classes - [Render target binding fix](https://github.com/doitsujin/dxvk/pull/4993)

[35d7974](https://github.com/doitsujin/dxvk/commit/35d7974a78e6adc023721294c08c556818cb6205) - [dxvk] Clean up and fix render target updates - [Render target binding fix](https://github.com/doitsujin/dxvk/pull/4993)

[f620939](https://github.com/doitsujin/dxvk/commit/f6209398a83752509b277a460a708c2345273a2c) - [dxvk] Properly end render pass if there are pending resolves

[de4d685](https://github.com/doitsujin/dxvk/commit/de4d685e88b835e351ba69b1b66d1e4739f6b6d3) - [dxvk] Use smaller global sampler set - [Post-descriptor buffer cleanup](https://github.com/doitsujin/dxvk/pull/4960)

[69b57e8](https://github.com/doitsujin/dxvk/commit/69b57e84f7b992e7cf74ae1fc49fdbc2febc597b) - [dxvk] Don't needlessly destroy samplers if there is space - [Sampler simplification](https://github.com/doitsujin/dxvk/pull/5006)

[c5e6e31](https://github.com/doitsujin/dxvk/commit/c5e6e3192d0cb09bca8992cfa75dc31f94a2a29b) - [dxvk] Fix live sampler reporting - [Sampler simplification](https://github.com/doitsujin/dxvk/pull/5006)

[e5e001e](https://github.com/doitsujin/dxvk/commit/e5e001e9146e8397b14429a48d9f82baae9080cd) - [dxvk] Remove total sampler counter - [Sampler simplification](https://github.com/doitsujin/dxvk/pull/5006)

[a06cb51](https://github.com/doitsujin/dxvk/commit/a06cb51b23934d5ca2875f84b114e543a6b2ca82) - [d3d9] Remove sampler count HUD - [Sampler simplification](https://github.com/doitsujin/dxvk/pull/5006)

[6eb92c2](https://github.com/doitsujin/dxvk/commit/6eb92c2e2c95b059f492db885fc34970b95b0bc6) - [d3d9] Rework RT binding logic - [[d3d9] Rework render target binding logic](https://github.com/doitsujin/dxvk/pull/5010)

[1cf46d3](https://github.com/doitsujin/dxvk/commit/1cf46d32f298801ec0a00171575e4944a7536e52) - [d3d9] Remove redundant GetImageView - [[d3d9] Rework render target binding logic](https://github.com/doitsujin/dxvk/pull/5010)

[366df98](https://github.com/doitsujin/dxvk/commit/366df986b2606423f85f83d685bd4473e2028d84) - [d3d8/9] Clean up CheckDeviceFormat and CreateImageSurface formats

[78b1e01](https://github.com/doitsujin/dxvk/commit/78b1e013214939fc09af6e888e7724abe6d653ea) - [d3d9] Return error when creating lockable MS texture - [[d3d9] Optimize StretchRect stretching resolves](https://github.com/doitsujin/dxvk/pull/5023)

[ab8ad4f](https://github.com/doitsujin/dxvk/commit/ab8ad4fb0ca0811126bee51a66edb046c088983d) - [dxvk] Add resolving blit - [[d3d9] Optimize StretchRect stretching resolves](https://github.com/doitsujin/dxvk/pull/5023)

[1bf8878](https://github.com/doitsujin/dxvk/commit/1bf88785e292766c622f13d59832ad3138d68be3) - [d3d9] Remove intermediate resolve in StretchRect - [[d3d9] Optimize StretchRect stretching resolves](https://github.com/doitsujin/dxvk/pull/5023)

[f2f7bf0](https://github.com/doitsujin/dxvk/commit/f2f7bf0978ff46d74e17415f276a7bf0d1e54e23) - [dxvk] Remove unused DxvkMetaBlitRenderPassKey - [D3D9 blit + resolve rework](https://github.com/doitsujin/dxvk/pull/5046)

[133e80a](https://github.com/doitsujin/dxvk/commit/133e80af700131836fda134aff10b661dfa4bc49) - [dxvk] Refactor meta blit pipeline creation - [D3D9 blit + resolve rework](https://github.com/doitsujin/dxvk/pull/5046)

[11590fb](https://github.com/doitsujin/dxvk/commit/11590fb7703284601a86a2930c6f432de26b7a3c) - [dxvk] Pass filter to blit pipeline - [D3D9 blit + resolve rework](https://github.com/doitsujin/dxvk/pull/5046)

[211e3bd](https://github.com/doitsujin/dxvk/commit/211e3bd0fb550e0d25eaed2ad38841657ffc8618) - [dxvk] Rework multisampled blit shader - [D3D9 blit + resolve rework](https://github.com/doitsujin/dxvk/pull/5046)

[5a2c246](https://github.com/doitsujin/dxvk/commit/5a2c24652bbb9620bab6032be4e68207f6ebce94) - [d3d9] Only use readonly depth layout if necessary

[c958880](https://github.com/doitsujin/dxvk/commit/c95888069febb8d3cb4c82c9f81293bb1d6bcf63) - Add missing ID3DDestructionNotifier support in DXGI - [Add missing ID3DDestructionNotifier support in DXGI](https://github.com/doitsujin/dxvk/pull/5063)

[8d74493](https://github.com/doitsujin/dxvk/commit/8d744937df5e66b96a59bbfff5709b66e1ece452) - [d3d9] Fix shared resource behavior - [[d3d9] Shared resource fixes (based on d3d9ex wine tests)](https://github.com/doitsujin/dxvk/pull/5065)

[6d48513](https://github.com/doitsujin/dxvk/commit/6d4851368871ac6d836374744b996f8e080503f9) - [dxvk] Support average resolve in blit shader

[4889adf](https://github.com/doitsujin/dxvk/commit/4889adf7769362b850a550cff196d9894e449f0a) - [d3d9] Don't use RT mask in UpdateActiveHazardsRT - [[d3d9] Bind framebuffer rework](https://github.com/doitsujin/dxvk/pull/5112)

[0f62760](https://github.com/doitsujin/dxvk/commit/0f627600aa6c196320c7fdb12918a91db1dd6291) - [d3d9] Rework BindFramebuffer - [[d3d9] Bind framebuffer rework](https://github.com/doitsujin/dxvk/pull/5112)

[4e603f7](https://github.com/doitsujin/dxvk/commit/4e603f7ad12b68b04bf32af53e16fe7d6d5f2110) - [d3d9] Avoid rebinding frame buffer based on shader change - [[d3d9] Bind framebuffer rework](https://github.com/doitsujin/dxvk/pull/5112)

[b8832d5](https://github.com/doitsujin/dxvk/commit/b8832d5d7d1912bb151ae434825e755f57b82fe5) - [d3d9] Consolidate ATOC & alpha test state changes - [[d3d9] TF2 fixes](https://github.com/doitsujin/dxvk/pull/5132)

[29dc5c1](https://github.com/doitsujin/dxvk/commit/29dc5c1781ab3e949efceeee8d9076d4699b0f27) - [d3d9] Correct spelling of Reference - [[d3d9] TF2 fixes](https://github.com/doitsujin/dxvk/pull/5132)

[6a37435](https://github.com/doitsujin/dxvk/commit/6a37435023adce5b66ac71c7960d43168e038b1d) - [d3d9] Override sampler anisotropy only on multi-mip textures - [[d3d9] Override sampler anisotropy only on multi-mip textures](https://github.com/doitsujin/dxvk/pull/5180)

[f271a1d](https://github.com/doitsujin/dxvk/commit/f271a1d19e0dc27921d229e10870366ac8d4c93d) - [d3d9] Don't hold adapter pointer in format table

[96b223e](https://github.com/doitsujin/dxvk/commit/96b223e2f91e09288fcd23a448e59475a6af263b) - [d3d9] Forward 9On12 args to device - [Display whether device is 11on12 or 9on12 device in HUD](https://github.com/doitsujin/dxvk/pull/5058)

[425e3c9](https://github.com/doitsujin/dxvk/commit/425e3c99b1124b2dc4ccc1864e7748dd653dd00d) - [d3d9] Display whether device is a 9On12 device - [Display whether device is 11on12 or 9on12 device in HUD](https://github.com/doitsujin/dxvk/pull/5058)

[86d4b25](https://github.com/doitsujin/dxvk/commit/86d4b258ce313dc6d1f9a032edcf95d178198bd2) - [d3d11] Display whether device is an 11on12 device - [Display whether device is 11on12 or 9on12 device in HUD](https://github.com/doitsujin/dxvk/pull/5058)

[edd935e](https://github.com/doitsujin/dxvk/commit/edd935e8557f24a252525ff0d99fe8c30d61c66a) - [d3d9] Add some missing texture validation - [[d3d9] Texture creation cleanup + missing D3D9Ex texture creation validations](https://github.com/doitsujin/dxvk/pull/5111)

[e0863c2](https://github.com/doitsujin/dxvk/commit/e0863c2b71f2a32f9a290cd8a46e5443ce5aa7a5) - [d3d9] Keep depth write state in mind when trying to keep DS hazards - [[d3d9] Keep depth write state in mind when trying to keep DS hazards](https://github.com/doitsujin/dxvk/pull/5327)

[89b7637](https://github.com/doitsujin/dxvk/commit/89b76375520e76c5b0cbb1de9067e14cb1de1696) - [d3d9] Keep COLORWRITEMASK state in mind when trying to keep RT hazards - [[d3d9] Keep depth write state in mind when trying to keep DS hazards](https://github.com/doitsujin/dxvk/pull/5327)

[841c499](https://github.com/doitsujin/dxvk/commit/841c499ed6230d48df64eff03b3b603358d555ad) - [dxvk] Get raw image view descriptors - [Implement descriptor buffers](https://github.com/doitsujin/dxvk/pull/4948)

[ff0f815](https://github.com/doitsujin/dxvk/commit/ff0f8157493181b3e3e2dca574f60246f4e601ee) - [util] Add convenience class for fence sync points - [Implement descriptor buffers](https://github.com/doitsujin/dxvk/pull/4948)

[0e78a8c](https://github.com/doitsujin/dxvk/commit/0e78a8c7c2f6dc2ecec3812bde70ba7da7a846b9) - [dxvk] Assign high memory priority to dedicated HVV allocations - [Implement descriptor buffers](https://github.com/doitsujin/dxvk/pull/4948)

[b327601](https://github.com/doitsujin/dxvk/commit/b327601362a5891164e4c81cea889530302dbbab) - [dxvk] Check whether views and samplers actually changed - [Implement descriptor buffers](https://github.com/doitsujin/dxvk/pull/4948)

[95001cd](https://github.com/doitsujin/dxvk/commit/95001cd64a1a0baad9464a927960c14c72359d70) - [dxvk] Use force_inline for some common refcounting methods - [Implement descriptor buffers](https://github.com/doitsujin/dxvk/pull/4948)

[833ee11](https://github.com/doitsujin/dxvk/commit/833ee1168c20c17fb43d3aff95a9ca96c2f46f9c) - [dxvk] Turn image view usage to flag type - [[d3d9] Add feedback loop usage to RT image view](https://github.com/doitsujin/dxvk/pull/5154)

[635dae6](https://github.com/doitsujin/dxvk/commit/635dae65d073e0d3e97bb233ebd1dd6ac1c6f443) - [d3d9] Add feedback loop usage to attachment image views - [[d3d9] Add feedback loop usage to RT image view](https://github.com/doitsujin/dxvk/pull/5154)

[cac185f](https://github.com/doitsujin/dxvk/commit/cac185f9b568eba4388e466c02997cf9c6aaa079) - [d3d9] Update the new texture type before checking diff

[b433d32](https://github.com/doitsujin/dxvk/commit/b433d3278035ddf2b883be7aa52f77dad7643acd) - [d3d9] Statically register all linker slots used by FF - [[d3d9] Preparation for the FF Ubershader](https://github.com/doitsujin/dxvk/pull/5203)

[ca749ed](https://github.com/doitsujin/dxvk/commit/ca749ed464ddfba46aab5e4b1342490508135270) - [dxso] Emit all outputs that fixed function fragment shaders expect - [[d3d9] Preparation for the FF Ubershader](https://github.com/doitsujin/dxvk/pull/5203)

[159f0c4](https://github.com/doitsujin/dxvk/commit/159f0c4da6734cac93dd1a5551a7b5462e65834d) - [d3d9] Reorganize spec constants - [[d3d9] Preparation for the FF Ubershader](https://github.com/doitsujin/dxvk/pull/5203)

[ed17382](https://github.com/doitsujin/dxvk/commit/ed17382bac0c3f53c61eda1ea020897fe484face) - [d3d9] Slightly improve spec const naming - [[d3d9] Preparation for the FF Ubershader](https://github.com/doitsujin/dxvk/pull/5203)

[2c3869a](https://github.com/doitsujin/dxvk/commit/2c3869ab2be5332c77f9846d9cc54274a30b98ee) - [d3d9] Turn drefScaling into spec constant - [[d3d9] Preparation for the FF Ubershader](https://github.com/doitsujin/dxvk/pull/5203)

[252891d](https://github.com/doitsujin/dxvk/commit/252891db8a4591d7b2b64c9067933cc19e4f74aa) - [d3d9] Reduce size of VertexBlendCount field - [[d3d9] Preparation for the FF Ubershader](https://github.com/doitsujin/dxvk/pull/5203)

[bb24f08](https://github.com/doitsujin/dxvk/commit/bb24f08cc80f25f648032e708a0a7b1d7ce4bd42) - [d3d9] Clean up parts of the fixed function generator - [[d3d9] Preparation for the FF Ubershader](https://github.com/doitsujin/dxvk/pull/5203)

[0e06635](https://github.com/doitsujin/dxvk/commit/0e06635e833b0b4c6836b3cfcdd3bc80ebe2b0ed) - [d3d9] Simplify vertex and index buffer binding - [Optimize D3D9 vertex buffer binding](https://github.com/doitsujin/dxvk/pull/5704)

[ea98788](https://github.com/doitsujin/dxvk/commit/ea987889efefa0839fdbb889c6a14b29ba470da8) - [d3d9] Only update buffer range when re-binding same vertex buffer - [Optimize D3D9 vertex buffer binding](https://github.com/doitsujin/dxvk/pull/5704)

[e4e43ed](https://github.com/doitsujin/dxvk/commit/e4e43edbcf57fa5e4859ed11b93f74887dc7a91f) - [d3d9] Move non-dirty flags out of D3D9DeviceFlag - [[d3d9] Move non-dirty flags out of D3D9DeviceFlag](https://github.com/doitsujin/dxvk/pull/5293)

[bd0dc07](https://github.com/doitsujin/dxvk/commit/bd0dc07ca93c40be2e8939a30baa7b4dcc0a3ba0) - [d3d9] Clean up SetRenderTargetInternal - [[d3d9] Move non-dirty flags out of D3D9DeviceFlag](https://github.com/doitsujin/dxvk/pull/5293)

[4bf7f3f](https://github.com/doitsujin/dxvk/commit/4bf7f3f156d727d8c107c39270a93eca6223ec9e) - [d3d9] Use D_READONLY_S_OPTIMAL layout for DS sampling views

[9e09adb](https://github.com/doitsujin/dxvk/commit/9e09adbef84be6aea3db2861b02f824acdad1cb1) - [d3d9] Reset texture projected bitmask

[660d382](https://github.com/doitsujin/dxvk/commit/660d382288ac9d09c55d71e905cf50feee2c5772) - [dxvk] Limit shader compiler threads to 8 on 32-bit - Note: Changed to 12 in GPLALL.

[30f6f83](https://github.com/doitsujin/dxvk/commit/30f6f8338e3f88aadfd38aa8fc6fc0d35b1c70cc) - [dxvk] Always include depth and stencil aspects in barriers

[07ae4ab](https://github.com/doitsujin/dxvk/commit/07ae4ab4d43f73d5583840046f3f13537ac1ecef) - [build] Link with version DLL on Windows builds - [Only hide Intel vendor ID for XeSS 1.x](https://github.com/doitsujin/dxvk/pull/5711)

[4ccfdab](https://github.com/doitsujin/dxvk/commit/4ccfdabddd3742095dfb632a29d55d31fd8ede6d) - [dxgi] Do not hide Intel GPU when the XeSS library is version 2 or above - [Only hide Intel vendor ID for XeSS 1.x](https://github.com/doitsujin/dxvk/pull/5711)

[843b200](https://github.com/doitsujin/dxvk/commit/843b200443e7c76215aefe6594937ddd0f0bd178) - [dxvk] Do not fuse clears with feedback loops

[ba4c7e0](https://github.com/doitsujin/dxvk/commit/ba4c7e07fb788feb32a62a276a3f21614fe308a0) - [d3d8] Always quick return on failure - [[d3d8] Handle odd cases of texture UAF](https://github.com/doitsujin/dxvk/pull/5714)

[f1fa1a5](https://github.com/doitsujin/dxvk/commit/f1fa1a53ffcab8f2ae215642594ca541cc5efab2) - [d3d8] Add a UAF texture guard config option - [[d3d8] Handle odd cases of texture UAF](https://github.com/doitsujin/dxvk/pull/5714)

[ec44064](https://github.com/doitsujin/dxvk/commit/ec440643861a94b46562338f0f502edfd9a72fb3) - [util] Force sampler anisotropy for Mafia

[d435948](https://github.com/doitsujin/dxvk/commit/d43594895e1c3036abbe323d1d33f373bcdddb85) - [dxvk] Disable HVV usage if zeroMappedMemory option is set

[5c45928](https://github.com/doitsujin/dxvk/commit/5c45928bdd7162a0094302cdbde513c955f872f3) - [d3d9] Pass view format and swizzle to samplers - [Implement border color swizzle](https://github.com/doitsujin/dxvk/pull/5390) - Note: Previously unimplemented part of PR#5390.

[5000fb1](https://github.com/doitsujin/dxvk/commit/5000fb1d825bc38ad9878febc276b3ad2e4945a0) - [d3d9] Simplify and fix light enablement - [Simplify D3D9 fixed-function lighting](https://github.com/doitsujin/dxvk/pull/5720)

[67dba69](https://github.com/doitsujin/dxvk/commit/67dba691fc01a0ae1b8821daafe97fbc53c5ceda) - [dxgi] Create a windowed swapchain instead when the fullscreen mode scanline order or scaling is invalid.

[68dbde1](https://github.com/doitsujin/dxvk/commit/68dbde1c600f65994e59f031c9a3009a4aac815b) - [dxvk] Enable VK_EXT_dynamic_rendering_unused_attachments - [Some rasterizer discard optimizations](https://github.com/doitsujin/dxvk/pull/5737)

[0566ef7](https://github.com/doitsujin/dxvk/commit/0566ef78b2d8d9cf64fa758f6b57f870f46828db) - [dxvk] Enable rasterizer discard if GS does not export position - [Some rasterizer discard optimizations](https://github.com/doitsujin/dxvk/pull/5737)

[9e293e7](https://github.com/doitsujin/dxvk/commit/9e293e776d68c1e2507b30c8686e4544ae243bec) - [dxvk] Do not pass unnecessary state for pipelines with rasterizer discard - [Some rasterizer discard optimizations](https://github.com/doitsujin/dxvk/pull/5737)

[3fcacb8](https://github.com/doitsujin/dxvk/commit/3fcacb8b5b9bc546f8283baeaed0296694132626) - [dxvk] Disable raster-related dynamic state if raster is disabled - [Some rasterizer discard optimizations](https://github.com/doitsujin/dxvk/pull/5737)

[5ab213f](https://github.com/doitsujin/dxvk/commit/5ab213f95d8707f7dd0f62391f1793bb7f2c548f) - [dxvk] Fix transform feedback synchronization - [Some rasterizer discard optimizations](https://github.com/doitsujin/dxvk/pull/5737)

[a30e715](https://github.com/doitsujin/dxvk/commit/a30e715c00917d82607e7db95c6bf8da51626477) - [util] Don't error out if created directory already exists

[0174158](https://github.com/doitsujin/dxvk/commit/01741583280826fc0253623f265282be284ebe1d) - [util] Add check for winevulkan usage - [Only enable CUDA interop extensions on winevulkan](https://github.com/doitsujin/dxvk/pull/5745)

[994aaf5](https://github.com/doitsujin/dxvk/commit/994aaf521aa7e5a7ef44de3cf6ada488242d7dcf) - [dxvk] Disable CUDA interop extensions on Windows and native - [Only enable CUDA interop extensions on winevulkan](https://github.com/doitsujin/dxvk/pull/5745)

[a2e671e](https://github.com/doitsujin/dxvk/commit/a2e671eeb9cc0ef4fa3ef9490bcced7f6d8f9fa1) - [util] Avoid division by zero with invalid refresh rates 

[6454283](https://github.com/doitsujin/dxvk/commit/64542839fedb9684a5636660d1d138121ee17eec) - [util] Actually return proper refresh period

[8dc0423](https://github.com/doitsujin/dxvk/commit/8dc04230705481734d67875c34a7e8801c850c28) - [dxvk] Fix memory ordering for release

[3c6a6ff](https://github.com/doitsujin/dxvk/commit/3c6a6ff140392ca9d9e5d7b0ac5621c5842cdbbf) - [dxvk] Fix self-assignment of resource cookie for imported resources

[f2f7b50](https://github.com/doitsujin/dxvk/commit/f2f7b5080b79835ae45ddc38a555004739dfbfaf) - [util] Add FPS limit for Manhunt

[6ff51fc](https://github.com/doitsujin/dxvk/commit/6ff51fcd7f293697be3e445477c556e913b370ac) - [d3d9] Do not transform normals if WorldView is not invertible

[cc13f9d](https://github.com/doitsujin/dxvk/commit/cc13f9deb35d710ed9f20881afe6e104a19bb3cb) - Revert "[d3d9] Ignore buffer lock range for static D3DPOOL_DEFAULT buffers"

[1c11472](https://github.com/doitsujin/dxvk/commit/1c11472cc3f90abe132094597b42587ae0d67d34) - [dxvk] Add helper for unmappable memory blobs - [Rewrite unmaped memory allocator](https://github.com/doitsujin/dxvk/pull/5773)

[31e1787](https://github.com/doitsujin/dxvk/commit/31e1787f0d1075d64bf8604f1dfe2f5f89c98a26) - [d3d9] Use new unmapping code for textures - [Rewrite unmaped memory allocator](https://github.com/doitsujin/dxvk/pull/5773)

[57343d1](https://github.com/doitsujin/dxvk/commit/57343d13811f5875daa602b6313daf292d863636) - [d3d9] Use new unmapping code for shaders - [Rewrite unmaped memory allocator](https://github.com/doitsujin/dxvk/pull/5773)

[8d4115b](https://github.com/doitsujin/dxvk/commit/8d4115b3953f857eb7b31245c778d4947d16e9d8) - [d3d9] Remove old unmapping code - [Rewrite unmaped memory allocator](https://github.com/doitsujin/dxvk/pull/5773)

[0002371](https://github.com/doitsujin/dxvk/commit/000237170601ad46612e81b7a55228fc8f7a389a) - [d3d9] Add option to ignore buffer locking ranges - [Add option to ignore D3DDPOOL_DEFAULT buffer lock range](https://github.com/doitsujin/dxvk/pull/5781)

[c2f9dfc](https://github.com/doitsujin/dxvk/commit/c2f9dfca3321299c50ec2a2b6e2684001d2854c7) - [util] Enable ignoring default lock ranges for Splinter Cell Chaos Theory - [Add option to ignore D3DDPOOL_DEFAULT buffer lock range](https://github.com/doitsujin/dxvk/pull/5781)

[deed337](https://github.com/doitsujin/dxvk/commit/deed3379a0061257504fbdcc2a386cd06fe06ffd) - [dxgi] Use singleton for DXGI options

[b5bebe5](https://github.com/doitsujin/dxvk/commit/b5bebe57fa22ac7be3c9a381eaa53b894eb40b0f) - [util] Enable ignoring default lock ranges for Halo Trial and Halo Custom Edition

[f08cb4d](https://github.com/doitsujin/dxvk/commit/f08cb4dc399450316bf24b8f6c692b13889bab90) - [dxgi] Write back altered swapchain flags

[a137f78](https://github.com/doitsujin/dxvk/commit/a137f78453239ae1e71c421770d7a4fe4f6c28aa) - [dxvk] Add option to enable descriptor update templates on legacy

[dbfb867](https://github.com/doitsujin/dxvk/commit/dbfb8677186c5b9e7bab408d1b94905274e2f47e) - [dxgi] Hide Intel vendor ID for XeSS < 2.0.2.68 (#5798)

**List of reverted upstream DXVK commits**:

[51f2e24](https://github.com/doitsujin/dxvk/commit/51f2e246fac2ecdfd05960a336c4b73b3f7a0621) - [util,dxvk] Limit frame rate based on deadline - [Limit frame rate to display refresh](https://github.com/doitsujin/dxvk/pull/4056) - Reverted

[d819ec2](https://github.com/doitsujin/dxvk/commit/d819ec2691b321e16f15d3b0aec8d56705ee9821) - [util] Implement refresh rate heuristic for frame rate limiter - [Limit frame rate to display refresh](https://github.com/doitsujin/dxvk/pull/4056) - Reverted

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