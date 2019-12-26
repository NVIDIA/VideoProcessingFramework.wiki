## Build process is same both for Windows & Linux.
VPF relies on FFmpeg for bitstream demuxing, Video Codec SDK for multimedia features and CUDA for processing on GPU.\
Make sure you have latest supported video driver & CUDA SDK 10.1 installed on your machine.

### Build procedure under Windows in details:
1. Get latest Nvidia video driver and CUDA SDK 10.1

2. Download Zeranoe FFMpeg build from https://ffmpeg.zeranoe.com/builds/ \
Get Windows 64-bit builds for both Shared and Dev linkage. \
Unzip Dev package e. g. to C:\Install\ffmpeg-20191224-287620f-win64-dev\
Unzip Shared package e. g. to C:\Install\ffmpeg-20191224-287620f-win64-shared

3. Download Nvidia Video Codec SDK from https://developer.nvidia.com/nvidia-video-codec-sdk \
Unzip package e. g. to C:\Install\Video_Codec_SDK_9.1.23

4. Install Python for Windows. \
Recommended version is Python 3.7

5. Clone VPF into e. g. c:\GitHub\VideoProcessingFramework\
Then generate Visual Studio project with CMake: \
`cd c:\GitHub\VideoProcessingFramework\`\
`mkdir build`\
`cd build`\
`cmake .. -G"Visual Studio 15 2017 Win64" -DFFMPEG_DIR:PATH="C:/Install/ffmpeg-20191224-287620f-win64-dev" -DVIDEO_CODEC_SDK_DIR:PATH="C:/Install/Video_Codec_SDK_9.1.23" -DGENERATE_PYTHON_BINDINGS:BOOL="1" -DCMAKE_INSTALL_PREFIX:PATH="C:/GitHub/VideoProcessingFramework"`

6. Open Visual Studio project & build the INSTALL target

7. Add path to FFMpeg dlls from Shared package to PATH or copy them to install folder

8. Run one of the Samples to check that build is fine

