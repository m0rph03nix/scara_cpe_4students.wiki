## PART 2 - Motion Planning with MoveIt!

### 2.1 Introduction to MoveIt!
Read this :
- [MoveIt Concept](https://moveit.ros.org/documentation/concepts) 
- [KDL Kinematics solver limitation](https://answers.ros.org/question/152591/kdl-kinematics-solver-limitations/)
- ["Writing an Inverse Kinematics Solver for ROS"](https://medium.com/careers-nymble/writing-an-inverse-kinematics-solver-for-ros-17b90c8677b5)

Answer those questions :
- Explain why is MoveIt! worth replacing your gotoXY service ?
- What are the limitations of the default solver
- In what way could a MoveIt! solution be associated with your analytical IK solution ? 


### 2.2 Setup MoveIt! package
We will create a MoveIt package for the scara_cpe robot with a dedicated tool.
Launch the [setup assistant](http://docs.ros.org/indigo/api/moveit_tutorials/html/doc/setup_assistant/setup_assistant_tutorial.html) :  ``` roslaunch moveit_setup_assistant setup_assistant.launch ```
- Select the urdf (xacro) file
- Generate a default collision matrix
- Add a planning group:
  - name: scara_cpe_group
  - solver : KDL
  - Add joints (of the robot)
  - Add links (of the robot)
  - Add a kinematic chain (of the robot)
- Add 3 poses : "straight" [0.0, 0.0], "right" [-0.4, 0.4], "left"[1.0, -1.0] 
- *end_link* is the link of the effector
- Generate your package with the name  ``` scara_cpe_moveit ``` in ``` scara_cpe_4students ``` 
- Once your new packet is generated, quit, make, source, and launch ``` demo.launch ``` from ``` scara_cpe_moveit ```
  - Click on [ ] Allow Approximate IK solution 
  - Drag the "blue ball" to change the query goal state
  - In the *Planning* tab, click on *Plan and Execute* and observe
  - In the *Planning* tab, in the *Query* area, in the *Select Goal State* sub-area, select one of your robot pose, click on *Plan and Execute* and observe
  - In the **MotionPlanning** display area, check and uncheck the different options (e.g. Planning Request / Query Goal State ) until you feel confident about what is what

| ![scara_gazebo](https://github.com/m0rph03nix/scara_cpe_4students/blob/master/img/Rviz_Moveit.png)  *View of Rviz + MoveIt plugin after launching demo.launch and dragging the "blue sphere"* |
|:----------:|

### 2.3 Python program (moveit_commander) to move your robot with MoveIt!
Read and try to understand the [moveit_commander (Move Group Python Interface) Tutorial](http://docs.ros.org/indigo/api/moveit_tutorials/html/doc/pr2_tutorials/planning/scripts/doc/move_group_python_interface_tutorial.html). If needed, through the following questions, check the [moveit_commander API](http://docs.ros.org/indigo/api/moveit_commander/html/classmoveit__commander_1_1move__group_1_1MoveGroupCommander.html)

Note : The methods behind the button *Plan and Execute* are ```plan()``` and ```execute()```

Let's create a new package (still beside the others) called ```scara_cpe_apps```. 

In a ```script/``` folder create the file ```moveit_test_named_target.py```
In this python file, write a program with a class called ```moveit_test_named_target``` with the following instructions:
- While the node is ON, move predefined targets to another : "straight" -> "right" -> "left" -> ...
- Use the method set_named_target()

In the ```script/``` folder create the file ```moveit_test_poses.py```
In this python file, write a program with a class called ```moveit_test_poses``` with the following instructions:
- While the node is ON, move from point B to D, from D to B, and so on...
- Use set_pose_reference_frame() to give frame reference (e.g. 'base_link')
- Use the method ```set_joint_value_target(Pose, True) ``` instead of ```set_pose_target(Pose) ``` because our arm DoF < 6

In the ```script/``` folder create the file ```moveit_test_path.py```
In this python file, write a program with a class called ```moveit_test_path``` with the following instructions:
- **NEW (update 9/11/2018)** FIX : move to another position than "straight" with set_named_target() or set_joint_value_target()
- While the node is ON, move from point B to D, from D to B, and so on...
- Use the method ```compute_cartesian_path() 

In the ```script/``` folder create the file ```moveit_test_fails.py```
In this python file, write a program with a class called ```moveit_test_fails``` with the following sequence :
- Use the method set_named_target() to move in "straight" position, then try to move to the pose [0, 13] cm with set_joint_value_target(Pose, True). Comment your observation
- Try to move to the pose [11, 5] cm with set_joint_value_target(Pose, True). Comment your observation (gazebo) --> 
**NEW (update 9/11/2018)** : Actually test it after PART3
- Use the method set_named_target() to go to "right", the use set_joint_value_target(Pose, True) to go to A. Comment your observation 

**NEW (update 9/11/2018)**:
- Update your repository if needed : ```git pull```
- Update your moveit package with ```roslaunch scara_cpe_moveit setup_assistant.launch``` and change the KDL solver by this one (analytical solution) : ```scara_cpe_scara_cpe_group_kinematics/IKFastKinematicsPlugin```
- Run again ```moveit_test_fails.py``` and give a comment

