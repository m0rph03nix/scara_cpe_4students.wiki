## PART 2 - Motion Planning with MoveIt!

### 2.1 Introduction to MoveIt!
[Read this](https://moveit.ros.org/documentation/concepts) carefully
- Explain why is MoveIt! worth replacing your gotoXY service ?
- In what way could they be merged ?

### 2.2 Setup MoveIt! package
Launch the setup assistant :  ``` roslaunch moveit_setup_assistant setup_assistant.launch ```
- Select the urdf (xacro) file
- Generate a default collision matrix
- Add a planning group:
  - name: scara_cpe_group
  - solver : KDL
  - Add joints (of the robot)
  - Add links (of the robot)
  - Add kinematics (of the robot)
- Add 3 poses : "straight", "right", "left"
- *end_link* is the link of the effector
- In ``` scara_cpe_4students ``` , name your packet ``` scara_cpe_moveit ```
- Once your new packet is generated, quit, make, source, and launch ``` demo.launch ``` from ``` scara_cpe_moveit ```
  - Click on #[checkbox:checked] Allow Approximate IK solution 
  - Drag the "blue ball" to change the query goal state
  - In the *Planning* tab, click on *Plan and Execute* and observe
  - In the *Planning* tab, in the *Query* area, in the *Select Goal State* sub-area, select one of your robot pose, click on *Plan and Execute* and observe

