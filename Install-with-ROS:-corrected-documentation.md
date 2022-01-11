Original documentation about installing flightmare with ROS sucks! It is incorrect and if you are a beginner then it will ruin your day. I have corrected the faults in that and here is the right way of installing it with ROS.


## Prerequisites
`sudo apt-get update` <br />
`sudo apt install build-essential cmake libzmqpp-dev libopencv-dev`

Install ROS by following the steps or video at: http://wiki.ros.org/Installation/Ubuntu 

Install Gazebo by `sudo apt-get install gazebo11` 
Here `gazebo11` means version 11 so you need to replace it with whatever latest version is out there. 

## Install system and ROS Dependencies
On Ubuntu 20 or above, replace the last part `python-vcstool` with `python3-vcstool` <br />
`sudo apt-get install libgoogle-glog-dev protobuf-compiler ros-$ROS_DISTRO-octomap-msgs ros-$ROS_DISTRO-octomap-ros ros-$ROS_DISTRO-joy python-vcstool`

## Get Catkin Tools 
`sudo apt-get install python3-pip` <br />
`sudo pip3 install catkin-tools`

## Create a Catkin Workspace
`cd` <br />
`mkdir -p catkin_ws/src` <br />
`cd catkin_ws` <br />
`catkin config --init --mkdirs --extend /opt/ros/$ROS_DISTRO --merge-devel --cmake-args -DCMAKE_BUILD_TYPE=Release`

## Installing Flightmare (here the original Wiki is wrong)

Clone the repository
`cd ~/catkin_ws/src` <br />
`git clone https://github.com/uzh-rpg/flightmare.git`

## Now it is important to do the following:
1. Generate an SSH Key (https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
2. Add a new SSH Key (https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
3. Test your SSH connection (https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)

After successfully testing the SSH connection you should continue the following steps.

## Clone dependencies:
`sudo vcs-import < ../flightmare/flightros/dependencies.yaml`

## Build 
`catkin build`

At this point, the system should give you a notification that some packages are built or installed on the system. Almost done! but still need some final touching.

From now onwards (Add sourcing of your catkin workspace and FLIGHTMARE_PATH environment variable to your .bashrc file:), you can continue following the instructions on the original wiki (https://github.com/uzh-rpg/flightmare/wiki/Install-with-ROS)
