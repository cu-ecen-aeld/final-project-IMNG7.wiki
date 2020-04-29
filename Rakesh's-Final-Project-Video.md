# Overview
This page provides an overview of Rakesh Kumar's contribution to the AESD Final Project Camera-based surveillance system.

# Demo Video Outline

[Click to view the Demo Video](https://drive.google.com/open?id=1SrvMy5rXpyNd6y0HnhTu89mIBbYU5DEl)
* This video will demonstrate the successful setup of ethernet for the BeagleBone Black and successful connection
  with the outside network through the local network.
* Successful setup of the MQTT Subscriber and data communication through MQTT publish.
* Data/Image reception, time-stamping and storage on BBB over multiple MQTT topics.

# Challenges

There were several challenges faced during the course of the project development:

* Installing all the required packages and modules to get the ethernet running, along with dhcp and setting up 
  the interface file to get the ethernet up and running [also even though every thing was done fine, didn't know 
  that "ifup" command needed to be used to to get the network running.]

* Complications regarding the incorporation of python3, python, pip, pip3 and paho-mqtt libraries and their 
  dependencies were faced and considerable time spent on the resolving the same.

* Understanding the MQTT arguments to get the desired results was a challenge. Also since there are two camera 
  nodes that would be trying to publish to the Central server node, the handling of multiple topics was a 
  challenge that had to be handled and executed appropriately. So current implementation now has Data/images 
  that could be published over multiple topics to the Central server's Subscriber.

* Another issue that cropped and troubled for a significant amount of time was when suddenly I couldn't ssh into
  my BeagleBone Black, fortunately/unfortunately my VMware Workspace trial ended and after moving on with VMware 
  player, the issue ceased coming and I could then move ahead with further progress.

* The implementation for receiving the full image over the MQTT Subscriber [since MQTT has a payload restriction] was another challenge faced but 
  successfully handled.

# Lessons Learned

* Developing the flow of the whole project and catering to as much scenarios as possible is always better 
  since hidden and unpleasant surprises could be a real trouble later. This is required and would be better 
  appreciated since we were in the face of COVID-19.
* Understanding the goal one is trying to achieve and what is capable with the development board you choose is 
  another important factor to set realistic and achievable goals.
* Documenting one's problems, work, achievements as much as possible and in as much detail as possible is 
  required to get acknowledged for the work/process one goes through and helps others understand it better.