# CoreAVC

[CoreAVC][1] is a very fast decoder for h.264 HD-videos, however it is not for free. You can get a trial version which is valid 14 days to see if the transcoding of h.264 HD-videos benefits from performance tuning.

First of all you have to disable decoding for h.264 in ffdshow. If you have installed k-lite codec pack, go to Windows start menu "programs &gt; K-Lite Codec Pack &gt; Configuration &gt; ffdshow video decoder". Select menu "Codecs" on the left side and change format H.264/AVC from "libavcodec" to "disabled" and press OK.

Now you can install CoreAVC:

![coreavc1.jpg][2]

![coreavc2.jpg][3]

Haali Media Splitter is already included in codec packs and therefore doesn't have to be installed once again.

You should enable [CUDA][4] if possible. Go to the Windows start menu "programs &gt; CoreCodec &gt; CoreAVC &gt; Configure CoreAVC". Check "Prefer CUDA Acceleration" and press OK. Please consider that CUDA is only available for NVidia based graphics cards. You also have to install an [up to date driver][5] (at least version 181.64!).

There is no GPU-support planned in ffdshow. So CoreAVC is the best choice for transcoding performance at the moment.

![coreavc3.jpg][6]

* * *

  * Next: [Command line arguments][7]
  * Previous: [AviSynth][8]
  * Top: [Help][9]

   [1]: http://www.coreavc.com/ (CoreAVC)
   [2]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/coreavc1.jpg
   [3]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/coreavc2.jpg
   [4]: http://en.wikipedia.org/wiki/CUDA (CUDA)
   [5]: http://www.nvidia.com/Download/index.aspx?lang=en-us (nvidia driver)
   [6]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/coreavc3.jpg
   [7]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Command-line-arguments
   [8]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/avisynth
   [9]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/index
  