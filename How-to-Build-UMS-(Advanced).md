##### Please note this is for advanced users

**Prerequisite(s)**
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

## Configure Netbeans to look to the Code Folder
* Click on File --> Open Project

![Open Project](http://content.screencast.com/users/DeFlanko/folders/Snagit/media/cde09078-54c2-4339-b981-1cd00e7e62d6/03.04.2014-13.57.png)

* Find your UMSBuilder-1.6 folder and select the Code Folder

![Open Code folder](http://content.screencast.com/users/DeFlanko/folders/Snagit/media/4cdfa828-2498-47b6-b9be-d08d34292329/03.04.2014-14.00.png)

* Right click on Universal Media Server --> Git --> Remote --> Fetch..

![Fetch all Branches](http://content.screencast.com/users/DeFlanko/folders/Snagit/media/23836499-35b0-4f10-b6ee-fc3d6e8985d7/03.04.2014-14.03.png)

* Select the Top Radio button; Click Next.

![Fetch 2](http://content.screencast.com/users/DeFlanko/folders/Snagit/media/c24692e8-e10b-42fb-9295-fd27e86561e1/03.04.2014-14.04.png)

* Select All to get all remote Branches; and Finish.

![Fetch 3](http://content.screencast.com/users/DeFlanko/folders/Snagit/media/b1a1adae-d868-473d-a5e8-8f788b4539aa/03.04.2014-14.05.png)

### Build UMS
* Right Click on Universal Media Server --> Build with Dependencies 

![Build with Dependencies ](http://content.screencast.com/users/DeFlanko/folders/Snagit/media/28c92f9a-5fc3-4bbe-a2c1-1d1e25c16435/03.04.2014-15.15.png)

* Wait for Makensis to finish... (this part may take a while)

![Wait for MAKENSIS](http://content.screencast.com/users/DeFlanko/folders/Snagit/media/d049c554-bf2b-4e98-a53f-4855fc413fdf/03.04.2014-15.16.png)

* Once you see **BUILD SUCCESS** your done compiling.

![Build Success](http://content.screencast.com/users/DeFlanko/folders/Snagit/media/ce6aab7d-4e38-4c96-a986-d6d8ca0f1115/03.04.2014-15.17.png)

* Navigate back out to your `UMSBuilder-1.6\code\target` folder and run `UMS-Setup.exe`

![Double click to install](http://content.screencast.com/users/DeFlanko/folders/Snagit/media/a031537d-95bc-49a0-aca5-4adf96d1aeb5/03.04.2014-15.19.png)

...and now you'e installed the latest UMS build. 

## How to Complile from another branch of UMS.

_same steps as above, just this time_

* Right Click on `Universal Media Server`-->`Git`-->`Branch\Tag`-->`Switch To Branch`

![Switch Branch](http://content.screencast.com/users/DeFlanko/folders/Snagit/media/850074a5-e40e-487f-8ab7-916db05b98c9/03.04.2014-18.47.png)

* Click the `Branch` dropdown and select the Branch you desire.

![Select Branch](http://content.screencast.com/users/DeFlanko/folders/Snagit/media/e4555fc5-5962-4d3f-8b6b-d6cf93cdc44d/03.04.2014-18.49.png)

* [Compile like above][5] at this point...

* Done!


[1]:https://netbeans.org/downloads/
[2]:http://sourceforge.net/projects/unimediaserver/files/Official%20Releases/Windows/UMSBuilder-1.6.zip/download
[3]:https://github.com/UniversalMediaServer/UniversalMediaServer.git
[4]:http://bit.ly/1fFdP0I
[5]:https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/How-to-Build-UMS-(Advanced)#wiki-build-ums