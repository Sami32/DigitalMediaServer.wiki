## Why transcode ?

You may think why bother with transcoding when muxing is available. That is absolutely right in most cases. But there are some video files which can't be muxed because of special conditions. For example, you may get a trailer with h.264 video codec and AVC level 5.1. but your playback device (PS3, Xbox, TV) might not support that. In that case you will need transcoding.

You can see that there are some reasons why people want to optimize transcoding. On the Windows platform there is an additional method available for transcoding.

## AviSynth

[AviSynth][1] is a frame server for free, available on Windows platform (development of the Linux version will not be continued). Regarding UMS readme one should install [AviSynth 2.5.7][2]. Latest AviSynth 2.5.8 seems to cause stuttering on certain files.

### [VSfilter][14]

After installing AviSynth you also have to install the plugin vsfilter. [Download it here][3]. You have to decompress the 7z-file and copy the vsfilter.dll from unicode-subdirectory to your AviSynth plugin directory (C:\program files\AviSynth 2.5\plugins).

### Decoding with ffdshow

Transcoding means decoding the video in the first step on the PC and in the second step encoding it to MPG2 and streaming it to your PS3. For decoding the free software [ffdshow][4] is commonly being used. In order to demux container formats ffdshow needs the free [Haali Media Splitter][5]. Both software are available as software packages, so called codec packs.

### K-Lite Mega Codec Pack

Who wants to get an "everything included" package should consider K-Lite Mega Codec Pack which is available [here][6]. There are different variants available, from basic to mega but also a 64-bit variant.

After installing k-lite codec pack you may have to configure subtitles and your speaker setup.

Change to Windows Start menu "programs &gt; K-Lite Codec Pack &gt; Configuration &gt; ffdshow audio decoder". In menu "mixer" you have to set your speaker config. In order to get 5.1 surround sound (speakers: 4x surround, 1x center, 1x subwoofer) on your PS3 you have to set "3/0/2 - 5 channels".

After that, run "programs &gt; K-Lite Codec Pack &gt; Configuration &gt;Haali Media Splitter" and change to options tab. Choose menu "languages" and select your language priority:

  * Audio language priority: ger,eng
  * Subtitle language priority: ger,eng
  * Audio and subtitle languages: ger,off;eng,ger;*,ger;*,eng
  * Trackset languages: ger,eng

The example above is optimized for German language. Here is an example for English language:

  * Audio language priority: eng
  * Subtitle language priority: eng
  * Audio and subtitle languages: eng,off;*,eng
  * Trackset languages: eng

The settings above are only valid when the avisynth video engine is used for transcoding.

Go to menu compatibility and set "autoload VSFilter" to "Yes".

### CCCP Codec Pack

For those who prefer minimal installations [CCCP codec pack][7] is the right choice. It is available [here][8]. Read [FAQ][9] for configuration. It should be similar to setup K-Lite Codec Pack.

## Activate AviSynth engine

![pms-engines2][10]

After installing and configuring AviSynth, ffdshow and Haali media splitter you can enable both engines AviSynth/MEncoder and AviSynth/ffmpeg.

* * *

  * Next: [CoreAVC][11]
  * Previous: [VLC media player][12]
  * Top: [Help][13]

   [1]: http://en.wikipedia.org/wiki/Avisynth (AviSynth)
   [2]: http://sourceforge.net/projects/avisynth2/files/AviSynth%202.5/AviSynth%202.5.7/Avisynth_257.exe/download (AviSynth 2.5.7)
   [3]: http://www.videohelp.com/software/VSFilter-DirectVobSub (VSfilter AviSynth)
   [4]: http://en.wikipedia.org/wiki/Ffdshow (ffdshow)
   [5]: http://en.wikipedia.org/wiki/Haali_Media_Splitter (Haali Media Splitter)
   [6]: http://www.codecguide.com/download_mega.htm (K-Lite Mega Codec Pack)
   [7]: http://www.cccp-project.net/ (CCCP Codec Pack)
   [8]: http://www.cccp-project.net/download.php?type=cccp (Download CCCP Codec Pack)
   [9]: http://www.cccp-project.net/wiki/index.php?title=FAQ (CCCP Codec Pack FAQ)
   [10]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/pms-engines2.jpg (pms-engines2)
   [11]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/coreavc
   [12]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/videolan
   [13]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/index
   [14]: http://avisynth.org.ru/docs/english/externalfilters/vsfilter.htm (VSfilter informations)
  