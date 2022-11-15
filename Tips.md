# Setup

## Packages to install on your own Ubuntu setup (or VM)
On the top of a full-desktop ROS install, you have to install the packages listed below.  
Replace (of course) `melodic` by your own ROS distro.

```shell
 sudo apt-get install ros-melodic-moveit
 sudo apt-get install ros-melodic-controller-manager
 sudo apt-get install ros-melodic-controller-interface 
 sudo apt-get install ros-melodic-effort-controllers
 sudo apt-get install ros-melodic-position-controllers
 sudo apt-get install ros-melodic-velocity-controllers
 sudo apt-get install ros-melodic-gazebo-ros-control
 sudo apt-get install ros-melodic-joint-state-controller
 sudo apt-get install ros-melodic-ros-controllers 
 sudo apt-get install ros-melodic-gazebo-ros
 sudo apt-get install ros-melodic-ros-control
 sudo apt-get install ros-melodic-combined-robot-hw
 sudo apt-get install ros-melodic-controller-interface 
 sudo apt-get install ros-melodic-controller-manager
 sudo apt-get install ros-melodic-controller-manager-msgs 
 sudo apt-get install ros-melodic-joint-limits-interface 
 sudo apt-get install ros-melodic-transmission-interface
 sudo apt-get install ros-melodic-rqt-controller-manager 
 sudo apt-get install ros-melodic-joint-state-publisher-gui
 sudo apt-get install ros-melodic-joint-trajectory-controller

 ```  


 ## Package to git clone in your catkin workspace sources (**EVEN at CPE** ): 
  ```shell
  git clone https://github.com/arebgun/dynamixel_motor.git
  git clone https://github.com/wjwwood/serial.git
  ```  

 ## Python package to install (**Maybe EVEN at CPE** ): 
  ```shell
  pip install pyserial # Add --user if it doesn't work
  ```
 

 ## Add symbolic link of gazebo models (as requested [here](https://github.com/m0rph03nix/scara_cpe_4students/wiki/Home#set-up-configuration))

```shell
cd ~/.gazebo/models/ # If 'models' folder does not exist... create it 
# Replace (of course) the path below with your own
ln -s ~/your_catkin_path/src/scara_cpe_4students/scara_cpe_gazebo/models/kinect_ros/ .
```  
  
## For older ROS version

Use kinetic branch of the git repository  

  
  
# FAQ


- Gazebo log the following error : "Error in REST request"
    > Google it or [click here](https://answers.gazebosim.org//question/25030/gazebo-error-restcc205-error-in-rest-request/)

- Robot looks well in Gazebo but seems to be messed up in Rviz 
  
    > Either a package is missing (check [here](#packages-to-install-on-your-own-ubuntu-setup))  

    > Or you missed setup instructions [here](Home.md#set-up-configuration)

    > In both cases you might see this warning : `Controller Spawner couldn't find the expected controller_manager ROS interface` somewhere in the logs
    



# Real robot connection problem checkup  

## Motors

- USB2AX (dynamixel dongle) is ttyACM0 ?
- Motor power supply is plugged, well wired, ON, and set to 12V ?

## Electro-magnet
- scara_cpe board USB is ttyUSB0 ?