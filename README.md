# AVA Elite

A faithful recreation of the classic 1984 **Elite** game by David Braben and Ian Bell, built with .NET 9 and Avalonia UI. Features authentic wireframe 3D graphics with hidden line removal.

## Screenshots

The game renders all ships, stations, and planets as green wireframe models on a black background, just like the BBC Micro original.

![AVA Elite title screen: the Cobra Mk III wireframe over a starfield, Commander Jameson](Images/AVAElite-title.png)

## Features

### 3D Wireframe Engine
- Back-face culling via face normal dot product for hidden line removal
- Perspective projection with convex hull ship models
- Edges drawn only when at least one adjacent face points toward the camera
- No external 3D libraries — pure `DrawingContext` line rendering

### Ships
Cobra Mk III, Sidewinder, Viper, Mamba, Krait, Asp Mk II, Python, Thargoid, Coriolis Station, Missile, Asteroid, Cargo Canister, Escape Pod

### Gameplay
- **Trading** — 17 commodities with supply/demand economics across 256 star systems
- **Combat** — 4 laser types, homing missiles, ECM, energy bomb
- **NPC AI** — pirates, traders, police, bounty hunters, Thargoids
- **Navigation** — galaxy map, short range chart, hyperspace jumps across 8 galaxies
- **Equipment** — 16 purchasable upgrades (lasers, fuel scoops, docking computer, etc.)
- **Procedural universe** — seed-based galaxy generation matching the original algorithm
- **Legal system** — Clean / Offender / Fugitive status
- **Combat rating** — Harmless through Elite

## Controls

| Key | Action |
|-----|--------|
| W / S | Pitch up / down |
| , / . | Roll left / right |
| Z / X | Speed up / slow down |
| Space | Fire lasers |
| T | Target missile |
| M | Fire missile |
| E | ECM (if equipped) |
| B | Energy bomb (if equipped) |
| 1-4 | Front / Rear / Left / Right view |
| J | Hyperspace jump |
| H | Galactic hyperspace (if equipped) |
| F1 | Launch / Flight |
| F4 | Market (when docked) |
| F5 | Commander status |
| F6 | Galaxy map |
| F7 | Short range chart |
| F8 | System data |
| F9 | Equipment (when docked) |

## Download

Ready-to-run builds for Windows, macOS and Linux (x64 and ARM) are on the
[releases page](https://github.com/Harlock123/AVAElite/releases): each tagged version, plus a `latest` pre-release of
every push to `main`. Each download is one self-contained program: no .NET install needed.

- **Windows**: unzip `AVAElite-win-x64.zip` (or `-win-arm64`, `-win-x86`) and run `AVAElite.exe`.
- **macOS**: untar `AVAElite-osx-arm64.tar.gz` (Apple silicon) or `-osx-x64` (Intel) and open `AVAElite.app`. It isn't
  signed with an Apple developer ID, so the first time macOS won't open it: choose **Done**, then open
  **System Settings › Privacy & Security**, scroll down to the note about AVAElite and click **Open Anyway**. If macOS
  says instead that the app "is damaged and can't be opened", clear the download mark once in Terminal, in the
  folder the app is in, then open it:
  ```bash
  xattr -dr com.apple.quarantine AVAElite.app
  ```
- **Linux**: untar `AVAElite-linux-x64.tar.gz` (or `-linux-arm64`, `-linux-arm`) and run `./AVAElite`. To put it in
  the app launcher with its icon, run `./AVAElite install-desktop` once (`uninstall-desktop` takes it out; after
  moving the game, install again).

`AVAElite --version` prints the version and exits.

## Build from source

Needs the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (the game targets .NET 9, the tests .NET 10).

```bash
dotnet run --project AVAElite
dotnet test AVAElite.sln     # the packaging tests (desktop entry, icon, version)
```

## Project Structure

```
AVAElite/
  Core/        — Game state, input, math (Vector3/Matrix3x3), seed RNG
  Models/      — Ship wireframe data (vertices, edges, faces)
  Universe/    — Galaxy generation, star systems, market, commodities
  Flight/      — Space entities, scene management
  Rendering/   — 3D renderer with hidden line removal, HUD, scanner
  Screens/     — Title, flight (with combat and NPC AI), maps, market, status, equipment
  Views/       — Avalonia GameCanvas control
  Desktop/     — Linux install-desktop entry
  Assets/      — the app icon (AppIcon.svg and its rendered .ico/.png/.icns)
packaging/     — macOS Info.plist, release install notes
tests/         — packaging tests
tools/         — CI's single-file check
```

## Credits

- Original game: David Braben and Ian Bell (1984)
- Avalonia recreation: Built by Lonnie Watson
