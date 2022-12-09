## PART 5 - Planning Scene with collision avoidance


In ```scara_cpe_apps``` create the script ```moveCoinsPlanningScene.py``` and do this :  

![Collision Avoidance](images/5_collision_avoidance.gif)

To do so, you will need the [Planning Scene](http://docs.ros.org/melodic/api/moveit_tutorials/html/doc/move_group_python_interface/move_group_python_interface_tutorial.html#adding-objects-to-the-planning-scene) API. After reading the tutorial, follow those steps : 

- Add the coins and the cylinder obstacle exactly as the gazebo world... except for cylinder obstacle radius : put 15mm instead of 20mm (too many fails otherwise). The coin markers can be spawned with : 
  ```python
  add_cylinder(name, pose, height, radius)
  ```  

> :bulb: In order to avoid bugs, add a 3 seconds delay between the scene initialisation and the moment you add elements to it.

- Let consider a place `E` matching with the arm in the "straight" position
- Move the coins with the following sequence :
  - C --> E
  - B --> C (initial pose)
  - D --> B (initial pose)
  - A --> D (initial pose)
- After 5 seconds, clear the scene


> :bulb: `RRTstar` can be quite CPU-hungry, so if your computer is slow, you might get a timeout before finding the path through the obstacles. If you prefer, change `RRTstar` to `RRT` (Rapid Random Tree, teached in Mobile Robotics) with the setup_assistant of MoveIt (Planning Group). However the movement might not be smooth. Have a look to [this video](https://www.youtube.com/watch?v=Ob3BIJkQJEw) to know the difference. 

Maybe have you seen the electro-magnet touching the cylinder obstacle. In Rviz, click on this check box `MotionPlanning`->`Scene Robot`->`Show Robot Collision` and explain why a slight collision might appear.  

In `scara_cpe_moveit`, modify values in kinematics.yaml, test, and explain the pros and cons to consider in the fine tuning.
