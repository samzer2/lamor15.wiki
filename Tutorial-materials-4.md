# Tutorial on Qualitative Spatial relations and human tracking

## Human tracking

The STRANDS project uses a Kalman Filter based human tracker that provides you with the `x,y,theta` position of the humans and their velocity vector. The tracker can be found here: https://github.com/strands-project/strands_perception_people/tree/indigo-devel/bayes_people_tracker

A short video explaining how it works, can be found [here](https://www.youtube.com/watch?v=zdnvhQU1YNo).

### Using the emulator in simulation

Starting the people tracker emulator in simulation requires the simulator to be running a human environment:

```
roslaunch strands_morse uol_bl_morse.launch env:=uol_bl_human
```

for the full simulation or

```
roslaunch strands_morse uol_bl_morse.launch env:=uol_bl_human_fast
```

for the fast wireframe mode. In the fast mode, the human can be seen everywhere in the environment, whereas in the normal mode the robot can only see the human when its camera can see it.
In addition to the simulator, run the navigation

```
roslaunch strands_morse uol_bl_nav2d.launch
```

When both of are running, you can launch the emulator:

```
rosrun people_tracker_emulator posestamped_to_ppl_tracker_msgs.py
```

Please see below for a description of the provided output and the visualisations.

### Using the people tracker on the robot

Starting the people tracker on the robot is as easy as running:

```
roslaunch perception_people_launch people_tracker_robot.launch machine:=$HEAD_PC user:=lamor
```

In the following the most important parameters:

* `machine` _default = localhost_: Determines on which machine this node should run. Ideally this machine should be connected to the Asus Xtion it uses. Use `machine:=$HEAD_PC`
* `user` _default = ""_: The user used for the ssh connection if machine is not localhost. Use `user:=lamor`
* `tf_target_frame` _default = /map_: The coordinate system into which the localisations should be transformed
* `log` _default = false_: Log people and robot locations together with tracking and detection results to message_store database into people_perception collection. Disabled by default because if it is enabled the perception is running continuously.

### Provided output

The tracker publishes the following:
* `pose`: A `geometry_msgs/PoseStamped` for the clostes person. Orientations are based on velocity and therefore undefined for stationary people.
* `pose_array`: A `geometry_msgs/PoseArray` for all detections. Orientations are based on velocity and therefore undefined for stationary people.
* `people`: A `people_msgs/People` for all detections. Can be used for layerd costmaps.
* `marker_array`: A `visualization_msgs/MarkerArray` showing little stick figures for every detection. Figures are orient according to the direction of velocity.
* `positions`: A `bayes_people_tracker/PeopleTracker` message. See below. 

```
std_msgs/Header header
string[] uuids             # Unique uuid5 (NAMESPACE_DNS) person id as string. Id is based on system time on start-up and tracker id. Array index matches ids array index
geometry_msgs/Pose[] poses # The real world poses of the detected people in the given target frame. Default: /map. Array index matches ids/uuids array index
float64[] distances        # The distances of the detected persons to the robot (polar coordinates). Array index matches ids array index.
float64[] angles           # Angles of the detected persons to the coordinate frames z axis (polar coordinates). Array index matches ids array index.
float64 min_distance       # The minimal distance in the distances array.
float64 min_distance_angle # The angle according to the minimal distance.
```

The poses will be published in a given `target_frame` (see below) but the distances and angles will always be relative to the robot in the `/base_link` tf frame.

### Visualising the output

![Tracker visualisation](images/tracker_rviz.png)

The tracker provides a pose array which gives you the position and orientation of the human (green arrow) and a a marker array visualising the human position with a stick figure. The can easily be added in rviz to achieve above visualisation.

### Configuring the tracker

The people tracker uses sensor fusion to achieve the best possible results. Adding your own detectors just requires to alter the config file:

```
bayes_people_tracker:
    filter_type: "UKF"                                         # The Kalman filter type: EKF = Extended Kalman Filter, UKF = Unscented Kalman Filter
    cv_noise_params:                                           # The noise for the constant velocity prediction model
        x: 1.4
        y: 1.4
    detectors:                                                 # Add detectors under this namespace
        upper_body_detector:                                   # Name of detector (used internally to identify them). Has to be unique.
            topic: "/upper_body_detector/bounding_box_centres" # The topic on which the geometry_msgs/PoseArray is published
            cartesian_noise_params:                            # The noise for the Cartesian observation model
                x: 0.5
                y: 0.5
            matching_algorithm: "NNJPDA"                       # The algorithm to match different detections. NN = Nearest Neighbour, NNJPDA = NN Joint Probability Data Association
        leg_detector:                                          # Name of detector (used internally to identify them). Has to be unique.
            topic: "/to_pose_array/leg_detector"               # The topic on which the geometry_msgs/PoseArray is published
            cartesian_noise_params:                            # The noise for the Cartesian observation model
                x: 0.2
                y: 0.2
            matching_algorithm: "NNJPDA"                       # The algorthim to match different detections. NN = Nearest Neighbour, NNJPDA = NN Joint Probability Data Association
```

New detectors are added under the parameter namespace `bayes_people_tracker/detectors`.

**Tracker Parameters**

The tracker offers two configuration parameters:
* `filter_type`: This specifies which variant of the Kalman filter to use. Currently, it implements an Extended and an Unscented Kalman filter which can be chosen via `EKF` and `UKF`, respectively.
* `cv_noise_params`: parameter is used for the constant velocity prediction model.
 * specifies the standard deviation of the x and y velocity.

**Detector Parameters**

* For every detector you have to create a new namespace where the name is used as an internal identifier for this detector. Therefore it has to be unique. In this case it is `upper_body_detector`
* The `topic` parameter specifies the topic under which the detections are published. The type has to be `geometry_msgs/PoseArray`. See `to_pose_array` in detector_msg_to_pose_array/README.md if your detector does not publish a PoseArray.
* The `cartesian_noise_params` parameter is used for the Cartesian observation model.
 * specifies the standard deviation of x and y.
* `matching_algorithm` specifies the algorithm used to match detections from different sensors/detectors. Currently there are two different algorithms which are based on the Mahalanobis distance of the detections (default being NNJPDA if parameter is misspelled):
 * NN: Nearest Neighbour
 * NNJPDA: Nearest Neighbour Joint Probability Data Association

All of these are just normal ROS parameters and can be either specified by the parameter server or using the yaml file in the provided launch file.

**Using a detector that does not publish a PoseArray**

Like the currently used leg_detector not all detectors will publish a `PoseArray`. Using the [detector_msg_to_posearray](https://github.com/strands-project/strands_perception_people/tree/indigo-devel/detector_msg_to_pose_array) node can circumvent this:

This small node that takes in an arbitrary message from a topic and extracts a pose according to a given identifier. The found poses are published as a `geometry_msgs/PoseArray`. The node is used to transform the output of any people detector to a pose array for the people_tracker. The node is configured using the `detectors.yaml` in the config directory:

```
to_pose_array:
    detectors:                                  # Add detectors under this namespace
        leg_detector:                           # Name of detector (used internally to identify them. Has to be unique.
            topic: "/people_tracker_measurements"  # The topic on which the geometry_msgs/PoseArray is published
            point_name: "pos"                   # The name of the point containing the coordinates in question
```

The parameter namespace `to_pose_array/detectors` can contain as many sub namespaces as needed. The above example shows the namespace `to_pose_array/detectors/leg_detector` which contains the information to parse the messages generated by the ros hydro package `leg_detector`. 

1. `topic`: this string is the topic name under which the messages containing the positions are published.
1. `point_name`: this string specifies the identifier for the detected positions. In this case the `leg_detector` publishes a message which contains data like:
```
pos.x
pos.y
pos.z
```
The message is parsed for all occurrences of the `pos` identifier and the result is published as a `PoseArray`.

## QTC and online qtc creation

QTC comes in many different variants. Here we will focus on two of them:

**QTC Basic (QTC_B) simplified**

![QTC_B Simplified](images/qtcb.png)

**QTC Double Cross (QTC_C) Simplified**

![QTC_C Simplified](images/qtcc.png)

See [slides](https://docs.google.com/presentation/d/1AaWjZiCZJ6Ifodrce542cdcqc7NAFcYhLLAJ4iQOVp8/pub?start=true&loop=false&delayms=3000) for recap of tutorial and brief overview of how it works.

# References

[Chen, J., Cohn, A. G., Liu, D., Wang, S., Ouyang, J., & Yu, Q. (2013). A survey of qualitative spatial representations. The Knowledge Engineering Review, 30(01), 106-136.](wiki/QSRs_survey.pdf)
