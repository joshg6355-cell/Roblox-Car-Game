# JG Motorsports — Roblox Car Game

A luxury-styled Roblox Luau car game featuring an Obsidian & Crisp White dealership showroom, 3D tuning workshop, persistent DataStore saving, AFK job system, procedural city builder, cinematic main menu, shared settings UI, A-Chassis gauge & GPS minimap plugin, and owner-gated admin panel.

## Project Description

**JG Motorsports** is a modular Roblox Studio project built with Luau and organized for both **Rojo** syncing and direct manual installation. Players start with **$15,000** (`DealershipConfig.StartingCash`), can explore a procedural city, earn cash via selectable jobs, purchase and spawn vehicles from a dealership kiosk, customize them inside a drive-in 3D workshop, and save their progress to Roblox DataStores.

> **Note:** Vehicle 3D models (`ServerStorage > Vehicles`), custom wheel assets (`ReplicatedStorage > CustomWheels`), and A-Chassis core chassis scripts are **not** stored in this repository because they are Studio binary assets. See [docs/Installation.md](docs/Installation.md) and [PROJECT-REPORT.md](PROJECT-REPORT.md) for details.

## Main Game Features

- **Main Menu & Cinematic Camera Tour** (`MainMenuClient`, `MainMenuServer`): Loading/menu screen with a configurable opening camera shot (any `BasePart` named `Camera` in `Workspace`) plus graphics, audio, FOV, and motion settings.
- **Dealership & Showroom** (`DealershipClient`, `DealershipServer`, `DealershipConfig`): ProximityPrompt (`E`) kiosk that closes past 10 studs, 3D showroom turntable, 18 paint swatches, gloss/metallic/matte finishes, server-side purchase/sell validation, and a 3-column **MY GARAGE** spawn/despawn manager.
- **3D Tuning Workshop** (`CustomizationClient`, `CustomizationServer`, `DealershipConfig`): Drive-in `CustomizationShop` pad with bottom-center `ENTER CUSTOMIZATION` prompt (`E` / tap / gamepad `X`). Customize paint, finishes, wheel styles & colors, bodykits (`Stock`, `StreetAero`, `TrackGT`, `WidebodyPro`), stance (suspension height, offset, camber), interior (color, material, ambient lighting), and license plates (text, style, position, tilt).
- **AFK Job System** (`JobClient`, `JobServer`, `JobConfig`): 5 selectable jobs (`Pizza Place`, `Auto Mechanic`, `Coffee House`, `Luxury Valet`, `Police Department`) with paycheck events and saved job minutes.
- **Procedural City Builder** (`CityBuilder`): Generates city environment geometry at runtime.
- **Shared Settings UI** (`SettingsClient` + `MainMenuClient`): Synchronized via `LocalPlayer` attributes (`MenuGraphicsQuality`, `MenuMusicVolume`, `MenuSoundVolume`, `MenuCameraFOV`, `MenuCameraMotion`), accessible both from the main menu and in-game under **JOB SELECTOR**.
- **Owner-Gated Admin Panel** (`AdminClient`, `AdminServer`, `AdminConfig`): Opens with `F2` or the **ADMIN** button (hidden automatically inside Showroom/Workshop focus modes). Supports `Owner`, `Admin`, and `Mod` ranks with DataStore-persisted access grants, money grants, garage management, player tools, server broadcasts, and time-of-day controls.

## Vehicle Systems

- **Catalog** (`src/Vehicles/Configurations/DealershipConfig.luau`): Includes 6 configured vehicles:
  - `porsche_911` (`911`)
  - `supra_2024` (`Toyota Supra GR 2024`)
  - `e63_2018` (`Mercedes AMG E63 2018`)
  - `bmw_m3_2022` (`2022 Bmw M3 G80 Competition`)
  - `mustang_gt500_2013` (`2013 Ford Mustang Shelby GT500`)
  - `R8_2023` (`2023 Audi R8 GT`)
  - Plus automatic discovery of additional `Model`s dropped into `ServerStorage > Vehicles` (cached for 2 seconds).
- **Spawn Pipeline** (`DealershipServer`): Bounding-box ground placement with 5-point raycast sampling (`RespectCanCollide = true`), `SPAWN_GROUND_CLEARANCE = 0.6`, auto-unanchoring (`KeepAnchored = true` opt-out), collision fallback (`ensureCarIsSolid`), and `watchForFalls` rescue checks.
- **Bodykit Stock Replacement** (`DealershipConfig.ApplyBodykit`): Supports `Bodykits` + `Replace Stock Parts` sibling folders; hides stock parts non-destructively so `Stock Body` restores them.
- **Wheel Customization**: `Stock OEM` plus auto-discovered models in `ReplicatedStorage > CustomWheels`.
- **License Plates**: Supports built-in plate parts and auto-mounted rear bumper raycast plates (`AutoCustomLicensePlate`) with text sanitization and Roblox `TextService` filtering.

