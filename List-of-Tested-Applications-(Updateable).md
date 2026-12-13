# List of Tested Applications (Updateable)

List of Applications that have been tested (i.e. completed) by Digger1955 with performance tweaks set to recommended values, which are specified in [Wiki](https://github.com/Digger1955/dxvk-all/wiki/dxvk.conf-Options-Guide#performance-tweaks), if not specified otherwise. Application version and/or application engine are specified where possible.

## D3D8

|                **Application**                |       **App Ver.**           |    **App Engine**    |                                   **Notes**                                 |
| --------------------------------------------- | ---------------------------- | -------------------- | ----------------------------------------------------------------------------|
| WarCraft 3                                    | 1.26a                        |                      | `dxvk.asyncCompileThreshold = 0`.                                           |
| Command & Conquer: Generals                   | 1.09 - SteamDB 13685961      | SAGE                 |                                                                             |
| Command & Conquer: Generals - Zero Hour       | 1.05 - SteamDB 13685995      | SAGE                 |                                                                             |

## D3D9

|                **Application**                |       **App Ver.**           |    **App Engine**    |                                   **Notes**                                 |
| --------------------------------------------- | ---------------------------- | -------------------- | ----------------------------------------------------------------------------|
| Borderlands 2 - Remastered                    | 1.8.5 - SteamDB 3902911      | Unreal Engine 3      | `dxvk.asyncCompileThreshold = 0`. Missing lava in Vault of the Warrior. *Reason:* `d3d9.floatEmulation = True`                                                                                                                                               |
| Star Wars: Empire at War - Gold Pack          | SteamDB 15987880             | Alamo Game Engine    |                                                                             |
| Heroes of Might and Magic V                   | 1.6                          | Silent Storm Engine  | Use `d3d9.maxAvailableMemory = 2048` to fix textures bug.                   |
| HoMM V: Hammers of Fate                       | 2.1                          | Silent Storm Engine  | Use `d3d9.maxAvailableMemory = 2048` to fix textures bug.                   |
| HoMM V: Tribes of the East                    | 3.1                          | Silent Storm Engine  | For Heroes 5.5 use DXVK x32 and `d3d9.maxAvailableMemory = 2048`            |
| Command & Conquer 3: Tiberium Wars            | 1.10 - SteamDB 13686146      | SAGE                 |                                                                             |
| Command & Conquer 3: Kane's Wrath             | 1.03 - SteamDB 13686210      | SAGE                 |                                                                             |
| Alpha Protocol                                | 1.1                          | Unreal Engine 3      |                                                                             |
| Titan Quest Anniversary Edition               | 2.10.6 - SteamDB 9739432     |                      | `dxvk.asyncCompileThreshold = 0`. Doesn't have AF settings - use `d3d9.samplerAnisotropy` to set AF factor.                                                                                                                                                |
| Star Wars: Battlefront II (2005)              | 1.1                          | Zero Engine          | Doesn't have AF settings - use `d3d9.samplerAnisotropy` to set AF factor.   |
| S.T.A.L.K.E.R.: Anomaly                       | 1.5.2-x64-AVX                | Open X-Ray Engine    |                                                                             |
| Star Wars: The Old Republic                   | 7.9a                         | HeroEngine           |                                                                             |
| Resident Evil 5                               | SteamDB 10544787             | MT Framework         | `dxvk.asyncCompileThreshold = 0`.                                           |

## D3D10

|                **Application**                |       **App Ver.**           |    **App Engine**    |                                   **Notes**                                 |
| --------------------------------------------- | ---------------------------- | -------------------- | ----------------------------------------------------------------------------|
| Need for Speed: Most Wanted (2012)            | 1.5.0.0                      | Chameleon Engine     |                                                                             |

## D3D11

|                **Application**                |       **App Ver.**           |    **App Engine**    |                                   **Notes**                                 |
| --------------------------------------------- | ---------------------------- | -------------------- | ----------------------------------------------------------------------------|
| Final Fantasy XV                              | SteamDB 6575095              | Luminous Engine      |                                                                             |
| Back4Blood                                    | SteamDB 14216215             | Unreal Engine 4.25   |                                                                             |
| Tunguska: The Visitation                      | 1.94 - SteamDB 18254301      | Unity Engine 2019.4  |                                                                             |
| Dragon Quest XI S - Definitive Edition        | SteamDB 6291077              | Unreal Engine 4.18   |                                                                             |
| MechWarrior 5: Mercenaries                    | 1.1.361 - SteamDB 14135168   | Unreal Engine 4.26.2 |                                                                             |
| Ace Combat 7: Skies Unknown                   | SteamDB 9855922              | Unreal Engine 4.18   |                                                                             |
| Chains of Freedom                             | 1.0.3 - SteamDB 18894568     | Unity Engine 2022.3  |                                                                             |
| Red Solstice 2: Survivors                     | 2.999 - SteamDB 12546450     | Unreal Engine 4.27.2 |                                                                             |
| Wolcen: Lords of Mayhem                       | 1.1.7.16 - SteamDB 11748300  | CryEngine 3.8.6      |                                                                             |
| System Shock Remake                           | 1.2.18898 - SteamDB 14321957 | Unreal Engine 4.27.2 | `dxvk.asyncCompileThreshold = 2`. Missing/black objects. *Reason:* `d3d11.relaxedBarriers = True`                                                                                                                                                             |
| StarCraft Remastered                          | 1.23.9.10756                 |                      |                                                                             |
| Classified: France '44                        | 1.03 - SteamDB 14361058      | Unity Engine 2021.3  |                                                                             |
| Act of Aggression                             | SteamDB 4170236              | IRISZOOM             |                                                                             |
| Dysmantle                                     | SteamDB 14715959             |                      |                                                                             |
| Granblue Fantasy: Relink                      | 1.3.1 - SteamDB 14468096     | Platinum Engine      |                                                                             |
| Need for Speed: Rivals                        | 1.4.0.0                      | Frostbite 3          | Overuse Device-Local Host-Visible VRAM - `d3d11.cachedDynamicResources = a` |
| Puzzle Quest: Immortal Edition                | SteamDB 19378553             | Unity Engine         | `dxvk.asyncCompileThreshold = 2`.                                           |
| Far Cry 5                                     | SteamDB 18766066             | Dunia Engine 2       |                                                                             |
| SpellForce: Conquest of Eo                    | SteamDB 19427202             | Unity Engine 2021.3  | `dxvk.asyncCompileThreshold = 1`.                                           |
| Mass Effect Legendary Edition                 | SteamDB 10352613             | Unreal Engine 3      |                                                                             |
| Arma 3                                        | 2.20.152939-SteamDB 18897792 | Real Virtuality 4    |                                                                             |
| Star Wars Battlefront II (2017)               | SteamDB 10351139             | Frostbite 3 2019-PR5 |                                                                             |
| Dying Light: The Beast                        | 1.7.1 SteamDB 25361591       | Chrome Engine        | `dxvk.asyncCompileThreshold = 1`.                                           |
| Heroes of Science and Fiction                 | SteamDB 26458421             | Unity Engine 2020.3  |                                                                             |