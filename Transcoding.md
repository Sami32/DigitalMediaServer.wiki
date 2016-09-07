# Transcoding settings

The _Transcoding settings_ tab allows you to specify how content will be transcoded. UMS uses external programs to transcode and stream content to your device.  
Some of these programs overlap in what kind of media they can transcode.  
On this tab you can specify which order of preference the programs have when UMS determines how to transcode media.  
For each media type there is a list of programs, sorted by preference. The topmost program is most likely to be used. If it cannot transcode the media, the next program on the list is used, and so on.

This tab also allows to set the details of transcoding for each program. Below is a list of the settings on this tab.

## Common transcode settings

### General settings

- **Maximum transcode buffer size in MB**  
    This value is about how much temporary space should be used for buffering a video before sending it to renderer.  
- **CPU threads to use when enabled for engine**  
    This value is about how many CPU cores should be used for transcoding. The maximum value depends on the physical available count of "real processor cores". That means hyperthreading virtual CPU cores do not count!  
If you are not sure, analyze your CPU with the free tool CPU-z on Windows systems. On Linux have a look at the virtual proc-filesystem. In the file /proc/cpuinfo you will find more details about your CPU. You also get much information about CPUs from AMD and Intel from their Wikipedia-articles.  
Regardless, UMS should be able to detect automatically and set the correct amount of cores.
- **#--TRANSCODE--# chapter folder support (interval in minutes)**  
    Enable the creation of chapters automatically every x minutes in #--TRANSCODE--# virtual folder.
- **Disable subtitles**  
    If you do not need subtitles enable this feature.

### Video quality settings

- **Maximum bandwidth in Mbits/s**  
    This is some kind of network throttle. One may think it is a brilliant idea to reduce network bandwidth in order to get HD videos streaming via WLAN. Experience shows that it does not work as expected. You need lots of CPU power for transcoding. If that is not a problem you will get really poor video quality when stream HD videos on low network bandwidth. So better leave the default value 0. You should also note that this setting won't affect muxed videos. You may have to enforce transcoding by choosing another transcoding engine.
Mpeg2 Video quality settings (dropdown)  
    If UMS is not able to stream directly or mux the audio/video to a PS3 compatible container it will transcode to MPEG2, which is PS3 compatible. This costs lots of CPU power. This also will increase the network traffic because MPEG2 compression is not very good for HD videos. You will need a 100MBit/s LAN or DLAN for playback of transcoded HD videos - WLAN won't work (maybe some 720p videos will do). You are able to control the quality settings of MPEG2 encoding which corresponds to needed network bandwidth. So there are some parameters available to control MPEG2 quality. Keyint means keyframes, keyint=3 means that every third frame is a keyframe which is a complete picture. In between there are two pictures which only contain differences to the predecessing picture. A high value for keyint will result in a lower network bandwidth but will also cause bad quality in fast action scenes in movies. There are also so called quantizer values (vqmqx, vqmin, vqscale). High values result in low quality. Try out some of the values available in the dropdown.

## Video Files Engines: FFmpeg  

## Video Files Engines: MEncoder  

- **Use multiple CPU cores**  
    Enable usage of special multicore version of MEncoder tool. This will improve performance on multicore systems.  
- **Skip loop filter deblocking for h.264**  
    Disable deblocking filter for h.264 HD videos.  
- **A/V sync alternative method**  
    If video and audio get out of sync disabling this might help.
- **Use video scaler / Width / Height**  
    Usually the TV or PS3 is used to upscale the video to optimal video resolution. MEncoder is also able to do that for you which will cost additional CPU power.  
- **Force framerate parsed from FFmpeg**  
    If framerate isn't recognized correctly (video is running too fast/slow) change this setting.  
- **Deinterlace-filter**  
    Enable deinterlace filter which will usually is done by your PS3 or TV.  
- **Switch to tsMuxeR when video when H.264 video is PS3 compatible**  
    Enable this! When MEncoder transcoding engine is used and UMS recognizes a PS3 compatible video it will switch to transcoding engine tsMuxeR. The video will then be streamed directly or muxed but not transcoded! This setting will dramatically reduce the need of transcoding. Matroska video (mkv) for example aren't supported on PS3. Mostly the contained audio and video stream is PS3 compatible. So tsMuxeR creates a PS3 compatible m2ts container which contains the original audio and video stream and the PS3 is able to playback. This feature reduces both network traffic (because of better compression as MPEG2) and CPU power needed for playback.
- **Expert settings: Codec-specific parameters**  
    Press the button to change MEncoder parameters for certain codecs  
- **Custom options**  
    Add specific commandline options for the external program MEncoder  
- **Audio language prority**  
    Fill in the abbreviation of your native language so that UMS will automatically select the right audio track.

## Video Files Engines: TsMuxer  

- **Force FPS parsed from FFmpeg in the meta file**  
    If framerate isn't recognized correctly (video is running too fast/slow) change this setting.  
- **Mux all audio tracks**  
    Enable it in order to get all audio tracks muxed.  

## Audio Files Engines: FFmpeg Audio  

## Audio Files Engines: Audio High Fidelity  

##  Web Video Streaming Engines: FFmpeg Web Video  

##  Web Video Streaming Engines: MEncoder Web  

##  Web Video Streaming Engines: VLC Web Video  

##  Web Video Streaming Engines: VLC Web Video (Legacy)

##  Web Audio Streaming Engines: VLC Web Audio (Legacy)  

## Misc Engines: FFmpeg DVR-MS remux  

- **Alternative FFmpeg path**  
    This feature is for users of Microsoft Windows Mediacenter Edition, a.k.a `alternativeffmpegpath` in UMS.conf
If you have recorded some TV shows and want to watch the DVR-MS files with UMS/PS3 this special version of FFmpeg will be used.

## Misc Engines: dcraw Thumnailer  

* * *

  * Next: [External applications][1]
  * Previous: [Navigation / Share Settings][2]
  * Top: [Help][3]

   [1]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/applications
   [2]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/navigation-share
   [3]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/index
  