# Guide: How to Control CasterSoundboard Using Your Phone or Tablet
Due to the inclusion of Open Sound Control (OSC) support into CasterSoundboard, you can now control your soundboards remotely by using an app on a smartphone or tablet that supports two-way OSC communication over a network.


For this guide, I focus on only one app. Namely, TouchOSC because of it's highly customizable user interface and low cost to purchase (about *5 USD*).

## Step 1: Purchase TouchOSC
You can buy TouchOSC for iOS or Android. All versions of the app are universal and will run on phones or tablets, so you only have to buy it once.

**Android** (Google Play Store):
https://play.google.com/store/apps/details?id=net.hexler.touchosc_a

**Android** (Amazon App Store):
https://www.amazon.com/gp/product/B00GN83WHQ

**iOS** (Apple App Store):
https://itunes.apple.com/app/touchosc/id288120394


## Step 2: Download the Free TouchOSC Layout Editor
Next, you will need to download the layout editor. Even if you plan on using a pre-made layout instead of creating your own, you still need to use it because it's the only way to send layouts to the ToucOSC app. The editor is a Java application, so it will run on any operating system including any Linux distro. Obviously, make sure you have the Java run-time for your platform installed prior to running the application.

Download the version of the editor for your OS from the developers website/product page and scroll to the bottom in the *downloads* section:

https://hexler.net/software/touchosc

## Step 3: Get Familiar with the Editor
Showing you how to use the editor is beyond the scope of this guide. Please, read the manual for the editor or watch tutorials on how to use it.

Here's a decent beginner tutorial on YouTube:

https://www.youtube.com/watch?v=Dq8rzOS1RnI

Here's the documentation for the editor on the developer's website:

https://hexler.net/docs/touchosc-editor-basics

Here's the manual for the iOS/Android App:

https://hexler.net/pub/touchosc/touchosc-manual-v1-1.pdf

## Step 4: Creating a Layout
Now that you know, more or less, how to use editor, I will show you how what UI elements to use and how to configure them to work with CasterSoundboard. It's **strongly** recommended that you read the documentation for the OSC two-way api, so you can more easily follow along with the next part of the guide:

https://github.com/JupiterBroadcasting/CasterSoundboard/wiki/OSC-Two-Way-API-Documentation

### Controlling Playback Behavior
In order to create buttons that 