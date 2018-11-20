## PART 4 - Link MoveIt! to the robot (real) 

In the part 3 you linked MoveIt! with gazebo. Let's drive the real robot, and then link it to MoveIt!

Prepare your robot:
- Plug the *USB2AX* dongle to your computer and connect it to the *SMPS2Dynamixel* module (power hub)
- Plug the power supply (check it's set to 12V) to the *SMPS2Dynamixel* module (power hub) 
- Link the *SMPS2Dynamixel* module to the first motor of the robot
- Check that the 2 motors are linked with a cable
- Hold the robot by placing your computer case on the bracket

| [Picture of the robot well installed]()       **Picture of the robot well installed** |
|:---------------------------------------:|

By default we will work in the package ```scara_cpe_robot``` for this whole PART.

### 4.1 Real robot dynamixel interface

At the end of this section, you will move the real robot and its position will be displayed on Rviz.

Complete the file ```state_publisher_student.py``` in order to create your own joint state publisher. In brief : Read the name, position, effort and speed of each motor, and publish them on the ```/joint_states``` topic with the ```JointState``` type of ```sensor_msgs.msg```. In other words, translate the ```JointState``` type from ```dynamixel_msgs.msg``` in ```JointState``` type from ```sensor_msgs.msg```.

Copy ```scara_cpe_gui.launch``` and rename it ```scara_cpe_bringup.launch```. Modify it as it follow : 
- Remove the GUI
- Replace the standard joint state publisher by your own
- include the 2 launch files for dynamixel motors
  - Check in the controller manager that the serial port name matches with the pluged dongle
  - The robot given to you works with a baudrate of 1Mb/s (change it the controller manager if needed)

In a terminal, move each joint with the dynamixel command topic and check that the Rviz robot model follows the real robot movement. Otherwise check the previous steps.


### 4.2 Implement the effector (electro-magnet)

Plug the electronic board which drives the electromagnet and check its serial port name. 
Complete the file ```emagnet_student.cpp``` with the following instructions : 
- When you read 1 on the serial port, publish *true* on the topic ```/detect_metal_pub```. When you read 0, publish *false*
- Check the name of the topic implemented to catch a coin
- Check your CMakeList and modify it if needed

Run your new node and test : 
- Listen to /detect_metal_pub . Place and remove coins and observe
- With the other topic try to catch a coin and release it

### 4.3 Moveit and real robot

With a bit more autonomy, try to link the real robot to moveit exactly as you did for the simulated (gazebo) robot. Create a new launch file for this purpose.

### 4.4 Play with coins

In ```scara_cpe_apps``` create the script ```moveCoins.py``` and write a program with the following sequence : 
- Go to position A
- Catch a coin
- Go to position B
- Release the coin

### 4.5 Planning scene

In ```scara_cpe_apps``` create the script ```moveCoinsPlanningScene.py```

[Planning Scene](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/move_group_python_interface/move_group_python_interface_tutorial.html#adding-objects-to-the-planning-scene)

With the same sequence than ```moveCoins.py``` : 
- Add a box to the scene (kind of virtual obstacle)
- Attach a box to the effector when you get a coin and move it with the effector. The box represent the coin
- Try obstacle avoidance and show your results

| ![scara_gazebo](https://github.com/m0rph03nix/scara_cpe_4students/blob/master/img/ScenePlanning.gif)  *Example of collision avoidance with a box in the scene and another attached to the effector* |
|:----------:|



