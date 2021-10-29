### Basic idea
VPF provides Python bindings to HW-accelerated video processing features such as decoding / encoding and some CUDA-accelerated features like color conversion.\
How do you know your Python video processing program shows optimal performance of not? By using performance profiling and measurement tools.\
You may think of VPF as just another CUDA and Video Codec SDK C++ library, so all existing CUDA tools apply to VPF as well.

### nvidia-smi
Small yet extremely useful CLI tool which shows a whole lot of information such as Nvdec / Nvenc / CUDA cores load level, GPU clocks and many more. Run this utility in parallel with your program to see what HW components are used.

Let's run it to get information about the HW, CUDA version and many more:
![`nvidia-smi` CLI utility output](https://user-images.githubusercontent.com/45193474/139242140-fa87b491-0f9a-45a4-89af-044f6761684c.png)

Below is example of `SampleDemuxDecode.py` which utilizes Nvdec for 1080p H.264 video decoding and CUDA cores for NV12 -> YUV420 color converson:

![`nvidia-smi dmon` CLI utility launched in parallel with SampleDemuxDecode.py](https://user-images.githubusercontent.com/45193474/139241402-3fbd0fef-232e-4118-af0e-03a65b7b1872.png)

_What do these numbers mean?_

Both Nvdec and CUDA cores aren't maxed out, their usage is between 15% and 23%. Hence something slows down the program.\
Usual reasons are:
* Network or disk IO speed
* Memory copies between RAM and vRAM
* CPU-accelerated code which takes long time to run

Let's check what's happening in our `SampleDemuxDecode.py` code:
```python
    while True:
        # Demuxer has sync design, it returns packet every time it's called.
        # If demuxer can't return packet it usually means EOF.
        if not nvDmx.DemuxSinglePacket(packet):
            break


        # Decoder is async by design.
        # As it consumes packets from demuxer one at a time it may not return
        # decoded surface every time the decoding function is called.
        surface_nv12 = nvDec.DecodeSurfaceFromPacket(packet)
        if not surface_nv12.Empty():
            surface_yuv420 = nvCvt.Execute(surface_nv12, cc_ctx)
            if surface_yuv420.Empty():
                break
            if not nvDwn.DownloadSingleSurface(surface_yuv420, rawFrame):
                break
            bits = bytearray(rawFrame)
            decFile.write(bits)
```
We can easily see that decoded surfaces are copied from vRAM to RAM and later saved on disk.
Let's comment out portion of the code which dumps the frames to disk and see the `nvidia-smi dmon` output again:
```python
            #bits = bytearray(rawFrame)
            #decFile.write(bits)
```

![`nvidia-smi dmon` output after frames aren no longer stored on disk](https://user-images.githubusercontent.com/45193474/139243424-648946eb-ec77-4f57-857a-e795d301cf01.png)

One can easily notice the performance improvement. Now let's remove a copy between RAM and vRAM which is done here:
```python
            #if not nvDwn.DownloadSingleSurface(surface_yuv420, rawFrame):
            #    break
```

And repeat analysis one more time:

![`nvidia-smi dmon` output after DtoH memcpy is eliminated](https://user-images.githubusercontent.com/45193474/139244275-50dfaca2-9eb0-40b5-991c-274643aec4db.png)

We see a decline in CUDA cores load and slightly more stable Nvdec usage which is stable at 33%. It doesn't go any higher than this simply because our Quadro RTX 3000 GPU has 3 Nvdec units, hence a single video stream can only occupy 1/3 of it's decoding capacity which is ~33%.

Now our modified `SampleDemuxDecode.py` script is clearly limited by Nvdec performance and can't be further optimized.
### Nsight Systems

Nsight Systems is an application profiler utility which is shipped alongside CUDA SDK. It supports both GUI and CLI mode.
Because Python interpreter is an application itself, it loads `PyNvCodec` module the similar way other applications load shared libraries.

VPF supports Nvidia NVTX library which allows to add custom markers seen at application timeline within Nsight Systems. To enable this, opt-in `USE_NVTX` option when configurin VPF with CMake.

See below how to collect timeline for `SampleDemuxDecode.py`:\
Make sure you opt-in "Collect CUDA trace" and "Collect NVTX trace" options.
![Setting up Nsight Systems for SampleDemuxDecode.py profiling](https://user-images.githubusercontent.com/45193474/139416711-7b9f3a5a-e671-475e-a2c8-b8a2223aa1ba.png)

As you're done collecting profiling samples, you can see the application timeline:

![Application timeline](https://user-images.githubusercontent.com/45193474/139426977-4aa8bc5d-dbed-40e5-9b05-739182a6a1ce.png)

All VPF `Task`s are encapsulated in NVTX markers, so you can inspect each and every task.\
Let's take a closer look:
![Nsight Systems application timeline - closeup](https://user-images.githubusercontent.com/45193474/139436566-323c2ae7-f1ea-4048-aa55-b4fd9d56705d.png)

You can see fragment of timeline which shows frame demux, decode, NV12 > YUV420 color conversion and DtoH CUDA memcpy.\
Please note that demuxing is done completely on CPU yet it's shown in application timeline. Same way you can add or modify any of NVTX markers, e. g. add frame PoC to the marker name to measure the latency between frame being submitted to decoder and moment it's ready for display.