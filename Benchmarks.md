# Benchmarks

## Digger1955 Benchmarks

In order to showcase the progress between different DXVK-GPLALL versions, improvements that were made to upstream DXVK's default FPS Limiter and the reason why DXVK-GPLALL 2.6.8-1 default mode was changed from `dxvk.framePace = "low-latency"` to `dxvk.framePace = "max-frame-latency"`, it has been decided to provide some benchmarks. Also, benchmarks show the direction of improvements in both upstream DXVK and DXVK-GPLALL.

#### System information

- **OS**: Windows 10 21H1;
- **CPU**: AMD Ryzen 9 5950X (Fixed Clock - 3.85 GHz, SMT Off, 16C/16T);
    - **Note:** Fixed Clock makes CPU Load metric more useful, because in Fixed Clock mode CPU Load metric shows the exact amount of used CPU Time at specific CPU Clock, which allows to showcase the efficiency improvements in software. Also, it negates the effect of ambient parameters on CPU performance - CPU Clock does not fluctuate.
- **GPU**: AMD Radeon RX 9060 XT 16 GB (Max Frequency Offset: -500 MHz, Voltage Offset: -100 mV, Power Limit: -30%, Fan Mode - Fixed, Fan Speed: 54% = approx. 1850 RPM);
- **Driver**: 
    - AMD Software: Adrenalin Edition 25.9.1 WHQL;
    - Vulkan Headers 1.4.315; 
    - Vulkan Driver 2.0.353;
    - VulkanCapsViewer_4.02 Report - [AMD Radeon RX 9060 XT.json](https://github.com/user-attachments/files/30193046/AMD.Radeon.RX.9060.XT.json);
- **Display**: 1920x1080, 60 Hz, No VRR/FreeSync;
- **DXVK-GPLALL versions**: 
    - `DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO.2.7.1-4` - DXVK 2.7.1 with some of the GPLALL improvements;
    - `DXVK-GPLALL-GCC-WinMacLinux-SSE2-O3-LTO.2.6.8-1` - DXVK-GPLALL 2.6.x branch's latest release, with all available GPLALL improvements at the moment of the release.
    - **Note:** GCC builds are used, because GCC builds are the default builds that are provided by upstream DXVK and DXVK Low Latency.

#### Test Conditions

 - **Reference Point**: Idle Desktop;
 - **Test Application**: Borderlands 2 - Remastered (1.8.5 - SteamDB 3902911, D3D9 x32, Unreal Engine 3) - D3D9 workload, which is perfect to showcase DXVK-GPLALL 2.6.8-1 improvements and improved FPS limiter;
 - **Test Scene**: Main Menu.
    - In Borderlands 2 in main menu in-game camera moves slowly around player's character in fixed pattern and shows distant landscapes, which guarantees consistency, repeatability, and similarity to in-game workload.
 - **Test Duration**: 2 minutes.
 - **Measurement Software**: GPU-Z v 2.68.0, Windows Task Manager, DXVK HUD.
 - **DXVK-GPLALL and Tested Application Settings:**
    - All hardware/software and system/in-game settings are the same for respective apllications between tests.
      - **Note**: In-Game Graphics Settings are not provided, because they are modified through application's config files to get better performance/visuals and, therefore, do not reflect actual graphics settings.
    - FPS Limit: 30 FPS (due to 60 Hz Display), set in `dxvk.conf`.
    - V-Sync: On, set in applicaiton.
    - Every DXVK-GPLALL version was checked in two modes:
       - `dxvk.framePace = "low-latency"` - DXVK Low Latency and DXVK-GPLALL up to 2.6.7-1 default setting; uses DXVK Low Latency FPS Limiter and tuned to get lowest render and input latency at the cost of the performance.
       - `dxvk.framePace = "max-frame-latency"` - upstream DXVK default setting; uses upstream DXVK FPS Limiter and tuned to get maximum performance - default setting in DXVK-GPLALL 2.6.8-1 and later.
    - Every other setting for every respective DXVK-GPLALL version was in its respective default state for each test.
    - Every run is a 1st run: state cache and shader cache deleted between runs.
 - **Ambient Conditions**: Same between tests. 
    - **Ambient Temperature**: +27 degrees Celsius.

#### Performance Metrics Comparison - CPU Load (%), CPU Temp. (C), GPU Load (%), GPU Temp. (C), GPU Watts, RAM Usage (MB), VRAM Usage (MB)

 - **Idle Desktop** - Reference Point:

| **Idle Desktop**                                                 | **Value**               |
| ---------------------------------------------------------------- | ----------------------- |
| CPU Load (%) - Average - Task Manager                            | 0%                      |
| CPU Load (%) on Cores that run Application - Task Manager        | -                       |
| CPU Temperature (C) - Average - GPU-Z                            | 39.0 degrees Celsius    |
| CPU Temperature (C) - Highest - GPU-Z                            | 39.1 degrees Celsius    |
| GPU Load (%) - Average - GPU-Z                                   | 0%                      |
| GPU Load (%) - Highest - GPU-Z                                   | 0%                      |
| GPU Temperature (C) - Average - GPU-Z                            | 29 degrees Celsius      |
| GPU Temperature (C) - Highest - GPU-Z                            | 29 degrees Celsius      |
| GPU Power Consumption (W) - Average - GPU-Z                      | 4 W                     |
| GPU Power Consumption (W) - Highest - GPU-Z                      | 6 W                     |
| RAM Used by App (MB) - Current - Task Manager                    | -                       |
| RAM Used Total (MB) - Current - GPU-Z                            | 2603 MB                 |
| VRAM Used by App (MB) - Current - Task Manager                   | -                       |
| VRAM Used Dedicated Total (MB) - Current - GPU-Z                 | 142 MB                  |

| **GPU-Z 2.68.0, Sensors**                |
| ---------------------------------------- |
| <img width="389" height="563" alt="GPU-Z_Idle" src="https://github.com/user-attachments/assets/69aaf880-9074-4466-9361-d0fc7385974b" /> |

| **Windows Task Manager. CPU Load per Core Graph** |
| ------------------------------------------------- |
| <img width="1020" height="470" alt="Task Manager_Idle" src="https://github.com/user-attachments/assets/bcfb513e-6678-4151-a8be-3ae826596290" /> |

 - **Borderlands 2 - Remastered**, `"low-latency"`:
   - *Note*: Best results highlighted in bold.

| **Borderlands 2 - Remastered**                              | **DXVK-GPLALL 2.7.1-4**           | **DXVK-GPLALL 2.6.8-1**               |
| ----------------------------------------------------------- | --------------------------------- | ------------------------------------- |
| CPU Load (%) - Average - Task Manager                       | 7%                                | **5%**                                |
| CPU Load (%) on Cores that run Application - Task Manager   | 25%-60%, bouncing between 2 cores | **10%-50%, bouncing between 2 cores** |
| CPU Temperature (C) - Average - GPU-Z                       | 42.9 degrees Celsius              | **41.9 degrees Celsius**              |
| CPU Temperature (C) - Highest - GPU-Z                       | 48.5 degrees Celsius              | **48.1 degrees Celsius**              |
| GPU Load (%) - Average - GPU-Z                              | 14%                               | **12%**                               |
| GPU Load (%) - Highest - GPU-Z                              | 18%                               | 18%                                   |
| GPU Temperature (C) - Average - GPU-Z                       | 33.4 degrees Celsius              | **33.0 degrees Celsius**              |
| GPU Temperature (C) - Highest - GPU-Z                       | 35.0 degrees Celsius              | 35.0 degrees Celsius                  |
| GPU Power Consumption (W) - Average - GPU-Z                 | 27.6 W                            | **25.2 W**                            |
| GPU Power Consumption (W) - Highest - GPU-Z                 | 30.0 W                            | 30.0 W                                |
| RAM Used by App (MB) - Current - Task Manager               | 1204 MB                           | **1176 MB**                           |
| RAM Used Total (MB) - Current - GPU-Z                       | **4522 MB**                       | 4541 MB                               |
| VRAM Used by App (MB) - Current - Task Manager              | 1023 MB                           | **887 MB**                            |
| VRAM Used Dedicated Total (MB) - Current - GPU-Z            | **1094 MB**                       | 1178 MB                               |

**GPU-Z v 2.68.0, Sensors**:
   - **Note**: GPU-Z shows current values by default.

| **DXVK-GPLALL 2.7.1-4** | **DXVK-GPLALL 2.6.8-1** |
| ----------------------- | ------------------------|
| <img width="389" height="563" alt="GPU-Z_B2_2 7 1-4_LL" src="https://github.com/user-attachments/assets/2010e4a3-c96b-4eac-88c5-849114bf7831" /> | <img width="389" height="563" alt="GPU-Z_B2_2 6 8-1_LL" src="https://github.com/user-attachments/assets/39aefc41-38b8-474c-b478-882858774c77" /> |

**Windows Task Manager, CPU Load per Core Graph**:

| **DXVK-GPLALL 2.7.1-4**        |
| ------------------------------ |
| <img width="1020" height="470" alt="B2_2 7 1-4_Task Manager_LL" src="https://github.com/user-attachments/assets/0144c84e-9fb8-48aa-b087-8ed3a543f2b2" /> |

| **DXVK-GPLALL 2.6.8-1**        |
| ------------------------------ |
| <img width="1020" height="470" alt="B2_2 6 8-1_Task Manager_LL" src="https://github.com/user-attachments/assets/15fbf48f-7ee5-4360-a218-c48627241d72" /> |

 - **Borderlands 2 - Remastered**, `"max-frame-latency"`:
   - *Note*: Best results highlighted in bold.

| **Borderlands 2 - Remastered**                              | **DXVK-GPLALL 2.7.1-4**          | **DXVK-GPLALL 2.6.8-1**                       |
| ----------------------------------------------------------- | -------------------------------- | --------------------------------------------- |
| CPU Load (%) - Average - Task Manager                       | 3%                               | **2%**                                        |
| CPU Load (%) on Cores that run Application - Task Manager   | 5%-30%, bouncing between 2 cores | **10%, equally distributed between 2 cores**  |
| CPU Temperature (C) - Average - GPU-Z                       | 42.4 degrees Celsius             | **41.3 degrees Celsius**                      |
| CPU Temperature (C) - Highest - GPU-Z                       | 48.8 degrees Celsius             | **47.1 degrees Celsius**                      |
| GPU Load (%) - Average - GPU-Z                              | 13%                              | **11%**                                       |
| GPU Load (%) - Highest - GPU-Z                              | 18%                              | 18%                                           |
| GPU Temperature (C) - Average - GPU-Z                       | 33.1 degrees Celsius             | **32.7 degrees Celsius**                      |
| GPU Temperature (C) - Highest - GPU-Z                       | 35.0 degrees Celsius             | **34.0 degrees Celsius**                      |
| GPU Power Consumption (W) - Average - GPU-Z                 | 26.5 W                           | **24.3 W**                                    |
| GPU Power Consumption (W) - Highest - GPU-Z                 | 30.0 W                           | 30.0 W                                        |
| RAM Used by App (MB) - Current - Task Manager               | 1263 MB                          | **1120 MB**                                   |
| RAM Used Total (MB) - Current - GPU-Z                       | 4479 MB                          | **4258 MB**                                   |
| VRAM Used by App (MB) - Current - Task Manager              | 1020 MB                          | **889 MB**                                    |
| VRAM Used Dedicated Total (MB) - Current - GPU-Z            | **1092 MB**                      | 1182 MB                                       |

**GPU-Z v 2.68.0, Sensors**:
   - **Note**: GPU-Z shows current values by default.

| **DXVK-GPLALL 2.7.1-4** | **DXVK-GPLALL 2.6.8-1** |
| ----------------------- | ----------------------- |
| <img width="389" height="563" alt="GPU-Z_B2_2 7 1-4" src="https://github.com/user-attachments/assets/91029a1d-311e-46bb-809b-233e5654392d" /> | <img width="389" height="563" alt="GPU-Z_B2_2 6 8-1" src="https://github.com/user-attachments/assets/f45f030d-88a5-4db9-a64f-bb966979e661" /> |

**Windows Task Manager, CPU Load per Core Graph**:

| **DXVK-GPLALL 2.7.1-4**     |
| --------------------------- |
| <img width="1020" height="470" alt="B2_2 7 1-4_Task Manager" src="https://github.com/user-attachments/assets/f48e3a4e-5083-4289-892a-5d582e00fd0f" /> |

| **DXVK-GPLALL 2.6.8-1**     |
| --------------------------- |
| <img width="1020" height="470" alt="B2_2 6 8-1_Task Manager" src="https://github.com/user-attachments/assets/a9dc1a40-2a0b-4d62-b9ff-de89729d74c9" /> |

#### FPS Limiter Metrics Comparison - MIN/MAX/AVG Frametime (ms), Frametime Variance (ms)

 - **Educational Info**:
    - AVG FPS can show general performance, but frametime is what actually shows image smoothness;
      - John Carmack, the guy behind Doom and Quake graphics programming, said that frame rendering jitter was generally perceived more poorly than lower frame rate.
    - MIN/MAX Frametime - ideally, for 30 FPS must be 33.3 ms - so the closer the result to 33.3 ms - the better;
    - Frametime Variance - difference between MIN and MAX Frametime, ideally 0.0 ms - the lower the better;
    - Frametime Variance is the reason of inconsistencies (micro-stutters) that make games feel choppy.

 - **Borderlands 2 - Remastered**, `"low-latency"`:
   - *Note*: Best results highlighted in bold.

| **Borderlands 2 - Remastered**           | **DXVK-GPLALL 2.7.1-4** | **DXVK-GPLALL 2.6.8-1** |
| ---------------------------------------- | ----------------------- | ----------------------- |
| MIN Frametime (ms)                       | 29.6 ms                 | **29.8 ms**             |
| MAX Frametime (ms)                       | 37.0 ms                 | **35.9 ms**             |
| Frametime Variance (ms)                  | 7.4 ms                  | **6.1 ms**              |

**DXVK HUD, Frametime Graph**:

| **DXVK-GPLALL 2.7.1-4**      | **DXVK-GPLALL 2.6.8-1**      |
| ---------------------------- | -----------------------------|
| <img width="440" height="102" alt="B2_2 7 1-4_FrameTimes_LL" src="https://github.com/user-attachments/assets/0ee7f9fe-d6ca-45e9-87e4-ed5946ca49c0" /> | <img width="440" height="102" alt="B2_2 6 8-1_FrameTimes_LL" src="https://github.com/user-attachments/assets/df0e26f2-333b-460d-b061-8940bcc224a6" /> |

 - **Borderlands 2 - Remastered**, `"max-frame-latency"`:
   - *Note*: Best results highlighted in bold.

| **Borderlands 2 - Remastered**           | **DXVK-GPLALL 2.7.1-4** | **DXVK-GPLALL 2.6.8-1** |
| ---------------------------------------- | ----------------------- | ------------------------|
| MIN Frametime (ms)                       | 31.4 ms                 | **33.1 ms**             |
| MAX Frametime (ms)                       | 35.2 ms                 | **33.6 ms**             |
| Frametime Variance (ms)                  | 3.8 ms                  | **0.5 ms**              |

**DXVK HUD, Frametime Graph**:

| **DXVK-GPLALL 2.7.1-4**   | **DXVK-GPLALL 2.6.8-1**   |
| ------------------------- | ------------------------- |
| <img width="440" height="102" alt="B2_2 7 1-4_FrameTimes" src="https://github.com/user-attachments/assets/b2f332de-f592-4bb1-8b2f-b383d570bec6" /> | <img width="440" height="102" alt="B2_2 6 8-1_FrameTimes" src="https://github.com/user-attachments/assets/f6223e90-8131-4463-b4d3-384586b6b4cc" /> |

#### Conclusions

1. DXVK-GPLALL 2.6.8-1 shows best results in almost all Performance Metrics, except `VRAM Used Dedicated Total (MB) - Current - GPU-Z`. Not a surprise, because it is basically `DXVK 2.7.1 + fastest to port parts of DXVK 3.0.2 + new GPLALL improvements`. 
    - Differences in `VRAM Used Dedicated Total (MB) - Current - GPU-Z` are present, probably, because `DXVK-GPLALL 2.7.1-4` uses `VK_EXT_descriptor_buffer`, while `DXVK-GPLALL 2.6.8-1` does not use it.
2. DXVK-GPLALL 2.6.8-1 in `"max-frame-latency"` mode shows better results, than DXVK-GPLALL 2.6.8-1 in `"low-latency"` mode in almost all Performance Metrics (even `RAM Used Total (MB) - Current - GPU-Z` **0_0**). That means that: 
    - `max-frame-latency` mode is more performant than `low-latency` mode;
    - `max-frame-latency` mode is more efficient at the same FPS than `low-latency` mode;
3. DXVK-GPLALL 2.6.8-1 in `"max-frame-latency"` mode shows best results in all FPS Limiter Metrics and best Frametime Graph. That is expected, due to the fact that `low-latency` mode FPS limiter creates a higher CPU Load, which is defined by its spin-lock design.
4. DXVK-GPLALL 2.6.8-1 in `"max-frame-latency"` mode shows better results and better Frametime Graph, than DXVK-GPLALL 2.7.1-4 in `"max-frame-latency"` mode in all FPS Limiter Metrics. Again, not a surprise, but shows what a small improvement to upstream DXVK FPS Limiter can do.
5. Most of the improvements in both upstream DXVK and DXVK-GPLALL affect CPU-bound performance and RAM/VRAM usage.

Based on these benchmarks and conclusions, in DXVK-GPLALL 2.6.8-1 default `dxvk.framePace` mode was changed from `dxvk.framePace = "low-latency"` to `dxvk.framePace = "max-frame-latency"`.

## Users Benchmarks

### **DXVK-GPLALL 2.6.7-1** vs **DXVK-GPLALL 2.6.8-2**

#### System information

- **OS**: Windows 11 24H2;
- **CPU**: Not mentioned;
- **GPU**: AMD Radeon RX 550 4GB;
- **Driver**: 
    - Not Mentioned;
    - Vulkan Headers 1.3.260; 
    - Vulkan Driver 2.0.279; 
    - **Important Compatibility Note:** No `VK_KHR_maintenance5` support and `maxPushConstantsSize` = 128;
    - Vulkan GPUInfo Report - https://vulkan.gpuinfo.org/displayreport.php?id=38106#device
    - **Note:** Report was found in GPUInfo database for similar GPU with the same Vulkan Headers and Driver versions, it was not provided by user.
- **Display**: Not mentioned;
- **DXVK-GPLALL versions**: 
    - `DXVK-GPLALL-MSVC-Windows-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64 2.6.7-1`;
    - `DXVK-GPLALL-MSVC-Windows-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64 2.6.8-2`.

#### Test Conditions

 - **Test Application**: Resident Evil 5 (D3D9 x32);
 - **Test Scene**: Same between tests;
 - **Test Settings:** Same between tests;
    - **Resolution:** 1920x1080
    - **FPS Limiter:** On, 30 FPS
    - **MSAA:** Off
 - **DXVK-GPLALL Settings:**
    - Default state for each test for every respective DXVK-GPLALL version.

#### Performance Metrics Comparison

| **DXVK-GPLALL 2.6.7-1** |
| ----------------------- |
| <img width="960" height="540" alt="RE5_2 6 7-1_JF_R" src="https://github.com/user-attachments/assets/cf4eaba4-2802-4320-9e29-559c5edd5cea" />    |

| **DXVK-GPLALL 2.6.8-2** |
| ----------------------- |
| <img width="960" height="540" alt="RE5_2 6 8-2_JF_R" src="https://github.com/user-attachments/assets/2631a9ba-c346-473f-ad47-b07cbdf59c64" />    |

#### Conclusions

1. DXVK-GPLALL 2.6.8-2 shows best results in almost all Performance Metrics, except `VRAM` (~50 MB diff.) and GPU Load (tie).
2. DXVK-GPLALL 2.6.8-2 in `"max-frame-latency"` mode shows better results, than DXVK-GPLALL 2.6.7-1 in `"low-latency"` mode. That means that: 
    - `max-frame-latency` mode is more performant than `low-latency` mode;
    - `max-frame-latency` mode is more efficient at the same FPS than `low-latency` mode.

Overall, the benchmark confirms the results of previous tests.

### **DXVK-GPLALL-MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64 2.6.8-2** vs **DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.6.8-2**

#### System information

- **OS**: Win 11 Pro 25H2;
- **CPU**: AMD Ryzen 9 3900X;
- **GPU**: AMD Radeon RX 9070 XT 16 GB;
- **Driver**: 
    - AMD Software: Adrenalin Edition 26.6.1 WHQL;
    - Vulkan Headers 1.4.349; 
    - Vulkan Driver 2.0.395; 
    - Vulkan GPUInfo Report - https://vulkan.gpuinfo.org/displayreport.php?id=49215
    - **Note:** Report was found in GPUInfo database for similar GPU with the same Vulkan Headers and Driver versions, it was not provided by user.
- **Display**: Not mentioned;
- **DXVK-GPLALL versions**: 
    - `DXVK-GPLALL-MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64 2.6.8-2`;
    - `DXVK-GPLALL-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.6.8-2`.

#### Test Conditions

 - **Test Application**: Assassin's Creed Origins (D3D1 x64, AnvilNext 2.0, v1.62);
 - **Test Scene**: In-Game Benchmark;
 - **Test Settings:** Same between tests;
    - **Resolution:** 2560x1440
    - **FPS Limiter:** Off
 - **DXVK-GPLALL Settings:**
    - Default state for each test for every respective DXVK-GPLALL version.

#### In-Game Benchmark Results

   - *Note*: Best results highlighted in bold.

| **Assassin's Creed Origins** | **MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64 2.6.8-2** | **GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 2.6.8-2** |
| ---------------------------- | -------------------------------------------------- | ------------------------------------------------- |
| Frames Score                 | **18176**                                          | 16786                                             |
| FPS MIN/AVG/MAX              | **84/147/191**                                     | 84/134/179                                        |
| CPU MIN/AVG/MAX (ms)         | **5/7/12**                                         | 6/8/12                                            |
| GPU MIN/AVG/MAX (ms)         | **5/7/18**                                         | 5/7/19                                            |

#### Conclusions

1. On Windows `MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64` build shows better results in all Benchmarks Metrics, than `GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC`. *Reasons*:
    - `MSVC` build was selected for Windows;
    - `AMD64` build was selected for AMD CPU;
    - `AVX2` build was selected for CPU that properly supports `AVX2` - AMD Ryzen 9 3900X.
2. Type of build can significantly affect DXVK-GPLALL performance, depending on user's configuration.
