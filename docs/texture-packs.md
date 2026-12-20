# Texture packs

The game's textures can be replaced by files of your own: higher resolution, cleaned up, or
changed. Each file is named after the texture it replaces, by what that texture holds, so the
same image is replaced wherever and whenever the game loads it, in any map or archive. Nothing on
the disc is changed, and with no pack nothing in the game changes.

## Make one in the launcher

If you only want sharper textures and not to edit them yourself, the launcher can make a pack from
your own game files: **Advanced** page, **Make an upscaled texture pack**. An AI model on your
graphics card redraws each texture at four times its size (or twice, with **Size 2x**), keeping
the original colours, and checks every result against the original.

- **It downloads the model first.** The models are not part of the game's download: the first time
  you press **START** with a quality, the launcher fetches that model from this game's release
  page on GitHub (Best 147 MB, Balanced 86 MB, Fast 5 MB) and checks each file before keeping it.
  Nothing about you or your PC is sent. Without an internet connection it says so and nothing
  else happens.
- **Quality**: **Best** (the default) gives the most new detail and takes about 3 hours on a
  GeForce RTX 4090, overnight or longer on mid-range cards. **Balanced** and **Fast** take about
  20 minutes on a fast PC.
- **Space**: about 30 GB when done (about 8 GB at 2x).
- **In the background**: it goes on with the launcher closed, waits while the game runs, and
  **STOP** / **GO ON** carry on where it left off.
- **It replaces the game's own textures**: the pack goes in `mods\textures\Upscaled` and is used
  like any other pack. Turn **Texture packs** off (or press **F2**) to see the originals again.
  Where another pack has the same texture, the made one is usually used; delete or move the `Upscaled`
  folder to give another pack the say.

