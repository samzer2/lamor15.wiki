**Welcome to the STRANDS Summer School on "Long-term Autonomy for Mobile Robots" (LAMoR)**

# Participant Information

Make sure you read the [general information](https://docs.google.com/document/d/1MWQXMtVZbvM8vuXgolkllLxmb2_4HYFWMdcbMKHt4-0/pub) for participants about accommodation, travel, etc.

## Map

[Google Map of all relevant places](https://www.google.com/maps/d/embed?mid=z6XG8OR_zLGs.kbwKNszasUZQ)

![](wiki/map.png)

## Local Computer Setup

The school organisers prepared the robots to be available to the individual groups with all software and hardware readily installed. Each participant, in order to be able to work in the team, should be following the installation instructions detailed below for their own PC:

1. Install Ubuntu Linux 14.04LTS 64bit on your computer. Please make sure that you have exactly this version installed: 14.04 for 64bit. Download the image from here: http://www.ubuntu.com/download/desktop. Note, that you can perfectly install Ubuntu 14.04 alongside an existing operating system (even on a MacBook).
1. Follow the instructions at https://github.com/strands-project-releases/strands-releases/wiki#using-the-strands-repository to install both ROS and the STRANDS software packages. We assume a basic understanding of Unix-like operating systems and shell usage here. If you need help using the command line, this might be a good start: https://help.ubuntu.com/community/UsingTheTerminal. 
The relevant installation steps are copied below for your convenience:
  1. Enable the ROS repositories: Accomplish steps 1.1-1.3 in http://wiki.ros.org/indigo/Installation/Ubuntu#Installation. No need to do the following steps after 1.3.
  1. Enable the STRANDS repositories:
    1. Add the STRANDS public key to verify packages:
       `curl -s http://lcas.lincoln.ac.uk/repos/public.key | sudo apt-key add -`
    1. Add the STRANDS repository: `sudo apt-add-repository http://lcas.lincoln.ac.uk/repos/release`
  1. update your index: `sudo apt-get update`
  1. install required packages: `sudo apt-get install ros-indigo-desktop-full ros-indigo-strands-desktop`
1. Try out the “MORSE” simulator (run all the following in your terminal): 
  1. configure ROS: `source /opt/ros/indigo/setup.bash`
  1. launch the simulator: `roslaunch strands_morse uol_mht_morse.launch`
    You should see the Morse simulator popping up with our robot platform being configured. If your graphics card cannot handle the simulation properly, please try the “fast mode”, using this command instead: `roslaunch strands_morse uol_mht_morse.launch env:=uol_mht_nocam_fast` 

If your laptop uses an NVidia graphics card it might be worth looking at: https://wiki.ubuntu.com/Bumblebee to use it to its full potential.
You should be all set now!


# Schedule

The school's programme is composed of morning research presentations by leading academics in their fields, followed by hands-on programming tutorials to get to know the software components being used to program the robots. The afternoons are dedicated to programming in teams to solve tasks on the robot during the course of the summer school. In these teams of 6-7 you will be working with one of four mobile Scitos G5 platform, equipped with two Kinect sensors, SICK Laser Scanner, Touch screen, pan-tilt camera, speakers, microphone, an actuated head for human-robot interaction, and a differential drive to go about. 

You will be working together in the team to implement one of a number of [[possible tasks]] (in C++ or Python), cumulating in the opportunity to present your achievements and yourself to the participants of the ECMR conference during a dedicated poster and demonstration session at the ECMR welcome reception.

## Day 1 - 27/8: Mapping and Navigation
* Learning Objectives for the day: 
  1. Understanding basics and creation of metric and topological mapping
  1. Get to know the challenges and solution of 4D (i.e. temporal) mapping
  1. Navigate in those maps
  1. Understand, create, and visualise "meta rooms" to perceive the dynamic environment
* [[Lecture materials 1]]
* [[Tutorial materials 1]]

## Day 2 - 28/8: Scheduling and Execution
* Learning Objectives for the day: 
  1. schedule task
  1. creating routines
* [[Lecture materials 2]]
* [[Tutorial materials 2]]

## Day 3 - 29/8: Computer Vision 
* Learning Objectives for the day: 
  1. 
* [[Lecture materials 3]]
* [[Tutorial materials 3]]

## Day 4 - 30/8: People tracking and Activities
* Learning Objectives for the day: 
  1. 
* [[Lecture materials 4]]
* [[Tutorial materials 4]]

## Day 5 - 31/8: Sightseeing, Hacking, and Demonstration
* Morning opportunity to go sightseeing
* Afternoon, finalising implementation of tasks in teams
* around 16:00, demonstration by groups of achievements

## (Day 6 - 1/9: Free)
* Participants *not* staying on for ECMR to depart

## (Day 7 - 2/9: First day of ECMR)
* 17:30 ECMR welcome reception with robot demonstrations and posters from LAMoR teams.

