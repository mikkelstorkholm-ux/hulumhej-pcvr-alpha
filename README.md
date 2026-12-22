<a href="https://hurlumhej-vr.web.app/#demo-tour">
  <picture>
    <source media="(max-width: 600px)" srcset="media/watch-mobile.png">
    <img src="media/watch-desktop.png" width="100%" alt="Hurlumhej. Your Stash in VR. Watch the 48-second tour.">
  </picture>
</a>

**Hurlumhej** brings your [Stash](https://stashapp.cc/) library into a room in SteamVR. Pick a moving preview out of the air, follow a tag to another clip or jump back to a moment you saved.

**[Download the Windows alpha · 18+](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.163)** &nbsp; · &nbsp; [Watch all 20 demos](DEMOS.md) &nbsp; · &nbsp; [Report a test](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/issues/new?template=alpha-feedback.md)

<a href="https://hurlumhej-vr.web.app/#demo-warp"><img src="media/watch-warp.png" width="49%" alt="Watch Warp. Follow a tag without losing your place, 22 seconds."></a>
<a href="https://hurlumhej-vr.web.app/#demo-video-wall"><img src="media/watch-wall.png" width="49%" alt="Watch Video wall. Expand one clip and return to the grid, 24 seconds."></a>

**[Warp](https://hurlumhej-vr.web.app/#demo-warp)** keeps your path through the library in view while a clip plays. **[Video wall](https://hurlumhej-vr.web.app/#demo-video-wall)** lets you watch up to 16 clips together and switch one to full size.

## Inside the headset

[![A Steam Frame recording with a rocket launch surrounded by previews in the Moon room.](media/player-live138.webp)](https://hurlumhej-vr.web.app/#demo-player-live)

[**Watch the Steam Frame recording · 6:26**](https://hurlumhej-vr.web.app/#demo-player-live)<br>
Jump to [150 moving previews](https://hurlumhej-vr.web.app/#demo-player-live/mirror-ball), [Stash markers and ratings](https://hurlumhej-vr.web.app/#demo-player-live/stash) or [a close-up of a moving subject](https://hurlumhej-vr.web.app/#demo-player-live/zoom). Recorded in Play 138. In Alpha 163, Native 3D uses Smooth edge by default to reduce flicker along moving outlines.

## Join the Windows alpha

**Adults only (18+).** Get the archive password privately from the developer before downloading. If you have an invitation, reply privately.

**[Full · 7.21 GB · 4 parts](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.163)**<br>
**Full includes both Demo Stash (249 clips) and My Stash.** Switch between the demo and your own Stash server in the same installation. The libraries stay separate. Allow 25 GB of free space.

**[Slim · 1.19 GB · 1 file](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.163)**<br>
Slim connects to your own Stash server only. Allow 10 GB of free space.

**Using your own Stash in either edition**

With HH closed, run `Configure HH.cmd` and enter your Stash server URL. Run `Start HH.cmd` and follow the My Stash instructions in `START HERE.txt`. In Full, use the Stash profile controls to switch back to Demo Stash. Neither edition can sign in or use an API key. If your server requires authentication, keep it enabled and use **Full → Demo Stash**.

You need 64-bit Windows, OpenGL 4.5, a PC VR headset and SteamVR as your OpenXR runtime. My Stash starts read-only. Saving markers or ratings to your own server requires write access.

### Can you get from a preview to playback?

I’ve tested mainly on a Steam Frame and an RTX 4080. I’d love to hear how other setups handle pointing with either hand, pausing and switching clips. If setup is where you get stuck, that’s useful feedback too.

[**First headset test**](TESTING.md) &nbsp; · &nbsp; [Send feedback](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/issues/new?template=alpha-feedback.md) &nbsp; · &nbsp; [Installation and downloads](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.163)

---

Hurlumhej is closed source. This repository hosts demos, documentation, releases and feedback. The original **Hulumhej** spelling remains in the repository address and installer.

[Project website](https://hurlumhej-vr.web.app/) · [Media credits](https://hurlumhej-vr.web.app/#credits) · [Third-party components](THIRD-PARTY-NOTICES.md) · [Alpha 1 demo credits](DEMO-CREDITS.md)
