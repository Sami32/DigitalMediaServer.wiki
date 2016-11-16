# VLC media player

VLC (Videolan Codec) is a good choice for playing web streaming content. VLC is available for almost every platform including Windows, Linux and MacOsX. [VLC version 0.9.8a][1] works well, later versions may have [issues][2].

After installing VLC you have to restart UMS and enable the VLC engine. In UMS go to menu "transcoding settings". Select "VLC" in the menu on the left side and press the plug-button to enable the engine. After that do the same with "videolan audio streaming". You can use the blue arrow-buttons to change the priority of engines. If you prefer VLC as default streaming engine, move VLC to the top position. Press the save button and restart UMS.

![pms-engines1.jpg][3]

## Windows7

Use [preferred filter tweaker for Windows 7][4] to change from preferred Microsoft DTV/DVD Decoder to another

## VLC and streaming web videos

Using VLC for streaming web videos like YouTube does not work well. It is better to use [pmsencoder][5], a UMS [plugin][6] which works as a wrapper for the external applications MEncoder and ffmpeg. Read the UMSEncoder README for instructions.

* * *

  * Next: [AviSynth][7]
  * Previous: [External applications][8]
  * Top: [Index][9]

   [1]: http://download.videolan.org/pub/videolan/vlc/0.9.8a/ (vlc 0.9.8a)
   [2]: http://forum.videolan.org/viewtopic.php?f=4&amp;t=63050 (VLC / UMS problems)
   [3]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/pms-engines1.jpg
   [4]: http://www.codecguide.com/windows7_preferred_filter_tweaker.htm
   [5]: http://github.com/chocolateboy/pmsencoder (pmsencoder)
   [6]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/plugins
   [7]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/avisynth
   [8]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/External-applications
   [9]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/index
  