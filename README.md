# Tiziane

[Español](README.es.md)

A free program for Windows and Mac that turns footage shot in LOG into finished video, on your own computer. It is made for simple jobs such as real estate at 25 fps: smooth slow motion, steady shots, straight walls and the same color in every room. You do not need to know how to grade. It uploads nothing and never changes the originals.

[**Windows installer**](https://github.com/AdrianGarnacho/Tiziane-installer/releases/latest/download/Tiziane-Setup.exe) · [**Mac installer**](https://github.com/AdrianGarnacho/Tiziane-installer/releases/latest/download/Tiziane-Mac.dmg) · [Installation and release notes](https://github.com/AdrianGarnacho/Tiziane-installer/releases/latest) · [How to use it](#how-to-use-it) · [Questions](#questions) · [License](#license)

**Already using an early build from the old Tiziane repository?** Those builds, including 1.1.0, check the old repository for updates. Finish any jobs, quit Tiziane and install the new download manually once. On Windows choose the existing installation folder. On Mac replace Tiziane in Applications. Keep your originals and project backups.

![Tiziane window with the original on the left and the result on the right](docs/screenshot.webp)

## Before and after

**Slow motion.** 25 fps at half speed. On the left each frame is repeated. On the right the program creates the missing ones.

![A person walks at half speed: jerky on the left, smooth on the right](docs/samples/slow-motion.webp)

**LOG to Rec.709.** The same S-Log3 clip as recorded and after converting it, with no manual settings.

![The same clip in flat LOG and with natural color and contrast](docs/samples/color.webp)

**Stabilize and straighten.** The original shot is steady. We added shake and a two-degree tilt to test it.

![A shaky, tilted staircase on the left. Steady and level on the right](docs/samples/steady.webp)

<sub>Clips made from <a href="https://opencontent.netflix.com">Sparks</a>, © Netflix, under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>. We converted the ungraded master to S-Log3 at 25 fps and processed it. Netflix does not endorse this program.</sub>

## What it does

| | |
| --- | --- |
| **Slow motion** | 2, 4 or 8 times slower, or more fps. RIFE 4.25 creates the missing frames. It never blends two different shots, and the sound stretches without changing pitch. |
| **Real estate, in one click** | A recipe that converts LOG, matches the color of every room, steadies the shot, straightens the walls, evens out flickering lamps and slows it down 2×. |
| **Stabilize** | Follows the picture to find out how the camera moved. If the picture does not tell, as in the dark, it uses the camera's gyroscope through Gyroflow. Four strengths, from gentle to tripod. |
| **Straight walls** | Levels the video and makes walls, doors and windows vertical. |
| **Color** | Recognizes the profile the camera recorded in and converts it to Rec.709, ready to watch. The curve adapts to each clip, so windows and lamps keep their detail instead of turning into white patches. |
| **Color for DaVinci Resolve** | Delivers any camera in DaVinci Intermediate. All your clips enter Resolve in the same space, without a color space transform for each one. LOG results only get changes that a color space transform reads correctly: white balance, exposure, flicker and noise. |
| **White balance** | The same in all videos, from the camera, automatic, by hand or with an eyedropper. You can choose one video as the reference and the rest follow it. |
| **Look from a picture** | Drag a photo or a film frame and your videos take its air: contrast, tint of the shadows, greens and sky. Skin stays natural. You choose the intensity, save the look and share it. |
| **LUTs on any camera** | Open a `.cube` LUT made for one camera and use it on clips of any other whose LOG profile Tiziane knows. Each clip is converted first, so they come out alike. You choose the intensity. |
| **Light** | Automatic exposure, contrast, highlights, shadows, whites, blacks, saturation, vibrance and clarity. It also removes the flicker of LED lamps. |
| **Noise and sharpness** | Measures the grain of the clip and cleans it by comparing five frames in a row. |
| **Clean voice** | Takes wind, traffic, air conditioning and hiss away from behind a voice, with DeepFilterNet 3. You choose how much. It is off until you turn it on, because it also takes away music and the sound of the place. **Even out the volume** is a separate switch that leaves the voice of every video about as loud, without distortion. |
| **From 1080p to 4K** | Four ways to enlarge. **AI faithful**, the default, respects faces and letters. **AI sharp** and **AI sharpest** give a crisper picture, but part of the detail was not recorded and small letters can change; they need about half an hour for each minute of video with an RTX 4070, and an hour on a Mac with an M4. **Quick** does not use AI. |
| **Cards and folders** | Copies your cards into a job and checks every file. The results go to one folder per job, with a folder inside for each camera. |
| **Export** | 10-bit H.265, H.264, AV1, ProRes 422 HQ and DNxHR HQX, with three quality levels and resizing. |

**Camera profiles.** The program reads the profile from the notes each camera leaves in the file and converts it by itself. When the file does not say, it warns you and you choose it from a list. It never converts blindly.

| Maker | Profiles |
| --- | --- |
| Sony | S-Log3, S-Log2, S-Log |
| DJI | D-Log2, D-Log. D-Log M with its LUT |
| Canon | C-Log3, C-Log2, C-Log |
| Panasonic, Leica | V-Log, L-Log |
| Fujifilm | F-Log2 C, F-Log2, F-Log |
| Nikon, RED | N-Log, Log3G10 |
| ARRI, Blackmagic, Kinefinity | LogC4, LogC3, Film Gen 5, DaVinci Intermediate, KineLOG3 |
| Apple | Apple Log 2, Apple Log |
| GoPro | GP-Log2, Protune. GP-Log with its LUT |
| Other phones | Xiaomi Mi-Log, OPPO O-Log and O-Log2, vivo Log, Huawei H-Log. Samsung Log with its LUT |
| HDR | HLG, PQ |

**Tested with real clips:** S-Log3 with S-Gamut3.Cine (Sony a7 V, Sony a7 IV, Sony a7C II, Sony FX3), D-Log2 (DJI Osmo Pocket 4P), Apple Log 2 (iPhone 17 Pro) and HLG (iPhone 17 Pro, Sony a7 III). The rest follow the formula their makers publish, but nobody has tried them here with real footage yet. The program marks the tested ones and tells you which kind yours is. If yours is not on this list and the color looks right or wrong, [tell us](https://github.com/AdrianGarnacho/Tiziane-installer/issues).

**Any other profile** works with the LUT its maker offers. Choose **Load a LUT (.cube)** under **Clip profile**. If the camera names the profile in its files, the program uses that LUT by itself from then on. Normal videos from a phone or a camera need nothing.

**Languages:** English and Spanish.

## What you need

- Windows 10 or 11, 64-bit, or a Mac with an Apple chip (M1 or later) and macOS 14 or later.
- About 10 GB free on Windows, or 3 GB on a Mac, and an internet connection to install it. After that it works offline.
- On Windows, an NVIDIA card if you want it to be fast. Without one everything works, but slow motion is very slow.

Seconds for an 8-second clip at 25 fps, with one task in each:

| Task | RTX 4070, 12 GB | MacBook Pro M4, 24 GB |
| --- | --- | --- |
| LOG to Rec.709 | 8.6 | 8.7 |
| 2× slow motion, fast | 20.4 | 46.5 |
| Stabilize | 7.5 | 10.4 |
| Automatic denoise | 12.8 | 19.2 |
| From 1080p to 4K | 16.2 | 31.8 |
| The five videos in the queue | 56.1 | 110.5 |

Measured with version 1.7.0 and the same 4K clips on both computers; the one to enlarge is 1080p. Your clips can take more or less time. Best quality slow motion takes longer. On a Mac, the first slow motion at each size takes up to 20 seconds more, to prepare the model.

Close other programs that use the graphics card. In version 1.1.0, with DaVinci Resolve open on the RTX 4070, everything together took three times as long.

The "Real estate" recipe, with everything on, takes 30 seconds for an 8-second 4K clip on the RTX 4070. That clip is not LOG; one that is can take a little longer.

## Install

### Windows

1. Download `Tiziane-Setup.exe` from the [latest version](https://github.com/AdrianGarnacho/Tiziane-installer/releases/latest).
2. Open it and choose your language. The program is not signed, so Windows may warn you: click **More info** and then **Run anyway**.
3. Wait for it to finish. It can take several minutes.

The installer brings everything: Python, FFmpeg, PyTorch, Gyroflow, ExifTool, the models and the lens profiles. You do not need to install anything beforehand or have administrator rights. Everything stays inside the program's folder and leaves with it when you uninstall. The only thing it cannot install is the NVIDIA driver, and it tells you if yours is missing or too old.

If something fails, the reason is at the end of `installer\setup.log`, inside the program's folder. Run the installer again and it continues where it stopped.

### Mac

1. Download `Tiziane-Mac.dmg` from the [latest version](https://github.com/AdrianGarnacho/Tiziane-installer/releases/latest), open it and drag Tiziane to **Applications**.
2. Open Tiziane. macOS says that it cannot check it, because signing a program for Mac costs money every year and this one is free. Click **Done**.
3. Open **System Settings › Privacy & Security**, go down to **Security** and click **Open Anyway** next to Tiziane. The button is there for about an hour after step 2. macOS asks for your password and does not ask again.
4. Wait for it to get ready. It downloads what it needs only the first time, and it can take several minutes.

You do not need Homebrew, Python or anything else beforehand. Everything it downloads goes to `~/Library/Application Support/Tiziane`, and the reason of any failure is there, in `installer/setup.log`. To uninstall it, delete that folder and the program. Your videos are in `Movies/Tiziane` and stay there.

## How to use it

1. Drag videos or folders into the window.
2. Choose a recipe under **Videos**, such as "Real estate" or "Phone video" (rest the cursor on one to see what it is for and what it does), or open a tool on the left and move its controls. The picture changes right away. Under **Apply to**, choose this video or all of them.
3. To export only a part, drag the blue handles of the timeline, or press **I** and **O** at the first and last frame. **Space** plays the video with its new color.
4. Click **Process**. Results are saved in `Videos\Tiziane` (`Movies/Tiziane` on a Mac), sorted by date and recipe. You can choose another folder in **Settings**.

The controls apply to one video, to several or to the whole queue, and you can save your own recipes. If one video fails, the others continue.

**To lose no time with bad shots,** Tiziane looks at a few moments of each video while the queue is stopped. It marks the ones that shake, are out of focus, very dark, with black shadows or with a lot of burnt light, and takes you to the moment. It is a hint, not a score: it changes nothing in the result, it can be wrong, and one click removes it. You can turn it off in **Settings**.

**To fix them,** look at the recommendation: stabilize, raise the light or remove noise. The tool that helps changes color. **Fix** turns it on in that video, or in every marked one from **Videos**. It processes nothing, and you can change it afterwards. What cannot be recovered, such as missed focus, is told in the mark.

**To keep the best of each video,** Tiziane follows the camera from start to end, in videos of up to 5 minutes, and suggests leaving out what is recorded while you place it or put it down. It also says which shots would look good in slow motion. You see it above the timeline and take it with **Trim** or **Slow motion**, one video at a time. Under **Videos**, the **See** button takes you to the next one with a suggestion. Nothing is trimmed until you say so, and the **✕** next to the length brings back the whole video. You can turn it off in **Settings**.

**To give a whole shoot the same color,** leave one video as you like it and click **Use this video as the color reference**. The others follow its white balance, brightness and picture settings. Clips that show the same room are matched together, from the surfaces they share, so the first one takes longer to come out. The others copy the reference, tint included. **Find videos of the same room** groups them and suggests a reference for each room. To match only one room, select its videos first.

**To give your videos the look of a picture,** drag a photo or a film frame to the window, or choose it under **Color**. The program finds the shadows, skin, greens and sky by itself. If a point is in the wrong place, drag it. The result has the air of the picture, it is not a copy: the light and the colors of your shot are still yours. The same look changes every clip in the same way, so the cuts match. **Share this look** saves a small `.tizlook` file with the color and without the picture. Looks are for the Natural result (Rec.709); LOG results stay LOG.

**To use a LUT you bought or downloaded,** drag the `.cube` file to the window, or open it under **Color**, and say what video it was made for, such as Sony S-Log3. The page you got it from says so. Tiziane converts each LOG clip to that profile and then applies the LUT, so the same one works for a Sony, a DJI and an iPhone. A LUT made for LOG is not applied to clips that already have their final color, and the program tells you. If yours was made for finished video, choose **Finished video, Rec.709** and it goes on top of the Natural result.

**To keep a shoot in order,** drag in the folder with all its cards and open **Organize**. Choose **By job** and type its name. The results go to one folder with the job's name and date, with a folder inside for each camera, and the tree shows how everything will look before you process. All the cards of a camera go together. Two cameras of the same model are told apart by what each one writes in its files (Sony, DJI and others) and, when there is nothing, Tiziane asks you if two of their clips were recorded at the same time. You can give each camera a name such as "Drone". If a card was copied twice, its videos are processed only once. Your originals are not moved or renamed.

Results that need your eye go to a **Review** folder inside the job, for example when the slow motion may show a mistake or the picture was cropped a lot. Press **It looks good** and the video goes to the folder of its camera. You can turn this folder off under **Organize**.

**To know what happened,** press **Report** in the contact sheet. It leaves a page in the folder of the job with each video, what was done to it, what failed and what is still to be reviewed. Any browser opens it, and prints it or saves it as a PDF. It needs no internet.

**To leave it working,** turn on **Process when the copy finishes** in the import window. The videos of the cards are processed with the settings of the queue as soon as all the cards are copied. Tiziane checks first that the originals and the results fit on the disk. With **Shut down when finished** as well, the computer turns off at the end, unless a card was not copied completely.

**To see the whole shoot at once,** open **Results** and choose the job. The contact sheet shows every clip before and after, and moving the mouse over a picture moves the line. The clips to review go first, with the reason and the moment. Open one to go straight to it, change its settings or discard it. **Save as picture** puts the whole sheet in one image. **Clear list** empties Results when it gets too full, and the **Delete** key (**⌫** on a Mac) takes out only the chosen one. Your videos stay in their folders, and you can show them in the list again.

![The folders of a job with three cameras, before processing](docs/organize.webp)

**To empty your cards,** click **Import from cards**. Connected cards and cameras appear by themselves. If one does not, or if it is already copied to a folder or an external disk, use **Choose a folder or disk…**. Give the job a name and import them one after another, or add more on another day by choosing the same job. Everything on the card is copied to the `Originals` folder of the job, sorted by camera and card, and each file is read back from the disk and compared before the card is called safe. A card you already imported only brings what is new, and an interrupted copy goes on where it stopped. The videos wait in the queue until you process them, and Tiziane always works with the copies, never with the card. If you drag videos straight from a card, it offers to import it first. Tiziane only reads cards: it never erases or formats them.

<img src="docs/cards.webp" width="560" alt="Three cards imported into one job: one checked, one copying and one waiting">

To change the language, open **Settings** and choose it under **Language**.

### From the command line

Open a terminal in the program's folder:

```bat
.venv\Scripts\python -m start_tiziane process clip.mp4 --slowmo 50 --interpolate fast --stabilize
.venv\Scripts\python -m start_tiziane process clip.mp4 --rec709 --white-balance --exposure auto
.venv\Scripts\python -m start_tiziane process kitchen.mp4 bedroom.mp4 --rec709 --white-balance --wb-mode match --reference living.mp4 --exposure auto
.venv\Scripts\python -m start_tiziane process clip.mp4 --from 4 --to 12 --stabilize
.venv\Scripts\python -m start_tiziane process clip.mp4 --davinci --format prores_hq
.venv\Scripts\python -m start_tiziane process --help
```

On a Mac, the program's folder is `~/Library/Application Support/Tiziane` and the command is `.venv/bin/python -m start_tiziane`.

`probe` shows what the program knows about a clip: camera, color profile, fps, gyroscope and more.

## Questions

**Does it change my videos?** No. It only reads them. Every result is a new file.

**Which slow motion mode should I choose?** Start with the fast one. The best quality mode calculates the motion in both directions, makes fewer mistakes and takes longer.

**My clip is D-Log M, Samsung Log or another profile without a public formula.** Download the maker's LUT to Rec.709, such as the ones DJI offers on the page of each drone or camera, and load it under **Clip profile**. The program does not make up formulas that nobody has published.

**A video finishes "With warnings" or "To review" and asks me to check a moment.** The program tests its slow motion against real frames of your clip. Mirrors, railings and fast turns are hard, so it tells you where to look. If it looks wrong, try the best quality mode or leave that video at normal speed.

**Why does stabilizing or straightening crop the picture a little?** It moves or tilts the picture and enlarges it to hide the edges. The program tells you how much it cropped.

**How do I open the DaVinci Intermediate files in Resolve?** With a DaVinci WG / Intermediate timeline you need no conversion. In a color managed project, set the input color space of the clips to DaVinci WG / Intermediate, because video files have no standard tag for it.

**Is anything missing on the Mac?** No. Lens correction also works, with supported fixed focal length lenses. Importing from cards works the same, but on a Mac it has only been tested with simulated cards.

**Does it work with AMD or Intel?** On Windows, yes, and it can encode with those cards, but the processor does the rest of the work.

## How it works

Each frame is decoded once and encoded once. In between, everything is calculated in floating point, in this order:

> decode → denoise → flicker → stabilize and straighten → color and light → size → new frames → sharpen → encode

The exceptions are Gyroflow and lens correction, which first write a high-quality intermediate file.

## Contribute

Bugs and ideas go in [Issues](https://github.com/AdrianGarnacho/Tiziane-installer/issues). If a clip causes trouble, attach the text that `.venv\Scripts\python -m start_tiziane probe clip.mp4` prints. Read it first, because it may include details about your camera.

**To add a language,** copy `src\tiziane\locales\es.json` with the code of your language, such as `fr.json`, and translate the text on the right of each line. It appears in Settings by itself.

## License

Tiziane is free, also for paid work, and what you make with it is yours. Its code is private. You may not sell the program, change it or share it under another name. The [license](LICENSE.md) says it in full.

Tiziane builds on [RIFE](https://github.com/hzwer/Practical-RIFE), [Gyroflow](https://github.com/gyroflow/gyroflow), [FFmpeg](https://ffmpeg.org), [Qt](https://www.qt.io) and other open projects. The full list, with licenses, is in [THIRD_PARTY.md](THIRD_PARTY.md).