**The launcher's way is the easy one, not the fast one.** It runs the model at full precision
through DirectML so that it works on any DirectX 12 card, one texture after another, which is why
Best takes hours. If you are at home with upscaling tools, it is often much quicker to dump the
textures (below) and upscale them with a dedicated upscaler such as
[chaiNNer](https://github.com/chaiNNer-org/chaiNNer), which can run the same models at half
precision or with TensorRT, with the model and settings you like. Then keep the file names and
put the results in `mods\textures\`. You then look after the details the launcher handles for you
(normal maps, textures that tile, transparent edges, compression), and dumping only catches the
textures you see while playing.

You can still make or download a pack of your own instead and put it in `mods\textures\`, as below.

## In short

1. **Dump** the textures: type `textures dump on` in the developer console (`` ` ``), or, from a
   command prompt, start `ninjablade.exe` with `--dump-textures`. Every texture a draw uses is written once, as you play, into
   `dumps\textures\` next to the exe: a `.dds` file (exactly what the GPU samples) and a `.png`
   beside it, named by the texture's key, with an `index.csv` listing them.
2. **Edit** the ones you want. Keep the name: `nb1_DXT1_1024x1024_0123456789abcdef.png`. Text
   after the 16 hex digits is yours (`nb1_DXT1_1024x1024_0123456789abcdef_rooftop_wall.png`).
3. **Install**: put the files in a folder of your pack inside `mods\textures\` next to the exe
   (`mods\textures\my_pack\...`, subfolders as you like).
4. **Load**: start the game, or press **Reload texture packs** on the menu's Graphics page
   (`textures reload` in the console). The Graphics page says how many textures the packs have
   and how many are loaded.

**Texture packs** on the Graphics page (`texture_packs` in `settings.ini`) turns them all off and
on; **F2** switches to the Xbox 360's textures and back, for a comparison, as with every other
setting.

## Names

```
nb1_<format>_<width>x<height>[c]_<16 hex digits>[_anything].dds | .png
```

* `<format>`, `<width>x<height>` are the **original's**, whatever your file holds: a 4096x4096
  BC7 file that replaces a 1024x1024 DXT1 texture is still `nb1_DXT1_1024x1024_...`.
* `c` after the size marks a cube map (reflections), which takes a `.dds` cube map.
* The 16 hex digits are the key: the XXH3-64 hash of the original's top level as the GPU samples
  it. The dump names every file for you; there is no need to work keys out.
* `nb1` is the key's version: a change to how keys are made would be `nb2`.

Formats in names: `DXT1`, `DXT3`, `DXT5` (colour), `DXN` and `CTX1` (normal maps, two channels),
`DXT5A`, `DXT3A` and `8` (one channel), `8888` (colour with alpha, uncompressed, mostly the HUD
and menus), `88`, and the 10, 16 and 32-bit formats, which the game hardly uses.

## Files

| File | Taken |
| --- | --- |
| `.dds` | BC1-BC5 (`DXT1`, `DXT3`, `DXT5`, `ATI1`, `ATI2`), BC7, RGBA8 and BGRA8 (with or without alpha), R8 (L8, and A8 read as it), R8G8 (A8L8), as DX9 or DX10 headers; sRGB variants read as their plain twins. 10, 16 and 32-bit formats only for originals of those formats. Mip levels as many as the file has; cube maps as DDS cube maps |
| `.png` | any PNG Windows reads, up to 4096 on a side; its mip levels are made when it loads (2x2 averages) |

**Use BC7 DDS files for anything big.** A PNG is held as 4 bytes a texel in video memory; BC7 and
BC3 as 1, BC1 and BC4 as half a byte. A 4x pack of the textures a 12-minute session shows would
be about 2 GB as BC files and about 9 GB from PNGs (an estimate from their sizes). For example,
with Microsoft's `texconv` (DirectXTex):

```
texconv -f BC7_UNORM -m 0 -y -o <pack folder> nb1_DXT1_1024x1024_0123456789abcdef.png
```

which keeps the name and makes every mip level. Normal maps (`CTX1`, `DXN`) go best in BC5,
one-channel textures (`DXT5A`, `DXT3A`, `8`) in BC4.

**Channels.** A replacement needs at least the original's channels (a BC4 file cannot replace a
DXT1 texture; a two-channel file can replace a normal map):

* Colour textures: red, green, blue and alpha as you see them in the PNG.
* `8888` textures are dumped as BGRA DDS files (the bytes as the game has them) and PNGs in true
  colour: either reloads right, and so does an RGBA file of yours.
* Normal maps (`CTX1`, `DXN`): X in red, Y in green (the dump's PNG shows them so, blue 0). The
  game reads X and Y and works Z out; the blue and alpha of your file are not used.
* One-channel textures: grey (red is used).

**Sizes.** Any size, best the original's shape (a 2x or 4x replacement): offsets some shaders add
are in the texture's own texels. Textures 8 texels or less on a side (gradient strips of 256x1,
4x4 tables) are data, not pictures: they are taken only at their own size.

**Mip levels.** The game sometimes shows only some of a texture's levels (its distant ones left
out); a replacement shows as many of its own as reach down to the same size. A `.dds` without mip
levels looks noisy at a distance: give it a full chain (`-m 0` above). One difference remains
where the game shows only a texture's top level: with anisotropic filtering on (Graphics page),
the GPU filters that level of a replacement that has mip levels a little more smoothly at a slant
than the original, which has none.

## Packs and folders

* Every folder under `mods\textures` is read, at any depth. A folder whose name starts with `_` or
  `.` is left out: rename a pack `_my_pack` to switch it off.
* Two files for one texture: the one in the folder whose path sorts later wins
  (`20_fixes\` over `10_hd\`); in one folder a `.dds` wins over a `.png`. The log names each clash.
* A file whose name is not a key is left out (the log counts them).
* **One image, one file.** A texture the game uses in several places (a common pattern, a blank
  normal map) has one key, so one file replaces it everywhere. Check `index.csv`'s addresses, or
  F11, before replacing something that small.

## What cannot be replaced

* What the GPU draws itself: the 3D scene, shadows, reflections, bloom, the screen effects.
* The pre-rendered movies and the font's letters (made from the font file as the game needs
  them).
* Ken's costume textures are put together by the game from his costume's colours as it loads them,
  so their keys change with the colours you pick: a file for one only matches that choice.
* Textures used only by the few draws this renderer does not draw yet.

## Video memory

Replacements use video memory beside the originals, which stay loaded (they show while a
replacement loads, with the setting off, and while F2 compares). By default they may take what Windows lets
the game have, less what the rest of the game uses; `texture_pack_memory = <MB>` in
`settings.ini` sets a limit of your own. Past the limit, replacements no draw has used for ten
seconds make room, and for the rest the originals show (the log says so once a minute).

Files load on threads of their own, never in the middle of a frame: a texture shows its original
for the frame or two its file takes to load (longer for a big PNG, and for many at a time as a
mission starts).

## Finding a texture

* `index.csv` in the dump lists each file with its original's format, size, levels, swizzle,
  address in the game's memory and the frame it was first used in. A texture the game also
  loads with more mip levels elsewhere is written again with them, and gets a second line.
* **F11** writes every draw of a frame into `ninjablade.log`, now with the key of each texture it
  uses (and the file that replaces it).
* `textures key <address>` in the console names the keys of the textures at an address
  (hexadecimal), as `index.csv` gives it.
* `textures` in the console: how many textures the packs have, how many are loaded, how much video
  memory they use, and the dump's state. `log_texture_packs` (a console switch) logs every file
  chosen, loaded and evicted.

## Options

| | |
| --- | --- |
| `--dump-textures [folder]` | the dump from the start (the title screen's textures too), into `dumps\textures` or the folder given |
| `textures dump on [folder]` / `off` | the dump from now on / no more |
| `textures dump flush` | the log says "texture dump: idle" once every texture queued now is written (tests) |
| `textures reload` | reads `mods\textures` again (as the Graphics page's button) |
| `texture_packs = on \| off` | `settings.ini`, `[graphics]`: the packs used or not (on by default) |
| `texture_pack_memory = auto \| <MB>` | the video memory they may have |

The dump writes each texture once: a second dump into the same folder adds only what is new. It
writes from a thread of its own, so playing stays smooth. To put it on another drive, name a folder:
`--dump-textures D:\dump`.
