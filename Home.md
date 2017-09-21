# Welcome to the multimon-ng SDL Wiki

Welcome to the multimon-ng SDL Wiki. The goals of this project are to port the SDL native audio layer to be used in mutlimon-ng. Why? SDL is a growing audio layer that can work on iOS, Android, Emscripten, and other platforms compared to the native Linux soundcard and Pulse Audio layers.

## About the Team

* Christopher Zenzel
Christopher will be leading the development of porting the input sound layer to support the SDL platform.

## Progress

* Sept 20th, 2017 - Initial SDL Work with accepting audio at 44.1 audio cards on Mac and iOS. Needs to be tested. By Mac keeps defaulting to a MJRecorder which isn't correct. Will need to test on iOS and Mac platforms with actual device microphone. Added SDL Conversion (Downsample).
* Sept 2017 - Start of Project, Started Adding SDL Layer