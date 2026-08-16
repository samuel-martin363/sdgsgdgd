XBOX 360 MOD HUB - INSTALLED SETUP
Updated: 2026-08-06

SAFE STATUS
- The working BadUpdate/XeUnshackle payload, launch.ini, PluginUI, Proto,
  FreestyleNXE, NXE 9199, Blades 6717, profiles, saves, and games were preserved.
- No NAND or Flash changes were made.
- Existing digital games remain in Content\0000000000000000, which is the
  standard Xbox 360 package location. Moving 38+ GiB was unnecessary and risky.
- FreestyleNXE and Aurora now scan Games, Content, Apps, Emulators, and Homebrew.

DASHBOARD HANDOFF SHORTCUTS
At the XeUnshackle information screen, press Back once, then immediately hold:
  no button = FreestyleNXE (default)
  A         = Aurora
  B         = FreestyleNXE
  X         = XeXMenu
  Y         = stock Metro dashboard
  START     = Blades 6717 dashboard
  LB        = NXE 9199 dashboard
Release after the selected dashboard appears. These are loading shortcuts, not
hotkeys to press while already browsing a dashboard.

WHAT IS INSTALLED
Apps:
- Aurora and FreestyleNXE launchers/file managers
- NXE2GOD for owned retail-disc installations
- GamePad36ster controller tester
- TimeFixer clock utility
- Lightshow Ring-of-Light player
- qLoader 1.0.0 fast favorites/recent-games launcher
- FFPlay 720p-oriented video player
- MOSSAD 0.2PR music player and visualizer
- MilkyTracker r325 music tracker/editor, retail JTAG build

Native Xbox 360 homebrew games:
- Beats of Rage v1, including its complete BOR.PAK game data
- Clone Hero Xbox 360 Edition, including the original, redistributable
  "Neon Circuit" song and four controller-friendly chart difficulties

Emulators:
- FCE360 Enhanced (NES)
- SNES360 Enhanced (SNES)
- Salvia 360 v1.0.3 with 20 cores: 3DO, PC Engine/TurboGrafx/CD, PC-FX,
  Virtual Boy, WonderSwan, DOSBox Pure, FinalBurn, MAME 2003 Plus, Game Boy,
  Genesis/Mega Drive/Mega CD, NES, PlayStation, Doom, Quake, SNES, and GBA.

Ready-to-play legal game content:
- 360sweeper v1.0.1 is installed as a native Xbox 360 Content package. It is a
  controller-friendly Minesweeper homebrew and should appear after a library
  scan under title ID 65656565.
- Freedoom 0.13.0 Phase 1 and Phase 2 are installed for the PrBoom core at
  Emulators\Salvia-360\roms\prboom\Freedoom-0.13.0. Launch prboom.xex and
  select freedoom1.wad or freedoom2.wad.
- 240p Test Suite is installed for Salvia's SNES, Genesis, and PC Engine cores:
  SNES 1.10, Genesis 1.32, and PC Engine HuCard 1.15. It provides legal
  homebrew patterns for checking sharpness, geometry, overscan, colors, motion,
  and display lag. Launch the matching Salvia core and select the 240pSuite ROM.
  Because this runs through emulation, it measures the Xbox/emulator/display
  chain rather than reproducing the original console's analog signal exactly.

NXE / BLADES DASHBOARD TILES
- Tiny Shortcut360 forwarders are installed for FIFA 16, Kinect Sports,
  Minecraft, Sonic Generations, and Just Dance 2018. They launch the existing
  extracted games in \Games\ and do not duplicate the game data.
- Direct FreestyleNXE and Aurora forwarders are installed as demo-type tiles so
  either file manager/dashboard can be opened without first entering XeXMenu.
- Beats of Rage, Clone Hero, and qLoader also have demo-type NXE/Blades tiles.
- The five game forwarders should appear with Xbox 360 games. FreestyleNXE and
  Aurora may appear under Demos on older dashboards. XeXMenu remains installed
  separately under its existing C0DE9999 package.
- Removing one of these small forwarder packages removes only its dashboard
  tile; it does not delete the actual game or app folder.
- Shortcut package headers, content types, Title IDs, source paths, hashes, and
  Microsoft Defender results were checked on the PC. The final launch still
  needs one console-side test after BadUpdate starts.

No commercial ROMs or unauthorized game packages are included. Put only your
own lawful dumps in Emulators\Salvia-360\roms\<system> and launch the matching
.xex. BIOS-dependent cores may also need your own BIOS in the system folder.

CUSTOM AURORA UTILITIES
Open Aurora > Back > Scripts > Utility:
- Mod Hub Quick Help: shows the shortcut and folder cheat sheet on the console.
- Mod Hub Library Scan: safely launches Aurora's normal scan of all five paths.
- ConsoleInfo, TempViewer, TextViewer, DiscInstaller, DiscRipper, DVDEject,
  ExportGamesList, AuroraRepo, HomebrewStore, and qLoader TUdumper remain
  installed.

LIGHTSHOW
Open Apps > Lightshow and press START. Xbox-Orbit is the active safe preset.
Other presets are in Apps\Lightshow\Presets:
- Blades-Green-Chase.conf
- Legacy-Alternating.conf
- Party-Ring.conf
- Traffic-Light-Pulse.conf
- Undertale-Once-Upon-A-Time-25s.conf
- Undertale-Once-Upon-A-Time-Full.conf
- Xbox-Orbit.conf
To change a preset, copy it over Apps\Lightshow\lightshow.conf on the PC. The
active Lightshow is not a boot plugin, avoiding a USB-path boot dependency.

BLADES / NXE GUIDE LIMIT
- The actual Blades 6717 dashboard is still available with START.
- PluginUI currently supplies its available NXE-style Guide fallback.
- A public, stable Blades Guide plugin is not available yet, so no unreleased or
  incompatible system binary was installed.

RECOVERY AND CLEANUP
- The incomplete Sonic Transformed copy and old dated folders were verified and
  archived to the PC backup before being removed from the USB, recovering about
  3.9 GiB. They remain recoverable from the PC archive.
- The NAND flasher was not deleted; it is parked in
  Recovery\DisabledApps\Simple360NANDFlasher-READ-ONLY so it cannot be launched
  accidentally from the Apps shelf.
- Existing recovery configs and disabled FakeAnim files remain intact.

ADDING CONTENT SAFELY
- Extracted games you own: Games\Game Name\default.xex
- Xbox digital/GOD packages: Content\0000000000000000\TitleID\ContentType\file
- Apps: Apps\App Name\default.xex
- Emulators: Emulators\Emulator Name\default.xex
- Homebrew games: Homebrew\Game Name\default.xex
After copying, run Mod Hub Library Scan in Aurora or use Freestyle's manual scan.

To refresh the retail/NXE/Blades tiles, fully restart the console, run BadUpdate,
and enter the desired dashboard. A Freestyle/Aurora library scan is not required
for stock-dashboard Content packages.

Do not unplug the USB while a dashboard, app, scan, copy, or game is using it.
Always use Windows Eject before removing it from the PC.
