### # Disable subtitles
### # -----------------
### # Default: false
### disable_subtitles =
### # ---< Audio settings tab >---------------------------------------------------

### # Universal Media Server decides what to do with the audio track by checking
### # options in the following order:
### # 1. (AC-3 and DTS tracks) Keep DTS track / Keep AC-3 track => remuxes track
### #    as-is
### # 2. (all tracks) Use LPCM transcoding => transcodes track with LPCM transport
### #    (lossless)
### # 3. (all tracks) Use AC-3 transcoding => transcodes track with AC-3 transport
### #    (lossy)

### # Maximum number of audio channels to output for AC-3 re-encoding
### # ---------------------------------------------------------------
### # The maximum number of channels used for AC-3 transcoding. Do not change this
### # value even if you use 2.0 speakers because of a MEncoder downmixing bug!
### # Default: 6
### audio_channels =

### # Use LPCM for audio
### # ------------------
### # Choose whether or not the Pulse Code Modulation (PCM) audio format should be
### # used instead of AC-3 with the MEncoder transcoding engine. Offers lossless
### # transcoding quality but higher bitrate. Bandwidth requirements are about 1.5
### # Mbit/s for 2.0 and 4.6 Mbit/s for 5.1 audio. Not suitable for Wi-Fi
### # streaming.
### # Default: false
### audio_use_pcm =

### # Keep AC-3 tracks
### # ----------------
### # Remux AC-3 instead of transcoding it.
### # Default: true
### audio_remux_ac3 =

### # Keep DTS tracks
### # ---------------
### # Remux DTS instead of transcoding it.
### # Default: false
### audio_embed_dts_in_pcm =

### # Encoded audio passthrough for AC-3 and DTS
### # ------------------------------------------
### # Encoded audio passthrough is used to embed HD Audio data like AC-3 and DTS 
### # into a LPCM stream, according to IEC-61937, used by S/PDIF.
### # Default: false
### encoded_audio_passthrough =

### # AC-3 re-encoding audio bitrate (in Kbps) (e.g. 576, 640)
### # --------------------------------------------------------
### # Specify the bitrate for AC-3 transcoding; do not exceed the quality
### # supported by the AV receiver or amplifier.
### # Default: 640
### audio_bitrate =

### # Audio language priority
### # -----------------------
### # A comma-separated list of language codes that defines the priority for
### # MEncoder when choosing audio languages, where "und" stands for "undefined".
### # XXX Can be empty, which overrides the default value.
### # Default: a localized list (e.g. "eng,fre,jpn,ger,und").
### # audio_languages =

### # ---< Subtitles settings tab >-----------------------------------------------

### # Subtitles language priority
### # --------------------------
### # A comma-separated list of language codes that defines the priority for
### # MEncoder when choosing subtitles languages, where "und" stands for
### # "undefined". XXX Can be empty, which overrides the default value.
### # Default: a localized list (e.g. "eng,fre,jpn,ger,und").
### # subtitles_languages =

### # Forced language
### # --------------
### # Default: "", which will let UMS pick the subtitles language.
### # XXX Can be empty, which overrides the default value.
### # forced_subtitle_language =

### # Forced tags
### # -----------
### # The tag string that identifies the subtitles language that will be forced
### # upon MEncoder.
### # Default: "forced"
### forced_subtitle_tags =

### # Audio/subtitle language priority
### # --------------------------------
### # Determine the string of audio language and subtitles language pairs ordered
### # by priority for MEncoder to try to match. Audio language and subtitles
### # language should be comma separated as a pair; individual pairs should be
### # semicolon separated. "*" can be used to match any language. Subtitles
### # language can be defined as "off" (e.g. "jpn,off;*,*").
### # Default: a localized list (e.g. "eng,off;*,eng;*,und").
### # audio_subtitles_languages =

### # Alternate subtitles folder
### # --------------------------
### # GUI offers a navigator to a folder generating an absolute path.
### # Default: ""
### alternate_subtitles_folder =

### # Codepage for non-Unicode subtitles
### # ----------------------------------
### # The character encoding (or code page) that MEncoder should use for
### # non-Unicode external subtitles.
### # Default: "" (auto detect, do not force encoding with -subcp key).
### subtitles_codepage =

### # FriBiDi mode
### # ------------
### # Determine whether or not MEncoder should use FriBiDi mode, which is needed
### # to display subtitles in languages that read from right to left, like Arabic,
### # Farsi, Hebrew, Urdu, etc.
### # Default: false
### mencoder_subfribidi =

### # Specify TrueType font
### # ---------------------
### # GUI offers a navigator to a folder generating an absolute path.
### # To use it the font must be registered in the OS. In the Win OS the font file 
### # should be either put into the "\Windows\Fonts" folder or Win 10 users
### # can click the right mouse button on the font file and choose "Install".
### # For other operational systems the font file must be also put into the font folder
### # or used the specific technique to register it to the OS.
### # If not properly specified or not registered in the OS the default font is used.
### #
### # Default: ""
### subtitles_font =

