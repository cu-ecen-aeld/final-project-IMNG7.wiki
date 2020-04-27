# Overview
To build a custom linux distribution for a beagle bone black Rev C and Raspberry Pi 3 Model B and develop an application which makes use of features offered by an embedded OS. We want to utilise new software which we have not used before which are:

1. OpenCV library
 
2. Implementing a camera module

3. MQTT mosquitto package

![Sytem Overview](https://github.com/cu-ecen-5013/final-project-IMNG7/blob/master/New_Project_Overview.jpeg)

# Project Update
### Update on the recent project status:

Our initial idea was using opencv to count the number of people who enter a room and publish their images over MQTT to a central node. 

The Central server's main task is to subscribe images over MQTT from the camera nodes and add a timestamp and record the images.

The Central server receives the data in proper format over MQTT subscribe, by employing a script which is provisioned to receive continuous packets of data and store them appropriately to while maintaining the integrity of the image being received. The received image is then suitably renamed using a timestamp after which it is stored in the local memory of the Beaglebone-Black board memory.

Originally, we had planned to execute the OpenCV application on both the camera modules. However we were unable to do so, because of cv2 package dependency issues. Our original OpenCV application used sciPY which proved to have too many dependencies to build in the short duration of time, we switched to another implementation which would detect a person without sciPY, however it too required dnn modules which we were unable to add to our image. We are demonstrating the OpenCV application on debian on the Beaglebone board, while on the Raspberrypi based camera module we have an image being captured and published over MQTT to the central node periodically.

### Below is the current representation of our project:

![New System Overview](https://github.com/cu-ecen-5013/final-project-IMNG7/blob/master/System%20Overview%20updated.jpeg)

# Hardware Platform
2 - Beaglebone Black Rev C 

2 - ESP8266 WiFi Modules for providing wireless connectivity to beaglebone black 

1 - Raspberry Pi 3 Model B

Linux on beaglebone black using Buildroot
https://beagleboard.org/p/30847/yocto-on-beaglebone-black-9ae649
https://jumpnowtek.com/beaglebone/BeagleBone-Systems-with-Yocto.html

Linux build on Raspberry Pi 3 Model B using Yocto 
https://hub.mender.io/t/raspberry-pi-3-model-b-b/57
https://jumpnowtek.com/rpi/Raspberry-Pi-Systems-with-Yocto.html

Borrowed 3 Beaglebone Black Rev C development boards from department

# Open Source Projects
### 1. OpenCV: (Open Source Computer Vision Library) 
OpenCV is an open source computer vision and machine learning software library. OpenCV was built to provide a common infrastructure for computer vision applications and to accelerate the use of machine perception in the commercial products. 

More Projects Used:
### 2. People Counter by Adrian Rosebrock
Tutorial on how to build a “people counter” with OpenCV and Python.
### 3. OpenCV Object Tracking by Adrian Rosebrock
Some of the components used in this project will be implemeted to help in the people counter.

### Note: Further references will be added as the project progresses. 
# Previous Content

The following are the important aspects of the course curriculum that would be leveraged for our project development.

They are broadly divided into the following categories:
### 1. Embedded System Custom Image Generation
### 2. File operations
### 3. Multi-threading and Synchronization
### 4. Version Control


## Embedded System Custom Image Generation:

Custom Linux-Based Embedded Image generation was a very important knowledge gained during the course of the curriculum.
The task was accomplished mainly by two approaches:
-> Buildroot based image generation
-> Yocto based image generation.

The Buildroot image generation process basically focuses on simplicity. The core Buildroot tool is kept small and makes it easy to use and understand. The image that is created is minimal and thus building/developing a system is faster in this approach. The output from this approach is a root file-system image. There is a root file-system layout that can be applied to the generated image and the required tree could be obtained.

The Yocto image generation process basically is a layered approach. Yocto tries to be versatile and support a wide range of embedded systems. One could specify the recipes that specify what software to be built. The layers specify what recipes could be used to in turn indicate what features could be added to the Yocto image generated. The main advantage of using Yocto is that, it supports a wide variety of images that could be used, thus providing more options.



## File Operations:

The driver level file operations is another important skill gained during the curriculum. File creation and operations on them with different file permissions is an important aspect on the driver level. Socket as well as client implementation is another important experience gained that we would be incorporating during our project development.


## Multi-threading and Synchronization:

This is a very important fundamental that one must have in their skill-set if one wishes to provide simultaneous execution of two or more parts of the program (threads) to maximize utilize CPU time. The multi-threading approach could well be used in our project for communication of feeds from different camera modules.This is a very important case when the synchronization needs to be done to maintain seamless operation and avoid data/resource race scenarios and corruption. Features like time-stamping, signalling mechanism and interrupt features could be added on to the camera image's fingerprint information.


## Version Control:

Version control is a very important tool, that every professional must utilize to manage changes and configurations of a project/product development.Git version control is a very important open source tool used by professionals/corporations worldwide. It allows to check files for modifications and keeping track for the contributions by individuals. It also allows one to revert to a previous stage of development in scenarios when a recent contribution leads to an undesired outcome. One could use this tool to extend the development to professionals/client for multiple purposes.

# New Content

### Camera Interface: 
New modules would be created that will include the method to interace the camera with the Linux Kernel.

### Image Processing Implementation: 
.py files will be created to implement image processing content for the camera interface.

### MQTT based client-server: 
Includes Mosquitto Module to initiate a Wireless communication between the clients containing the camera and the central control server.

### Interfacing Beaglebone black with ESP8266:
Using the ESP8266 as a wifi module to support the MQTT protocol.

# Shared material
N/A

### Note: Further references will be added as the project progresses.

# Source Organization 
Raspberry Pi Yocto Implementation: https://github.com/cu-ecen-5013/final-project-KaiserS0ze

OpenCV Implementation: https://github.com/cu-ecen-5013/final-project-IMNG7

Beaglebone Buildroot Build Implementation: https://github.com/cu-ecen-5013/final-project-GitRaka

# Team Members
### 1. Abhijeet Dutt Srivastava
Raspberry Pi Camera module setup
### 2. Nitik Gupta
Beaglebone Black Camera module setup
### 3. Rakesh Kumar
Beaglebone Black Central Server device setup


# Schedule Link
[Schedule](https://github.com/cu-ecen-5013/final-project-IMNG7/wiki/Schedule)

# Student Issues
Remote interaction issues due to Covid-19

# Project Goals and Motivation
Our project is a camera based surveillance system. 

![](https://github.com/cu-ecen-5013/final-project-IMNG7/blob/master/Project%20Overview.jpeg)
In this project we will have,

Two camera modules(nodes) which use OpenCV to identify when a person approaches the camera.
One central device (Hub) which acts as the command centre and stores all of the data sent by the nodes.

The nodes will perform a basic analysis to keep a count of the number people who have entered or exited a room. 
The nodes will capture images whenever a person is identified.
The images along with a timestamp will be stored in local memory.
The images and analysis will be periodically published to a central device (Hub)

The hub will have the main storage of the network to store all of the data sent by the nodes. 

The network will be MQTT based to utilise publish/subscribe model.

Publish/Subscribe Model   
The nodes will act as publisher and will be associated with a topic. The hub will act as a subscriber and will have the ability to subscribe from any topic at any point at which time the nodes will have to send any data in their respective local storage.
    
