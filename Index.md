# Universal Media Server documentation

Universal Media Server (UMS) is a [DLNA][1] compliant [UPnP][2] Media Server. Originally written to support the PlayStation 3, it has been expanded to support a range of other media renderers, including Xbox 360 and various Samsung and Sony televisions. Written in Java, it streams or transcodes many different media formats with minimum configuration from many platforms. It is supported by the MPlayer and FFmpeg packages.

## Contents

  * [Introduction][3]
  * [Networking and technical basics][4]
  * [Installation and basic configuration][5]
    * [Linux install][24]
    * [Headless mode][28]
  * [General configuration][6]
    * [Security and Privacy][20]
  * [Navigation / Share settings][7]
  * [Transcoding settings][8]
    * [Audio and Subtitles][23]
    * [Video settings] [25]
  * [External applications][9]
    * [VLC media player][10]
    * [AviSynth][11]
    * [CoreAVC][12]
  * [Web interface] [26]
  * [ChromeCast] [27]
  * [Command line arguments][22]
  * [Plugins][13]
  * [Pushing media to a renderer][21]
  * [Editing / Creating a custom device configuration][29]
  * [How to change to TRACE logging][30]
  * [Frequently Asked Questions (FAQ)][14]
  * [Useful links][15]

## Development

If you like this program, you can donate here. Thank you for your support !

[![btn_donateCC_LG.gif][16]][19]

## Current features

  * Ready to launch and play. No codec packs to install. No folder configuration and pre-parsing or this kind of annoying thing. All your folders are directly browsed by the PS3, there's an automatic refresh also.
  * Real-time video transcoding of MKV/FLV/OGM/AVI, etc.
  * Direct streaming of DTS / DTS-HD core to the receiver
  * Remux H.264/MPEG-2 video and all audio tracks to AC-3/DTS/LPCM in real time with tsMuxeR when H.264 is PS3/Level4.1 compliant
  * Full seeking support when transcoding
  * DVD ISOs images / VIDEO_TS Folder transcoder
  * OGG/FLAC/MPC/APE audio transcoding
  * Thumbnail generation for Videos
  * You can choose with a virtual folder system your audio/subtitle language on the PS3!
  * Simple streaming of formats PS3 natively supports: MP3/JPG/PNG/GIF/TIFF, all kind of videos (AVI, MP4, TS, M2TS, MPEG)
  * Display RAW camera thumbnails (Canon / Nikon, etc.)
  * ZIP/RAR files as browsable folders
  * Support for pictures based feeds, such as Flickr and Picasaweb
  * Internet TV / Web Radio support with VLC, MEncoder or MPlayer
  * Podcasts audio/ Video feeds support
  * Basic Xbox360 support
  * FLAC 96kHz/24bits/5.1 support
  * Windows Only: DVR-MS remuxer and AviSynth alternative transcoder support

## Credits

These instructions would not exist without the invaluable efforts of Otmanix and meskibob on the forums.

DeFlanko used a Conversion tool "HTML to Markdown" with the help of this tool for the Wiki: [Fuck Yeah Markdown][17]

* * *

  * Next: [Introduction][3]
  * Home: [Home][18]

   [1]: http://en.wikipedia.org/wiki/Digital_Living_Network_Alliance
   [2]: http://en.wikipedia.org/wiki/UPnP
   [3]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Introduction
   [4]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Networking
   [5]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Installation
   [6]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/General-Configuration
   [7]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Navigation-Share
   [8]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Transcoding
   [9]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/External-applications
   [10]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/VideoLAN
   [11]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/AviSynth
   [12]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/CoreAVC
   [13]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Plugins
   [14]: http://www.universalmediaserver.com/faq/
   [15]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Links
   [16]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/btn_donateCC_LG.gif
   [17]: http://fuckyeahmarkdown.com/
   [18]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki
   [19]: https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=86EZ3CGNMZB5G
   [20]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Security-and-Privacy
   [21]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Pushing-Media-to-a-Renderer
   [22]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Command-line-arguments
   [23]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Audio-and-Subtitles
   [24]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Linux-install-instructions
   [25]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Video-settings
   [26]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Web-interface
   [27]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/ChromeCast
   [28]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Headless-mode
   [29]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Creating-a-custom-device-configuration
   [30]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/How-to-change-to-TRACE-Logging