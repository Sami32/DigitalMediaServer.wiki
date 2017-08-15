Chromecast is a line of digital media players developed by Google.  
Designed as small dongles, the devices play audio/video content on a high-definition television or home audio system by directly streaming it via Wi-Fi from the Internet or a local network.  
Users select the media to play using mobile apps and web apps that support the Google Cast technology.  
Alternatively, content can be mirrored from the Google Chrome, Chromium or Vivaldi web browsers running on a personal computer, as well as from the screen of some Android devices.
***

UMS include [Chromecast](https://en.wikipedia.org/wiki/Chromecast) support since december 2014, using that open source [library](https://github.com/vitalidze/chromecast-java-api-v2).

If you encounter some issue, add `chromecast_debug = true` in your _UMS.conf_ file inside your profile folder and  select only the _Google-Android-Chromecast.conf_ or force the _Chromecast_ renderer, before posting your "Trace" log file.

**Note**: In case you get issue while using Android devices at the same time, you can disable _Chromecast_ support adding `chromecast_extension = false` into your UMS.conf file found in your profile folder.  
macOS users will find their _UMS.conf_ file following this path:  
 _/home/<username>/Library/Application Support/UMS_.

***
  * Next: [Command line arguments][2]
  * Previous: [Web interface][1]
  * Top: [Index][3]

   [1]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Web-interface
   [2]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Command-line-arguments
   [3]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Index