# Project Report — JG Motorsports (`Roblox-Car-Game`)

Generated after organizing the existing project into a GitHub-ready, Rojo-compatible repository without modifying or deleting any source scripts.

## 1. Script Inventory & Counts

- **Total Luau scripts:** **17** (`20,198` total lines)
- **Rojo auto-synced scripts:** **16** (mapped in `Roblox-Car-Game/default.project.json`)
- **Manual A-Chassis plugin scripts:** **1** (`JGMotorsportsGauge.client.luau`, intentionally excluded from `StarterPlayerScripts`)
- **Offline test harnesses copied into `tests/`:** **8** (`admin_panel_test.py`, `admin_ui_test.py`, `bodykit_stock_replace_test.luau`, `hud_layout_test.py`, `menu_camera_test.luau`, `plate_persistence_test.luau`, `run_plate_persistence_test.py`, `workshop_prompt_test.luau`)
- **Byte-for-byte parity:** **17 / 17** scripts in `Roblox-Car-Game/src/` are SHA-256 identical to `roblox/`.
- **Duplicate script names:** **0**

| Script | Type | Repository Path | Rojo Target |
| --- | --- | --- | --- |
| `AdminConfig.luau` | ModuleScript | `src/Shared/Config/AdminConfig.luau` | `ReplicatedStorage.AdminConfig` |
| `JobConfig.luau` | ModuleScript | `src/Shared/Config/JobConfig.luau` | `ReplicatedStorage.JobConfig` |
| `DealershipConfig.luau` | ModuleScript | `src/Vehicles/Configurations/DealershipConfig.luau` | `ReplicatedStorage.DealershipConfig` |
| `PlayerDataManager.luau` | ModuleScript | `src/Server/Data/PlayerDataManager.luau` | `ServerScriptService.PlayerDataManager` |
| `DealershipServer.server.luau` | Script | `src/Server/Economy/DealershipServer.server.luau` | `ServerScriptService.DealershipServer` |
| `JobServer.server.luau` | Script | `src/Server/Economy/JobServer.server.luau` | `ServerScriptService.JobServer` |
| `CustomizationServer.server.luau` | Script | `src/Server/Vehicles/CustomizationServer.server.luau` | `ServerScriptService.CustomizationServer` |
| `CityBuilder.server.luau` | Script | `src/Server/Services/CityBuilder.server.luau` | `ServerScriptService.CityBuilder` |
| `MainMenuServer.server.luau` | Script | `src/Server/Services/MainMenuServer.server.luau` | `ServerScriptService.MainMenuServer` |
| `AdminServer.server.luau` | Script | `src/Server/Player/AdminServer.server.luau` | `ServerScriptService.AdminServer` |
| `AdminClient.client.luau` | LocalScript | `src/Client/Controllers/AdminClient.client.luau` | `StarterPlayer.StarterPlayerScripts.AdminClient` |
| `DealershipClient.client.luau` | LocalScript | `src/Client/UI/DealershipClient.client.luau` | `StarterPlayer.StarterPlayerScripts.DealershipClient` |
| `CustomizationClient.client.luau` | LocalScript | `src/Client/UI/CustomizationClient.client.luau` | `StarterPlayer.StarterPlayerScripts.CustomizationClient` |
| `JobClient.client.luau` | LocalScript | `src/Client/UI/JobClient.client.luau` | `StarterPlayer.StarterPlayerScripts.JobClient` |
| `MainMenuClient.client.luau` | LocalScript | `src/Client/UI/MainMenuClient.client.luau` | `StarterPlayer.StarterPlayerScripts.MainMenuClient` |
| `SettingsClient.client.luau` | LocalScript | `src/Client/UI/SettingsClient.client.luau` | `StarterPlayer.StarterPlayerScripts.SettingsClient` |
| `JGMotorsportsGauge.client.luau` | LocalScript (Plugin) | `src/Vehicles/Handling/JGMotorsportsGauge.client.luau` | Manual: `[Car Model] > A-Chassis Tune > Plugins` |

## 2. Systems Found

