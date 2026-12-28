# Super Metroid 3D Effects

Plays your own copy of Super Metroid with rounded, lit characters and rooms, moving light, clear text and smooth controls, on Windows, Linux and Android.

**Bring your own game.** No game data is included, not a single picture: everything you see is worked out from your own ROM while you play.

## Download

Get the file for your system from the [latest release](https://github.com/Tron-cell/Super-Metroid-3D-Effects/releases/latest):

| System | File |
|---|---|
| Windows | `Super-Metroid-3D-Effects-1.1-Windows.zip` |
| Linux | `Super-Metroid-3D-Effects-1.1-Linux.tar.gz` |
| Android | `Super-Metroid-3D-Effects-1.1-Android.apk` |

## You need

Your own Super Metroid (Japan/USA) ROM, `.sfc` or `.smc`, SHA-1

```
da957f0d63d14cb441d215462904c4fa8519c613
```

A copier header (512 extra bytes) doesn't matter. The European game runs too but was tried less. Changed versions of the game (hacks) start with a warning that something may look wrong. Any other game is refused.

Please don't ask for the ROM or post it here.

## Start

**Windows** (10 or 11, a graphics chip with OpenGL 3.3)

1. Unpack the zip into a folder of its own.
2. Copy your ROM into that folder and name it `sm.smc`. Or leave it where it is and choose it in the next step.
3. Open `Super Metroid 3D Effects.exe` and pick **Play sm**, or **Choose your Super Metroid file**. You can also drag the file onto the window.

**Linux** (64-bit PC, from about 2022 on: Ubuntu 22.04, Debian 12, Fedora 35, SteamOS 3 or newer; OpenGL 3.3 or OpenGL ES 3)

1. Unpack the archive into a folder of its own, with your ROM beside the program as `sm.smc` if you like.
2. Start `super-metroid-3d-effects`. `./super-metroid-3d-effects "my rom.sfc"` opens one straight away.

If the folder can't be written to, saves and settings go to `~/.local/share/super-metroid-3d-effects`.

**Android** (8.0 or newer, 64-bit)

1. Copy the APK and your ROM to the device, open the APK there and allow the installation.
2. Start the app, tap **Choose your Super Metroid file** and pick your ROM.

The buttons are on the screen until a controller is used. The back button opens the menu. Removing the app also removes your saves: they are in `Android/data/org.effects3d.supermetroid/files/saves`.

The program remembers where your ROM is and never changes it. Progress that you save in the game is kept in `saves`.

## Status

| Part | State |
|---|---|
| Runs the Japan/USA game | The game's own demos play through. Not played from start to end with this program |
| Rounded, lit Samus and enemies | Done, also when they flash, fade or are only partly on the screen |
| Rounded, lit rooms | Done |
| Title screen and the first Ceres room | The game turns and zooms these pictures, so they stay flat. They still get the light |
| Bosses | Kraid, Phantoon, Ridley, Spore Spawn and Botwoon look right. Draygon, Crocomire, the Torizos and Mother Brain weren't seen fighting yet |
| Windows | Tried |
| Linux | Built and tried only by automatic tests |
| Android | Built. Not tried on a device yet |

If something looks wrong, open an issue that says where in the game it was. Please don't attach the ROM.

## Controls

On a computer, press **F1** or **Esc** for the menu and **F11** for full screen. On a controller, press a stick in for the menu.

| Console button | Keyboard | Controller |
|---|---|---|
| Directions | Arrow keys | Left stick or pad |
| B, A | Z, X | The button in the same place |
| Y, X | A, S | The button in the same place |
| L, R | Q, W | LB, RB |
| Start, Select | Enter, Backspace | Menu, View |

**Controllers.** It takes USB and wireless controllers that the system knows as a game controller, several at once if you like:

- **Xbox** controllers, and those that act like one.
- **PlayStation 4 and 5** controllers. One on a cable may still be asleep: press its PS button. Cross is the lower button (Xbox A), Square the left one (X), Circle the right one (B) and Triangle the upper one (Y); Share is Select and Options is Start.
- **Nintendo Switch Pro** controllers and those that act like one.
- **More than 1000 others** on Windows and Linux, such as 8BitDo, Logitech and many simple USB gamepads: it has a list of where their buttons are, made by the [SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB) community. One that isn't in the list is tried with the usual order.

Only a PlayStation 4 controller on a cable has been tried on real hardware so far; the rest follows how those controllers are known to work. If a button is in the wrong place, choose **Remap controller** in the menu. If a controller has a switch for it, X or XInput is the safest choice. A controller that isn't noticed at all: please open an issue with its name.

A modern layout is set at first: A jumps, X shoots, B runs, Y puts the weapon away. **Remap controller** and **Remap keyboard** in the menu change any of this. Each shows what every button does now: choose a line, then press the button or key you want. If that one is already in use, the two trade places. **Back to the first layout** undoes it all. The left stick always moves too. A stick click can be used as well; the other one then opens the menu.

## Settings

| Setting | What it does |
|---|---|
| Resolution | See below |
| Light, Light colour, Glow trails | How strongly bright things light up what is around them, in which mood, and how long that lingers |
| Shadows | How deep the shadows behind walls and characters are |
| Glow | A soft shine around bright things |
| 3D look | Characters and rooms, characters only, or off |
| Clear text | Draws letters and numbers with smooth, sharp edges |
| Smooth motion | Moves everything in finer steps on monitors faster than 60 Hz |
| Picture shape | 4:3, square pixels, or fill the window |
| Crowded scenes | Never drop sprites, or flicker like the console |
| Quick response | Shows the result of a button press 1 or 2 frames sooner |
| Play with | Keyboard, controller or both (Windows and Linux) |
| Stick feel | Even, easy straight lines, or easy diagonals |
| Early jump | A jump pressed just before landing still counts |
| Volume | |
| Show speed | Writes at the top how fast it runs and where the time goes |

| Resolution | For |
|---|---|
| Automatic | Everyone at first. It starts at 1024 x 896, or 768 x 672 with Quick response off on modest phone chips, and goes lower by itself if the game stays or keeps falling below 56 pictures a second. If the game itself is what takes too long, it turns Quick response off. As a last step it turns the light and Clear text off. It remembers this; choose Automatic again to start over. |
| 512 x 448 | Slow devices |
| 768 x 672 | Modest ones, such as the Logitech G Cloud |
| 1024 x 896 | Most phones and computers |
| 1536 x 1344, 2048 x 1792 | Strong systems with a screen finer than 1080p |

If it is still slow at 512 x 448, turn **Quick response** and **Clear text** off, set **3D look** to Characters only, then **Light**, **Shadows** and **Glow** to Off.

## How the 3D look works

No pictures and no 3D models come with the program. It takes the flat pictures your own game shows, rounds each one into a solid shape and lets light from the top left fall on it, with highlights, folds and shadows. Suits, hits and fades keep the game's own colours.

This happens while you play. A picture is worked out the first time it is met and kept only until the program ends, so none of the game's pictures are ever saved or passed on.

## Licence

The program is free to use, and you may share the complete, unchanged download free of charge. It may not be sold or changed, and its source code isn't public. [LICENSE](LICENSE) has the exact terms.

Some parts were made by others and keep their own licences, which are in `licenses`; [CREDITS.md](CREDITS.md) lists them.

Videos and streams of it are welcome.

Super Metroid belongs to Nintendo. This project isn't connected with Nintendo.
