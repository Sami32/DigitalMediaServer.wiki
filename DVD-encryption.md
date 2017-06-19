DVD playing is actually done by _MPlayer/MEncoder_ video engine, as _FFmpeg_ is still not able to handle it correctly and is not able to use tne external [`libdvdcss`][6], [`libdvdcss2`][4] or [`libdvdread`][5] libraries for encrypted DVDs.

If you get an issue, like pixelated video, while playing DVD / DVDISO, make sure that you have installed and updated all your libraries used by _Mplayer_.  
If your issue still persist, installing the latest _MPlayer_ should solve your issue.  

Some tutorial links picked around:  
**macOS**  
http://www.multipelife.com/install-libdvdcss-on-mac.html  
http://mac.softpedia.com/get/Development/Libraries/libdvdcss.shtml  
https://www.winxdvd.com/resource/libdvdcss-el-capitan-download-install.htm  
**Windows**  
https://www.winxdvd.com/resource/libdvdcss-windows-download.htm  

**Linux**  
http://libre-software.net/dvd-support-on-ubuntu-linux-mint/  
https://help.ubuntu.com/community/RestrictedFormats/PlayingDVDs  
http://debian-facile.org/doc:media:libdvdcss  

***
  * Next: [Headless mode][1]
  * Previous: [Linux install][2]
  * Top: [Index][3]

   [1]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Headless-mode
   [2]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Linux-install-instructions
   [3]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/index
   [4]: https://download.videolan.org/libdvdcss/1.4.0/
   [5]: https://www.winxdvd.com/resource/libdvdcss-windows-download.htm
   [6]: https://download.videolan.org/libdvdcss/1.2.12/