- **Main Menu & Cinematic Camera Tour** (`MainMenuClient`, `MainMenuServer`, `MainMenuRemotes.PlayGame`).
- **Dealership & Showroom** (`DealershipClient`, `DealershipServer`, `DealershipConfig`, `DealershipRemotes`). 6 configured vehicles (`porsche_911`, `supra_2024`, `e63_2018`, `bmw_m3_2022`, `mustang_gt500_2013`, `R8_2023`) plus auto-discovery from `ServerStorage > Vehicles`.
- **3D Tuning Workshop** (`CustomizationClient`, `CustomizationServer`, `DealershipConfig`, `CustomizationRemotes`). Paint, finish, wheels, bodykits (`Stock`, `StreetAero`, `TrackGT`, `WidebodyPro`), stance, interior (`Leather`, `Alcantara`, `Carbon` + ambient lighting), and license plates.
- **AFK Job System** (`JobClient`, `JobServer`, `JobConfig`, `JobRemotes`). 5 jobs (`PizzaPlace`, `AutoMechanic`, `CoffeeBarista`, `LuxuryValet`, `PoliceDept`).
- **Procedural City Builder** (`CityBuilder`).
- **Shared Settings UI** (`SettingsClient`, synced with `MainMenuClient` via `LocalPlayer` attributes).
- **DataStore Persistence** (`PlayerDataManager` using `DealershipPlayerData_v1`, `Version = 2`, plus `<DataStoreName>_AdminAccess_v1` in `AdminServer`).
- **Owner-Gated Admin Panel** (`AdminClient`, `AdminServer`, `AdminConfig`, `AdminRemotes`).
- **A-Chassis Gauge HUD & GPS Minimap Plugin** (`JGMotorsportsGauge`).

## 3. Incomplete Systems & Reserved Folders

The following requested repository folders currently have no standalone scripts and contain only `.gitkeep` (no placeholder scripts were fabricated):

- `src/Client/Camera/` (camera logic currently lives inside `MainMenuClient`, `DealershipClient`, and `CustomizationClient`)
- `src/Client/Input/` (input bindings currently live inside UI/controller scripts)
- `src/Shared/Modules/`
- `src/Shared/Constants/`
- `src/Shared/Utilities/`
- `src/Vehicles/Suspension/` (stance customization lives in `DealershipConfig` / `CustomizationServer`)
- `src/Vehicles/Customization/` (customization logic lives in `DealershipConfig` / `CustomizationServer` / `CustomizationClient`)
- `screenshots/` (add game screenshots manually from Roblox Studio)

## 4. Missing Dependencies (Studio-Only Binary Assets)

These assets are referenced by the scripts but cannot be stored as `.luau` files and must exist inside your Roblox Studio place file:

- `ServerStorage > Vehicles` — A-Chassis car `Model`s matching `DealershipConfig.Vehicles[*].ModelName`.
- `ReplicatedStorage > CustomWheels` — optional custom wheel models (`Stock OEM` works without it).
- `ReplicatedStorage > VehiclePreviews` — optional showroom preview models.
- **A-Chassis Core Scripts** (`A-Chassis Tune`, `Initialize`, etc.) inside each car model.
- Optional `Workspace` objects: a `BasePart` named `Camera` (main menu opening shot) and `CustomizationShop` pad (workshop entry).

## 5. Issues & Open Items Needing Fixes or Verification

1. **Live license plate saving (unresolved):** Offline tests passed earlier for plate text/style/offsets/tilt/rejoin/auto-plates/`WeldConstraint` plates, but the exact Studio symptom is not yet reproduced. Studio Output lines starting with `[Dealership] Plate saved=`, `[Dealership] Restored plate on`, and `Loaded saved data for` are still needed.
2. **`Motor6D`-welded built-in plates (unverified offline):** The offline mock in `tests/plate_persistence_test.luau` does not simulate `Motor6D` joint physics, so that path is not verified offline.
3. **Offline plate test mock bug:** In `tests/plate_persistence_test.luau`, `createLeaderstats` hit a missing second argument in `rawget(node._props).Value = 0` during the last run.
4. **License plate `#` character mismatch:** `DealershipConfig.SanitizePlateText` allows `#` (`[^A-Z0-9 %-#]`), while `CustomizationClient.client.luau` strips `#` in the input box (`[^A-Z0-9 %-]`).
5. **Bodykit auto-discovery (open decision):** Confirm whether extra bodykit models (e.g., `LibertyWalk`) inside each car's `Bodykits` folder should be auto-discovered automatically.
6. **Luau compiler check:** Earlier checks compiled 17/17 scripts cleanly offline, though `~/.cache/freecode-deps/luau-compile` was not present during this final packaging check so compilation was not re-run in this step.
7. **Studio runtime verification:** Visual UI layout, lighting, audio, driving physics, and live DataStore saves must be tested inside Roblox Studio.

## 6. Quality Checks Summary

| Check | Result |
| --- | --- |
| Script parity (`roblox/` vs `Roblox-Car-Game/src/`) | **PASS** — 17 / 17 byte-identical (SHA-256), 20,198 total lines |
| Duplicate `.luau` filenames in `src/` | **PASS** — 0 duplicates |
| `default.project.json` JSON validation (`python3 -m json.tool`) | **PASS** |
| Rojo `$path` existence check | **PASS** — 16 / 16 paths exist |
| `require()` target check (`WaitForChild` / `FindFirstChild`) | **PASS** — `AdminConfig`, `DealershipConfig`, `JobConfig`, `PlayerDataManager` all mapped in Rojo |
| Offline `luau-compile` re-run | **NOT RE-RUN** — binary not present in `~/.cache/freecode-deps/` |
