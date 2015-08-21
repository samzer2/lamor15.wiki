# Object modeling
## Install RTM Toolbox
### Dependencies
* Qt 4 (http://qt-project.org/) 
* Boost (http://www.boost.org/) 
* Point Cloud Library 1.7.x (http://pointclouds.org/) 
* Eigen3 (http://eigen.tuxfamily.org/) 
* OpenCV 2.x (http://opencv.org/) 
* Ceres Solver 1.9.0 (http://ceres-solver.org/) 
* OpenGL GLSL mathematics (libglm-dev)

### Compiling
```
tar -xvzf RTMT.tgz
cd RTMT 
mkdir build 
cd build 
cmake .. 
make 
sudo make install (optional) 
```
## Model an object
* Place the object on a newspaper or something similar. This allows you to rotate the object without touching it. The texture on the newspaper also helps view registration.
* Start the modelling tool: bin/rtmtModelling-oni
* Press the buttons...
  * Camera Start: You should now see the camera image
  TODO INSERT IMAGE
  * ROI Set: Define a ROI (optional): press SetROI and click e.g. to the turntable
  + Start Tracker
  + Stop Tracker/ Camera
  + Optimize Poses (optional): bundle adjustment of all cameras (be patient!)
  + Segment Object: 
    click to the object, 
    check segmentation (< > buttons), 
    click to wrong segmentations (undo) or add areas
  + Store for Recognizer: saves the point clouds in a format for object recognition
  + Store for Tracker
  
- If the 3d point cloud visualization is activated +/- can be used to increase/ decrease the size of dots

- Configurations:
  + Set data folder and model name 
    (File -> Preferences -> Settings -> Path and model name)
  + Configure number of keyfames to be selected 
    by a camera rotation and a camera translation threshold
    (File -> Preferences -> Settings -> Min. delta angle, Min. delta camera distance)
  + Instead of clicking to the object the ROI can be used for segmentation 
    (File -> Preferences -> ROI Settings -> Use ROI for object segmentation)

## Trouble shooting
If the OpenNI device is not recognized check the USB configuration in "/etc/openni/GlobalDefaults.ini" (FW/BULK)