# Third-party components

Tiziane has its own license ([LICENSE.md](LICENSE.md)). It uses the components below, which belong to their authors and keep their licenses. Full texts are in the `licenses` folder and next to each part.

## Separate programs

Tiziane does not include these programs. The setup downloads them unchanged from their authors, and Tiziane only opens them with commands. You can replace them with another copy in the `third_party` folder.

| Program | Used for | License | Source code |
| --- | --- | --- | --- |
| [FFmpeg](https://ffmpeg.org) | Reading and writing video | [GPL 3](licenses/GPL-3.0.txt) | Windows: [version 8.1.2](https://ffmpeg.org/releases/ffmpeg-8.1.2.tar.xz) in the [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) build. Mac: [version 9.1](https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz) in the [conda-forge](https://github.com/conda-forge/ffmpeg-feedstock) build |
| [Gyroflow 1.7.1](https://github.com/gyroflow/gyroflow) | Gyroscope stabilization | [GPL 3](licenses/GPL-3.0.txt), with its own exception | [Version 1.7.1](https://github.com/gyroflow/gyroflow/tree/v1.7.1) |
| [ExifTool 13.69](https://exiftool.org) | Reading the notes of each camera | Artistic or GPL | [Windows](https://github.com/photostructure/exiftool-vendored.exe) and [Mac](https://github.com/photostructure/exiftool-vendored.pl) packages |
| [micromamba](https://github.com/mamba-org/mamba) | Downloading Python and FFmpeg on Mac, only during the setup | BSD 3 | Its page |

## Qt

The window uses [Qt for Python](https://doc.qt.io/qtforpython-6/) (PySide6-Essentials and shiboken6) under the [LGPL 3](licenses/LGPL-3.0.txt), which adds permissions to the [GPL 3](licenses/GPL-3.0.txt). The setup downloads it unchanged, as separate libraries in `.venv`. You can replace it with another compatible version, and Tiziane does not prevent it. The source code of each version is at [download.qt.io](https://download.qt.io/official_releases/QtForPython/pyside6/) and that of Qt at [download.qt.io/official_releases/qt](https://download.qt.io/official_releases/qt/).

## Models and code inside Tiziane

| Component | Used for | License |
| --- | --- | --- |
| [Practical-RIFE 4.25](https://github.com/hzwer/Practical-RIFE) | Motion, slow motion and smoothness | [MIT](src/tiziane/vendor/rife/LICENSE). Adapted code. The model is downloaded |
| [SEA-RAFT S](https://github.com/princeton-vl/SEA-RAFT) | Slow motion of what moves fast | [BSD 3](src/tiziane/vendor/searaft/LICENSE), code and [model](https://huggingface.co/MemorySlices/Tartan-C-T-TSKH-spring540x960-S). Adapted code. The model is downloaded |
| [PULSE](https://huggingface.co/Phips/PULSE) | Enlarging | [MIT](src/tiziane/vendor/pulse/LICENSE). Adapted code and model |
| [DeepFilterNet 3](https://github.com/Rikorose/DeepFilterNet) | Cleaning the voice | [MIT](src/tiziane/vendor/deepfilternet/LICENSE), which the author lets you choose instead of Apache 2.0. Adapted code and model |
| [Real-ESRGAN x2plus](https://github.com/xinntao/Real-ESRGAN) | Extra sharpness when enlarging | [BSD 3](src/tiziane/vendor/realesrgan/LICENSE), with the network of [BasicSR](https://github.com/XPixelGroup/BasicSR) under [Apache 2.0](src/tiziane/vendor/realesrgan/LICENSE-BasicSR). Adapted code. The model is downloaded |
| [YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) | Finding the skin in the reference picture of a look | [MIT](src/tiziane/models/face/LICENSE) |
| [AMD FidelityFX CAS](https://github.com/GPUOpen-Effects/FidelityFX-CAS) | Adaptive sharpening | [MIT](licenses/AMD-FidelityFX-CAS.txt). Adapted formula |
| [ACES](https://github.com/ampas/aces-input-and-colorspaces), from the Academy of Motion Picture Arts and Sciences | Compressing colors out of range, and some camera curves | [Apache 2.0](licenses/Apache-2.0.txt). Adapted formulas |
| [Lucide](https://lucide.dev) | Icons of the window | [ISC and MIT](src/tiziane/ui/art/icons/LICENSE.txt) |
| [Hanken Grotesk](https://github.com/marcologous/hanken-grotesk) | Typeface of the window | [OFL 1.1](src/tiziane/ui/art/HankenGrotesk-OFL.txt) |

## Libraries and data that the setup downloads

Each one keeps its notices in its own folder, inside `.venv` or `third_party`.

| Component | License |
| --- | --- |
| [Python 3.11](https://www.python.org) | PSF |
| [PyTorch](https://github.com/pytorch/pytorch) | BSD 3 |
| [OpenCV](https://opencv.org) | Apache 2.0 |
| [NumPy](https://numpy.org), [SciPy](https://scipy.org), [colour-science](https://github.com/colour-science/colour) and [coremltools](https://github.com/apple/coremltools) | BSD 3 |
| [Pillow](https://python-pillow.org) | MIT-CMU |
| [huggingface_hub](https://github.com/huggingface/huggingface_hub) | Apache 2.0 |
| [lensfun](https://lensfun.github.io) lens profiles | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Used unchanged |
| NVIDIA CUDA, which PyTorch brings for NVIDIA cards | NVIDIA's own license |
| Microsoft Visual C++ runtime, which PyTorch needs on Windows | Microsoft's own license |

The other camera curves come from colour-science and from the documents of each maker. The D-Log2 and D-Gamut2 constants are the ones DJI publishes in its official ACES DCTL.

The picture of the empty window comes from [Sparks](https://opencontent.netflix.com), © Netflix, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was cropped and graded. Netflix does not endorse Tiziane.