## Driving and Handling Systems

- **A-Chassis Integration**: Cars are expected to be A-Chassis-equipped models in `ServerStorage > Vehicles`.
- **Gauge HUD & GPS Minimap Plugin** (`src/Vehicles/Handling/JGMotorsportsGauge.client.luau`): Designed to be placed inside `[Car Model] > A-Chassis Tune > Plugins` (not auto-synced to `StarterPlayerScripts` by Rojo).
- Core A-Chassis physics/handling/suspension scripts (`A-Chassis Tune`, `Initialize`, etc.) are **not included** in this repository and must exist on your car models in Roblox Studio.

## Economy and Progression

- Starting cash: **$15,000** (`leaderstats.Cash`), synced server-side in `PlayerDataManager`.
- Vehicle purchases and sales (80% refund per `README`) validated on the server.
- Workshop customization pricing enforced server-side in `CustomizationServer` (charges only for changed options).
- AFK job paychecks delivered via `JobServer` and tracked per job (`JobMinutes`).
- All progression is persisted to Roblox DataStore (`DealershipPlayerData_v1`, `Version = 2`) with retry loops, 60-second auto-save, wipe protection, and `BindToClose`. Admin access grants persist separately in `<DataStoreName>_AdminAccess_v1`.

## Multiplayer Features

- Server-authoritative remotes across `DealershipRemotes`, `CustomizationRemotes`, `JobRemotes`, `MainMenuRemotes`, and `AdminRemotes`.
- One active spawned vehicle per player (`activeVehicles[player.UserId]`).
- Broadcast license plate text filtering via `TextService:FilterStringAsync`.
- Admin server broadcasts (`AdminAnnounce`) and rank-protected player moderation actions.
- Rate-limiting and permission checks on all admin actions.

## Technology Used

- **Language:** Luau (Roblox Studio)
- **Sync Tool:** [Rojo](https://rojo.space/) (`default.project.json`, format compatible with Rojo 7.x)
- **Platform Services:** `DataStoreService`, `TextService`, `Players`, `ReplicatedStorage`, `ServerStorage`, `ServerScriptService`, `StarterPlayer`, `Workspace`, `TweenService`, `ContextActionService`, `UserInputService`
- **Offline Testing:** Standalone Luau CLI (`0.673`) and Python 3 test harnesses in `tests/`

## Folder Structure

```text
Roblox-Car-Game/
├── README.md
├── LICENSE
├── default.project.json
├── PROJECT-REPORT.md
├── .gitignore
├── src/
│   ├── Client/
│   │   ├── Controllers/      # AdminClient
│   │   ├── UI/               # Dealership, Customization, Job, MainMenu, Settings UIs
│   │   ├── Camera/           # (reserved — camera logic lives in UI scripts)
│   │   └── Input/            # (reserved — input bindings live in UI/Controller scripts)
│   ├── Server/
│   │   ├── Services/         # CityBuilder, MainMenuServer
│   │   ├── Data/             # PlayerDataManager
│   │   ├── Economy/          # DealershipServer, JobServer
│   │   ├── Vehicles/         # CustomizationServer
│   │   └── Player/           # AdminServer
│   ├── Shared/
│   │   ├── Modules/          # (reserved)
│   │   ├── Config/           # AdminConfig, JobConfig
│   │   ├── Constants/        # (reserved)
│   │   └── Utilities/        # (reserved)
│   └── Vehicles/
│       ├── Handling/         # JGMotorsportsGauge (A-Chassis Plugin)
│       ├── Suspension/       # (reserved)
│       ├── Customization/    # (reserved)
│       └── Configurations/   # DealershipConfig
├── docs/
│   ├── Features.md
│   ├── Development.md
│   ├── Installation.md
│   └── Systems.md
├── tests/                    # Offline Luau & Python test harnesses
└── screenshots/              # Place game screenshots here
```

## Installation Instructions

See [docs/Installation.md](docs/Installation.md) for both **Rojo** and **manual Roblox Studio** setup steps, including DataStore API access and `ServerStorage > Vehicles` model setup.

## Development Status

Active development. All 17 Luau scripts compile cleanly offline via `luau-compile` (0.673). Known items requiring Studio verification:
- License plate persistence on built-in `Motor6D`-welded plates (see `PROJECT-REPORT.md`).
- Visual/audio verification of UI, lighting, and physics inside Roblox Studio.
- Car 3D models, custom wheels, and A-Chassis core scripts must be supplied inside Studio.

## Developer Information

- **Project:** JG Motorsports (Roblox Studio)
- **License:** MIT (see [LICENSE](LICENSE))
- **Documentation:** See `docs/` and `PROJECT-REPORT.md`
