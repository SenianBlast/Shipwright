# Free Strafing Camera Mod for Ship of Harkinian

A custom build of [Ship of Harkinian](https://github.com/HarbourMasters/Shipwright)
that adds a new playstyle: no Z-targeting required. 

## How it works

Hold **Modifier button 2** to activate Free Strafing Camera (Free third person look must be enabled). While it is held,
Link always faces the direction the camera is pointing, so you can move, strafe,
jump, attack and aim freely without locking on to a target.
Tutorial and showcase [in this reddit post](https://www.reddit.com/r/shipofharkinian/comments/1y1jtlw/introducing_free_strafing_camera_mod_a_new_way_of/)

This build changes some vanilla controls, these changes are hard-coded. **There are no toggles in the SoH menu yet.**
## Main enhancements
- **Free Strafing Camera mod**: while holding down M2 button (you can bind this button through the controls settings tab). Regular Z targeting still works , although parallel targeting no longer snaps the camera to the direction of link. Stabbing animations have been replaced for standard forward slashes. You also need to remove the M2 button from the button combination used to reset the game, you can find this on the General settings tab.

- **Jump button on L**: Regular autojump has been disabled. Minimap now toggles with Z+L
- **Third person aiming on all weapons**: Except the shooting gallery minigames. Entering third person aim is instant, unlike the original.
- Holding M2 while third person aiming will open up all of the jumps and hops from z targeting.
- Pressing A while Z targeting performs a forward roll instead of a jump slash (jump slash is now dependent on manual jumping)
- Sword attacks (B) while shielding now lower the shield automatically, and pressing B while shielding attacks or unsheathes the sword
- You can now manually jump while shielding

## Other enhancements

- Camera while flying with hookshot is not locked in place anymore
- Biggoron sword no longer rotates Link to the left after every swing
- Rolls now start at maximum speed
- The camera is no longer locked after throwing the boomerang, and you can move freely after throwing it.
- Aiming reticle for boomerang now enabled for third person aiming (through the enhancements tab)

## Status: work in progress

-  Based on SoH 9.2.3 from May 17, 2026
  ([`772fe2bb9`](https://github.com/HarbourMasters/Shipwright/commit/772fe2bb9)).
- The changes are hard-coded. There are no toggles in the SoH menu yet.
- Some original lines were removed to make the changes work.
- Planned: menu toggles that follow SoH's enhancement structure, comments in
  the code, and a clean port onto current SoH for a pull request.

## A note on AI

The free strafing camera was written by me. Jumping, third-person aiming and the other smaller enhancements were
made almost entirely with AI. Every step is in the commit history.

## Download

See the [Releases](../../releases) page. You need your own legally obtained
Ocarina of Time ROM. No ROM or game assets are included.

## Building

This is a fork of Ship of Harkinian. Build it by following the project's
[BUILDING.md](docs/BUILDING.md). You need your own legally obtained copy of the game.
No game assets are included.

## Credits

All credit for Ship of Harkinian goes to the HarbourMasters team and its
contributors. This is an unofficial modification.

---

# Original Ship of Harkinian README

![Ship of Harkinian](docs/shiptitle.darkmode.png#gh-dark-mode-only)
![Ship of Harkinian](docs/shiptitle.lightmode.png#gh-light-mode-only)

## Website

Official Website: https://www.shipofharkinian.com/

## Discord

Official Discord: https://discord.com/invite/shipofharkinian

If you're having any trouble after reading through this `README`, feel free to ask for help in the Support text channels. Please keep in mind that we do not condone piracy.

# Quick Start

The Ship does not include any copyrighted assets.  You are required to provide a supported copy of the game.

### 1. Verify your ROM dump
You can verify you have dumped a supported copy of the game by using the compatibility checker at https://ship.equipment/. If you'd prefer to manually validate your ROM dump, you can cross-reference its `sha1` hash with the hashes [here](docs/supportedHashes.json).

### 2. Download The Ship of Harkinian from [Releases](https://github.com/HarbourMasters/Shipwright/releases)

### 3. Launch the Game!
#### Windows
* Extract the zip
* Launch `soh.exe`

#### Linux
* Place your supported copy of the game in the same folder as the appimage.
* Execute `soh.appimage`.  You may have to `chmod +x` the appimage via terminal.

#### macOS
* Run `soh.app`. When prompted, select your supported copy of the game.
* You should see a notification saying `Processing OTR`, then, once the process is complete, you should get a notification saying `OTR Successfully Generated`, then the game should start.

#### Nintendo Switch
* Run one of the PC releases to generate an `oot.o2r` and/or `oot-mq.o2r` file. After launching the game on PC, you will be able to find these files in the same directory as `soh.exe` or `soh.appimage`. On macOS, these files can be found in `/Users/<username>/Library/Application Support/com.shipofharkinian.soh/`
* Copy the files to your sd card
```
sdcard
└── switch
    └── soh
        ├── oot-mq.o2r
        ├── oot.o2r
        ├── soh.nro
        └── soh.o2r
```
* Launch via Atmosphere's `Game+R` launcher method.

### 4. Play!

Congratulations, you are now sailing with the Ship of Harkinian! Have fun!

# Configuration

### Default keyboard configuration
| N64 | A | B | Z | Start | Analog stick | C buttons | D-Pad |
| - | - | - | - | - | - | - | - |
| Keyboard | X | C | Z | Space | WASD | Arrow keys | TFGH |

### Other shortcuts
| Keys | Action |
| - | - |
| ESC | Toggle menu |
| F2 | Toggle capture mouse input |
| F5 | Save state |
| F6 | Change state |
| F7 | Load state |
| F9 | Toggle Text-to-Speech (Windows and Mac only) |
| F11 | Fullscreen |
| Tab | Toggle Alternate assets |
| Ctrl+R | Reset |

# Project Overview
Ship of Harkinian (SOH) is built atop a custom library dubbed libultraship (LUS). Back in the N64 days, there was an SDK distributed to developers named libultra; LUS is designed to mimic the functionality of libultra on modern hardware. In addition, we are dependant on the source code provided by the OOT decompilation project.

In order for the game to function, you will require a **legally acquired** ROM for Ocarina of Time. Click [here](https://ship.equipment/) to check the compatibility of your specific rom. Any copyrighted assets are extracted from the ROM and reformatted as a .o2r archive file which the code uses.

### Graphics Backends
Currently, there are three rendering APIs supported: DirectX11 (Windows), OpenGL (all platforms), and Metal (MacOS). You can change which API to use in the `Settings` menu of the menubar, which requires a restart.  If you're having an issue with crashing, you can change the API in the `shipofharkinian.json` file by finding the line `gfxbackend:""` and changing the value to `sdl` for OpenGL. DirectX 11 is the default on Windows.

# Custom Assets

Custom assets are packed in `.otr` archive files. To use custom assets, place them in the `mods` folder.

If you're interested in creating and/or packing your own custom asset `.otr` files, check out the following tools:
* [**retro - OTR generator**](https://github.com/HarbourMasters64/retro)
* [**fast64 - Blender plugin**](https://github.com/HarbourMasters/fast64)

# Development
### Building

If you want to manually compile SoH, please consult the [building instructions](docs/BUILDING.md).

### Playtesting
If you want to playtest a continuous integration build, you can find them at the links below. Keep in mind that these are for playtesting only, and you will likely encounter bugs and possibly crashes. 

* [Windows](https://nightly.link/HarbourMasters/Shipwright/workflows/generate-builds/develop/soh-windows.zip)
* [macOS](https://nightly.link/HarbourMasters/Shipwright/workflows/generate-builds/develop/soh-mac.zip)
* [Linux](https://nightly.link/HarbourMasters/Shipwright/workflows/generate-builds/develop/soh-linux.zip)

### Further Reading
More detailed documentation can be found in the 'docs' directory, including the aforementioned [building instructions](docs/BUILDING.md).

* [Credits](docs/CREDITS.md)
* [Custom Music](docs/CUSTOM_MUSIC.md)
* [Controller Mapping](docs/GAME_CONTROLLER_DB.md)
* [Modding](docs/MODDING.md)
* [Versioning](docs/VERSIONING.md)

<a href="https://github.com/Kenix3/libultraship/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/poweredbylus.darkmode.png">
    <img alt="Powered by libultraship" src="./docs/poweredbylus.lightmode.png">
  </picture>
</a>
