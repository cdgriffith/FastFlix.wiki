# Welcome to FastFlix!

If you are having any troubles or errors with FastFlix, please [open an issue](https://github.com/cdgriffith/FastFlix/issues)! 

Check the pages on the right side for additional information -> 

[Join us on discord](https://discord.gg/GUBFP6f) for discussions or bounding ideas around!

# Third-party software

* FFmpeg (required)
* NVEncC (optional Nvidia encoder)
* VCEEncC (optional AMD encoder)
* hdr10plus_parser (optional)
* mkvpropedit (optional)

## FFmpeg

The FFmpeg themselves do not provide pre-built binaries. Instead you have to either build it yourself or rely on someone else's kind efforts to do said work for you. 

[BtbN's Windows FFmpeg builds](https://github.com/BtbN/FFmpeg-Builds) is the most complete build that I currently recommend for Windows users. You can find static downloads for Mac and Linux linked on [FFmpeg's download page](https://ffmpeg.org/download.html).

Other options: 
* [Windows FFmpeg (and more) auto builder](https://github.com/m-ab-s/media-autobuild_suite)
* [Windows cross compile FFmpeg (build on linux)](https://github.com/rdp/ffmpeg-windows-build-helpers)
* [FFmpeg compilation guide](https://trac.ffmpeg.org/wiki/CompilationGuide)


## NVEncC - Nvidia NVENC hardware encoder

[NVEncC](https://github.com/rigaya/NVEnc) by rigaya is an excellent encoder for using with your Nvidia graphics card. It supports HDR10 and even HDR10+! 

You will have to download it, extract it, and link it in FastFlix settings (or add it's parent's folder to the PATH of your operating system). 


## VCEEncC- AMD VCE hardware encoder

[VCEEncC](https://github.com/rigaya/VCEEnc) by rigaya is an excellent encoder for using with your AMDgraphics card that supports HDR10.

You will have to download it, extract it, and link it in FastFlix settings (or add it's parent's folder to the PATH of your operating system). 

## HDR10+ parser

[hdr10plus_parser](https://github.com/quietvoid/hdr10plus_parser) by quietviod is a command line tool to extract HDR10+ metadata from video files. If it is on your path, you will be able to one click extract those files for re-encoding with via the UI. 


## mkvpropedit

mvpropedit is a program provided with [MKVToolNix](https://mkvtoolnix.download/downloads.html) that allows for fixing subtitle disposition (FFmpeg sets first subtitle track as default no matter what) 


