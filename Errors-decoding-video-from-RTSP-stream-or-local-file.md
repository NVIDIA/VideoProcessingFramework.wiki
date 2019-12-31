If you're facing issues while decoding video from local file or rtsp stream with source code like this:

```
import PyNvCodec as nvc
encFile = "rtsp://user:pass@hostname/Path/To/Video/"
decFile = open("output.nv12", "wb")
nvDec = nvc.PyNvDecoder(encFile, 0)

while True:
    rawFrame = nvDec.DecodeSingleFrame()
    if not (rawFrame.size):
        break

    frameByteArray = bytearray(rawFrame)
    decFile.write(frameByteArray)
```
With error message like below:

```
Decoding on GPU 0
rtsp://user:pass@hostname/Path/To/Video/
[-----] General error -1330794744 at line 178 in file /VideoProcessingFramework/PyNvCodec/TC/src/FFmpegDemuxer.cpp
[-----] No AVFormatContext provided.
Traceback (most recent call last):
  File "vpf_test.py", line 7, in <module>
    nvDec = nvc.PyNvDecoder(encFile, 0)
RuntimeError: CUDA error: CUDA_ERROR_INVALID_SOURCE
```
This is most probably caused by FFMpeg version mismatch. \
Please make sure that you've compiled VPF with the same libraries version that are loaded by VPF at runtime. \
This often happens under Linux as user may have ffmpeg library installed at default locations. \
VPF uses `find_library` to locate ffmpeg which searches in default path first and then in user-provided location.