## PART 3 - Link MoveIt! to the robot (real) 

Let's drive the real robot, and then link it to MoveIt!

Prepare your robot:
- Plug the *USB2AX* dongle to your computer and connect it to the *SMPS2Dynamixel* module (power hub)
- Plug the power supply (check it's set to 12V) to the *SMPS2Dynamixel* module (power hub) 
- Link the *SMPS2Dynamixel* module to the first motor of the robot
- Check that the 2 motors are linked with a cable
- Hold the robot by placing your computer case on the bracket

<!--
| [Picture of the robot well installed]()       **Picture of the robot well installed** |
|:---------------------------------------:|
-->

By default we will work in the package ```scara_cpe_robot``` for this whole PART.

### 3.1 Real robot dynamixel interface

At the end of this section, you will move the real robot and its position will be displayed on Rviz.

Complete the file ```state_publisher_student.py``` in order to create your own joint state publisher. In brief : Read the name, position, effort and speed of each motor, and publish them on the ```/joint_states``` topic with the ```JointState``` type of ```sensor_msgs.msg```. In other words, translate the ```JointState``` type from ```dynamixel_msgs.msg``` in ```JointState``` type from ```sensor_msgs.msg```.

Copy ```scara_cpe_gui.launch``` and rename it ```scara_cpe_bringup.launch```. Modify it as it follow : 
- Remove the GUI
- Replace the standard joint state publisher by your own
- include the 2 launch files for dynamixel motors
  - Check in the controller manager that the serial port name matches with the pluged dongle
  - The robot given to you works with a baudrate of 1Mb/s (change it the controller manager if needed)

In a terminal, move each joint with the dynamixel command topic and check that the Rviz robot model follows the real robot movement. Otherwise check the previous steps.


### 3.2 Implement the effector (electro-magnet)

In the package ```scara_cpe_robot```, the node ```emagnet_student``` manages the electro-magnet so that you can :
- suscribe on ```/detect_metal``` to know if a coin is detected below the electro-magnet
- publish on ```/grip``` to catch or release the coin

```emagnet_student``` is compiled with `/dev/ttyUSBO` for the dynamixel adapter. Modify it if needed.


Add your new node to ```scara_cpe_bringup.launch``` and test : 
- Listen to `/detect_metal` . Place and remove coins and observe
- With the other topic try to catch a coin and release it

You can notice it takes time for the electromagnet to catch and especially to release the coin.



### 3.3 Moveit and real robot

#### 3.3.1 Add a controller in the Setup Assistant 

Since ROS Melodic, the MoveIt setup assistant helps you to connect with a real or simulated robot. Before ROS Melodic, we had to modify several files and create a few others... it was such a pain with many way to make an error. So be gratefull, now it's quite easy ! :)

So launch again the setup assistant :  

```sh
  roslaunch scara_cpe_moveit setup_assistant.launch
```

![ROS Controller](images/SetupAssist/8.png)

- Load files
- Add the default controller but with name `scara_cpe_controller`
- Re-generate the package (be shure every files are checked)


#### 3.3.2 Link real robot controller and joint_state feedback

Follow the instructions :

- Check the generated content of ```ros_controllers.yaml``` in the folder ```config``` and add this line :
  ```yaml
  controller_manager_ns: 'scara_cpe'
  ```
  juste avant `controller_list:`
- Check the generated content of ```scara_cpe_moveit_controller_manager.launch.xml```

```scara_cpe_moveit_controller_manager.launch.xml``` is called by ```trajectory_execution.launch.xml``` called itself by ```move_group.launch```


Beside the previous file, create a file named ```moveit_planning_real_robot.launch``` and fill it as it follows : 
```xml
<launch>

  <!-- Load the URDF, SRDF and other .yaml configuration files on the param server -->
  <include file="$(find scara_cpe_moveit)/launch/planning_context.launch" >
    <arg name="load_robot_description" value="true" />
  </include>

  <!-- We have a robot connected, so publish its joint states -->
  <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
    <param name="/use_gui" value="false"/>
    <rosparam param="source_list">[/scara_cpe/joint_states]</rosparam>
  </node>

  <!-- Run the main MoveIt executable -->
  <include file="$(find scara_cpe_moveit)/launch/move_group.launch">
    <arg name="publish_monitored_planning_scene" value="true" />
  </include>

  <!-- Run Rviz -->
  <include file="$(find scara_cpe_moveit)/launch/moveit_rviz.launch">
    <arg name="config" value="true"/>
  </include>

</launch>
```

Finally we can test:
- Launch first the robot bringup : ```roslaunch scara_cpe_robot scara_cpe_bringup.launch``` 
- Then launch MoveIt! : ```roslaunch scara_cpe_moveit moveit_planning_real_robot.launch```
- Finally, run a test with one of your moveit program (PART2)  




### 3.4 Play with coins

In ```scara_cpe_apps``` create the script ```moveCoins.py``` and write a program with the following sequence : 
- Move to position A with invert kinematics
- Catch a coin
- Move to position B with invert kinematics
- Release the coin





