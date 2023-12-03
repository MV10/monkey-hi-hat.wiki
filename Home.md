## Introduction

The wiki explains how to use monkey-hi-hat, but also how to set up your system correctly.

Other than a source of music, there are only three requirements to use monkey-hi-hat on Windows: .NET 8.0, the OpenAL drivers, and an audio-loopback driver. However, monkey-hi-hat is designed for interactive control from a remote device, so if you run it full-screen, you may also want ssh remote-terminal support, or the dedicated [monkey-droid](https://github.com/MV10/monkey-droid) GUI (for Windows or Android devices). 

I support Linux in the sense that I know monkey-hi-hat v1 worked on my Raspberry Pi 4B (32-bit Debian 11 Bullseye), although I have dropped support for 32-bit and OpenGL earlier than the full 4.6 API, so as of v2 the Raspberry Pi is no longer supported. The source should still compile and work on Linux but there was a bug in one of the libraries I use. As of version 3.1.0 I will be testing Linux x64 and assuming everything works, I'll add a Linux build to the release page. In terms of setup, although Linux technically has fewer requirements (OpenAL is already available, and audio-loopback is supported by default), as usual, getting everything working requires a lot more effort.

The Quick-Start guides will explain all of this for Windows 10 and Windows 11, and for the Raspberry Pi (which probably also applies to other Linux distros / hardware, I will make updates as time permits).

If you're interested in the technical underpinnings, there is some information in the [eyecandy wiki](https://github.com/MV10/eyecandy/wiki), which is the library that powers monkey-hi-hat. But at this point, most of the information is here (and in fact, developers interested in eyecandy are directed to this wiki to get their system set up right).

## Running for the First Time

The _Quick Start_ wiki pages have some mandatory and some optional items. After you've completed the mandatory basics and you've pointed the configuration at your directory of visualizer content (see the _App Configuration_ wiki topic), you should be able to run the program. The _Commands and Keys_ topic shows you all of the command-line options, but that can be overwhelming at first. Here's a quick step-by-step (which assumes you are also using the visualizer and FX content from Volt's Laboratory):

* On Linux, launch your desktop environment if it isn't already running
* Open a console window and `cd` to the application directory
* Execute the `mhh` program
* You should see a spinning swirly ball thing -- this is the "idle" shader built into the program:

![image](https://github.com/MV10/monkey-hi-hat/assets/794270/780ab053-8ee3-432c-b2e0-9d8f5322627a)

If your program is running full-screen, press the <kbd>Spacebar</kbd> to switch to windowed mode. The program hides the mouse pointer by default, but the graphical output (not the terminal) must have focus for this to work. You can alter the startup mode in the configuration file. Alternately, instead of launching from a console window, you could make a desktop shortcut to the mhh application and double-click that to launch it. (Under Windows, this will also create a console window. Under most Linux X11 desktop implementations, the console window will probably be hidden.)

Now let's verify you can load the visualizer files from Volt's Laboratory. 

With the idle shader still running:

* Open another console window and `cd` to the application directory again
* Execute the `mhh` program again -- it will notice the program is already running and show you command help
* Execute the command-line `mhh --load warp_speed` ... you should see a "flying through space" visualization start
* Try applying an FX, execute the command-line `mhh --load warp_speed rainbow_borders` for a more colorful version
* Finally, start some music and try the playlist command: `mhh --playlist variety`

If any of these fail to load, check the console window for error messages. If you have problems, feel free to open an issue and ask for help.

## Hardware Notes

Generally speaking, I probably won't pay much attention to problems with Intel GPUs, particularly laptop-level integrated GPUs. Simply put, Intel's drivers are so buggy they're nearly worthless. This may be a non-issue, because many of them can't handle OpenGL API level 4.6. Sad but true. My own laptop, a relatively-new and otherwise excellent Dell XPS13, can barely chug through some of the more basic shaders at just 1920 x 1080. 

On the other hand, my "living room" mini-PC, which is mainly where we use this program, has no problem running most of these at full 2K (which my amp then upscales to 4K). That machine is a Minisforum UM790 Pro, which has an AMD Radeon 780M laptop-class GPU.

In short, NVIDIA and AMD GPUs are strongly recommended. If you're having problems, please update your GPU driver before submitting a bug report.
