# Third-party components

## Alpha 136 R2

Full includes [Stash v0.31.1](https://github.com/stashapp/stash/tree/v0.31.1) for the local demo. The archive includes the sources and credits for the sample clips in `Demo/CREDITS.md` and `Demo/manifest.json`. Both editions include component notices in `Engine/THIRD-PARTY-NOTICES.md` and `Engine/licenses`.

Native 3D uses an ONNX conversion of [ZipDepth](https://github.com/fabiotosi92/ZipDepth/tree/91f3fd21e131641f51e8d35736d1958350180e3a) by Fabio Tosi. See `Engine/licenses/ZipDepth-LICENSE.txt` in the package. SteamVR and the optional FlatVR integration require separate installations.

See the [website credits](https://hurlumhej-vr.web.app/#credits) for the public demos.

## Alpha 1

Hulumhej connects to your own installation of Stash. SteamVR and FlatVR are installed separately through Steam.

- `Install HH.cmd` downloads original Windows archives from [FFmpeg Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds), [VideoLAN](https://download.videolan.org/videolan/vlc/3.0.24/), and [MSYS2](https://www.msys2.org/license/). Exact versions and checksums are in `deps-manifest.json`. Installed library notices are under `licenses/`.
- The Native 3D runtime contains [Python 3.12](https://www.python.org/psf/license/), [NumPy 2.3.5](https://github.com/numpy/numpy/tree/v2.3.5), [ONNX Runtime DirectML 1.24.4](https://pypi.org/project/onnxruntime-directml/1.24.4/) and Microsoft Visual C++ runtime files. Python and NumPy notices are in `depth-python/`. The ONNX Runtime notices are in `licenses/`.
- Native 3D uses [Depth Anything V2 Small](https://github.com/DepthAnything/Depth-Anything-V2), by the Depth Anything authors, under the Apache License 2.0. The [ONNX export](https://huggingface.co/onnx-community/depth-anything-v2-small) is pinned to revision `4472b7362082ad9968fee890ca0f1e5aca36b93d`.
- The six geometric sculptures in this package were created for the Hulumhej demo. The separate video credits identify its nature and space footage.
