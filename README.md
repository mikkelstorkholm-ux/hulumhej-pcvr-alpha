<a href="https://hurlumhej-vr.web.app/#demo-tour">
  <picture>
    <source media="(max-width: 600px)" srcset="media/watch-mobile.png">
    <img src="media/watch-desktop.png" width="100%" alt="Hurlumhej. Your Stash in VR. Watch the 48-second tour.">
  </picture>
</a>

**Hurlumhej** brings your [Stash](https://stashapp.cc/) library into a room in SteamVR. Pick a moving preview out of the air, follow a tag to another clip or jump back to a moment you saved.

**[Download the Windows alpha · 18+](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.207)** &nbsp; · &nbsp; **[Installation](#installation)** &nbsp; · &nbsp; [Changelog](CHANGELOG.md) &nbsp; · &nbsp; [Watch all 20 demos](DEMOS.md) &nbsp; · &nbsp; [Report a test](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/issues/new?template=alpha-feedback.md)

> **Using your own Stash? Enter `xxx` (three lowercase x’s).**  
> Choose **My Stash** and enter the code in the Hurlumhej PC window. **Demo Stash** opens without a code.

<a href="https://hurlumhej-vr.web.app/#demo-warp"><img src="media/watch-warp.png" width="49%" alt="Watch Warp. Follow a tag without losing your place, 22 seconds."></a>
<a href="https://hurlumhej-vr.web.app/#demo-video-wall"><img src="media/watch-wall.png" width="49%" alt="Watch Video wall. Expand one clip and return to the grid, 24 seconds."></a>

**[Warp](https://hurlumhej-vr.web.app/#demo-warp)** keeps your path through the library in view while a clip plays. **[Video wall](https://hurlumhej-vr.web.app/#demo-video-wall)** lets you watch up to 16 clips together and switch one to full size.

## Inside the headset

[![A Steam Frame recording with a rocket launch surrounded by previews in the Moon room.](media/player-live138.webp)](https://hurlumhej-vr.web.app/#demo-player-live)

[**Watch the Steam Frame recording · 6:26**](https://hurlumhej-vr.web.app/#demo-player-live)<br>
Jump to [150 moving previews](https://hurlumhej-vr.web.app/#demo-player-live/mirror-ball), [Stash markers and ratings](https://hurlumhej-vr.web.app/#demo-player-live/stash) or [a close-up of a moving subject](https://hurlumhej-vr.web.app/#demo-player-live/zoom). Recorded in Play 138.

## Download the Windows alpha

**Free open alpha · 18+**  
Download and extract directly with 7-Zip. No invitation or archive password is required. Both packages include an adult sculpture gallery with accessible files.

**[Full · 7.21 GB · 4 parts](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.207)**<br>
**Full includes both Demo Stash (249 clips) and My Stash.** Switch between the demo and your own Stash server in the same installation. The libraries stay separate. Allow 25 GB of free space.

**[Slim · 1.19 GB · 1 file](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.207)**<br>
Slim connects to your own Stash server only. Allow 10 GB of free space.

**[Download HH Setup 207 for Windows x64](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/download/v0.1.0-alpha.207/HH-Setup-207.exe)** · 278 KB · unsigned

Setup is a separate download for **Full or Slim**. It installs and verifies the extracted player and offers two optional GPU effects. Use Setup 207 with the matching Alpha 207 archive. Close HH and its launcher before you begin.

## What to try in Alpha 207

- **Who else have they worked with?** Pick a performer in Warp and open **Co-stars**, even from a solo scene. Pin a tag to narrow the results. **Show in room** turns the matches into moving previews.
- **Find a moment without scrubbing.** Open **⋯ → Same movie → 4×4** to play 16 parts of one film side by side. Double-click to go full screen and again to return to the grid.
- **Try a clip without losing your place.** Grab a preview and hold **Try** with the other controller. Release to go back to your film. On a video wall, drop a preview onto a tile when the border turns green to pin it.
- Check **Settings → Performance** to change GPU decoding or see where rendering time goes. The FPS panel shows which decoder is actually in use.

## 3D and frame generation in Alpha 207

**Full and Slim both include Native 3D.** It converts regular 2D video to stereo in real time. Smooth edge is on by default to reduce flicker along moving outlines. No separate 3D software is required.

**Want smooth super slow motion in Native 3D?** For a 30 fps clip at 0.25× speed, you need **NVIDIA Video Frame Generation (VFG)** to target 30 fps. At quarter speed, the clip supplies just 7.5 frames per second. VFG can generate three extra frames between each pair. The built-in 2× option cannot reach that target. Actual playback depends on your GPU and the clip.

The **Frame generation 2×** switch in Native 3D uses Hurlumhej’s built-in interpolation. It can add one intermediate frame between consecutive video frames at supported playback rates.

Native 3D works without either add-on. The separate Setup tool can add NVIDIA VFG and the third-party Visual Enhancer. The “DLSS 5” label in HH refers to that Visual Enhancer integration.

## Installation

You need 64-bit Windows, an OpenGL 4.5 graphics driver and SteamVR. Select SteamVR under **SteamVR Settings → OpenXR**. You can leave the headset disconnected during setup.

1. **Extract the player.** Use a new folder for Alpha 207. Download [Full or Slim](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.207). For Full, put all four parts in one folder and open only `Hurlumhej-Full-207-open.7z.001` in [7-Zip](https://www.7-zip.org/). For Slim, open `Hurlumhej-Slim-207-open.7z`. Extract to an empty folder on a local NTFS drive, e.g. `D:\HH`.
2. **[Download HH-Setup-207.exe](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/download/v0.1.0-alpha.207/HH-Setup-207.exe)** and open it. Click **Browse** and choose the extracted **Hulumhej Alpha** folder containing `Start HH.cmd`. You can keep Setup in Downloads.
3. **Click Install and verify.** On a fresh copy, Setup runs `Install HH.cmd` and waits for `HULUMHEJ_INSTALL_PASS`, then runs `Verify HH.cmd`. An installed copy goes straight to verification. Look for **`HH_ALPHA_CHECK_PASS`**. For a warning or failure, read the message, address the issue and click **Verify again**.
4. **Choose a library.** For **Demo Stash** in Full, no configuration is needed. For **My Stash** in either edition, start your Stash server. Click **Configure My Stash** and enter its base URL. Close the configuration window when finished. If you have already configured your server, keep your settings.
5. **Optional** — Install either GPU effect below while HH is closed. You can also add them later.
6. **Start playback.** Connect the headset and both controllers to SteamVR. In Setup, click **Open HH folder**, then run `Start HH.cmd`. Leave the launcher open. Full offers **Demo Stash** and **My Stash**. Slim opens **My Stash** directly. When prompted on your PC, enter **`xxx`** (three lowercase x’s) for **My Stash**.

**Next time**, connect your headset, check SteamVR and run `Start HH.cmd`. Volume starts at zero.

**Manual setup** remains available. Run `Install HH.cmd` once, then `Verify HH.cmd` and, for your own server, `Configure HH.cmd`. Continue with step 6.

My Stash starts read-only. Enabling writes can change ratings, play history and markers. This alpha cannot sign in or use an API key. If your server requires authentication, keep it enabled and use **Demo Stash** in Full.

### Optional GPU effects

- **NVIDIA VFG** for smooth slow motion. Use the two NVIDIA links in Setup. Sign in to NGC in your browser if prompted. Download [SDK Core](https://catalog.ngc.nvidia.com/orgs/nvidia/maxine/resources/vfx_sdk_core/-) version `1.3.0.0_windows` and [Video Frame Generation](https://catalog.ngc.nvidia.com/orgs/nvidia/maxine/models/nvvfxvideoframegeneration/-) version `1.3.0.0_lib_windows` from **File Browser**. Keep the two Windows x64 ZIPs together and zipped. Click **Select both ZIPs and test** and Ctrl-click both. After the GPU test passes, restart HH and enable **Settings → Performance → NVIDIA VFG**. The player’s **⋯** menu also offers a 60 fps target for 2D and Native 3D.
- **Visual Enhancer 8.0** for image processing. Click **Download and test** to fetch the [third-party v8.0 release](https://github.com/Merserk/dlss5-visual-enhancer/releases/tag/v8.0) from GitHub (498 MB), or **Select a local ZIP**. Allow 2.2 GB free. After the test passes, restart HH and open **Picture → DLSS 5 · Visual Enhancer**. Keep the installation in its original location.

Setup checks each optional download against its expected SHA-256 and tests synthetic frames before enabling the effect. Real playback still needs a headset test.

**Installer SHA-256** for `HH-Setup-207.exe` (unsigned)  
`0d96749198ecbe802b0b9989b65ca008b4ce67fb113b56fef05f045bb365aaa7`

### Can you get from a preview to playback?

I’ve tested mainly on a Steam Frame and an RTX 4080. I’d love to hear how other setups handle pointing with either hand, pausing and switching clips. If setup is where you get stuck, that’s useful feedback too.

[**First headset test**](TESTING.md) &nbsp; · &nbsp; [Send feedback](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/issues/new?template=alpha-feedback.md) &nbsp; · &nbsp; [Installation and downloads](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.207)

---

Hurlumhej is closed source. This repository hosts demos, documentation, releases and feedback. The original **Hulumhej** spelling remains in the repository address and installer.

[Project website](https://hurlumhej-vr.web.app/) · [Media credits](https://hurlumhej-vr.web.app/#credits) · [Third-party components](THIRD-PARTY-NOTICES.md) · [Alpha 1 demo credits](DEMO-CREDITS.md)
