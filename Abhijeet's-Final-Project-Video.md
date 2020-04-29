# Overview
This page provides an overview of Abhijeet Dutt Srivastava's contribution to the project- camera-based surveillance system.
*Video Outline*
Link
This video demonstrates:
The camera node capturing images periodically and publishing them over MQTT to the central node.
# Challenges
1) The biggest problem I faced was bringing up the WiFi on the raspberry pi. The Yocto build for raspberry pi does not naturally bring up WiFi as a part of its build. The reasons for this problem were: 
### Bitbake Target Mismatch
I was using rpi-basic-image as my bitbake target which did not support WiFi firmware for Raspberry Pi and provides basic features to boot up the Rpi. This issue was solved by switching to core-image-base.
### WiFi Firmware 
The firmware linux-firmware-rpidistro-bcm43430 needed to be included in the image using the IMAGE_INSTALL_append variable in local.conf, further the name of the package had been changed from brcm43430 to bcm43430. 
### wpa_supplicant
I edited the wpa_supplicant file before build to allow the Rpi to connect to my home router when wlan0 was turned on. 
         