## Custom camera

Open **Settings** and turn on **Custom camera** to zoom further out in the game. Set how far with the **Zoom** slider, or type the number beside it. The value is the largest camera distance: the original game uses about 10.5, so the default of 30 zooms out 2.8 times as far. Values above 30 can cause graphical glitches or crash the game.

How far terrain is drawn follows the zoom automatically. At 4:3 resolutions, some fog can appear at the top of the screen from a zoom of about 21.

The values are applied in memory each time the game is started from Mod Studio, including with runtime effects or a prepared game network. `Empires_DMW.exe` is not modified, and games started elsewhere keep their own camera. An executable already changed by EmpiresDMWZoomChanger also works; the zoom chosen here replaces its own for that launch. Changes take effect at the next launch. Multiplayer use has not been verified.

## Widescreen resolutions

The game's video options only list 4:3 resolutions up to 1600x1200. Turn on **Widescreen resolutions** in **Settings** and start the game from Mod Studio to list all 32-bit resolutions of the monitor from 800x600 to 1920x1200, or 2560x1440 with [DXVK](#dxvk), including widescreen ones; the outdated 16-bit modes are hidden. Then choose one in the game under **Options > Video**. Menu text is drawn at the selected resolution, so a higher one also looks sharper; the background pictures keep their original detail. The option also corrects the bottom edge of button and panel frames, which the game draws too thick at other aspect ratios than 4:3. Like the custom camera, this changes only the running game.

## DXVK

**Use DXVK (Vulkan)** in **Settings** runs the game through [DXVK](https://github.com/doitsujin/dxvk), which translates its old Direct3D 8 graphics to Vulkan. Without it, the game crashed while loading a match at 2560x1440 on an NVIDIA card. It needs a graphics card and driver with Vulkan 1.3 support, and is off by default. DXVK is not officially supported on Windows.

Turning it on places `d3d8.dll` and `d3d9.dll` in the game folder, so DXVK is also used when the game is started without Mod Studio. Turning it off removes them. Other files with these names are never replaced; remove them first if Mod Studio reports a conflict. DXVK may write log files to the game folder.

The game remembers its resolution. Choose 1920x1200 or less in the game **before** turning DXVK off.

## Skip intros

Turn on **Skip intros** in **Settings** to start the game without the two company videos. Like the custom camera, this changes only the running game and works when the game is started from Mod Studio. It is off by default.
