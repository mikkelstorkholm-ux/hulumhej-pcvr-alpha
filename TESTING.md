# First headset test · Alpha 207

[Download the Windows alpha and follow the installation steps](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.207). This free open alpha is for adults (18+). Both editions contain an adult sculpture gallery. Full includes 249 demo clips. Slim comes without a video library and connects to your own Stash server.

> **Using your own Stash? Enter `xxx` (three lowercase x’s).**  
> Choose **My Stash** and enter the code in the Hurlumhej PC window. **Demo Stash** opens without a code.

## Before your first launch

[Download HH-Setup-207.exe](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/download/v0.1.0-alpha.207/HH-Setup-207.exe) separately. Close HH and its launcher. Use **Browse** to choose your extracted **Hulumhej Alpha** folder and click **Install and verify**. A new copy runs `Install HH.cmd` first. An existing installation skips that step. Both run `Verify HH.cmd`. Check for `HH_ALPHA_CHECK_PASS` before starting HH. See the [installation guide](README.md#installation) for the manual route, **Configure My Stash** and optional GPU effects.

## Start with one clip

1. Check that SteamVR sees the headset and both controllers. Select SteamVR as the OpenXR runtime.
2. Run `Start HH.cmd` and leave its window open. With **Full**, choose **Demo Stash** or **My Stash**. **Slim** opens **My Stash** directly. For **My Stash**, type **`xxx`** (three lowercase x’s) in the PC window.
3. Point at a preview and pull the trigger. Try the other hand. Check whether each pointer lines up with its target.
4. Turn up the volume. It starts at zero. Pause, seek, resume and select another clip. Try returning to the same set of previews.
5. If playback stutters, compare a 1080p clip in 2D with 10–20 previews against your original settings. Note which change helped.

## Try Native 3D in Alpha 207

Choose a regular 2D clip with a moving subject against a bright background. Select **Native 3D** under MainCube and open **3D Setup → Edges**. Replay the same few seconds with **Smooth edge** (the default) and **Edge-aware**. Watch the outline of the moving subject. Let us know if you see flicker, halos or missing detail.

## If you installed an optional effect

- For **NVIDIA VFG**, open **Native 3D → 3D Setup → Motion**. Compare the same 30 fps clip at 0.25× with VFG off and on. If the switch says **Frame generation 2×**, HH is using its own interpolation.
- For **Visual Enhancer**, open **Picture** and compare the same 720p or 1080p 2D clip with **DLSS 5 · Visual Enhancer** off and on.

## What to report

A failed setup is useful feedback too. [Open a test report](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/issues/new?template=alpha-feedback.md) with your headset, controllers, GPU and the first step that behaved unexpectedly. If everything worked, a short confirmation helps identify working combinations.

`Verify HH.cmd` checks the PC setup. It cannot confirm what happens inside the headset. After the test you can run `Compatibility Report.cmd` locally and copy the relevant hardware details.

GitHub issues are public. Leave out passwords, private addresses, file paths, titles, images, logs and the contents of your `User` folder. Never share a configured installation.

[Back to Hurlumhej](README.md)
