Headless mode, also called Daemon mode, is a non Graphical User Interface (GUI) mode.  
Meaning that you can only interact with UMS through interfaces like the web browsers.  
Sometimes, graphical interface, or at least translucency, are not supported by the operating system, like [Puppy Linux](http://puppylinux.com/) or [X2GO](https://wiki.x2go.org/doku.php), so running UMS headless is the only way.
***

### In Linux
UMS can be run in headless mode only. For that you need to run it with `./UMS.sh console` or `./UMS.sh headless` command line.  
UMS can also be installed as headless mode. More instructions can be found [here][1] and [there][2].  
Running as a service requires to open the 5001 and 9001 ports in the firewall.  
Running as a service allows UMS to be still available, usable even if your are logged out of your account.  
If you're running headless you can't enable trace mode from the GUI, so you need to add "trace" after "UMS.sh" on the command line: `./UMS.sh trace`

### In Windows
Right click on the UMS icon link and select "Properties", then select "Shortcut" tab. In the "Target" box add `headless`. After that you will need to "Apply" and validate with "OK" and you'll be done.  
You can now run it manually or put this link in the "start up" menu of Windows.  

Example:  
`"C:\Program Files\Universal Media Server\UMS.exe" headless`

### In [Macintosh][6]
Open a Terminal windows and type the following command lines:  
`cd /Applications/Universal\ Media\ Server.app/Contents/Resources`  
`java -jar /Applications/Universal\ Media\ Server.app/Contents/Java/ums-6.5.1-jar-with-dependencies.jar headless`

**Note**: The name of the JAR must be adapted to the version used obviously.  
Running UMS headless and GUI simultaneously is possible, as long as they have different configurations, that mean  different folders with different databases, and different ports configured.

***
  * Next: [Mac OS X issue][3]
  * Previous: [DVD encryption][4]
  * Top: [Index][5]

   [1]: http://www.slsmk.com/how-to-install-universal-media-server-ums-on-ubuntu-in-headless-mode/
   [2]: http://www.universalmediaserver.com/forum/viewtopic.php?f=3&t=1240&start=10#p7392
   [3]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Mac-OS-X-issue
   [4]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/DVD-encryption
   [5]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/index
   [6]: https://github.com/tofi86/universalJavaApplicationStub