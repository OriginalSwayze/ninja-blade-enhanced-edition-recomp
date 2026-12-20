# Ninja Blade Enhanced Edition Recomp

[![The launcher: the Play page](pictures/play.png)](pictures/play.png)

<p align="center"><b><a href="../../releases/latest">⬇ Download the latest release</a></b> &nbsp;·&nbsp; 🚧 Work in progress, <a href="#what-needs-testing">testers welcome</a> &nbsp;·&nbsp; <a href="../../issues">Give feedback</a></p>

## Full path tracing

New in 2.0: all the light in the 3D picture worked out anew by following rays, cleaned by NVIDIA DLSS Ray Reconstruction. Every lamp, lantern, lit window, explosion and the moon lights the place and throws real shadows, and the light bounces on in the colours of what it meets. The game's own light is on the left, full path tracing (High) on the right, at 4K: click a picture for the full size.

[![Blast Mite: the game's light and full path tracing](pictures/path-tracing/blast-mite-compare_small.webp)](pictures/path-tracing/blast-mite-compare.png)

[![Mutant Andy: the game's light and full path tracing](pictures/path-tracing/mutant-andy-compare_small.webp)](pictures/path-tracing/mutant-andy-compare.png)

[![Impaler Leech: the game's light and full path tracing](pictures/path-tracing/impaler-leech-compare_small.webp)](pictures/path-tracing/impaler-leech-compare.png)

[![Pox Giant: the game's light and full path tracing](pictures/path-tracing/pox-giant-compare_small.webp)](pictures/path-tracing/pox-giant-compare.png)

<p align="center"><sub>Each one alone in 4K: Blast Mite <a href="pictures/path-tracing/blast-mite-original.jpg">original</a> · <a href="pictures/path-tracing/blast-mite-path-traced.jpg">path traced</a> &nbsp;|&nbsp; Mutant Andy <a href="pictures/path-tracing/mutant-andy-original.jpg">original</a> · <a href="pictures/path-tracing/mutant-andy-path-traced.jpg">path traced</a> &nbsp;|&nbsp; Impaler Leech <a href="pictures/path-tracing/impaler-leech-original.jpg">original</a> · <a href="pictures/path-tracing/impaler-leech-path-traced.jpg">path traced</a> &nbsp;|&nbsp; Pox Giant <a href="pictures/path-tracing/pox-giant-original.jpg">original</a> · <a href="pictures/path-tracing/pox-giant-path-traced.jpg">path traced</a></sub></p>

It is off by default and needs a GeForce RTX card with NVIDIA DLSS as the anti-aliasing (Graphics page, Full Path Tracing: Low, Medium or High). It is the most demanding setting: on an RTX 4090 at 1440p, Medium takes a frame from about 2.7 ms to 10 to 14 ms at DLSS Native and about 6 ms at DLSS Performance.

## The launcher and the F1 menu

[![The F1 menu, over the game](pictures/f1-menu_small.webp)](pictures/f1-menu.png)

<p align="center"><sub><b>The F1 menu</b>: every setting while you play, with mouse, keyboard or controller.</sub></p>

<table>
  <tr>
    <td width="50%"><a href="pictures/graphics.png"><img src="pictures/graphics_small.webp" alt="The launcher: Graphics"></a><br><b>Graphics</b>: presets, DLSS, FSR, textures</td>
    <td width="50%"><a href="pictures/ray-tracing.png"><img src="pictures/ray-tracing_small.webp" alt="The launcher: Ray tracing"></a><br><b>Ray tracing</b>: shadows, occlusion, light, reflections</td>
  </tr>
  <tr>
    <td width="50%"><a href="pictures/path-tracing.png"><img src="pictures/path-tracing_small.webp" alt="The launcher: Path tracing"></a><br><b>Path tracing</b>: full path tracing with DLSS Ray Reconstruction, and the picture</td>
    <td width="50%"><a href="pictures/effects.png"><img src="pictures/effects_small.webp" alt="The launcher: The game's own effects"></a><br><b>The game's own effects</b>: each from off to its original strength</td>
  </tr>
  <tr>
    <td width="50%"><a href="pictures/display.png"><img src="pictures/display_small.webp" alt="The launcher: Display"></a><br><b>Display</b>: frame rate, frame generation, HDR</td>
    <td width="50%"><a href="pictures/audio.png"><img src="pictures/audio_small.webp" alt="The launcher: Audio"></a><br><b>Audio</b>: every kind of sound on its own</td>
  </tr>
  <tr>
    <td width="50%"><a href="pictures/controller.png"><img src="pictures/controller_small.webp" alt="The launcher: Controller"></a><br><b>Controller</b>: remap every button, Xbox or PlayStation prompts</td>
    <td width="50%"><a href="pictures/keyboard.png"><img src="pictures/keyboard_small.webp" alt="The launcher: Keyboard and mouse"></a><br><b>Keyboard and mouse</b>: every key can be changed</td>
  </tr>
  <tr>
    <td width="50%"><a href="pictures/gameplay.png"><img src="pictures/gameplay_small.webp" alt="The launcher: Gameplay"></a><br><b>Gameplay</b>: HUD, QTE time, assistance, language</td>
    <td width="50%"><a href="pictures/advanced.png"><img src="pictures/advanced_small.webp" alt="The launcher: Advanced"></a><br><b>Advanced</b>: benchmark, profiles, texture packs, save backups</td>
  </tr>
  <tr>
    <td width="50%"><a href="pictures/install.png"><img src="pictures/install_small.webp" alt="The launcher: Install"></a><br><b>Install</b>: or play straight from your disc image</td>
    <td width="50%"><a href="pictures/credits.png"><img src="pictures/credits_small.webp" alt="The launcher: Credits"></a><br><b>Credits</b>: a thank-you to everyone who reports and tests</td>
    <td width="50%"><a href="pictures/mods.png"><img src="pictures/mods_small.webp" alt="The launcher: Mods"></a><br><b>Mods</b>: add, switch and order mods; the game's own files are never changed</td>
  </tr>
</table>

<p align="center"><sub>The launcher, in 4K: click a picture to open it full size. The artwork in it is read from your own copy of the game (shown here with a sharper texture pack, which is not included).</sub></p>

**Ninja Blade** (FromSoftware, Xbox 360, 2009) running natively on Windows, with modern graphics, high frame rates, keyboard and mouse, and a launcher for it all. It is a static recompilation: the game's own code translated to run on a PC, on a runtime and a Direct3D 12 renderer written for it. There is no emulator underneath.

> ### 🚧 Work in progress: testers and feedback very welcome
> This has been developed and tested on **one PC with an NVIDIA GeForce RTX 4090**, and the whole game has **not been played through yet**. Expect bugs. If you try it, please [tell me how it went](../../issues), even if everything worked. See [What needs testing](#what-needs-testing) and [Known problems](#known-problems).

You need your own copy of the game. **No game art, sound, video or levels are included**: they are read from your own disc image.

## How to start

1. Download the `.zip` from the [latest release](../../releases/latest) and unzip all of it into its own folder, for example `C:\Games\Ninja Blade Enhanced Edition` (not Program Files).
2. Open **NinjaBladeLauncher.exe**. If Windows says "Windows protected your PC", that is because the programs aren't signed: choose **More info**, then **Run anyway**.
3. Choose your own Ninja Blade (Xbox 360) disc image, an `.iso` file. Install the game from it (about 4 GB), or play straight from the image.
4. Press **PLAY**. While playing, **F1** (or Back + Start) opens the settings.

More help: [install guide](docs/install.md) · [every setting explained](docs/settings.md) · [texture packs](docs/texture-packs.md)

## What you need

- Your own disc image of Ninja Blade for Xbox 360 (`.iso`). It is made for the World release, the one with ten languages on the disc (English, Japanese, French, German, Spanish, Italian, Chinese, Korean, Polish and Russian). Other releases may not start; the launcher tells you if it doesn't know yours
- Windows 10 or 11, 64-bit (tested on Windows 11 only)
- A processor with AVX (nearly every PC made since 2012)
- A graphics card with DirectX 12. Ray tracing and path tracing need DirectX Raytracing 1.1; DLSS needs an NVIDIA RTX card, and DLSS frame generation an RTX 40 series or newer
- About 4 GB free if you install the game

## What's enhanced

Every change to the picture can be turned off, and **F2** switches to the Xbox 360 picture at any time to compare (your frame rate, menu style and colour filter stay).

### Picture
- **Resolution:** internal resolution from 640x360 up to 5120x2880 (the Xbox 360 drew 1280x720)
- **Widescreen:** 21:9 and 32:9 show more to the sides and 16:10 more above and below, with the HUD at the picture's edges. Choose it with Aspect Ratio (16:9 at first). Menus and movies stay 16:9, and so do cutscenes unless you turn on Wide Cutscenes
- **Frame rate:** 30 as on the Xbox 360, or 60, 120, 144, 165, 240 or unlimited (above 30 is experimental)
- **Anti-aliasing and upscaling:** NVIDIA DLSS and DLAA, AMD FSR, TAA, MSAA, FXAA and SMAA, with sharpening and a dynamic resolution that holds your frame rate
- **Frame generation:** AMD FSR (x2), or NVIDIA DLSS (GeForce RTX 40 series or newer, with Windows' hardware-accelerated GPU scheduling on). RTX 50 series cards can choose up to x6, but x3 to x6 have never been tested
- **HDR** output, with brightness and peak brightness settings
- **Low latency** mode, VSync, and a frame rate display
- **Graphics presets** from Low to Ultra, with one suggested for your PC, and Original (Xbox 360)

### Lighting
- **Full path tracing:** all the light worked out anew with rays and cleaned by NVIDIA DLSS Ray Reconstruction: every lamp, lantern, window, explosion and the moon lights the place and throws real shadows ([pictures](#full-path-tracing); a GeForce RTX card)
- **Path tracing:** a lighter new look, with light shaped by how open each place is and colour bounced from the surfaces around
- **Ray tracing:** shadows, ambient occlusion, indirect light and reflections, each with its own quality, plus optional shiny floors
- **Without ray tracing:** light beams and a low mist, shadows that soften the further they fall (Shadow Spread), ambient occlusion, contact shadows, indirect light, softer shadows, and a longer shadow and fog distance
- **Dark Areas, exposure, saturation and colour temperature** for the 3D picture

### Textures and effects
- **Simulated fire:** the game's flames as moving 3D fire that tears when a sword sweeps through and lights the smoke around it
- **Texture packs:** replacement textures from the `mods\textures` folder (none is included)
- **Make your own upscaled texture pack:** the launcher's Advanced page redraws every texture at four times its size with an AI model on your graphics card, from your own game files (the model is a one-time download from this page's releases). It is the easy way, not the fast one: Best takes hours, so if you know your way around upscaling tools, dumping the textures and upscaling them in a dedicated upscaler such as chaiNNer is often much quicker ([how](docs/texture-packs.md#make-one-in-the-launcher))
- **Mods:** add, switch and order mods on the launcher's Mods page; the disc's files are never changed
- **The game's own effects, your way:** depth of field, motion blur, bloom, film grain, vignette, zoom blur, lens distortion, colour grading and Ken's afterimage, from off to their original strength
- **Sharp menus and movies:** sharp menus and text at any resolution, and a sharper filter for the movies
- **Distant detail** and up to 16x texture filtering

### Controls
- **Keyboard and mouse,** with every key changeable, mouse sensitivity and inversion
- **Full controller remapping,** stick swap, deadzones, vibration and camera inversion
- **PlayStation button prompts.** The controller itself needs Steam Input or DS4Windows, because the game reads Xbox-style (XInput) controllers only. With DS4Windows, set Button Prompts to PlayStation yourself

### Gameplay and accessibility
- **More time for button prompts (QTEs)** and hold instead of mashing
- **Toggle instead of hold** for Block, Dash, Ninja Vision and Change Ninjutsu
- **Field of view, camera distance and camera shake**
- **HUD:** size, opacity, placement, and six groups you can hide
- **Redrawn icons:** every weapon, spray, bullet, element, number and button prompt on the HUD, sharp at 4K. One switch brings the originals back
- **Subtitles:** long lines wrap, with a size, a colour and a dark box behind them
- **Gameplay modifiers:** damage taken, enemy health, endless Chakra, healing and drops
- **Trigger deadzones** for worn controllers
- **Colour filters** for protanopia, deuteranopia and tritanopia

### Sound
- Separate volumes for music, effects, ambience, dialogue, movies, button prompts and menus
- Stereo, headphones, 5.1 and 7.1, with a night mode for playing quietly

### Extras
- **Checkpoint saves:** stop in the middle of a mission and go on from your last checkpoint next time. F5 keeps a checkpoint as a place of your own
- **Play from Steam:** take the place of your Ninja Blade on Steam, or be added as a non-Steam game, with its own library pictures
- **Boss fights:** fight a finished mission's bosses again, one at a time, for a best time
- **Photo mode** (F3): hold the game still, hide the HUD and fly the camera, with six filters, a background blur with focus, and a choice of who is shown. F12 saves a screenshot
- **Cut Content gallery:** unused artwork and textures, read from your own disc
- **All 50 achievements,** kept with your saves
- **Seven menu styles** and faster menus
- **Nine text fonts** for menus, captions and subtitles, with a preview, and an outline that keeps captions readable over bright floors
- **Settings inside the game:** F1, or a PC Settings page in the game's own Options
- **All ten languages** on the disc, and **Brazilian Portuguese** (translated by Lucaz "BIG BOSS" Andrade)

### Launcher
- Installs from your `.iso` and checks every file, or plays straight from the image
- Every setting explained, with presets, profiles you can share, and recommended settings for your PC
- Prepares the game's shaders before it starts, so it stops less the first time
- Automatic save backups, a benchmark, a screenshot gallery, achievements, and a bug and crash reporter

## What was changed and fixed along the way

- The game's code was translated to native PC code, and its 3,412 shaders to Direct3D 12 ahead of time
- A new renderer, sound output, controller input, saves, achievements and file system were written to take the console's place
- Frame rates above 30 needed the game's own timing reworked: movement, physics, cameras, effects, cutscenes, menus, button prompts, wall runs, pole swings and the grapple wire now follow real time
- Pauses of several seconds in the middle of fights are gone
- Fewer hitches: textures and meshes no longer hold up a frame, and what the graphics driver prepares for new effects is kept for the next time you play
- One press moves one row in the menus at any frame rate

## What needs testing

| What | Why |
|---|---|
| **The whole game, all 9 missions** | Testing so far has concentrated on the first mission. Later missions have had little or none |
| **AMD and Intel graphics cards** | Not tested at all |
| **Older or weaker PCs, and other NVIDIA cards** | Not tested. The suggested preset is a guess on anything but an RTX 4090: tell me if it runs too slowly or could go higher |
| **Windows 10** | Not tested |
| **Frame rates above 30** | Experimental. If something moves oddly or a jump can't be made, set Frame Rate to 30 and tell me where it was |
| **DLSS frame generation x3 to x6** | Needs a GeForce RTX 50 series card. Never run yet |
| **7.1 sound and PlayStation controllers** | Little or no testing on the real thing |
| **HDR** | Tested on one HDR monitor |
| **Ray tracing and path tracing** | Tested on one NVIDIA RTX card, mostly in the first mission |
| **The texture maker (2.1)** | Tested on one NVIDIA card only. It should work on any DirectX 12 card, AMD and Intel included: tell me if it does not start, or how long Best took on yours |
| **What is new in 2.0** | Full path tracing, simulated fire, light beams, Shadow Spread, boss fights, modifiers and the Mods page were tested in a handful of fights each, not through whole missions |

## Known problems

- **Stutters the first time you play,** or after a new graphics driver, as new effects appear. They are much shorter the next time.
- **The game starts in a window.** Press Alt+Enter for borderless fullscreen, or set Window Mode in the launcher.
- **Frame rates above 30** can still make something in a later mission run too fast or too slow.
- **DLSS frame generation** smears parts of the city lights in the opening flight.
- **Photo mode** can show black sky or missing walls when you fly away from what a scene was built to show.

## Feedback and bug reports

Good and bad, it all helps: **[open an issue](../../issues)**.

For a bug, the easiest way is **Report a bug** in the launcher, or **Shift+F12** in the game. It makes a `.zip` with the log, your settings and, if you like, a screenshot and your PC's specs. Your user name, computer name, e-mail addresses and the paths of your user, game and launcher folders are taken out of every file. You see the report's text and the list of files before it is saved, and you can open the `.zip` to check the rest. Nothing is sent by itself: you attach the file to your issue, which is public.

Everyone who helps is thanked in the launcher's **Credits** page and [below](#thank-you), by their GitHub name. If you want another name, or none, say so in your report.

Please say which **mission**, what you were **doing**, your **graphics card** and your **frame rate setting**.

## Good to know

- Saves from an Xbox 360 or an emulator have not been tested with it.
- The programs go online only to check for a new version here (only if you press that button or turn on the automatic check), and to download the texture maker's model from this page's releases the first time you make a pack. Nothing about you or your PC is sent.
- Please don't ask for or share disc images or game files here.

## Thank you

- **itsamino**: The crash after Retry, the shaking camera, frame pacing and button prompts
- **Androu1**: No sound on some PCs
- **darkerraven**: The idea for checkpoint saves
- **real-guilty**: Upgrades that did not speed up
- **Lucaz "BIG BOSS" Andrade**: The Brazilian Portuguese translation
- **Evlofenn**: Hold Instead of Mashing that held buttons everywhere

## Credits

Built on [XenonRecomp](https://github.com/hedge-dev/XenonRecomp) and [XenosRecomp](https://github.com/hedge-dev/XenosRecomp) by hedge-dev, with parts after [Xenia](https://github.com/xenia-project/xenia) and ReXGlue. It also uses FFmpeg, libmspack, Dear ImGui, AMD FidelityFX, NVIDIA DLSS, Streamline and Reflex, SMAA, bcdec, stb_dxt, xxHash and SIMDe. Their licences are in the download's `licenses` folder, with the source of the two LGPL parts (FFmpeg and libmspack).

This is a free fan work, not connected to or approved by FromSoftware, Microsoft or anyone else who holds rights to Ninja Blade. Ninja Blade belongs to its respective owners.
