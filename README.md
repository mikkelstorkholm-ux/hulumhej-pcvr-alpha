<a href="https://hurlumhej-vr.web.app/#demo-tour">
  <picture>
    <source media="(max-width: 600px)" srcset="media/watch-mobile.png">
    <img src="media/watch-desktop.png" width="100%" alt="Hurlumhej. Your Stash in VR. Watch the 48-second tour.">
  </picture>
</a>

**Hurlumhej** brings your [Stash](https://stashapp.cc/) library into a room in SteamVR. Pick a moving preview out of the air, follow a tag to another clip or jump back to a moment you saved.

**[Download the Windows alpha · 18+](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.163)** &nbsp; · &nbsp; **[Installation](#installation)** &nbsp; · &nbsp; [Watch all 20 demos](DEMOS.md) &nbsp; · &nbsp; [Report a test](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/issues/new?template=alpha-feedback.md)

<a href="https://hurlumhej-vr.web.app/#demo-warp"><img src="media/watch-warp.png" width="49%" alt="Watch Warp. Follow a tag without losing your place, 22 seconds."></a>
<a href="https://hurlumhej-vr.web.app/#demo-video-wall"><img src="media/watch-wall.png" width="49%" alt="Watch Video wall. Expand one clip and return to the grid, 24 seconds."></a>

**[Warp](https://hurlumhej-vr.web.app/#demo-warp)** keeps your path through the library in view while a clip plays. **[Video wall](https://hurlumhej-vr.web.app/#demo-video-wall)** lets you watch up to 16 clips together and switch one to full size.

## Inside the headset

[![A Steam Frame recording with a rocket launch surrounded by previews in the Moon room.](media/player-live138.webp)](https://hurlumhej-vr.web.app/#demo-player-live)

[**Watch the Steam Frame recording · 6:26**](https://hurlumhej-vr.web.app/#demo-player-live)<br>
Jump to [150 moving previews](https://hurlumhej-vr.web.app/#demo-player-live/mirror-ball), [Stash markers and ratings](https://hurlumhej-vr.web.app/#demo-player-live/stash) or [a close-up of a moving subject](https://hurlumhej-vr.web.app/#demo-player-live/zoom). Recorded in Play 138.

## Join the Windows alpha

**Adults only (18+).** Get the archive password privately from the developer before downloading. If you have an invitation, reply privately.

**[Full · 7.21 GB · 4 parts](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.163)**<br>
**Full includes both Demo Stash (249 clips) and My Stash.** Switch between the demo and your own Stash server in the same installation. The libraries stay separate. Allow 25 GB of free space.

**[Slim · 1.19 GB · 1 file](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.163)**<br>
Slim connects to your own Stash server only. Allow 10 GB of free space.

## 3D and frame generation in Alpha 163

**Full and Slim both include Native 3D.** It converts regular 2D video to stereo in real time. Smooth edge is on by default to reduce flicker along moving outlines. No separate 3D software is required.

**Want smooth super slow motion in Native 3D?** For a 30 fps clip at 0.25× speed, you need **NVIDIA Video Frame Generation (VFG)** to target 30 fps. At quarter speed, the clip supplies just 7.5 frames per second. VFG can generate three extra frames between each pair. The built-in 2× option cannot reach that target. Actual playback depends on your GPU and the clip.

The **Frame generation 2×** switch in Native 3D uses Hurlumhej’s built-in interpolation. It can add one intermediate frame between consecutive video frames at supported playback rates.

**Neither edition includes NVIDIA Video Frame Generation (VFG) or NVIDIA DLSS 5.** The experimental Visual Enhancer shown as “DLSS 5” in some test builds is also excluded.

## Installation

**First run only** — Complete steps 1–3 before starting the player. If you already extracted the files, begin at step 2.

You need current 64-bit Windows, an OpenGL 4.5 graphics driver and SteamVR. In **SteamVR Settings → OpenXR**, select SteamVR as your current runtime. You can leave the headset disconnected during installation and verification.

1. **Extract with [7-Zip](https://www.7-zip.org/).** For Full, put all four parts in one folder and open only `Hurlumhej-Full-163.7z.001`. For Slim, open `Hurlumhej-Slim-163.7z`. Enter the archive password and extract to an empty folder on a local NTFS drive. Open the extracted **Hulumhej Alpha** folder. Run all commands from there.
2. **Double-click `Install HH.cmd`.** Wait for `HULUMHEJ_INSTALL_PASS`. The first run checks 45 archives and builds the video index. You do not need to install Python or VLC separately.
3. **Double-click `Verify HH.cmd`.** Look for `HH_ALPHA_CHECK_PASS`. If you see `HH_ALPHA_CHECK_PARTIAL` or a failed check, read the message, address the reported issue and run verification again.
4. **Choose your library.** For **Demo Stash** in Full, skip to step 5. For **My Stash** in either edition, start your Stash server. With HH closed, run `Configure HH.cmd` and enter the server URL. My Stash starts read-only.
5. **Connect your headset and start HH.** Once SteamVR sees the headset and both controllers, double-click `Start HH.cmd`. Leave the launcher open. Full lets you choose **Demo Stash** or **My Stash**. Slim opens **My Stash** directly. For My Stash, enter the in-app code from `START HERE.txt` in the PC window. It differs from the archive password.

**Next time**, connect your headset, check SteamVR and run `Start HH.cmd`. Volume starts at zero.

This alpha cannot sign in to Stash or use an API key. If your server requires authentication, keep it enabled and use **Demo Stash** in Full. Enabling writes in My Stash can change ratings, play history and markers.

### Can you get from a preview to playback?

I’ve tested mainly on a Steam Frame and an RTX 4080. I’d love to hear how other setups handle pointing with either hand, pausing and switching clips. If setup is where you get stuck, that’s useful feedback too.

[**First headset test**](TESTING.md) &nbsp; · &nbsp; [Send feedback](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/issues/new?template=alpha-feedback.md) &nbsp; · &nbsp; [Installation and downloads](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.163)

---

Hurlumhej is closed source. This repository hosts demos, documentation, releases and feedback. The original **Hulumhej** spelling remains in the repository address and installer.

[Project website](https://hurlumhej-vr.web.app/) · [Media credits](https://hurlumhej-vr.web.app/#credits) · [Third-party components](THIRD-PARTY-NOTICES.md) · [Alpha 1 demo credits](DEMO-CREDITS.md)
