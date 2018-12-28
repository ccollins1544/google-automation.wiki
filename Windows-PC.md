## 1. Windows PC

**You will need push2run installed for all of these scripts to work. Can be downloaded [here](http://www.push2run.com/Push2RunSetup.exe)**

#### 1.1 Set Computer Volume
Files Needed:
* **[Set computer volume.p2r](https://github.com/ccollins1544/google-automation/blob/master/push2run/Set%20computer%20volume.p2r)** package
* **[setvolume.bat](https://github.com/ccollins1544/google-automation/blob/master/assets/setvolume.bat)** script
* **nircmd.exe*** - Can be downloaded from this repo [here](https://github.com/ccollins1544/google-automation/blob/master/assets/nircmd-x64.zip) or the official site [here](http://www.nirsoft.net/utils/nircmd.zip)

Save all these files in __ C:\Windows\AdminArsenal\ __ and double click on **Set computer volume.p2r** once you have it downloaded. It should automatically load into your push2run program and look like this,
![set-computer-volume](https://github.com/ccollins1544/google-automation/blob/master/img/set-computer-volume.png)

**Extra Notes:** The command used is,
```
"C:\Windows\AdminArsenal\nircmd.exe" setsysvolume %vol%
```
Where **%vol%** is set based on what get's passed into the batch file as the "**volume percentage**" value. If you look in the batch file you'll see I couldn't just set vol=50 to get 50% volume. The value "**32818**" represents **50**% volume. That's just how nircmd works I guess but I went ahead and set all the possible conversions from 1%-100% for you in the batch file. 

******
[back](Home)