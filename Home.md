# Welcome to FastFlix!

If you are having any troubles or errors with FastFlix, please [open an issue](https://github.com/cdgriffith/FastFlix/issues)! 

Check the pages on the right side for additional information -> 

[Join us on discord](https://discord.gg/GUBFP6f) for discussions or bounding ideas around!

# Third-party software

* FFmpeg (required)
* NVEncC (optional Nvidia encoder)
* VCEEncC (optional AMD encoder)
* hdr10plus_parser (optional)

## FFmpeg

The FFmpeg themselves do not provide pre-built binaries. Instead you have to either build it yourself or rely on someone else's kind efforts to do said work for you. 

You can find static downloads for Mac and Linux linked on [FFmpeg's download page](https://ffmpeg.org/download.html).

### Windows

[BtbN's Windows FFmpeg builds](https://github.com/BtbN/FFmpeg-Builds/releases) is the most complete build that I currently recommend for Windows users. 

Other options: 
* [Windows FFmpeg (and more) auto builder](https://github.com/m-ab-s/media-autobuild_suite)
* [Windows cross compile FFmpeg (build on linux)](https://github.com/rdp/ffmpeg-windows-build-helpers)
* [FFmpeg compilation guide](https://trac.ffmpeg.org/wiki/CompilationGuide)

### Linux

[BtbN's Linux FFmeg builds](https://github.com/BtbN/FFmpeg-Builds/releases)

<details>
<summary>Custom Compile</summary>

As well as static binaries, you can compile it yourself to get the best compatibility with FastFlix. 

If you want `rav1e` support, first install `cargo` for rust. 

```
curl https://sh.rustup.rs -sSf | sh -y
```

Then install dependence and build ffmpeg using markus-perl's [excellent build script](https://github.com/markus-perl/ffmpeg-build-script). 

```
sudo apt install build-essential curl libzip-dev libtool git -y
git clone https://github.com/markus-perl/ffmpeg-build-script.git 
cd ffmpeg-build-script
./build-ffmpeg -b --enable-gpl-and-non-free --latest
``` 

Note: This repo currently mixes GPL and non-free together, so if you want support for x265/x264 you will also get options like `fdk-aac` and it becomes a non-redistributable build. You can use it yourself just fine, but cannot send it to other people / share it online. 

</details>


## Hardware encoders

FFmpeg has support for basic hardware encoding (FastFlix includes these for NVENC), however it does not support all options or HDR10. For the following external programs, you will have to download them separately, extract the files to a safe location, and link them in FastFlix settings (or add it's parent's folder to the PATH of your operating system).  

### NVEncC - Nvidia NVENC hardware encoder

[NVEncC](https://github.com/rigaya/NVEnc) by rigaya is an excellent encoder for using with your Nvidia graphics card. It supports HDR10 and even HDR10+! 

### VCEEncC - AMD VCE hardware encoder

[VCEEncC](https://github.com/rigaya/VCEEnc) by rigaya is an excellent encoder for using with your AMD graphics card that supports HDR10.


## HDR10+ parser

[hdr10plus_parser](https://github.com/quietvoid/hdr10plus_parser) by quietviod is a command line tool to extract HDR10+ metadata from video files. If it is on your path, you will be able to one click extract those files for re-encoding with via the UI. 


