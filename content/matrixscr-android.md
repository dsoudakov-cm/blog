Title: Bringing MatrixScr from Windows to a Pixel 5
Date: 2026-12-18 17:55
Category: Technology
Tags: Android, Rust, OpenGL, MatrixScr
Slug: matrixscr-android
Authors: DS
Summary: I ported my digital rain screen saver to Android. A black strip above the rain and a screen that stayed too bright sent me digging into display cutouts, shaders and what happens when Android takes over.

The first time I ran MatrixScr on my Pixel 5, the green letters came pouring down exactly as I'd hoped. They just seemed to be falling out of a black shelf. Across the top of the screen, a strip of pixels was doing absolutely nothing.

That little strip gave me a surprisingly good test for the port. Could I get the rain to fill the display right up to the camera hole, even when Android started the screen saver on its own?

<img src="{static}/images/matrixscr-rain.png" alt="Columns of green glyphs at different depths in the Windows version of MatrixScr" style="display:block;width:100%;height:auto">

*The original Windows version. The closest letters sweep past you as you fly through the rain.*

## Keeping the rain in Rust

MatrixScr started as a Windows screen saver. The part I wanted to keep was the way it feels to move through the columns. Pick a nearby letter and watch how quickly it slips out of view. Behind it, you can still follow a distant column for several seconds.

The Rust code already knew where each letter belonged and how to draw the 53 glyphs. I kept that code and gave it a new way to talk to the screen. On Android, Java allocates a buffer, Rust fills it with the vertices for each frame through JNI, and OpenGL ES draws them. The [Rust bridge](https://github.com/dsoudakov-cm/MatrixScr/blob/4d484117f98a2b8b2e943ece1846528427de7f78/src/android.rs) is short enough to read in one sitting.

I built the APK on an Omarchy VM running on an old Dell Latitude E7440, with the Pixel connected over USB. That meant I could make a change on the laptop, install it with ADB and see the result on the actual display.

## Three ways to watch it

Tap the rain in the app to adjust the camera, speed and colours. You can also use the same scene as a live wallpaper or let Android launch it as a screen saver while charging. I added a way to pin a separate style for the screen saver so experimenting with a fast barrel roll in the app wouldn't leave me with a spinning bedside clock.

The app and the system screen saver each have their own window. Hiding the status bar still left the camera cutout to deal with. I put the [edge-to-edge setup](https://github.com/dsoudakov-cm/MatrixScr/blob/4d484117f98a2b8b2e943ece1846528427de7f78/android/Rain.java) in one place and used it for both windows. On the Pixel, the rain now fills the 1080 × 2340 display around the camera hole.

## A dimmer switch for the letters

The next surprise came when I left the phone charging. Changing the window brightness had no effect in the system screen saver. So I moved the dimmer into the shader. The line that made the difference was tiny.

    color = tint.bgr * intensity;

The default screen saver intensity is 25%. Optional night mode brings it down to 5% from 10 pm to 7 am. Those percentages describe the colour multiplier for each glyph. Bright letters can still overlap, and the phone's brightness slider still matters.

## Half an hour on the charger

I ran version 0.2.1 as the system screen saver for 30 minutes on the Pixel 5 with Android 14. At the 30 FPS setting, the samples averaged **30.03 FPS**. Memory peaked at 76.6 MiB and ended at 75.2 MiB. The battery temperature rose from 25.3 °C to 28.2 °C.

The phone gained five percentage points of charge during the run, so I can't tell you how long it would last on battery. I also haven't tested overnight burn-in. For a bedside setup, I'd start with the 15-minute timer.

I tested the shader dimming separately in version 0.2.2. The Pixel started the screen saver automatically, rendered the dimmed scene at 29.95 FPS and dismissed it with a touch. That was the test I wanted when I first spotted the black strip.

## Try it

The [Android branch](https://github.com/dsoudakov-cm/MatrixScr/tree/android) has the [build and install instructions](https://github.com/dsoudakov-cm/MatrixScr/blob/android/android/README.md) and [test notes with the raw measurements](https://github.com/dsoudakov-cm/MatrixScr/tree/android/android/tests). You'll need Android 7 or later and OpenGL ES 2.0.

Once installed, open MatrixScr, tap the rain and scroll to the screen saver settings. Choose MatrixScr and the charging trigger, plug in the phone, then let the display time out on its own. Pressing the power button usually skips the very thing you're trying to see.