### # Styled subtitles: Font scale
### # ----------------------------
### # The font scale used for ASS subtitling.
### # Default: 1.4
### subtitles_ass_scale =

### # Styled subtitles: Font outline
### # ------------------------------
### # The outline parameter used for ASS subtitling.
### # Default: 1
### subtitles_ass_outline =

### # Styled subtitles: Font shadow
### # -----------------------------
### # The shadow parameter used for ASS subtitling.
### # Default: 1
### subtitles_ass_shadow =

### # Styled subtitles: Margin
### # ------------------------
### # The margin used for ASS subtitling.
### # Default: 10
### subtitles_ass_margin =

### # Load subtitles
### # --------------
### # Choose whether UMS should check for external subtitles files with the same
### # name as the media (*.srt, *.sub, *.ass, etc.).
### # Default: true
### autoload_external_subtitles =

### # Color
### # -----
### # The integer value for the subtitles colour. GUI offers a palette to choose
### # from that will generate a number. Default is empty, causing UMS to pick
### # white.
### # Default: ""
### subtitles_color =

### # Force external subtitles
### # ------------------------
### # Whether we should force external subtitles with the same name as the media
### # (*.srt, *.sub, *.ass, etc.) to display, regardless of whether language
### # preferences disable them.
### # Default: true
### force_external_subtitles =

### # Use embedded style
### # ------------------
### # Whether the style rules defined by styled subtitles (ASS/SSA) should be
### # followed (true) or overridden by our style rules (false).
### # Default: true
### use_embedded_subtitles_style =

### # 3D subtitles depth (%)
### # ----------------------
### # The depth of the 3D subtitles.
### # Note: This should be between "-2" and "+2".
### # Default: "0"
### 3d_subtitles_depth =

### # Live subtitles limit
### # --------------------
### # The maximum number of live subtitles results to show.
### # Default: 20
### live_subtitles_limit =

### # Keep live subtitles
### # -------------------
### # Whether to keep downloaded live subtitles permanently.
### # See live_subtitles_timeout below.
### # Default: false
### live_subtitles_keep =

### # Live subtitles timeout
### # ----------------------
### # Determines how many days to keep downloaded live subtitles.
### # If live_subtitles_keep is true this setting is ignored.
### # Default: 14
### live_subtitles_timeout =
### # Fontconfig/Embedded fonts
### # -------------------------
### # Whether FFmpeg should use fontconfig for its subtitles
### # Default: false
### ffmpeg_fontconfig =

### # Defer to MEncoder when transcoding subtitles
### # --------------------------------------------
### # Whether FFmpeg should defer to MEncoder when there are subtitles that need
### # to be transcoded.
### # Both engines can handle subtitles, but MEncoder is more stable right now.
### # Default: true
### ffmpeg_mencoder_problematic_subtitles =
### # ---< Subtitles settings >---------------------------------------------------

### # Use ASS/SSA subtitles styling
### # -----------------------------
### # Whether MEncoder should use ASS/SSA subtitles styling.
### # Default: true
### mencoder_ass =

### # Fontconfig/Embedded fonts
### # -------------------------
### # Default: true
### mencoder_fontconfig =

### # Plaintext subtitles settings: Font scale
### # ----------------------------------------
### # The subfont text scale parameter used for subtitling without ASS.
### # Default: 3
### mencoder_noass_scale =

### # Plaintext subtitles settings: Font outline
### # ------------------------------------------
### # The subfont outline parameter used for subtitling without ASS.
### # Default: 1
### mencoder_noass_outline =

### # Plaintext subtitles settings: Font blur
### # ---------------------------------------
### # The subfont blur parameter used for subtitling without ASS.
### # Default: 1
### mencoder_noass_blur =

### # Plaintext subtitles settings: Margin (%)
### # ----------------------------------------
### # The subpos parameter used for subtitling without ASS.
### # Default: 2
### mencoder_noass_subpos =

### # DVD/VOBsub subtitles quality (0-4) (higher is better)
### # -----------------------------------------------------
### # Default: 3
### mencoder_vobsub_subtitle_quality =

### # ----------------------------------------------------------------------------
### # Transcoding Settings Tab: tsMuxeR Page
### # ----------------------------------------------------------------------------

### # Force FPS parsed from FFmpeg in the meta file
### # ---------------------------------------------
### # Default: true
### tsmuxer_forcefps =

### # Mux all audio tracks
### # --------------------
### # Default: false
### tsmuxer_mux_all_audiotracks =


### https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes

### :warning: Work in progress :construction: 