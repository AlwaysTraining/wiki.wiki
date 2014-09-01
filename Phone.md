# Cyanogen 10.2 or 11 on Galaxy s3 relay
[Basic Documentation](http://wiki.cyanogenmod.org/w/Install_CM_for_apexqtmo)

## Downloads
* [Cyannogenmod](https://download.cyanogenmod.org/?device=d2tmo)
** 10.x produces random reboots
** [cm-11-20140104-SNAPSHOT-M2-d2tmo.zip worked for me](https://download.cyanogenmod.org/get/jenkins/53806/cm-11-20140104-SNAPSHOT-M2-d2tmo.zip)
* adb is for some hard to get for some reason
** [15 Second ADB Installer](http://click.xda-developers.com/api/click?format=go&jsonp=vglnk_jsonp_14095422874856&key=f0a7f91912ae2b52e0700f73990eb321&libId=7635d3a4-8e5e-433b-b193-03cb8b3ca545&loc=http%3A%2F%2Fforum.xda-developers.com%2Fshowthread.php%3Ft%3D2588979%26__utma%3D248941774.1134153752.1409542257.1409542257.1409542257.1%26__utmb%3D248941774.1.10.1409542257%26__utmc%3D248941774%26__utmx%3D-%26__utmz%3D248941774.1409542257.1.1.utmcsr%3Dgoogle%7Cutmccn%3D(organic)%7Cutmcmd%3Dorganic%7Cutmctr%3D(not%2520provided)%26__utmv%3D-%26__utmk%3D235127810&v=1&out=https%3A%2F%2Fwww.dropbox.com%2Fs%2Fpzhmrprqmg811as%2Fadb-setup-1.3.exe&ref=http%3A%2F%2Fwww.xda-developers.com%2Fandroid%2F15-second-adb-installer-gives-you-lightning-fast-adb-fastboot-and-driver-installation%2F&title=%5BTOOL%5D%20%5BWINDOWS%5D%20ADB%2C%20Fastboot%20and%20Drivers%20-%E2%80%A6%20%7C%20Android%20%7C%20XDA%20Forum&txt=Dropbox) installs to c:\adb
* [google apps] (http://wiki.cyanogenmod.org/w/Google_Apps) required to get play store

## Procedure to load zips
* Power Off
* Boot to recovery
** hold "vol up", "home", and "power"
** release as soon as it says booting to recovery in blue at top
* Wipe cache
* Wipe data, reset to factory
* select install zip
* select sideload
* run adb sideload cyanogen_download.zip
* run adb sideload gapps_download.zip
* reboot device