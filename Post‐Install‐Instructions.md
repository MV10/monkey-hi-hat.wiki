## About This Page

This page is for users who have just finished running the installation script. 

Only the first section about audio configuration is necessary to start using Monkey Hi Hat.

You may already be configured properly if you followed the step-by-step instructions offered during installation, but this is still useful information to understand (sometimes Windows Update will mess up your audio configuration).

## Audio Loopback Configuration

The script will install the VB-Audio Cable driver, but it has to be configured manually. 

You usually only have to do this once. (The reasons the installer doesn't do this are complicated and technical and boring, but even if it did do this, there are scenarios where Windows might mess up your configuration again, so ultimately manual configuration needs to be documented no matter what.)

First, you need to access the original Windows Sound dialog. Open the Start menu, type _Control Panel_ and press <kbd>Enter</kbd>. If your Control Panel is in the default configuration (grouped by category), click _Hardware and Sound_, then under "Sound" click _Manage audio devices_. If your Control Panel is showing the more rational individual-icon layout, just click _Sound_.

You will see the _Playback_ tab of a dialog similar to the one below, depending on your hardware configuration. IMPORTANT: **Note which device is currently set as the default.** You will need to know that later. Right-click on _CABLE Input_ and choose _Set as default device_. If you have a 5.1 or 7.1 surround setup, you should also make sure _CABLE Input_ is selected, then click _Configure_ to provide your speaker arrangement. It usually isn't necessary to change the _Properties_.

![image](https://github.com/MV10/monkey-hi-hat/assets/794270/ecb043c9-62d0-4479-9b22-2ebd222be66f)

Next, click the _Recording_ tab. You will see something like the dialog shown below, again depending on your hardware configuration. If you don't have any microphones or other input devices connected, the _CABLE Output_ device might already be the default, as shown below. If it isn't, just right-click it and choose _Set as default device_.

![image](https://github.com/MV10/monkey-hi-hat/assets/794270/e93b9db1-b0d9-4896-9cd1-03f72d4096ef)

Now, make sure _CABLE Output_ is selected, then click _Properties_. When that dialog opens, click the _Listen_ tab as shown below. Ensure _Listen to this device_ is checked, and set _Playback through this device_ to the device that was originally the playback default when you opened the Sound dialog -- the device where your physical speakers are connected.

![image](https://github.com/MV10/monkey-hi-hat/assets/794270/92b8f690-c79a-43f9-8345-af59724693c8)

Finally, click _Ok_ twice to exit both dialog boxes, and you're done.

Don't forget to send Vincent five bucks for making this possible! 

* [https://shop.vb-audio.com/en/win-apps/11-vb-cable.html](https://shop.vb-audio.com/en/win-apps/11-vb-cable.html)

Now hop over to the _Running for the First Time_ section on the [wiki](https://github.com/MV10/monkey-hi-hat/wiki) home page. Enjoy!

## Audio Troubleshooting: No Sound

Sometimes Windows will mess up your audio settings. 

When this happens, usually you just have to follow the _Recording_ tab instructions above.

I have seen this on my "living room" setup where the TV as output device is sometimes present (turned on), and other times not present (turned off, such as listening through the AV amp, but the computer is still turned on and also plugged into the amp). When it happens on my living room setup, I find that _Playback through this device_ changes to _Default Playback Device_ and I have to change it back to _LG TV-OLED-77-C1_ (which is the input that the amp uses for audio).

If you have problems with this frequently, the free application [SoundSwitch](https://github.com/Belphemur/SoundSwitch) might be able to fix it for you automatically. (I haven't tried it myself yet, but it looks promising.)

## Audio Troubleshooting: Use Maximum Volume

Loopback audio means the program sees _everything_ playing on your system -- streaming audio, but also Windows notification sounds and so on. It doesn't know anything about the _source_ of that audio. That means it only sees the _playback_ volume. For best results, use the Windows sound mixer to set your streaming app (such as Spotify) to maximum volume, then use an external control (your AV amplifier) to control the actual audio. The audio signals that the program "sees" will be strongest this way.

## Configuration Suggestions

By default, the installer will create an `mhh.conf` configuration file in the `C:\Program Files\mhh` application directory. The only thing the installer does is add paths to the default visualization content (which is normally in `C:\ProgramData\mhh-content`).

You can edit the `mhh.conf` configuration file in Notepad.

There are a couple of settings you might want to change. I like having Monkey Hi Hat launched in standby mode when Windows starts. That makes it easier for me to use Monkey Droid to control it, and I prefer that it goes back to standby if I hit <kbd>ESC</kbd> on my wireless keyboard. At the top of the file are three settings, and I change them to this:

* `StartFullScreen = false`
* `StartInStandby = true`
* `CloseToStandby = true`

