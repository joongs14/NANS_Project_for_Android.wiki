<ISSUES 2017.08.29>

#Wiki 
Current NANS project supports Android 5.1.1(Lollipop) 
Master branch is lineage OS. So this need to edited 
Developer's Guide link is just same page.  
  
#Quick Start Guide 
Hardware 
Google Nexus serires – Need to classify the model (e.g., Nexus 5 and above …) 
Software  
A Linux -> Need to classify the version. (16.04 has some issue during 5.1.1 build like the forum thread) 
JDK 7 -> need to classify wherther openJDK is possibile or not. And android site's initialize doc only mentions openjdk8. But 5.1.1 need jdk (or openjdk) 1.7 
 
Downloading NANS source trees 
Need to classify 5.1.1 or 7.1.2 on this guide  
 
Downloading proprietary binaries  
There are several drivers in 5.1.1. So need to classify which one is right 
 
Build the code 
Building 5.1.1 on Ubuntu 16.04 has below issues. (I met 1, 3) 
https://community.nxp.com/docs/DOC-331316 
1) OpenJDK  
2) recipe for target 'out/host/linux-x86/obj32/lib/libc++.so' failed 
=> for me issue was solved by cp ld.gold  
(I also did fix HOST_x86.commom.mk. But only this was not working. I am not sure both are needed or cp ld.gold is only needed) 
 
 
#NANS Framework Dev Guide Doc 
AVD with master build  
I have experienced connection drop during repo sync.  
I tried again. But the result was same.  
 
Sudo apt-get install an package is needed before brunch 
 
Error cannot find symbol: gsmcdmaconnection.java  
Setting global connected line identification + phone.getsubid()... 
I couldn't solve this.
 
#Etc 
There are so much time needed. So it would be helpful to mentioned expected time. For me to download source, 2+ hours are required. And to build image for android device, 2+ hourse required. (But I suffered with many issues. So the entire time is much longer than the actual...) Additionally my machine is i5, ram8g, hdd 1T) 
 
#Forum 
I also get the R.java error. (including comment related) mentioned /packages/Settings … -> Path are wrong is missing. So I couldn't edit to solve.  
 
#Installation  
Install NANS SDK 
.\local\Android\platform -> wrong path 
=> .\local\Android\sdk\platforms\android-25 
 
NANS 5.1.1?  
Installed OS is 5.0 version. So SDK version is 21.  
And Nouga(7.1.1 sdk 25) is confused  
  
Install NANS system image 
Path is wrong  
=> local/android/sdk/system-image-android-25/google-apis/x86 