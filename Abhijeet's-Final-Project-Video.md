# Overview
This page provides an overview of Abhijeet Dutt Srivastava's contribution to the project- camera-based surveillance system.
# Video Outline

[Abhijeet's Demo Video](https://drive.google.com/open?id=1PFwrT4SPEeMsbHa73y0mGxUhRWdOOVUM)

This video demonstrates:

The Raspberry Pi camera node taking pictures periodically using pi-cam and publishing it over MQTT to a laptop running Rakesh's subscriber script.  

# Challenges
1) One of the problems I faced was bringing up the WiFi on the raspberry pi. The Yocto build for raspberry pi does not naturally bring up WiFi as a part of its build. The reasons for this problem were: 
Bitbake Target Mismatch
I was using rpi-basic-image as my bitbake target which did not support WiFi firmware for Raspberry Pi and provides basic features to boot up the Rpi. This issue was solved by switching to core-image-base.
WiFi Firmware 
The firmware linux-firmware-rpidistro-bcm43430 needed to be included in the image using the IMAGE_INSTALL_append variable in local.conf, further the name of the package had been changed from brcm43430 to bcm43430. 
wpa_supplicant
wpa_supplicant file needed to be setup to connect to a LAN. I edited the wpa_supplicant in yocto build directory so the Rpi could connect to the LAN after wlan0 was setup

2) Acquiring and adding packages according to the needs of my application was a big issue. There was a learning curve involved as well as I did not understand whether to add the packages as IMAGE_INSTALL_append or CORE_IMAGE_EXTRA_INSTALL. 
Python3 imutils was not available in the meta-python layer and this was required to run my python script, to solve this problem I added pip3 to my yocto image, however pip3 requires time to be synchronised which I did by adding the ntp package to yocto.    

3) I had some problems understanding how to add a custom layer to yocto. I had some trouble writing a recipe for adding my image capturing and publishing program.

### Lessons Learned

1) How to add packages. I learned how to locate layers and recipes for my application. I also learned a little too late the use of the command bitbake -s | grep package, using this command I was able to find packages very easily. 
2) Don't trust posts on pipermail older than a year ago.
3) Understanding application dependencies should be done as a part of the preliminary research.
4) Project definition based on new technologies should be simple. 