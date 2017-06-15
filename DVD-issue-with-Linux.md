DVD playing is actually done by _MPlayer/MEncoder_ video engine, as _FFmpeg_ is still not able to handle it correctly and is not able to use tne external `libdvdcss`, `libdvdcss2` or `libdvdread` libraries for encrypted DVDs.

If you get an issue, like pixelated video, while playing DVD / DVDISO, make sure that you have installed and updated all your libraries used by _Mplayer_.  
If your issue still persist, installing the latest _MPlayer_ should solve your issue.  

***
  * Next: [Headless mode][1]
  * Previous: [Linux install][2]
  * Top: [Index][3]

   [1]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Headless-mode
   [2]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Linux-install-instructions
   [3]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/index