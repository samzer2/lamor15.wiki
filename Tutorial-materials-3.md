# Overview
In this tutorial you will learn how to recognise trained 3D object models. You will first model objects by rotating them in front of an RGB-D camera. These objects can then be recognised by a recognition component via a ROS service call. You will also learn how much you can (or can't) trust recogniser responses.

This tutorial requires installation of a specific vision library, which is part of the STRANDS repositories.

# The V4R (Vision for Robotics) library
This library is part of the STRANDS repositories 'https://github.com/strands-project/v4r'. The library itself is independent of ROS, so it is built outside ROS catkin. There are wrappers for ROS 'https://github.com/strands-project/v4r_ros_wrappers', which can then be placed inside the normal catkin workspace.

## Dependencies
* Qt 4 (http://qt-project.org/) 
* Boost (http://www.boost.org/) 
* Point Cloud Library 1.7.x (http://pointclouds.org/) 
* Eigen3 (http://eigen.tuxfamily.org/) 
* OpenCV 2.x (http://opencv.org/) 
* Ceres Solver 1.9.0 (http://ceres-solver.org/) 
* OpenGL GLSL mathematics (libglm-dev)
* GLEW - The OpenGL Extension Wrangler Library (libglew-dev)
* libraries for sparse matrices computations (libsuitesparse-dev)

## Installation
Clone 'https://github.com/strands-project/v4r' somewhere on your computer, e.g. `~/somewhere/v4r/') and build using cmake:
```
cd ~/somewhere
git clone 'https://github.com/strands-project/v4r'
cd v4r
mkdir build
cd build
cmake ..
make
sudo make install (optional)
```
Now you can install the STRANDS ros wrappers. Clone v4r_ros_wrappers into your catkin workspace:
```
cd my_catkin_ws/src
git clone https://github.com/strands-project/v4r_ros_wrappers.git
cd ..
```
Then call catkin_make once. If you chose not to install the V4R library (optional point above) you will get an error regarding V4RModules.cmake. This is easy to fix:
```
cd my_catkin_ws/build
ccmake ../src
```
Locate the option `V4R_DIR` and set it, according to where you build V4R library, e.g.:
```
V4R_DIR   /home/somewhere/v4r/build
```
Then call catkin again, and all should now compile fine.

# Object modelling
First you have to model all the objects you want to recognise later. You use an offline tool for this, the RTM Toolbox.

* Place the object on a flat surface on a newspaper or something similar. This allows you to rotate the object without touching it. The texture on the newspaper also helps view registration. The pictures below were taken with the object on a turn table, which is the most convenient way of rotating the object.
* Start the modelling tool: ~/somewhere/v4r/bin/RTMT
* Press "Camera Start": You should now see the camera image  
  ![](images/object-modeling-01.png)
* Press "ROI Set" + click on the flat surface next to the object  
  ![](images/object-modeling-02.png)
* Press Tracker Start: you now see the tracking quality bar top left  
  ![](images/object-modeling-03.png)
* Rotate 360 degrees, the program will generate a number of keyframes.  
  **IMPORTANT:** Do not touch the object itself while moving it.  
  ![](images/object-modeling-04.png)
  ![](images/object-modeling-05.png)
* Press "Tracker Stop"
* Press "Camera Stop"
* Press "Pose Optimize" (optional): bundle adjustment of all cameras (be patient!)
* Press "Object Segment": The object should already be segmented correctly thanks to the ROI set previously  
  ![](images/object-modeling-06.png)
  You can check segmentation (< > buttons), and you can click to wrong segmentations (undo) or add areas.
* Press "Object ...Ok"  
  ![](images/object-modeling-07.png)
  ![](images/object-modeling-08.png)
* Press "Store for Recognizer": saves the point clouds in a format for object recognition. You will be asked for an model name.
* Press "Store for Tracker": save a different model suitable for tracking
* If the 3D point cloud visualization is activated +/- can be used to increase/ decrease the size of dots

This is a convenient way to model objects with the STRANDS robots. Put the objects on something elevated (a trash can in this case) to bring it within a good distance to the robot's head camera.

![](images/object-modeling-09.jpg)

## Configuration options:
* Set data folder and model name:  
  (File -> Preferences -> Settings -> Path and model name)
* Configure number of keyfames to be selected using a camera rotation and a camera translation threshold:  
  (File -> Preferences -> Settings -> Min. delta angle, Min. delta camera distance)

## Trouble shooting
* If you press any of the buttons in the wrong order, just restart.
* If you do not get an image, there is a problem with the OpenNI device driver.
Check the file `/etc/openni/GlobalDefaults.ini`, set `UsbInterface=2` (i.e. BULK).

# Object recognition
With the models created above you can now call the object recognition service within the STRANDS system.

![](images/object-recognition-01.png)

## Trouble shooting
* If you get an error like this
```
terminate called after throwing an instance of 'flann::FLANNException'
  what():  Saved index does not contain the dataset and no dataset was provided.
[recognition_service-2] process has died [pid 17534, exit code -6, cmd /home/mz/work/STRANDS/code/catkin_ws/devel/lib/singleview_object_recognizer/recognition_service __name:=recognition_service __log:=/home/mz/.ros/log/61fb16b8-4afc-11e5-801d-503f56004d09/recognition_service-2.log].
log file: /home/mz/.ros/log/61fb16b8-4afc-11e5-801d-503f56004d09/recognition_service-2*.log
```
locate the file `sift_flann.idx`, probably right in your catkin workspace or in `~/.ros`, and remove it.