Right click on the UMS icon in the TaskBar and select _Web interface_.  
It will open UMS web interface in your web browser.

From UMS.conf

## Web port  
 --------  
The port that the web interface can be accessed by.  
Note: Users can try to use port 80 in case that port is not being used by
another program. Port 80 has an benefit that is not necessary to explicitly
define the port and only localhost (e.g. http://192.168.0.100) is needed to
open the web interface.  
Also the web interface can be opened only by http://[pc name] which is useful
in case the DHCP is used in the network and the address for the PC running UMS
is assigned dynamically.
Example: 7000, which means the web interface is at localhost:7000  
Default: 9001  
`web_port =`

## Web enable  
 ----------  
Whether the web interface will be loaded and accessible  
Default: true  
`web_enable =`

## Web path  
 --------  
Path to where the UMS web files (like javascripts etc) are to be found.  
Default: web  
`web_path =`

## Web authentication  
 ------------------  
Whether to force authentication or not over the web interface.  
Default: true  
`web_authenticate =`

## Web width and height  
 --------------------  
Width and height of the player in the web browser.  
Default: 720 and 404  
`web_width =`  
`web_height =`

## Web size  
 --------  
Set the size of the player as a wxh string.  
Default: use web_height and web_width defaults  
`web_size =`

## Web continue  
 ------------  
Continue automatically.  
One setting per media type  
Default: true for audio, false for others  
`web_continue_audio =`  
`web_continue_image =`  
`web_continue_video =`

## Web loop  
 --------  
Loop at the beginning and end of a folder.  
If set, pressing "next" on the last media in a folder will play the first in
the folder, and vice versa.  
One setting per media type.  
Default: true for audio, false for others  
`web_loop_audio =`  
_web_loop_image =_  
_web_loop_video =_

## Web Image slide show delay  
 --------------------------  
Number of milliseconds to wait before showing the next image automatically.  
Requires web_continue_image to be true.  
Default: 0 meaning you have to manually go to the next image.  
`web_image_show_delay =`

## Web Threads  
 -----------  
How many threads/connections/user requests the web server can have at the same time.  
Maximum: 100  
Default: 30  
`web_threads =`

## Web flash  
 ---------  
Use flash player by default.  
Default: false  
`web_flash =`

## Web subtitles  
 -------------  
Force subtitles to be transcoded on top of the video.  
Default: false  
`web_subtitles_transcoded =`

## Other web settings  
 ------------------  
# Not documented  
`web_chrome_mkv_as_webm_spoof =`  
`web_firefox_linux_mp4` 