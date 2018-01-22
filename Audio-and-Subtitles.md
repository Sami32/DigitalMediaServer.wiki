## 1. Audio settings tab

- **Maximum number of audio channels to output for AC-3 re-encoding**  
The maximum number of channels used for AC-3 transcoding.  
**Note**: Do not change this value if you use MEncoder, even if you use 2.0 speakers, because of a MEncoder downmixing bug !  

- **Use LPCM for audio**  
Choose whether or not the Linear Pulse Code Modulation (LPCM) audio format should be
used instead of AC-3 with the transcoding engine. Offers lossless
transcoding quality but higher bitrate.  
Bandwidth requirements are about 1.5 Mbit/s for 2.0 and 4.6 Mbit/s for 5.1 audio.  
It's not suitable for Wi-Fi streaming below 802.11AC standard.

- **Keep AC-3 tracks**  
Remux AC-3 instead of transcoding it.  
If Avisynth engine is used, you will need to use [NicAudio](http://avisynth.nl/index.php/FAQ_loading_clips#How_do_I_load_MP1.2FMP2.2FMP3.2FMPA.2FAC3.2FDTS.2FLPCM_into_AviSynth.3F) plugin.
- **Keep DTS tracks**  
Remux DTS instead of transcoding it.
This enables playback of DTS digital surround sound via optical digital audio output (toslink) of your PS3. Keep in mind that this increases network traffic. Your AV-receiver or amplifier needs an integrated DTS-decoder for playback.

- **Encoded audio passthrough for AC-3 and DTS**  
Encoded audio passthrough is used to embed HD Audio data like AC-3 and DTS 
into a PCM stream, according to [IEC-61937](https://webstore.iec.ch/preview/info_iec61937-7%7Bed2.0%7Den.pdf), used by [S/PDIF](https://en.wikipedia.org/wiki/S/PDIF).

- **AC-3 re-encoding audio bitrate (in Kbit/s) (e.g. 384, 448, 576, 640)**  
Specify the bitrate for AC-3 transcoding; it will not exceed the quality
supported by the AV receiver or amplifier.

- **Audio language priority**  
A comma-separated list of language codes [ISO 639-2][4] that defines the priority for when choosing audio languages.  
Where `und` stand for "undefined", `loc` for locale; if empty, the default values will be overridden.  
The configuration by default is "eng,fre,jpn,ger,und".

## 2. Subtitles settings tab

- **Subtitles language priority**  
A comma separated list of language codes [ISO 639-2][4] that defines the priority when choosing Live subtitles languages. It would give the expected result only if such subtitles are found.  
Where `und` stands for "undefined". If empty, the default values, that depends on the configured GUI language, will be used.  

- **Forced language**  
By default this field is empty, which will let UMS automatically pick the subtitles language [ISO 639-2][4] as specified by the default or defined language priority.  

- **Forced tags**  
This tag identify the subtitles language that will be forced. By default this value is set to "forced".  
To detect this keyword in subtitle description, UMS need it to be preceded by a hyphen as delimiter.  
Partial search works, so defining "forc" will find also "forcé" or "forced".  
Example: moviename.en-forced.srt

- **Audio / subtitle language priority**  
Determine the audio language and subtitles language pairs ordered by priority to try to match.  
Audio language and subtitles language should be comma separated as a pair; individual pairs should be semicolon separated. `*` can be used to match any language. Subtitles language can be defined as `off`.  
By default the values are `eng,off;*,eng;*,und`; that mean no subtitle for english audio track and all others audio track will get an english subtitle if present or anything else otherwise.  
`*,*` will display all the possible combinations.  
**Note**: If you are running UMS in headless mode, edit your _UMS.conf_ file and uncomment the following line as showed in this example:  
`audio_subtitles_languages = fre,off;*,eng;*,und`

- **Alternate subtitles folder**  
GUI offers a navigator to a folder generating an absolute path.

- **Codepage for non-Unicode subtitles**  
The characters encoding (code page) that should be used for non-Unicode external subtitles.  
"Auto detect" leave UMS choose the right code page. Change it manually only if you have a recognition problem.  
**Note**: As the default automatic codepage recognition can sometimes fail, if your subtitles don't display, or even the video with subtitle fail, just select manually the correct codepage.

- **FriBiDi mode**  
Determine whether or not MEncoder should use FriBiDi mode, which is needed to display subtitles in languages that read from right to left, like Arabic, Farsi, Hebrew, Urdu, etc.

- **Specify TrueType font**  
Allow to choose a font, TTF or OTF, already registered in the OS. For Windows users it's mean that the font file should be into the "\Windows\Fonts" folder, that can be done manually or clicking the right mouse button on the font file and choose "Install".
For other operational systems the font file must be also put into the font folder or used the specific technique to register it to the OS.
If not properly specified or not registered in the OS, the _Universal Media Server_ default font is used.

- **Styled subtitles**  
Will have effect only if you use _FFmpeg_ video engine and you selected `Use font settings` in _Transcoding Settings --> Video Files Engines --> FFmpeg_ or that you set `ffmpeg_fontconfig=true` in your _UMS.conf_ file.  
  - **Font scale**  
The font scale used for ASS/SRT subtitling.  
  - **Font outline**  
The outline parameter used for ASS/SRT subtitling.  
  - **Font shadow**  
The shadow parameter used for ASS/SRT subtitling.  
  - **Margin**  
The margin used for ASS/SRT subtitling.  
  - **Color**  
The integer or hexadecimal value used for the subtitles colour. The GUI offers a palette to choose from.  
By default UMS pick the white color.

  **Note**: If your subtitles style settings are not taken in consideration as expected, edit your renderer configuration file, and comment or delete the last lines beginning with `SupportedExternalSubtitlesFormats` and `SupportedInternalSubtitlesFormats`, then restart UMS.

- **Load subtitles**  
Choose whether UMS should check for external subtitles files with the same name as the media (*.srt, *.sub, *.ass, etc.).

- **Force external subtitles**  
Whether we should force external subtitles with the same name as the media (*.srt, *.sub, *.ass, etc.) to display, regardless of whether language preferences disable them.

- **Use embedded style**  
Whether the style rules defined by styled subtitles (ASS/SSA) should be followed or overridden by our style rules.

- **3D subtitles depth (%)**  
The depth of the 3D subtitles.  
**Note**: This value should be between "-2" and "+2".

**General note**:  
For the users using **UMS in headless mode**, all these parameters can be found and modified into their _UMS.conf_ file.  
Users wishing to hide the subtitle information from the filenames while browsing, will need to add `hide_subs_info` into their _UMS.conf_ file.  
***
  * Next: [Video settings][2]
  * Previous: [Transcoding settings][1]
  * Top: [Index][3]

  [1]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Transcoding
  [2]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Video-settings
  [3]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Index
  [4]: https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes