## PART 2 - Motion Planning with MoveIt!

### 2.1 Introduction to MoveIt!
Read this :
- [MoveIt Concept](https://moveit.ros.org/documentation/concepts) 
- [KDL Kinematics solver limitation](https://answers.ros.org/question/152591/kdl-kinematics-solver-limitations/)

What are the limitations of the default solver ? 

<!--Answer those questions :
- Explain why is MoveIt! worth replacing your gotoXY service ?
- What are the limitations of the default solver
- In what way could a MoveIt! solution be associated with your analytical IK solution ? -->


### 2.2 Setup MoveIt! package
We will create a MoveIt package for the scara_cpe robot with a dedicated tool.
Launch the [setup assistant](http://docs.ros.org/indigo/api/moveit_tutorials/html/doc/setup_assistant/setup_assistant_tutorial.html) :  ``` roslaunch moveit_setup_assistant setup_assistant.launch ```
- Select the urdf (xacro) file
  ![Select the urdf (xacro) file](images/SetupAssist/1.png)
- Generate a default collision matrix
  ![collision matrix](images/SetupAssist/2.png)
- Add a planning group:
  - name: `scara_cpe_group`
  - solver : chose a solver and explain why (according to [2.1 Introduction to MoveIt!](#21-introduction-to-moveit))
  - OMPL : I recommand `RRTstar`
  - Add joints (of the robot)
  - Add links (of the robot)
  - Add a kinematic chain (of the robot)

  ![planning group](images/SetupAssist/4.png)

- Add 3 poses : "straight" [0.0, 0.0], "right" [-0.4, 0.4], "left"[1.0, -1.0] 
  ![Add 3 poses](images/SetupAssist/5.png)

- *end_link* is the link of the effector
  ![end_link](images/SetupAssist/6.png)

- Generate your package with the name  ``` scara_cpe_moveit ``` in ``` scara_cpe_4students ``` 
  
- If for some reason you want to reload your configuration in the setup assistant (and not start again from scratch), just do 
  ```sh
    #roslaunch <name_of_the_paquet_generated> setup_assistant.launch
    roslaunch scara_cpe_moveit setup_assistant.launch
  ```

- Once your new packet is generated, quit, make, source, and launch ``` demo.launch ``` from ``` scara_cpe_moveit ```
  - Click on [ ] Allow Approximate IK solution 
  - Drag the "blue ball" to change the query goal state
  - In the *Planning* tab, click on *Plan and Execute* and observe
  - In the *Planning* tab, in the *Query* area, in the *Select Goal State* sub-area, select one of your robot pose, click on *Plan and Execute* and observe
  - In the **MotionPlanning** display area, check and uncheck the different options (e.g. Planning Request / Query Goal State ) until you feel confident about what is what

| ![scara_rviz](https://github.com/m0rph03nix/scara_cpe_4students/blob/master/img/Rviz_Moveit.png)  *View of Rviz + MoveIt plugin after launching demo.launch and dragging the "blue sphere"* |
|:----------:|

### 2.3 Python program (moveit_commander) to move your robot with MoveIt!
Read and try to understand the [moveit_commander (Move Group Python Interface) Tutorial](https://docs.ros.org/en/melodic/api/moveit_tutorials/html/doc/move_group_python_interface/move_group_python_interface_tutorial.html). If needed, through the following questions, check the [moveit_commander API](http://docs.ros.org/en/noetic/api/moveit_commander/html/classmoveit__commander_1_1move__group_1_1MoveGroupCommander.html)

Note : The methods behind the button *Plan and Execute* are ```plan()``` and ```execute()```

Let's create a new package (still beside the others) called ```scara_cpe_apps```. 

#### 2.3.1 Predefined targets

In a ```script/``` folder create the file ```moveit_test_named_target.py```
In this python file, write a program with a class called ```moveit_test_named_target``` with the following instructions:
- While the node is ON, move predefined targets to another : "straight" -> "right" -> "left" -> ...
- Use the method set_named_target()
  
#### 2.3.2 Invert Kinematics

In the ```script/``` folder create the file ```moveit_test_poses.py```
In this python file, write a program with a class called ```moveit_test_poses``` as it follows : While the node is ON, move from point B to D, from D to B, and so on..

- Use first ```set_pose_target(Pose)``` ? Does it work ? A pose  contains an orientation... do we have enough DoF to set an orientation in addition to X-Y coordinates ? look at the [moveit_commander API](http://docs.ros.org/en/noetic/api/moveit_commander/html/classmoveit__commander_1_1move__group_1_1MoveGroupCommander.html) to add a tolerance on orientation (you can set 2*pi). What's your conclusion ?
  > :bulb: Be sure to check the Z-value between your reference frame (default "/world") and your effector link ("/end_link"). You can use set_pose_reference_frame() to set another frame reference (e.g. 'base_link'). Anyway, if Z is wrong, no path will be found by the solver !
  
- Let's use another method (comment the lines out of the previous dash) : ```set_position_target(Pose) ``` 
- Try methods ```set_joint_value_target(Pose, True) (comment the lines out of the previous dash). Explain from the API documentation how it is used and how it is different from ```set_pose_target(Pose) ```

#### 2.3.3 Cartesian Path

In the ```script/``` folder create the file ```moveit_test_path.py```
In this python file, write a program with a class called ```moveit_test_path``` with the following instructions:
- Move to another position than "straight" with the method of your choice
- While the node is ON, move from point B to D, from D to B, and so on, with the method ```compute_cartesian_path()```



<!--
    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d7/Desktop_computer_clipart_-_Yellow_theme.svg/1200px-Desktop_computer_clipart_-_Yellow_theme.svg.png" alt= "Computer" width=100>
-->
<!--
<img src="images/material/wiring.png" alt= "Computer" width=600>
<img src="images/material/arrow" alt= "Computer" width=100>
-->