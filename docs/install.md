# Installing Ninja Blade: Enhanced Edition

Ninja Blade: Enhanced Edition contains none of the game's art, sound, video or levels. They are read from your own copy of the game, which is why it asks for your disc image. Nothing is downloaded and nothing is compiled on your PC.

## What you need

- **Your own disc image of Ninja Blade for Xbox 360**, as an `.iso` file. A full disc dump (about 7.3 GB) and a game-only image both work. It is made for the World release, the one with ten languages on the disc (English, Japanese, French, German, Spanish, Italian, Chinese, Korean, Polish and Russian). Other releases may not start; the launcher tells you if it doesn't know yours.
- **Windows 10 or 11, 64-bit.**
- **A processor with AVX**, which nearly every PC made since 2012 has.
- **A graphics card with DirectX 12.** Ray tracing and path tracing need a card with DirectX Raytracing 1.1; DLSS needs an NVIDIA RTX card. The launcher greys out anything your PC can't use and tells you why.
- **About 4 GB of free space** if you choose to install. Playing from the disc image needs no extra space.

## Step by step

1. Unzip the whole download into a folder of its own, for example `C:\Games\Ninja Blade Enhanced Edition`, and start **NinjaBladeLauncher.exe** there. Don't use Program Files: the game keeps your settings and saves in its own folder, and Windows blocks that there.
2. Open the **Install** page. The first time, the Play page also sends you there with a "Choose your game" link.
3. Choose how you want to play, **before anything is copied**: Install, or Play from the disc image. The two options are explained below and on the page itself.
4. Press **Continue**, then pick your `.iso` file.
5. The launcher checks the image: that it's an Xbox 360 disc image, that it's Ninja Blade, and that its files are complete. If something is wrong, it tells you what.
6. **If you chose Install:** pick a folder, check the space it needs against the space free on that drive, and press Install. A progress bar shows each file as it's copied and checked. You can cancel at any time; cancelling removes only what the install wrote.
7. When it's done, go back to **Play** and press **PLAY**.

The first time you start, the launcher offers the recommended graphics settings for your PC. You can accept them or keep the defaults, and change everything later.

## Install or play from the disc image?

**Install** *(recommended)*

Copies the game's files out of your disc image into a folder on your PC, checking each one as it goes.

Benefits
- Uses less space overall. The installed game takes about 4 GB, while a disc image is about 7.3 GB. After installing you can delete the disc image and get that space back.
- Your disc image is free to move. Move it, back it up to another drive or delete it; the game keeps working.
- Problems are caught up front. Every file is checked while it's copied, so a damaged or incomplete disc image is reported during install with a clear message, not as a crash hours into the game.
- Fastest loading, because the game reads its files directly.

Drawbacks
- Takes a minute or two to install, longer on a slow hard drive.
- Needs about 4 GB free on the drive you choose. If you keep the disc image too, you're storing the game twice.

**Play from the disc image**

Nothing is copied. The game reads its files straight from your disc image each time you play.

Benefits
- Ready immediately. No install, no waiting.
- No extra space used, if you want to keep your disc image anyway, for example as your archived copy.

Drawbacks
- The disc image must stay where it is. If you move, rename or delete it, or it's on a drive that isn't connected, the game can't start until you point the launcher to it again.
- Takes more space if you didn't plan to keep the image, since it's about 7.3 GB against about 4 GB installed.
- Damaged files are found later. The image is checked when you choose it, but a damaged file deep in the disc only shows up when the game reaches it.
- Slightly slower loading on a hard drive, since the image is one very large file. On an SSD there's no noticeable difference.

You can switch at any time from the Install page, for example to install after first playing from the image.

## Changing settings

Every setting is on the launcher's Graphics, Display, Audio, Controls, Gameplay and Advanced pages. Point at a setting to see what it does, what it costs in performance, its original Xbox 360 value and whether it needs a restart. The same explanations are in the [settings guide](settings.md).

While you play, press **F1** (or Back + Start on a controller) for the in-game settings menu.

## Playing from Steam

On the launcher's **Advanced** page, under **Steam** (or **Play from Steam** on the Play page):

- **You own Ninja Blade on Steam and it is installed there:** press **Add** next to "In place of Steam's Ninja Blade". Play in Steam then opens this launcher. Only a small starter goes into Steam's folder; the original program is kept next to it, and **Remove** puts it back. You still need your Xbox 360 disc image: the Steam version's files are different and can't be used.
- **You don't own it there:** close Steam (choose Exit in its Steam menu), then press **Add** next to "As a non-Steam game". Start Steam again and the game is in your library.

Tick "With new pictures in the library" to give the game its own background, cover and logo in Steam. They are drawn on your PC from your own game files. If you had chosen pictures of your own, Remove brings them back.

If you move this folder, or if Steam repairs or reinstalls Ninja Blade, open the launcher and press Add (or Update) again. The game's achievements are kept in this launcher's Achievements page; the Steam version has none.

## Your saves

Saves are kept in the `storage` folder next to the launcher. Before each start, the launcher backs them up automatically (the last 10, on the Advanced page), and you can restore any backup there while the game is closed.

## Moving to a newer version

Close the game and the launcher, then unzip the new version over the old folder and let Windows replace the files. Your saves, settings and installed game stay. Don't delete the old folder: your saves are in it, and so is the installed game (in its `Game` folder, unless you chose another place).

## If something goes wrong

| What you see | What to do |
|---|---|
| "Windows protected your PC" | Windows shows this for programs that aren't signed, and this one isn't. If you got it from the official page, choose **More info**, then **Run anyway**. |
| "That file isn't an Xbox 360 disc image" | Pick the `.iso` itself, not a `.zip` or another file. If it's compressed, extract it first. |
| "That disc image isn't Ninja Blade" | Choose your Ninja Blade disc image. |
| "A damaged file was found" or "Its file … is missing" | Your disc image is incomplete or damaged. Make the disc image again from your disc and try again. |
| "Not enough free space" | Choose a folder on another drive, or free up space. The page shows the space needed and the space free. |
| The game can't find its files | If you play from the disc image, it may have moved or its drive is disconnected. Open the Install page and choose it again. |
| A setting is greyed out | Your graphics card doesn't support it; the reason is shown next to it. |
| The game closed unexpectedly | The launcher offers a ready-made crash report the next time it opens. See below. |

## Reporting a problem

Use **Report a bug** in the launcher, or press **Shift+F12** in the game (also in the F1 menu), which takes a screenshot of that moment. Describe what happened, then press **Preview** to see the report's text and the list of files in it, and **Save**. Your user name, computer name, e-mail addresses and the paths of your user, game and launcher folders are removed from every file. Your PC specs are only included if you tick the box. The report is saved as a `.zip` file in the `Bug reports` folder next to the game; nothing is sent automatically.

To post it, press **Open the issue page**: it opens a new issue on GitHub in your browser (you need a free GitHub account). The report's text is already on the clipboard, so paste it there with Ctrl+V, drag the `.zip` onto it and submit it. What you post there is public.

Everyone who helps is thanked on the launcher's **Credits** page, beside About, in the next version. You are named as you post on GitHub; if you want another name, or none, say so in your report.
