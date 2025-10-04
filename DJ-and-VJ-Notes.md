## New for Version 5.0.0
The features described on this page apply to version 5.0.0 and later.

## Line-Level Audio
Rather than relying on playback (and volume level), as is normally done for at-home use, the program supports any audio capture source on the computer -- the line-in or microphone jack, for example. When properly configured, the input does not have to be "audible" on the PC. Under the windows sound API (WASAPI), a device will not be "known" until it is actually used. After that it will be remembered even if it is not connected, so for this to work you should plug something into line-in at least once.

You will need to know the "Friendly Name" of the device, which goes into the configuration file as the `CaptureDeviceName` in the `[windows]` section.

A utility is available to list all of the sources. The program uses a library called eyecandy for audio-processing. That repository's [Releases](https://github.com/MV10/eyecandy/releases) page has two files available, `demo.exe` and `demo.dll`. Download those and copy them to the install directory, which is normally `C:\Program Files\mhh`.

Open a terminal window (type `cmd` into the Start Menu), go to the program directory (type `cd \program files\mhh`), and run `demo info`. You will see output similar to this:

```
WASAPI Device Information (excluding "Not Present" devices)
---------------------------------------------------------------

Playback devices:
  Digital Audio (S/PDIF) (Realtek(R) Audio) (Disabled)
  CABLE Input (VB-Audio Virtual Cable) (Disabled)
  DELL U4323QE (NVIDIA High Definition Audio) (Active)

Capture devices:
  Line In (Realtek(R) Audio) (Unplugged)
  CABLE Output (VB-Audio Virtual Cable) (Disabled)
  Microphone (Realtek(R) Audio) (Active)

Default devices:
  Playback: DELL U4323QE (NVIDIA High Definition Audio)
  Capture:  Microphone (Realtek(R) Audio)
```

Notice the `Microphone` capture device is marked `(Active)`. To respond to audio from that, modify the `CaptureDeviceName` setting in your configuration file (typically `mhh.conf` in the application directory).

> The device name must match _exactly_ or it will not be found.

```
[windows]
LoopbackApi=WindowsInternal
CaptureDeviceName=Microphone (Realtek(R) Audio)
```


## Spout Output Support
Spout output to other applications on the same PC is easy to enable. The Spout name is always _Monkey Hi Hat_. Simply change the `SpoutSender` setting in your configuration file to true:

```
[windows]
SpoutSender=true
```


## NDI Output Support
NDI output to other NDI devices locally and on the LAN is easy to enable. There is an `[ndi]` section in the config file. Change the `NDISender` setting to true, and if desired, specify an `NDIDeviceName`, otherwise the name _Monkey Hi Hat_ will be used. You can also specify a comma-delimited `NDIGroupList` to limit where this output is visible.

```
[ndi]
NDISender=true
NDIDeviceName=DJ Baby Anne Studio Viz Box
NDIGroupList=studio,monitor
```

The first time you run with NDI sending activated, Windows Firewall may prompt you to allow network access. Click Ok and you will not be prompted again.


## Troubleshooting Received Images

If the received images are blank, dim, or darkly discolored, check the final output shader (either the visualization's final pass, or the post-processing FX's final pass). The output color's alpha (transparency) channel should always be 1.0. Because Monkey Hi Hat and Shadertoy don't care about the alpha channel, sometimes it is set to zero, or calculated to some interim value as a side-effect. Some Spout and NDI clients render in a way that alpha is blended with a black background.

I try to ensure it doesn't happen in the installed shaders (when Spout and NDI support was added, I had to fix more than 30 shaders). If you see this problem with a visualizer or FX that shipped with Monkey Hi Hat, please open an Issue to report it in the [Volt's Laboratory](https://github.com/MV10/volts-laboratory/issues) repository where MHH shaders are kept and I will fix it.


## Spout / NDI Receive Modes

Spout and NDI receiving from other senders is planned for a future release. 

Visualizers and FX will be able to receive these as shader `sampler2D` uniforms.
