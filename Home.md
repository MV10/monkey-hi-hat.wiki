## Introduction

The wiki explains how to use monkey-hi-hat, but also how to set up your system correctly.

As of version 4.0.0, the install program should handle _all_ major setup requirements. All you need to do is provide the music! 

After installation, you may want to glance at the [Post-Installation](https://github.com/MV10/monkey-hi-hat/wiki/Post%E2%80%90Install%E2%80%90Instructions) wiki notes.

Even though the installer should get you running, Monkey Hi Hat is designed for interactive control from a remote device, so if you run it full-screen, you may also want to use the dedicated [Monkey Droid](https://github.com/MV10/monkey-droid) GUI for Windows or Android devices. More advanced users can also use SSH terminal commands to control the device running the program.

64-bit Linux support is in testing. Currently Linux isn't supported, but Linux builds do run, I just haven't finished figuring out all the audio-related details. The earliest version supported the 32-bit Raspberry Pi 4B (including audio support), but the Broadcom GPU doesn't have enough throughput, and later versions needed newer OpenGL versions than the Pi supports.

The Quick-Start guides will explain all of this for Windows 10 and Windows 11. The Linux Quick-Start was focused on the obsolete Raspberry Pi support, so that content has been moved to the [Archived Content](https://github.com/MV10/monkey-hi-hat/wiki/12.-Changelog#archived-content) section of the Changelog wiki page.

If you're interested in the technical underpinnings, there is some information in the [eyecandy wiki](https://github.com/MV10/eyecandy/wiki), which is the library that powers Monkey Hi Hat. But at this point, most of the information is here (and in fact, developers interested in eyecandy are directed to this wiki for various aspects of setup and usage).

## Running for the First Time

The _Quick Start_ wiki pages have some mandatory and some optional items. After you've completed the mandatory basics and you've pointed the configuration at your directory of visualizer content (the installer will do this, but see the _App Configuration_ wiki topic for details), you should be able to run the program. The _Commands and Keys_ topic shows you all of the command-line options, but that can be overwhelming at first. Here's a quick step-by-step for Windows users. This assumes you are also using the visualizer and FX content from Volt's Laboratory, which is installed automatically.

* Launch the program with the _Monkey Hi Hat_ icon on the Desktop or from your Start Menu
* You should see a spinning swirly ball thing -- this is the "idle" shader built into the program:

![image](https://github.com/MV10/monkey-hi-hat/assets/794270/780ab053-8ee3-432c-b2e0-9d8f5322627a)

If your program is running full-screen, press the <kbd>Spacebar</kbd> to switch to windowed mode. The program hides the mouse pointer by default, but the graphical output (not the terminal) must have focus for this to work. Now let's verify you can load the visualizer files from Volt's Laboratory. 

With the idle shader still running:

* Launch a console window with the _Monkey Hi Hat Console_ icon on the Desktop or from your Start Menu
* The console window automatically starts by displaying the help info (like running `mhh --help`)
* Execute the command `mhh --load warp_speed` ... you should see a "flying through space" visualization start
* Try applying an FX, execute the command `mhh --load warp_speed rainbow_borders` for a more colorful version
* Finally, start some music and try the playlist command: `mhh --playlist variety`

If any of these fail to load, check the console window for error messages. 

If you have problems, please open an [issue](https://github.com/MV10/monkey-hi-hat/issues) and ask for help.

## Hardware Notes

Generally speaking, I probably won't pay much attention to problems with Intel GPUs, particularly laptop-level integrated GPUs. Simply put, Intel's drivers are so buggy they're nearly worthless. This may be a non-issue, because many of them can't handle the required OpenGL API level 4.5. Sad but true. My own laptop, a relatively-new and otherwise excellent Dell XPS13, can barely chug through some of the more basic shaders at just 1920 x 1080. 

On the other hand, my "living room" mini-PC, which is mainly where we use this program, has no problem running most of these at full 2K (which my amp then upscales to 4K). That machine is a Minisforum UM790 Pro, which has an AMD Radeon 780M laptop-class GPU.

In short, NVIDIA and AMD GPUs are strongly recommended. If you're having problems, please update your GPU driver before submitting a bug report.
