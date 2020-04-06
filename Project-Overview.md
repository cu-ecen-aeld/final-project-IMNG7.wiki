# Overview
## Motivation: 
To build a custom linux distribution for a beagle bone black (Version) and Raspberry Pi (Version) and develop an application which makes use of features offered by an embedded OS. We want to utilise new software which we have not used before which are:
OpenCV library 
Implementing a camera module
MQTT mosquitto package


## Project Description and Goals
Our project is a camera based surveillance system. 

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
    
# Hardware Platform
2 - Beaglebone Black Rev C 
2 - ESP8266 WiFi Modules for providing wireless connectivity to beaglebone black 
1 - Raspberry Pi 3 Model B

Linux on beaglebone black using Yocto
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
# Source Organization 
# Team Members
### 1. Abhijeet Dutt Srivastava
### 2. Nitik Gupta
### 3. Rakesh Kumar

# Schedule Link
# Student Issues
# Project Goals and Motivation
