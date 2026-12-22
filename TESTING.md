# First headset test · Alpha 163

[Download the Windows alpha and follow the installation steps](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/releases/tag/v0.1.0-alpha.163). This private test is for adults who have the archive password. Full includes 249 demo clips. Slim comes without a video library and connects to your own Stash server.

## Before your first launch

Follow the [installation guide](README.md#installation) for Full or Slim. In the extracted **Hulumhej Alpha** folder, run `Install HH.cmd` and wait for `HULUMHEJ_INSTALL_PASS`. Then run `Verify HH.cmd` and check for `HH_ALPHA_CHECK_PASS`. If you’re using your own Stash server, run `Configure HH.cmd` to set its URL before starting HH.

## Start with one clip

1. Check that SteamVR sees the headset and both controllers. Select SteamVR as the OpenXR runtime.
2. Run `Start HH.cmd` and leave its window open. With **Full**, choose **Demo Stash** or **My Stash**. **Slim** opens **My Stash** directly. For My Stash, use the code in `START HERE.txt`.
3. Point at a preview and pull the trigger. Try the other hand. Check whether each pointer lines up with its target.
4. Turn up the volume. It starts at zero. Pause, seek, resume and select another clip. Try returning to the same set of previews.
5. If playback stutters, compare a 1080p clip in 2D with 10–20 previews against your original settings. Note which change helped.

## Try Native 3D in Alpha 163

Choose a regular 2D clip with a moving subject against a bright background. Select **Native 3D** under MainCube and open **3D Setup → Edges**. Replay the same few seconds with **Smooth edge** (the default) and **Edge-aware**. Watch the outline of the moving subject. Let us know if you see flicker, halos or missing detail.

## What to report

A failed setup is useful feedback too. [Open a test report](https://github.com/mikkelstorkholm-ux/hulumhej-pcvr-alpha/issues/new?template=alpha-feedback.md) with your headset, controllers, GPU and the first step that behaved unexpectedly. If everything worked, a short confirmation helps identify working combinations.

`Verify HH.cmd` checks the PC setup. It cannot confirm what happens inside the headset. After the test you can run `Compatibility Report.cmd` locally and copy the relevant hardware details.

GitHub issues are public. Leave out passwords, private addresses, file paths, titles, images, logs and the contents of your `User` folder. Never share a configured installation.

[Back to Hurlumhej](README.md)
