Repository Description

Necessary files for the Gazebo™ simulation of the Baxter Research Robot from Rethink Robotics Inc.
## Prequisites:
* Ubuntu 18.04 LTS
* ROS Melodic
* Gazzebo
* Moveit
* Terminator

Ensure the following software packages are installed:

You have already downloaded and installed the Rethink Robotics SDK into a catkin workspace

## Baxter Installation

From your catkin workspace where the SDK resides, use wstool to install and update:
```
    $ cd ~/catkin_ws/src
    $ git clone git@github.com:RethinkRobotics/baxter_simulator.git
    $ cd ..
    $ wstool init # need to do this only if this is a new workspace where this command was not executed before.
    $ wstool merge baxter_simulator/baxter_simulator.rosinstall
    $ wstool update
```
## Install other dependent packages:
```
    $ cd ~/catkin_ws/src
    $ sudo apt install ros-melodic-xacro
    $ sudo apt install ros-melodic-roslint
```
    Build:
```
    $ source /opt/ros/melodic/setup.bash
    $ cd ~/catkin_ws
    $ catkin_make
    $ catkin_make install 
```
Use baxter.sh - it has a special hook for sim:
```
    $ cp src/baxter/baxter.sh .
```
** Edit ** `baxter.sh` and change distribution to `melodic`
###Edit the your_ip value in baxter.sh and replace it by `127.0.0.1`


# Alternate option: Use the docker container
![](https://github.com/CNCR-NTU/baxter_simulator/blob/master/lxde.png)

1. Setup docker as explained [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)

2. Download the docker image and launch file from [here][http://im/owncloud/index.php/s/IwwRxvdALrq7A5d]

3. Load the docker image 
```
$ docker load lxde_ros-latest.tar.xz
```

4. Launch the container
```
% ./lauchLXDE.sh
```
5. Access the container from a vnc client
* Connect to the container by using `localhost:5901`
* enter the password `root`

# Launch the simulator from the container
Open terminator and
## Terminal 1
```
$ cd catkin_ws
$ ./baxter.sh sim
$ roslaunch baxter_gazebo baxter_world.launch
```
## Terminal 2
```
$ cd catkin_ws
$ ./baxter.sh sim
$ rosrun baxter_tools enable_robot.py -e
$ rosrun baxter_tools tuck_arms.py -u
```
## Terminal 3
```
$ cd catkin_ws
$ ./baxter.sh sim
$ rosrun baxter_interface joint_trajectory_action_server.py
```
## Terminal 4
```
$ cd catkin_ws
$ ./baxter.sh sim
$ roslaunch baxter_moveit_config demo_baxter.launch right_electric_gripper:=true left_electric_gripper:=true
```