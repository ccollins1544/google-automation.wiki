# Windows PC
**You will need push2run installed for all of these scripts to work. Can be downloaded [here](http://www.push2run.com/Push2RunSetup.exe)**

Most of the p2r scripts are pretty straight forward and you can just download them from the assets folder and double click on them to get them loaded. So I probably wont list them all out here just the ones that are more complex. You can easily see how they work by looking at the configuration settings.

#### Table of Contents
|             #                   | Section                                       | Short Description                          |
|:-------------------------------:|:----------------------------------------------|:-------------------------------------------|
| [1](#1-set-computer-volume)     | [Set Computer Volume](#1-set-computer-volume) | Set computer volume with google assistant. |
| [2](#2-close-all-programs)      | [Close All Programs](#2-close-all-programs)   | Close all running programs on your PC.     |
| [3](#3-shutdown-pc-restart-pc)  | [Shutdown PC](#3-shutdown-pc-restart-pc)      | Shutdown computer with google assistant.   |

******
## 1. Set Computer Volume
Files Needed:
* **[Set computer volume.p2r](https://github.com/ccollins1544/google-automation/blob/master/push2run/Set%20computer%20volume.p2r)** package
* **[setvolume.bat](https://github.com/ccollins1544/google-automation/blob/master/assets/setvolume.bat)** script
* **nircmd.exe*** - Can be downloaded from this repo [here](https://github.com/ccollins1544/google-automation/blob/master/assets/nircmd-x64.zip) or the official site [here](http://www.nirsoft.net/utils/nircmd.zip)

Save all these files in __C:\Windows\AdminArsenal__ and double click on **Set computer volume.p2r** once you have it downloaded. It should automatically load into your push2run program and look like this,
![set-computer-volume](https://github.com/ccollins1544/google-automation/blob/master/img/set-computer-volume.png)

**Extra Notes:** The command used is,
```
"C:\Windows\AdminArsenal\nircmd.exe" setsysvolume %vol%
```
Where **%vol%** is set based on what get's passed into the batch file as the "**volume percentage**" value. If you look in the batch file you'll see I couldn't just set vol=50 to get 50% volume. The value "**32818**" represents **50**% volume. That's just how nircmd works I guess but I went ahead and set all the possible conversions from 1%-100% for you in the batch file.

******
## 2. Close All Programs
Files Needed:
* **[Close all programs.p2r](https://github.com/ccollins1544/google-automation/blob/master/push2run/Close%20all%20programs.p2r)** package
* **[close-all-programs.bat](https://github.com/ccollins1544/google-automation/blob/master/assets/close-all-programs.bat)** script
* **[close-all-programs.ps1](https://github.com/ccollins1544/google-automation/blob/master/assets/close-all-programs.ps1)** script

Download all files. Save the .bat and .ps1 files in __C:\Windows\AdminArsenal__ and double click on **Close all programs.p2r** and it should automatically load into your push2run program.

This one is pretty straight forward, the trick was getting it to close all programs but "Push2Run". Also the .bat file should run the ps1 with Administrator privileges bypassing the UAC popup.

[top](#table-of-contents)

******
## 3. Shutdown PC & Restart PC
* **[shutdown.p2r](https://github.com/ccollins1544/google-automation/blob/master/push2run/shutdown.p2r)** package
* **[Restart.p2r](https://github.com/ccollins1544/google-automation/blob/master/push2run/Restart.p2r)** package
* **[shutdown_manual.bat](https://github.com/ccollins1544/google-automation/blob/master/assets/shutdown_manual.bat)** script

Download all files. Save the .bat file in __C:\Windows\AdminArsenal__ and double click on the **p2r** files and they should automatically load into your push2run program.

shutdown.p2r - Will shutdown your computer in 60 seconds.
Restart.p2r - Will restart your computer in 60 seconds. If you look at the settings for this you'll see that we can run commands directly in the push2run program. So I didn't necessarily have to write a shutdown.bat file I could have done it the same as the restart.p2r. This was a new feature added after I made the shutdown.p2r.

******

[top](#table-of-contents)

******
[back](Home)
