# AGENTS.md

Notes for anyone, human or AI agent, changing this code. `README.md` covers the game, its features and controls;
this file covers how the code is put together and the rules that keep it working.

## What this is

A recreation of Elite (Acornsoft, 1984, by David Braben and Ian Bell) in C# on .NET 9 and Avalonia 11 (11.3.22). The
ships, stations and planets are wireframes with hidden-line removal, drawn with Avalonia's `DrawingContext`; there
is no 3D library and no sound. The galaxy is generated from the original three-word seed algorithm.

## Commands

```bash
dotnet build AVAElite.sln              # needs the .NET 10 SDK (the game targets net9.0, the tests net10.0)
dotnet test AVAElite.sln               # tests/AVAElite.Tests: the desktop entry and the icon
dotnet run --project AVAElite          # play it; --version, install-desktop and uninstall-desktop are its only arguments
```

The tests cover only the packaging (desktop entry, icon, version), not the game.

## Layout

All game code is under `AVAElite/`; `tests/AVAElite.Tests` holds the packaging tests.

- `MainWindow.axaml.cs`: the game loop. A 16 ms `DispatcherTimer` measures the real elapsed time (capped at 0.1 s),
  updates the `InputManager`, calls `Update(dt, input)` on the current screen and redraws.
- `Views/GameCanvas.cs`: a plain control whose `Render` hands the `DrawingContext` to the current screen.
- `Core/`
  - `GameState.cs`: the commander (credits and fuel in tenths, cargo, equipment, lasers, kills, legal status) and
    `CurrentScreen`.
  - `InputManager.cs`: held keys and keys pressed this frame (`IsDown`, `JustPressed`), by Avalonia `Key`.
  - `MathUtil.cs`: the `Vector3` and `Matrix3x3` types.
  - `RandomSeed.cs`: `EliteSeed`, the original 3x16-bit seed with `Twist` and `NextGalaxy`.
- `Universe/`: `GalaxyGenerator` (256 systems per galaxy from the seed), `StarSystem`, `CommodityTable` (the 17
  goods) and `Market` (prices and quantities per system).
- `Models/`: `ShipModel.Create` builds a model from vertices and faces, computing face normals and the edges with
  their two faces. `ShipDefinitions` holds the ships, station, missile, asteroid and cargo can.
- `Flight/`: `SpaceScene` (the player's position, orientation, speed, shields and the entities in the system) and
  `SpaceEntity`.
- `Rendering/`: `Renderer3D.DrawShip` (perspective projection, near clipping, back-face test per edge) and
  `HudRenderer` (dashboard and scanner).
- `Screens/`: one class per screen, each an `IGameScreen`. `FlightScreen` holds the flight controls, combat and the
  NPC AI (`UpdateAI`). The others are the title, hyperspace, market, equipment, status, galaxy map, short-range
  chart and system data screens.
- `Images/` (at the root): the README's screenshot.
- `AVAElite/Desktop/DesktopEntry.cs`: the Linux `install-desktop` entry. `AVAElite/Assets/`: the icon. `packaging/`:
  the macOS Info.plist and the release notes' install section. `tools/check_single_file.py`: CI's check of the
  published file.

## Rules that keep it working

- **Screens switch by replacing `CurrentScreen`.** Each screen sets `_state.CurrentScreen = new OtherScreen(...)` on
  its function key and passes the `FlightScreen` along so flight can resume. A new screen implements `IGameScreen`
  and is wired into the key handling of the screens that lead to it.
- **Time steps vary.** Updates take the real frame time `dt`, so scale movement and timers by `dt`.
- **The galaxy must match the original.** `EliteSeed` and `GalaxyGenerator` reproduce the 1984 algorithm (Lave is
  system 7 of galaxy 1). Changing the bit operations there changes every system name and position.
- **Fixed seeds elsewhere.** Starfields and the title use `new Random(42)`; `SpaceScene` and `Market` seed `Random`
  from the system's coordinates, so a system always looks and trades the same. Keep new randomness seeded the same
  way where repeatability matters.
- **Hidden lines need closed models.** Edges are drawn only when one of their two faces points at the camera, and
  normals come from each face's vertex order. A new model's faces must be convex and wound consistently, or
  edges vanish or show through.
- **Pitch sign.** In `FlightScreen`, S rotates by a positive angle about X and W by a negative one. Keep keys and
  any new input on that convention.
- **No saves.** Nothing is written to disk; a new game starts as Commander Jameson at Lave.
- **The icon** is drawn in `AVAElite/Assets/AppIcon.svg` (and `AppIcon-small.svg`, simpler shapes for 16 to 24 px).
  `Assets/make-icons.sh` renders them into `AppIcon.ico` (the .exe's `ApplicationIcon`, and the window's `Icon`),
  `AppIcon.png` and `AppIcon.icns`; commit what it writes. A new window needs `Icon="/Assets/AppIcon.ico"`. On macOS
  the build (`build.yml`, on a `macos-15` runner; the rest on Linux) puts the program in `AVAElite.app` with
  `AppIcon.icns` and `packaging/macos/Info.plist`, then `codesign --force --sign -` seals the whole bundle ad hoc and
  `codesign --verify --deep --strict` checks it; the arm64 build must start there (`--version`). There's no developer
  ID or notarization, so users click **Open Anyway** in System Settings › Privacy & Security, with
  `xattr -dr com.apple.quarantine AVAElite.app` as the fallback (README, `packaging/release-install.md`). On Linux,
  `install-desktop` (`Desktop/DesktopEntry.cs`, run by `Program` before any window) writes
  `~/.local/share/applications/avaelite.desktop` and the PNG; its `StartupWMClass` is the window's X11 class, the
  assembly name `AVAElite`. The icon is original art: never the original game's logo, lettering or ships.
- **One self-extracting file.** Publish with both `IncludeNativeLibrariesForSelfExtract` and
  `IncludeAllContentForSelfExtract`. CI checks with `tools/check_single_file.py`.
- **The version** is `<Version>` in `AVAElite/AVAElite.csproj`; `--version` (or `-v`) prints `AVAElite <version>` and
  CI checks it, and the macOS build writes it into `Info.plist`.

## Making a change

- Check changes by running the game; the tests don't cover the game.
- Keep the README's controls table, features list and project structure in step with the code.

## CI and releases

`.github/workflows/build.yml` builds and tests every push and pull request with the .NET 10 SDK (10.0.401). It then
publishes self-contained single-file builds for win-x64/x86/arm64, linux-x64/arm64/arm and osx-x64/arm64 (the macOS
ones on a `macos-15` runner, as a sealed `.app`), checks each is one file and that it starts (`--version`), and keeps
them as workflow artifacts for a day. A tagged release's notes start with `packaging/release-install.md`. Pushes
to `main` replace the assets of the `latest` pre-release, and a `v*` tag makes a proper release. After a release
it asks the portfolio site to rebuild, if the `SITE_REFRESH_TOKEN` secret is set.
