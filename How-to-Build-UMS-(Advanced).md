##### Please note this is for advanced users

**Prerequisites**
* Install [Netbeans][1]
* Install [UMSBuilder][2]
* The UMS GitHub Repo path that can be copied from [here][3]
* Slight knowledge on [how GitHub works][4]...

***
## Install [UMSBuilder][2]
Extract the contents to a folder that you can remember to. 

Run one time the `Build for Windows.bat` so that the **Code** gets pulled from the Repo and built locally on your machine. (This step is a must for the first time Netbeans/UMS builder/user as this will setup all external dependencies. If you miss this step you will not be able to build UMS in Netbeans)  

## Install [Netbeans][1]
There are several flavors to download and install:

**Java SE**, **Java EE,** **C/C++**, **HTML5 & PHP**, and **All**

I chose ALL because "why not right?"

You can install Netbeans with the commandline argument "--javahome XXX" to use the JDK downloaded with UMSBuilder-1.6. For example:

`netbeans-8.0-windows.exe --javahome C:\path-to-extracted-UMSBuilder-1.9\JDK-1.7.80\`

## Configure Netbeans to look to the Code Folder
* Click on File --> Open Project

![Open Project](http://www.universalmediaserver.com/images/Wiki/Open_Project.png)

* Find your UMSBuilder-1.9 folder and select the Code Folder

![Open Code folder](http://www.universalmediaserver.com/images/Wiki/Open_Code_Folder.png)

* Right click on Universal Media Server --> Git --> Remote --> Fetch..

![Fetch all Branches](http://www.universalmediaserver.com/images/Wiki/Fetch_All_Branches.png)

* Select the Top Radio button; Click Next.

![Fetch 2](http://www.universalmediaserver.com/images/Wiki/Fetch_2.png)

* Select All to get all remote Branches; and Finish.

![Fetch 3](http://www.universalmediaserver.com/images/Wiki/Fetch_3.png)

### Build UMS
* Right Click on Universal Media Server --> Build with Dependencies 

![Build with Dependencies](http://www.universalmediaserver.com/images/Wiki/Build_With_Dependencies.png)

* Wait for Makensis to finish... (this part may take a while)

![Wait for MAKENSIS](http://www.universalmediaserver.com/images/Wiki/Wait_For_MAKENSIS.png)

* Once you see **BUILD SUCCESS** your done compiling.

![Build Success](http://www.universalmediaserver.com/images/Wiki/Build_Success.png)

* Navigate back out to your `UMSBuilder-1.6\code\target` folder and run `UMS-Setup.exe`

![Double click to install](http://www.universalmediaserver.com/images/Wiki/Double_Click_to_Install.png)

...and now you'e installed the latest UMS build. 

## How to Complile from another branch of UMS.

_same steps as above, just this time_

* Right Click on `Universal Media Server`-->`Git`-->`Branch\Tag`-->`Switch To Branch`

![Switch Branch](http://www.universalmediaserver.com/images/Wiki/Switch_Branch.png)

* Click the `Branch` dropdown and select the Branch you desire.

![Select Branch](http://www.universalmediaserver.com/images/Wiki/Select_Branch.png)

* [Compile like above][5] at this point...

* Done!


**Note**: In case you encounter NetBeans build error, many chance are that you will need to upgrade your Maven version to 3.1.1 or newer and apply it in Netbean following steps:
**Options > Java > Maven > Maven Home: Browse <select> < Open > Apply > OK**
More detailed informations can be found on [this forum topic][7].

  [1]:https://netbeans.org/downloads/
  [2]:http://sourceforge.net/projects/unimediaserver/files/Official%20Releases/Windows/UMSBuilder-1.6.zip/download
  [3]:https://github.com/UniversalMediaServer/UniversalMediaServer.git
  [4]:http://bit.ly/1fFdP0I
  [5]:https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/How-to-Build-UMS-(Advanced)#wiki-build-ums
  [6]:http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html
  [7]:http://www.universalmediaserver.com/forum/viewtopic.php?f=14&t=3582