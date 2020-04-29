# Overview
This page provides an overview of Nitik Gupta's contribution to the project- camera-based surveillance system.
# Video Outline

Demo Video Link:
[Link to Video](https://drive.google.com/file/d/1ZszjjUBBlUQtk3cMjoUdk1ettHDf3ymG/view?usp=sharing)

This video demonstrates:
Opencv based people counter applicatiion running on my beaglebone board. 

# Challenges
1) Opencv and python were new tools for me and developing an application for people detection was a challenging task.    
2) Running the application on beaglebone running my buildroot was the biggest problem. Acquiring the dependencies and 
   packages for buildroot image proved to be very time consuming and as a result, I had to switch to debian in order to 
   showcase my opencv application. 
3) My application originally used scipy, but it proved very challenging to port the scipy library to my buildroot image as 
   I result I had to use an application which did not use scipy.
4) I was unable to acquire dlib by sudo apt-get install or by pip so I had to build the package from a git repository in 
   order to run the dlib package needed by my application. 



### Lessons Learned
1) Working with multiple new technologies requires a lot of research. I understood that applications which work on 
   operating systems such as ubuntu and debian may not necessarily work easily on custom Linux images running on boards 
   with limited capabilities. The project dependencies should be understood properly before embarking on the project. 