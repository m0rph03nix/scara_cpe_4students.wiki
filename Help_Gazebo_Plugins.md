# Aide sur les plugins Gazebo


## Doc Gazebo
- [Doc officielle de Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_gzplugins) :warning: Attention, certains noms de balises ne sont pas à jour (naming ROS1). Voir ci-dessous pour plus de détails.  

- [Excellente explication](https://articulatedrobotics.xyz/tutorials/ready-for-ros/gazebo/) (partie texte) et bons exemples d'implémentation d'une simulation sous gazebo.  


## Plugins Gazebo

Le plugin gazebo_ros2_control permets d'interfacer tous les capteurs / actionneurs / systèmes d'un robot simulé sous gazebo. Il a l'avantage de pouvoir être interfacé de la même manière qu'un hardware réel avec ros2_control. Il a en revanche l'inconvénient d'être plus difficile à appréhender car il necessite de maitriser le framework ros2_control qui sera vu dans un second temps.  

Les multiples plugins ci-dessous sont **indépendant** de ros2_control. Ce sont des interfaces spécifiques à gazebo, beaucoup plus simple à implémenter et interfacer:  
  
### Plugin d’entraînement différentiel (Base mobile) 

- [Doc ROS2 d’adaptation du plugin](https://docs.ros.org/en/ros2_packages/rolling/api/gazebo_plugins/generated/classgazebo__plugins_1_1GazeboRosDiffDrive.html)

- [Doc différence ROS1 / ROS2](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Diff-drive)  


- Exemple adapté... à modifier avec vos valeurs:  

    ```xml
        <gazebo>
            <plugin name="gazebo_ros_diff_drive" filename="libgazebo_ros_diff_drive.so">

                <!-- Update rate in Hz -->
                <update_rate>50</update_rate>

                <!-- wheels -->
                <left_joint>left_wheel_joint</left_joint>
                <right_joint>right_wheel_joint</right_joint>

                <!-- kinematics -->
                <wheel_separation>0.28</wheel_separation>
                <wheel_diameter>0.08</wheel_diameter>

                <!-- limits -->
                <max_wheel_torque>10</max_wheel_torque>
                <max_wheel_acceleration>1.0</max_wheel_acceleration>

                <!-- input -->
                <command_topic>cmd_vel</command_topic>            

                <!-- output -->
                <publish_odom>true</publish_odom>
                <publish_odom_tf>true</publish_odom_tf>
                <publish_wheel_tf>true</publish_wheel_tf>

                <odometry_topic>odom</odometry_topic>
                <odometry_frame>odom</odometry_frame>
                <robot_base_frame>base_footprint</robot_base_frame>
            </plugin>
        </gazebo>
    ```

- Exemple de commande pour piloter le robot en vitesse au travers du plugin :  
    ```bash
    ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2}, angular: {z: 0.1}}"
    ```


### Plugin de lecture et publication des valeurs de Joints
- [Doc ROS2 d’adaptation du plugin](https://docs.ros.org/en/ros2_packages/rolling/api/gazebo_plugins/generated/classgazebo__plugins_1_1GazeboRosJointStatePublisher.html)  


- Exemple adapté... à modifier avec vos valeurs:  

    ```xml
    <gazebo>
        <plugin name="joint_state_publisher_controller"
                filename="libgazebo_ros_joint_state_publisher.so">

            <!-- Update rate in Hertz -->
            <update_rate>10</update_rate>

            <!-- Name of joints in the model whose states will be published. -->
            <joint_name>nom_du_1er_joint_de_mon_bras</joint_name>
            <joint_name>nom_du_2eme_joint_de_mon_bras</joint_name>

        </plugin>
    </gazebo>
    ```

- Exemple de commande pour lire les valeurs des "joints" au travers du plugin :
    ```bash
    ros2 topic echo /joint_states
    ```    

### Plugin pilotage d'une trajectoire de bras  

- [Doc ROS2 d’adaptation du plugin](https://docs.ros.org/en/ros2_packages/rolling/api/gazebo_plugins/generated/classgazebo__plugins_1_1GazeboRosJointPoseTrajectory.html)   


- Exemple adapté... à modifier avec vos valeurs:  

    ```xml
    <gazebo>
        <plugin name="joint_pose_trajectory_controller"
                filename="libgazebo_ros_joint_pose_trajectory.so">

            <!-- Update rate in Hz -->
            <update_rate>2</update_rate>
            
        </plugin>
    </gazebo>
    ```

- Exemple de commande pour piloter le bras en position au travers du plugin (consigne à un instant t, sans maintient):  
    ```bash
    ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory '{header: {frame_id: base_link}, joint_names: [nom_du_1er_joint_de_mon_bras, nom_du_2eme_joint_de_mon_bras], points: [{positions : {0.1, 0.1}} ]}'
    ```