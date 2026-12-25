# Hurlumhej changelog

[Download Alpha 207 for Windows · 18+](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.207) · [Installation](README.md#installation) · [Watch the demos](DEMOS.md) · [First headset test](TESTING.md)

**Alpha** numbers identify GitHub releases. **Play** numbers identify the local builds used to develop and test them. This is a selection of changes from the development log. The demo videos show earlier builds, so some controls have moved.

## Alpha 207 · 25 December 2026

Full and Slim now unpack without a password. Both include Native 3D and an adult sculpture gallery. Full includes 249 demo clips and can also connect to your own Stash.

> **Using your own Stash? Enter `xxx` (three lowercase x’s)** in the Hurlumhej PC window when you choose **My Stash**. Demo Stash opens without a code.

### Find a moment in a long video

<a href="https://hurlumhej-vr.web.app/#demo-video-wall"><img src="media/watch-wall.png" width="49%" alt="Watch the video wall demo"></a>
<a href="https://hurlumhej-vr.web.app/#demo-warp"><img src="media/watch-warp.png" width="49%" alt="Watch the Warp demo"></a>

- **One film, up to 16 starting points** · Play 205–207. Open **⋯ → Same movie** beneath the main screen. Choose 2×2, 3×3 or 4×4 to see different parts of the film playing side by side. Double-click a tile to watch it full size. Double-click again to return to the same grid. A single click still pauses.
- **Keep the tiles you like** · Play 171 and 188. Grab a preview from the room or search results with either hand. Drop it when a tile’s border turns green. The clip stays pinned when you replace the rest. You can also swap tiles, feature one, or let audio follow your aim.
- **Save a wall** · Play 171. Six Stash slots remember the layout, pinned clips and focus. Playback positions aren’t saved with the layout.
- **Try a clip without abandoning the current one** · Play 199. Grab a preview, then hold **Try** with the other controller. You can seek through the candidate on the main screen. Release to return to your original film where you left off.

### Explore Stash through people, studios and tags

- **Co-stars** · Play 182. Select a performer, even in a solo scene, to see who they’ve worked with elsewhere. Each card counts shared scenes that match your pinned filters. Pick a co-star to browse those scenes.
- **Performer cards and studios** · Play 185. See a performer’s most frequent tags and total plays. Choose **Plays** to see only watched scenes, most played first, or combine a studio, performer and tag in search. Studios also appear as branches in Warp.
- **Fewer trips through menus** · Play 187–189. Point at a collapsed stack to fan out more branches. Scroll over the cards or clips to browse them separately. Grab a preview to see its rating, performers, tags, resolution, frame rate, duration and play count.
- **Smart lists** · Play 172. Save a combination of tags, rating, minimum resolution and time since last played. Reopening the list runs the search again. You’ll be asked before it replaces an existing queue.

### Watch, reframe and replay

- **Director** · Play 180. Choose **Record movement**, zoom and pan while watching, then use **Play tour** to replay the same camera moves. Pausing also pauses recording.
- **Save last 15 s** · Play 191. In Stash or local folders, save the part you just watched and adjust either end in one-second steps. The saved excerpt points back to the original video.
- **Undo a seek** · Play 193. After a timeline jump of at least 15 seconds, a return arrow appears beside the speed for five seconds.
- **Native 3D** · Play 175–184. Save adaptive depth settings per clip. Try **Pop-out** at 1.5×, 2× or 2.5× with **Smooth edge**. Set **Preview 3D** to **1** to see depth in a grabbed Stash preview even while the main screen stays in 2D.
- **Atmosphere** · Play 176. Set how strongly the room picks up colours from the film and whether the lights dim during playback. Each room remembers its own settings.

### Make the headset fit you

- **Controller Studio** · Play 168–169. Inspect stick input, tune sensitivity and dead zones, and swap bindings. **Toggle grab** lets you hold a preview without continuously squeezing the grip. Changes require confirmation before they go live.
- **Recline mode** · Play 169. Look where you want the screen, choose **Align to gaze**, then fine-tune or save the angle. Available in VR180 and 360° playback too.
- **My player** · Play 197. Pick four shortcuts under **⋯ → My player**. Keep separate layouts for Stash, YouTube and VR180.
- **SteamVR desktop** · Play 198. Starting in 2D or Native 3D leaves FlatVR closed. This avoids an unnecessary virtual display change when returning to the desktop.

### Playback and performance

| Change | What to look for |
| --- | --- |
| Preview budget · Play 170 and 196 | Run **Settings → Performance → Preview budget → Test PC** in Demo Stash. Review the suggested preview count before applying it. |
| Frame generation · Play 165–183 and 202–205 | Optional NVIDIA VFG normally activates below 25 effective fps. The experimental **60 FPS** target works in 2D and Native 3D. Enabling it pauses preview videos. You can restart them manually without disabling VFG. |
| Hardware decoding · Play 203 and 206 | Added a direct NVDEC path for supported 4K AV1 clips and fixed a WMV case that lost GPU decoding after seeking. The FPS panel reports the decoder actually in use. |
| GPU graph · Play 204 | Compare preview rendering time with total Hurlumhej rendering time and the frame budget. These are sampled OpenGL timings. The graph doesn’t isolate the cost of VFG or depth inference. |

**A measured limit.** In one Play 206 headset test with 4K video, VFG targeting 60 fps and 100 animated previews, the main screen averaged **50.8 distinct video frames/s** while the room averaged **106.6 fps**. Those counters measure different things. Results vary with the clip, GPU and settings.

**Installation checks.** Both 207 editions passed local extraction, installation, OpenGL, DirectML and OpenXR checks. These checks don’t test tracking or controller ergonomics in a headset. Stash login and API keys remain unsupported.

## Alpha 163 · 22 December 2026

- **Moving edges in Native 3D** · Play 163. A revised edge calculation became the default **Smooth edge** mode after headset comparisons on moving subjects against high-contrast backgrounds. **Edge-aware** remained available for comparison.
- **Room details** · Play 138–157. Reworked the lunar rover and lander, added movement to the reef and adjusted screen and menu clearance in Boudoir and Horror.
- **Playback controls** · Play 155–158. Added a browser keyboard in the headset and restored seeking with the left grip while the main menu is open.
- **Setup** gained installation and verification for Full and Slim, with optional NVIDIA VFG and Visual Enhancer setup.

## Alpha 136 R2 · 21 December 2026

Selected changes from the local builds leading up to this release.

- **[Warp](https://hurlumhej-vr.web.app/#demo-warp)** · Play 116–131. Animated preview stacks, scrolling and pinned filters arrived in the room. Selecting the small play arrow keeps the current network. Selecting the picture follows that clip. **Show in room** turns the filtered results into regular previews.
- **[Zoom and tracking](https://hurlumhej-vr.web.app/#demo-zoom)** · Play 131–132. Increased zoom to 300%. The overview stays visible during tracking or stabilisation, with a yellow outline showing the current crop.
- **[Stash search](https://hurlumhej-vr.web.app/#demo-find-clips)** · Play 78–89 and 135. Tag counts show the total and the remaining matches after another selection. Added match-all and match-any filtering, preview playback in search results and resume from search.
- **[YouTube Discovery](https://hurlumhej-vr.web.app/#demo-discovery)** · Play 78–94. Added topic pinning, side-by-side branch comparisons and a way back to the previous network without carrying every earlier keyword into a new search.

## Alpha 1 · 20 November 2026

The first Windows alpha brought Stash browsing into SteamVR with a preview room, a timeline, tags and search. The main screen could switch between 2D, Native 3D and optional FlatVR.

[Back to Hurlumhej](README.md) · [Report a problem](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/issues/new?template=alpha-feedback.md)
