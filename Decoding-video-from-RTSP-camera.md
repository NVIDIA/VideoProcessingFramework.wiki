If you struggle to get video frames from RTSP camera with built-in demuxer you may try to use external one.\
VPF is written in such a way that `PyNvDecoder` may accepts Annex.B elementary bitstream video data.

Below is the code snippet which illustrates how to use `python-ffmpeg` module in conjunction with VPF:
```python
import ffmpeg
import subprocess

import numpy as np
import PyNvCodec as nvc

args = (ffmpeg
    .input('big_buck_bunny_1080p_h264.mov')
    .output('pipe:', vcodec='copy', **{'bsf:v': 'h264_mp4toannexb'}, format='h264')
    .compile())

proc = subprocess.Popen(args, stdout=subprocess.PIPE)

nvdec = nvc.PyNvDecoder(int(1920), int(1080), nvc.PixelFormat.NV12, 
                        nvc.CudaVideoCodec.H264, 0)

raw_frame = np.ndarray(shape=(0), dtype=np.uint8)

with open('out.nv12', 'wb') as dec_file:
    while True:
        # Read 4Kb of data as this is most common mem page size
        bits = proc.stdout.read(4096)
        if not len(bits):
            break

        # Decode
        enc_packet = np.frombuffer(buffer=bits, dtype=np.uint8)
        if nvdec.DecodeFrameFromPacket(raw_frame, enc_packet):
            bits = bytearray(raw_frame)
            dec_file.write(bits)
            dec_file.flush()

    # Now we flush decoder to emtpy decoded frames queue.
    while True:
        if nvdec.FlushSingleFrame(raw_frame):
            bits = bytearray(raw_frame)
            dec_file.write(bits)
        else:
            break
```

Same principle applies to gstreamer demuxer (code snippet made by Phillipp Schmidt):
```bash
gst-launch-1.0 rtspsrc location="rtsp://xxx:xxx@xxx.xx.xx.xx:31055/axis-media/media.amp" protocols=tcp ! queue ! "application/x-rtp,media=video" ! rtph264depay ! h264parse ! video/x-h264, stream-format="byte-stream" ! filesink location=/dev/stdout | python GPUPipeTest.py
```
GPUPipeTest.py:
```python
import numpy as np
import PyNvCodec as nvc

import sys

nvdec = nvc.PyNvDecoder(int(1920), int(1080), nvc.PixelFormat.NV12, 
                        nvc.CudaVideoCodec.H264, 0)

raw_frame = np.ndarray(shape=(0), dtype=np.uint8)

with open('out.nv12', 'wb') as dec_file:
    while True:
        # Read 4Kb of data as this is most common mem page size
        bits = sys.stdin.buffer.read(4096)
        if not len(bits):
            break
        
        print("MEMPAGE IN")
        
        # Decode
        enc_packet = np.frombuffer(buffer=bits, dtype=np.uint8)
        if nvdec.DecodeFrameFromPacket(raw_frame, enc_packet):
            bits = bytearray(raw_frame)
            dec_file.write(bits)
            dec_file.flush()
```