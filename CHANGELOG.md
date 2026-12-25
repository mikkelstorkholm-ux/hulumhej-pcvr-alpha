# Hurlumhej changelog

[Download Alpha 207 for Windows · 18+](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.207) · [Install](README.md#installation) · [Report a problem](TESTING.md) · [Demos](DEMOS.md)

| GitHub release | Published | Changes since the previous release |
| --- | --- | --- |
| [Alpha 207](#alpha-207) | 25 Dec 2026 | 4K decoding, frame generation, multi-position playback, Warp, controller mapping |
| [Alpha 163](#alpha-163) | 22 Dec 2026 | Native 3D edge reconstruction, SteamVR desktop, room rendering, Setup |
| [Alpha 136 R2](#alpha-136-r2) | 21 Dec 2026 | Stash and YouTube navigation, video walls, tracking, playback and renderer changes |
| [Alpha 1](#alpha-1) | 20 Nov 2026 | First Windows release |

**How to read this log.** “Play” identifies a local development build. Several builds went into each downloadable alpha. The entries below reconstruct that work from build records, source changes, test notes and measurements. Dates are in UTC. Tests and discarded experiments are labelled separately from shipped behaviour.

## Alpha 207

**25 December 2026 · Play 164–207**

**Distribution.** Replaced the encrypted archives with the **-open** packages. Both editions unpack without a password. Updated the extraction instructions inside each package and published new SHA-256 checksums. The player binary stayed the same during repackaging.

> **My Stash** uses `xxx` (three lowercase x’s) in the PC launcher. This local prompt is separate from extracting the download. Demo Stash opens without a code.

### 25 Dec · Play 207–198 · 4K playback and returning to the wall

#### Play 207 · Fixed double-click return

- **Fixed** a one-way interaction in **Same movie**. Double-clicking a tile enlarged it, but double-clicking the enlarged picture didn’t restore the grid. It now returns to the same set of positions. A single click still pauses.
- **Checked** both hands, four screen faces and all 29 tile positions across 2×2, 3×3 and 4×4 layouts. The playback check also verified that time advanced after returning to the grid.

#### Play 206 · Kept GPU decoding after seeking

- **Fixed** a WMV playback path that could fall back to software decoding after a seek. Retested the affected section after jumping back and changing decoder settings. The DirectX hardware decoder was active again.
- **Measured in Steam Frame** with a 4K clip, VFG targeting 60 fps and 100 animated previews. MainCube averaged **50.8 distinct video frames/s**. The room averaged **106.6 fps**. A high room rate alone doesn’t guarantee smooth video.

#### Play 205 · Same movie moved into the player

- **Changed** the separate grid workflow into a **⋯ → Same movie** toggle. It uses the current film or the selected wall tile. Switch it off to return to a wall of different clips.
- **Added** 2×2, 3×3, 4×4 and **Back to grid** controls. Moving between a moment and the grid now preserves playback instead of requiring a detour through the ordinary wall.
- **Added** the 60 FPS switch under **⋯** and as an assignable **My player** shortcut. The shortcut and Performance page control the same setting.

#### Play 204 · Made the cost of previews visible

- **Added** a GPU graph to **Settings → Performance**. It plots sampled OpenGL time for previews and the whole application against the room’s frame budget. Each series has its own scale.
- **Measurement limit.** The graph cannot isolate NVIDIA frame generation and depth inference individually. The decoder indicator refers only to the main video’s decoding stage.
- **Experiment, Plays 204–205.** Compared preview processing on CPU and GPU while the main 4K AV1 stream stayed on NVDEC. With 150 previews, the PC display check recorded 58.36 fps on the CPU-preview run and 59.07 on the GPU-preview run. These figures include startup. Neither run measured headset delivery.

#### Play 203 · Added a direct hardware path for 4K AV1

- **Investigated** slow starts when expanding a video-wall tile. The affected 10-bit AV1 stream reported Direct3D hardware frame errors even though the decoder had initially announced hardware acceleration.
- **Added** a direct NVDEC path for supported AV1 streams. The FPS panel reports the decoder in use, including GPU / NVDEC, GPU / DirectX and CPU / Software. **GPU decoding** can be changed in Performance while staying at the same point in the film.
- **PC regression check.** On the 3840×2160, 29.97 fps test clip, the baseline display check with VFG averaged 25.63 fps. An early NVDEC attempt averaged only 8.72 fps. A later run averaged 54.81 fps over 640 displayed frames and 59.57 after warm-up. Results varied across individual runs.

#### Play 202 · Separated VFG from Native 3D

- **Fixed** the dependency on the Native 3D menu. The 60 fps target can be selected in **Settings → Performance** and used with ordinary 2D playback.
- **Checked** lower resolutions while tuning 4K. At both 1080p and 1440p the old and new PC runs were already near 60 fps after warm-up. The change showed no meaningful gain on those clips.

#### Play 201 · Reverted automatic preview scheduling for VFG 60

- **Reverted** the Play 190 experiment that left animated previews running automatically. It didn’t keep the main video smooth enough under load.
- **Restored** the initial preview pause when enabling VFG 60. Users can restart or pause previews manually without turning off frame generation. This remains the Alpha 207 behaviour.

#### Play 200 · Fixed a stalled return from a single moment

- **Fixed** the transition back to a multi-position wall after choosing one point in a film. Added a check that the film clock advances after returning. The separate double-click shortcut came later in Play 207.

#### Play 199 · Reduced the delay when trying a preview

- **Changed** preparation to start when the preview is grabbed. Previously, holding **Try** could leave the viewer waiting several seconds before the temporary clip started.
- **Added** seeking during **Try**. Left grip plus the stick jumps 10 seconds either way. Grip plus D-pad goes back 30 seconds or forward 60. Releasing **Try** returns to the original film without applying the temporary seek to it.

#### Play 198 · Stopped starting FlatVR unnecessarily

- **Changed** startup so 2D and Native 3D can run without launching FlatVR or moving the desktop onto a virtual screen. This addressed reports of missing controller focus and offset desktop clicks after switching applications.
- **Checked** the dashboard bounds, launcher handoff and repeated launches. FlatVR remains a separate optional application.

### 25 Dec · Play 197–185 · Personal controls, previews and Stash

| Play | Change |
| --- | --- |
| 197 | **Added My player.** Choose four shortcuts, place them by dragging or selecting a slot, and save different layouts for Stash, YouTube and VR180. The VR180 shortcuts reappear with the Y controls. |
| 196 | **Added Test PC** under Preview budget in Demo Stash. It samples playback under different loads and returns to the original session. Recommendations apply only after confirmation. Tested loss of focus, incomplete runs and unavailable Native 3D. |
| 195 | **Added a preview cost comparison.** The FPS panel compares main-screen delivery with preview animation running and paused. It suppresses the comparison when the samples don’t match. |
| 194 | **Prototyped the multi-position wall.** Added 4, 9 and 16 independently selectable moments from one film. Ray tests covered all 29 positions. Follow-up fixes in 200, 205 and 207 addressed playback and returning to the grid. |
| 193 | **Added seek undo.** A jump of at least 15 seconds shows a return arrow for five seconds. Small corrections and clip changes clear it. Also standardised spacing and the distinction between toggles and buttons that open another page. |
| 192 | **Added Hold · Try** for a grabbed preview. Verified release, focus loss and clip changes with either hand. A follow-up in 199 added seeking and earlier preparation. |
| 191 | **Added Save last 15 s** for Stash and local files. Save a time range, adjust either end by one second and reopen it later. If less than 15 seconds have played, the range starts at zero. No new video file is written. |
| 190 | **Experiment.** Kept the current preview play/pause state when enabling VFG 60 and tried adapting the load. Reverted in 201 after headset testing. |
| 189 | **Fixed Sphere hit targets.** Grab and Teleport previously required aiming above the icons. Also compacted the grabbed-preview card to show five rating slots, title, performers, tags, resolution, frame rate, duration and plays. Long lines scroll. |
| 188 | **Added drag-to-pin.** Drop a room or search preview on an unlocked tile when its border turns green. A locked tile or a drop outside the wall leaves the wall untouched. The new clip survives row and wall replacements. |
| 187 | **Replaced paging in Warp** with branches that fan out on hover. The joystick scrolls the card or clip list under the pointer. A moving card can’t be selected mid-transition. The stack folds away when the pointer leaves. |
| 185–186 | **Play 185 added performer cards and studio navigation.** Cards show frequent tags and total plays. Selecting Plays filters to watched scenes, most played first. Search can combine a studio, performer and tag. **186 regression check** covered the Plays button and three tag filters with both hands. |

### 25 Dec · Play 184–169 · Native 3D, Warp and controller ergonomics

| Play | Change |
| --- | --- |
| 184 | **Added Pop-out** for Smooth edge. Off restores the normal depth range. The 1.5×, 2× and 2.5× options increase how far foreground detail projects in front of the screen. |
| 183 | **Fixed manual control after a VFG pause.** The D-pad, player controls and wrist menu can resume previews while 60 FPS remains enabled. Holding a button no longer repeatedly switches the state. |
| 182 | **Added Co-stars.** A solo scene can lead to other scenes featuring the same performer. Counts reflect shared scenes within the current search and pinned filters. Choosing a co-star shows their shared clips and tags. No second performer tag is required. |
| 181 | **Restored the private browser shortcut** beside Director in Player. Opening it shows shortcuts without automatically loading a site. It stays hidden in Demo and guest mode. |
| 180 | **Added movement recording to Director.** Record zoom and pan while watching, then replay the camera path with Play tour. Pausing pauses recording. Seeking ends the take as a draft. An existing tour can be kept or replaced. |
| 179 | **Added automatic preview pause** when enabling VFG 60. Turning it off restored the earlier state. Play 183 added manual override. |
| 178 | **Fixed missing VFG output** at low effective frame rates and with picture filters enabled. Generation waits for two distinct input pictures. A source already at the target bypasses interpolation. |
| 177 | **Added Native 3D to grabbed previews.** Select 1 under Preview 3D to prioritise the held clip even with the main film in 2D. Auto follows the main screen. Tested room, Warp and search previews. |
| 176 | **Added per-room atmosphere settings.** Rooms remember colour response and automatic dimming separately. Also exposed an experimental 60 fps target for clips below 60 fps, including sources below 25 fps. |
| 175 | **Added per-clip depth profiles.** Adaptive depth can be saved or removed for one film without changing the global frame-generation setting. |
| 174 | **Added Director camera points.** The initial workflow required manual placement and editing. Feedback on the number of steps led to recording camera movement in 180. |
| 172–173 | **Added Smart lists.** Saved searches can include rating, minimum resolution and time since last played. Reopening refreshes the matches. Playing a list queues up to 48 clips and asks before replacing an existing queue. Older saved searches still load. |
| 172 | **Added the excerpt panel** and neighbouring timeline thumbnails. Tested creating, stopping, reopening, seeking within and removing a saved range. |
| 171 | **Expanded wall controls.** Swap tiles, feature one, follow the pointer with audio and rotate unlocked content. Six Stash slots save layout, locks and focus. Tile playback times aren’t saved. |
| 170 | **Added preview budgets.** Quality, Balanced and Speed adjust preview work from measured main-screen delivery. Recalibration keeps the room refresh rate and resolution. VFG defaults on for supported installations unless a preference was saved. |
| 169 | **Added Controller Studio.** Raw input and response readouts help set dead zones and sensitivity. Toggle grab lets Index users keep a preview without a continuous squeeze. Slots let users try a mapping before committing it. |
| 169 | **Added Recline mode.** Align the room to the current gaze after a two-second delay, fine-tune by 5° and save the angle. Also available in VR180 and 360° playback. |

### 23–24 Dec · Play 168–164 · Input and playback defaults

- **24 Dec · Play 168 · Fixed accidental remapping.** Previously, browsing bindings could capture unrelated input and hide the targeting rays. Both rays now stay available while tracked. A change requires **Save → Confirm save**. Cancelling leaves the active profile untouched.
- **Play 167 · Restored left-grip transport.** Grip plus the stick seeks. Grip plus D-pad handles time jumps and speed. Mapping Grab to the right shoulder swaps the conflicting YouTube scroll action. Undo restores the previous assignment.
- **23 Dec · Play 166 · Added controller-specific mapping.** Separated saved profiles and default recovery. Tested five input profiles in software. Physical headset coverage is narrower.
- **Play 165 · Changed normal VFG activation.** With the optional NVIDIA components installed, the normal mode generates frames below **25 effective fps**. Exactly 25 fps is idle. The separate 60 FPS target introduced later follows a different threshold.
- **Play 164 · Added playback speed at the end of the timeline.** The readout follows quarter-speed steps and leaves the scrolling title and tags clear.

### Installation checks for 207

Both editions were extracted without credentials and compared with their internal file manifests. The only payload file changed during repackaging was `START HERE.txt`. Local installation and verification passed for both editions, including the 45 dependency archives, OpenGL context, DirectML depth output and OpenXR runtime checks.

**Still limited.** The package checks don’t exercise physical controller tracking. An earlier Valve Index and GTX 1070 trial covered basic Stash and YouTube playback. Grip ergonomics and 3D video-wall performance were issues. Authenticated Stash servers remain unsupported. Keep authentication enabled and use the Full demo if necessary.

## Alpha 163

**22 December 2026 · Local builds 135 and 137–163**

### Play 163–154 · Native 3D edge reconstruction

The original complaint was a flickering outline where a moving subject crossed a high-contrast background. Increasing depth resolution alone made some scenes slower without reliably removing the flicker. The development sequence below records what changed and how it was checked.

| Play | What changed | What the test showed |
| --- | --- | --- |
| 163 | **Changed the default to Smooth edge** after an A/B comparison with the previous reconstruction. Kept Edge-aware available. | A porous white edge against water was inconclusive. The improvement was much easier to see on the moving diver in the headset. |
| 160–162 | **Changed how exposed areas are filled** by using the video image and stabilised depth when choosing edge samples. Used FrameLab to repeat the same passage with different settings. | Switching depth stabilisation alone produced little visible improvement in the first guided comparison. |
| 159 | **Compensated for small image movements** before reusing prior depth. Reuse requires a match in both the subject and depth. | Two short PC checks reduced measured moving-edge variation by 18% and 13% against Play 158. |
| 158 | **Added a load fallback to 1024 Auto.** Sustained load can reduce depth resolution during playback. Pausing restores full depth. | Addressed severe slowdown at the highest setting. Contrast edges still needed work. |
| 157 | **Added 1024×576 depth testing** and a same-frame comparison between two depth resolutions. | The larger depth map raised cost and could introduce more instability on some clips. |
| 155 | **Damped small depth changes** when Stable depth is selected. | Improved some motion, but hard outlines remained visible. |
| 154 | **Changed depth input sampling** to four colour samples per point, leaving the full-resolution viewing image intact. | Eight controlled PC pans showed about 22% less measured variation on average. This was a clip-specific result. |

### SteamVR, controls and startup

- **162 · Fixed startup with SteamVR already running.** Reuse a suitable virtual display. If the required display is missing, too small or unverifiable, use Native 3D for that session to avoid changing desktop geometry.
- **161 · Fixed Stash startup.** The screen preparation introduced in 160 had been skipped on the Stash launch path.
- **160 · Changed display cleanup.** Prepare the FlatVR display before SteamVR starts where possible and restore temporary display changes on exit. This followed reports that desktop clicks landed away from the ray.
- **158 · Restored seeking while menus are open.** Left grip plus stick or D-pad works with the main menu visible.
- **155 · Added an in-headset keyboard** for searches in the private browser.
- **153 · Improved FlatVR recovery** when the virtual display is disconnected at launch.
- **141 · Reduced abrupt tracking corrections.** A PC comparison at 176% zoom measured 28% less camera jerk over the same 243 samples. A separate higher-frequency tracking trial increased uncertain time from 0.29 to 0.54 seconds.
- **140 · Tested FlatVR startup in Demo Stash.** Later startup changes in 198 removed the need to launch it for ordinary 2D or Native 3D playback.

### Rooms and visibility

| Play | Change |
| --- | --- |
| 156–157 | **Boudoir** moved the main screen 34 cm up and 46 cm nearer to clear the ceiling and lower controls. **Underwater** revised the head and neck join, tail fins and overlapping scales. |
| 153 | Moved the Boudoir trolley and side table away from Tags and FPS. Moved swimmers farther out to keep them clear of the viewer and preview frame. |
| 149–152 | Added two swimmers on separate paths at different depths. Revised arm strokes, elbows, wrists, blinking, hair lag and facial geometry over successive builds. |
| 148 | **Fixed clipped text.** The open tag list and FPS panel now clear the floor in Horror and Boudoir. Checked six rows at different screen sizes. |
| 147 | **Reduced hidden-surface work** by drawing nearby surfaces earlier in Horror and Boudoir. Kept the same models and materials. |
| 145–146 | Reworked leaking pipes so a single drop detaches, accelerates and disturbs the liquid. Added head direction and height to scare triggers, moving nest jaws, room-specific sculpture stands and lighting. |
| 142–144 | Introduced Horror, its optional scare switch and the Boudoir gallery. Reworked the cistern creature’s eye with a raised cornea and moving lids. |
| 139 | Rebuilt the lunar rover and lander after the first headset review. |
| 137–138 | Rebuilt Moon and Underwater with terrain, shadows and adjustable light. In a 3036×3036 PC check, environment rendering alone took 0.61 ms per eye for Moon and 0.48 ms for Underwater. Neither room covered the test film in either eye. |

### Packaging and slow motion

- **Added HH Setup 163** to install and verify either edition and manage optional NVIDIA VFG and Visual Enhancer components.
- **PC test.** A 30 fps demo clip at 0.25× supplied 7.5 source frames/s. With NVIDIA VFG, two runs reached 30 stereo pairs/s after warm-up. The startup-inclusive average was about 18.7. VLC logged errors during both runs, although pause, seek and resume passed. The test stopped before SteamVR presentation.
- **Play 135 · Stash title controls.** Click a scrolling performer or tag to prepare a filter without replacing the room immediately. Added match-all and match-any selection. This was a local follow-up to the Play 134 package baseline.

## Alpha 136 R2

**21 December 2026 · Packaging baseline Play 134**

**Installer checks.** Added a graphics test to verification and checked both packages in Windows Sandbox. The verifier reported missing OpenGL support, a DirectML failure and missing SteamVR configuration as separate problems. A successful file check alone could previously give an incomplete picture of readiness.

### Play 134–114 · Stash in the room

| Play | Change |
| --- | --- |
| 134 | **Fixed a moving slider.** Resizing MainCube moved the control away from the pointer. The slider and menu now stay anchored throughout the drag. Added rating changes directly on the stars below the timeline. |
| 133 | **Fixed gaze selection** in YouTube Discovery and other controls that didn’t respond when the controllers were asleep. Restored dwell feedback. |
| 132 | Raised maximum zoom from 200% to 300%. The slider and controller shortcut use the same range. |
| 131 | **Kept the zoom overview visible** during tracking and stabilisation. A yellow rectangle shows the current crop. Added scrolling performer names and tags, five rating positions and Face Player in the player drawer. Replaced the Warp keep-network icon with a small play arrow. |
| 130 | Preserved the paused image on the video wall. |
| 129 | Made YouTube start muted and adjusted volume in five-point steps with the D-pad. |
| 128 | **Stopped rebuilding the entire wall** on layout changes. The current clip enters the wall. Expanding retains existing tiles and fills new positions. Shrinking keeps the leading clips. |
| 127 | **Fixed intersecting Warp filters.** Counts and preview stacks now respect all pinned performers and tags. Show in room applies the full result, even if only 12 clips are visible in the stack. |
| 126 | Removed duplicate transport controls from the main Player page. Grouped Sources and History, and added one-to-five star ratings with read-only handling. |
| 125 | **Reversed a preview-layout regression.** Forcing animated formations into a line had removed their motion and timing. Auto now adjusts size while preserving original paths, heights and speeds. Corrected Face Player on moving previews. |
| 124 | Moved 3D Setup and Sharpen into the player drawer. Moved Visual Enhancer into Picture. Separated shared settings from the room cards. |
| 123 | **Stopped pinned branches jumping to the top.** Kept the selected card in its slot, rotated representative images, animated scrolling and restored the correct gallery when switching libraries. |
| 122 | **Added two Warp playback actions.** Follow a clip to change the network or start it while retaining the current branch, filters and scroll position. Kept Warp interactive over the main menu. Set startup volume to zero. |
| 121 | Added a direct Warp shortcut and reset position. Moved stacks and connections clear of the main picture. Hid controller models during VR180 playback. |
| 120 | Fixed the draw order of expanded Warp previews against the FPS, tracking and zoom panels. Kept the same hit area for locked and unlocked states. |
| 119 | Added a draggable time slider to the five-second VR180 controls. Fixed clip activation with either trigger in Warp. |
| 118 | The black SteamVR waiting panel stopped appearing in the headset retest. Its underlying cause was not established. |
| 117 | Fixed timeline thumbnails to follow the selected wall tile. Hid the persistent VR180 menu and FPS strip, restored it for five seconds on Y and reduced the trigger menu. Corrected Warp preview playback speed. |
| 116 | Added animated Warp stacks for tags and performers, scrolling through large selections and pinning filters. Only a window of the results needs to be visible. |
| 115 | Made filename search the default in Stash. Added scrollable live suggestions and optional matching against additional metadata. |
| 114 | Reduced the wait for the first Stash clip while the room’s previews were loading. |

### Play 111–92 · Where the missing frames went

- **111 · Experiment.** At a requested 120 Hz, turning off both anti-aliasing and FlatVR frame generation moved room performance from 84.2 to 95.8 fps, while stereo changes fell from 60.8 to 45.5 per second. Both settings changed together, so this run couldn’t isolate either one.
- **105 · Changed screen privacy and shortcuts.** Replaced the Windows taskbar’s live playback preview with a neutral view. Added compact search and VR180 controls under the main screen.
- **103 · Restored wall controls.** Added direct grid-size changes and restored playlist and playback-speed actions. Repeated speed adjustments no longer require reopening the list.
- **102 · Fixed projection detection and recentering.** Corrected over-under 360° handling with and without black side bands. Recentring in Stash keeps the current search and filters. Added sortable duration, FPS, resolution and rating columns.
- **101 · Fixed stalled video after speed changes** where audio continued over a frozen picture. Recentring during YouTube playback now keeps the video and source. Corrected preview and menu layering in Discovery.
- **100 · Checked hardware decoding** on 4K60 playback and full-resolution 8K VR playback. Follow-up speed-switch and projection problems are recorded in 101–102.
- **99 · Added speed changes in 25-point steps** with left grip and D-pad. An early attempt to reduce zoomed Native 3D edge flicker was rejected in headset testing. The later reconstruction work is listed under Alpha 163.
- **98 · Fixed periodic logging stalls.** In seven Native 3D runs, all 70 frames that wrote the periodic status line exceeded 8.33 ms. The logger now formats the line in memory and writes it once. In 64 alternating PC comparisons, median write time fell from 10.80 to 0.07 ms and the output text matched in all 64 pairs. These are log-write timings.
- **97 · Changed preview scheduling** to account for new images reaching MainCube. With 150 animated previews, Native 3D following FlatVR went from 45.30 to 52.42 distinct images/s. Typical preview updates fell from 8.97 to 5.30/s. Room rate moved from 118.88 to 118.28 fps. A fresh Native 3D start reached 59.42 images/s. FlatVR showed no consistent gain.
- **94 · Isolated a session-order difference.** In four 4K60 headset runs, source uploads stayed near 60/s. Native 3D produced 59.0 new images/s after a fresh start and 51.1 after FlatVR. This motivated measuring the output stage separately from input uploads.
- **92–94 · Changed Discovery navigation.** Preserved previews when result lists grew, explained connections on focus, made recent steps clickable and restored the previous network when going back. Added timestamps to Last played.

### Play 91–76 · Search, queues and browsing

| Play | Change |
| --- | --- |
| 91 | **Fixed queue clearing.** Adding a clip to a cleared queue could bring back old entries. Moved queue inspection closer to the main player. |
| 89 | Added enlarged and grabbable previews directly in Stash search results, with background thumbnail loading. |
| 88 | Made wrist tags scrollable with either stick and added a view of selected tags. |
| 87 | Added the next-clip preview, hold-to-compare for the original picture, a full-frame zoom overview and readable scrolling metadata on a held Stash clip. |
| 85–86 | Fixed resume when reopening a clip from search. Added side-by-side Discovery branches and playback prioritisation under load. |
| 84 | Added saved searches, pinned topics, additional routes out of sparse Discovery branches and undo for queue and playlist edits. |
| 83 | Displayed the total tag count and the filtered count together. Fixed tag colours to follow the selected UI theme. Added microphone selection and level feedback. |
| 81–82 | **Experiment.** At 4K59.94 with 150 previews, enabling priority in Play 81 reduced typical preview cadence from 6.70 to 3.53/s. Play 82 narrowed the gap to 6.00 versus 5.84/s, without a clear improvement in returned stereo images. |
| 80 | Split the VR180 FPS readout into room rendering and video delivery. |
| 79 | Added prospective hit counts for additional tags and feedback when Stash confirms a play. |
| 78 | **Changed play-history rules.** Record once per opening after 30 seconds of actual playback, with Stash write access enabled. Pausing and seeking don’t advance the timer. Fixed Discovery searches inheriting unrelated terms from previous branches. Split player, source, wrist and main-menu code into smaller modules. |
| 76 | Separated browser shortcuts and navigation controls during the menu refactor. |

### Play 75–49 · Playback, browser and playlists

- **75** · Added scrolling with the hand pointing into the browser. Tested green-key and packed alpha masks in VR.
- **74** · Improved stabilisation after sudden camera movement. In a 241-frame PC comparison at 1.5× zoom, estimated residual movement fell from 1.48 to 0.92 pixels. This measured one passage using optical flow.
- **72–73** · Fixed browser clicks and navigation after pauses. Added switching between 2D and stereo in the browser, and individual detail and colour controls for Visual Enhancer.
- **70–71** · Separated alpha selection from VR projection, expanded the available mask controls, adjusted Sphere handle placement and improved hands-free input when controllers sleep.
- **68–69** · Added six editable playlists, a volume percentage bar and the browser in the room. Releasing a pan while stabilisation is active now sets a new reference point instead of disabling it.
- **67** · Added recently created sorting and a random starting clip for Stash. Addressed clips that opened at quarter speed without advancing.
- **66** · Added moving the preview sphere as a unit and travelling to its centre and back. Requested marker-image generation after creating a Stash marker.
- **65** · Fixed Play next replacing the active list. It now inserts at the front. Kept the playlist visible while grabbing a preview.
- **64** · Added grabbing the current video from the wrist, scrolling the narrow playlist and clearer topic labels in Discovery.
- **62–63** · Moved wall pinning onto the hovered tile, kept a small check on locked tiles and enlarged focused previews.
- **59–61** · Moved YouTube Discovery out of a list into connected groups of previews around MainCube. Added saving the current film directly to a playlist.
- **51–52** · Added timeline thumbnail previews, tile locking, A–B repeat, Cinema Focus, per-clip position memory and two room profiles.
- **49–50** · Reworked the player strip, timed timeline visibility, moved tags beside FPS and grouped zoom and tracking beside MainCube.

### Earlier development · November and December 2026

- **Play 45** · Integrated the home cinema rooms, zoom changes and video enhancement controls.
- **Play 39** · Decoupled sharpening from zoom. Added a 0–100 control with a saved level and a separate RTX video enhancement experiment.
- **Play 38** · Indexed VLC plugins during preparation to shorten first-picture delays. On two local test clips, startup changed from 27,939 to 184 ms and from 160 to 148 ms respectively. The long delay was specific to one cold start.
- **Plays 35–38** · Compared feature tracking with a learned point tracker, including controlled occlusions. Added reselection of a tracking point and delayed model loading until tracking was requested.
- **Plays 27–33** · Fixed grabbed-preview masking against menus, moved panning to grip, added frame-edge navigation, made Preview a permanent tab and separated decorative effects from formation movement.
- **11–13 Dec** · Integrated photo mosaics, YouTube playback and stereo previews. Stabilised Stash search and preview rendering before the new player and room work.
- **6–7 Dec** · Integrated the YouTube preview room and an attended demo, then revised playback controls.
- **27 Nov** · Moved browser shutdown off the render thread, prepared search results once per stereo frame and reused the wrist catalogue across both eyes. Separated preview decoding, photo rasterisation, source lifecycle and room media updates.
- **23–26 Nov** · Added interactive walls, swapping wall clips with room previews, YouTube browsing, photo viewing and mosaics. Kept test and approved launch targets separate.
- **22 Nov** · Added quick controls under MainCube, folder queues and stereo previews. Added retry handling for OpenXR session handover and cleanup of FlatVR instances started by the session.

## Alpha 1

**20 November 2026 · Initial public Windows alpha**

- Introduced browsing and watching a Stash library in SteamVR, with in-room video previews, a timeline, tag browsing and search.
- Included a Native 3D package, 2D playback and optional FlatVR integration.
- The initial installer downloaded and verified media and platform runtimes during setup.

[Back to the installation guide](README.md#installation) · [Headset testing and feedback](TESTING.md)
