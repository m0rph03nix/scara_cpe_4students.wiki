# Aide sur les plugins Gazebo


## Doc Gazebo
- [Doc officielle de Gazebo Harmonic](https://gazebosim.org/docs/harmonic/tutorials)


## Plugins Gazebo

Le plugin gz_ros2_control permet d'interfacer tous les capteurs / actionneurs / systèmes d'un robot simulé sous gazebo. Il a l'avantage de pouvoir être interfacé de la même manière qu'un hardware réel avec ros2_control. Il a en revanche l'inconvénient d'être plus difficile à appréhender car il nécessite de maîtriser le framework ros2_control qui sera vu dans un second temps.  

Les multiples plugins ci-dessous sont **indépendants** de ros2_control. Ce sont des interfaces spécifiques à gazebo, beaucoup plus simple à implémenter et interfacer:  
  
### Plugin d'entraînement différentiel (Base mobile) 


- Exemple adapté... à modifier avec vos valeurs:  

    ```xml
    <gazebo>
        <plugin
          filename="gz-sim-diff-drive-system"
          name="gz::sim::systems::DiffDrive">

            <!-- wheels -->
            <left_joint>left_wheel_joint</left_joint>
            <right_joint>right_wheel_joint</right_joint>

            <!-- kinematics -->
            <wheel_separation>0.28</wheel_separation>
            <wheel_radius>0.04</wheel_radius>

            <!-- limits -->
            <max_linear_acceleration>1.0</max_linear_acceleration>
            <max_angular_acceleration>2.0</max_angular_acceleration>
            <max_linear_velocity>0.5</max_linear_velocity>
            <max_angular_velocity>1.0</max_angular_velocity>

            <!-- topics -->
            <topic>cmd_vel</topic>
            <odom_topic>odom</odom_topic>

            <!-- frames -->
            <frame_id>odom</frame_id>
            <child_frame_id>base_footprint</child_frame_id>

            <!-- output -->
            <odom_publish_frequency>50</odom_publish_frequency>
        </plugin>
    </gazebo>
    ```

- Configuration du bridge ROS 2 dans le launch file:
    ```python
    bridge = Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        arguments=[
            '/cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist',
            '/odom@nav_msgs/msg/Odometry@gz.msgs.Odometry',
        ],
        output='screen'
    )
    ```

- Exemple de commande pour piloter le robot en vitesse:  
    ```bash
    ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2}, angular: {z: 0.1}}"
    ```


### Plugin de lecture et publication des valeurs de Joints


- Exemple adapté... à modifier avec vos valeurs:  

    ```xml
    <gazebo>
        <plugin
          filename="gz-sim-joint-state-publisher-system"
          name="gz::sim::systems::JointStatePublisher">

            <!-- Name of joints in the model whose states will be published. -->
            <joint_name>nom_du_1er_joint_de_mon_bras</joint_name>
            <joint_name>nom_du_2eme_joint_de_mon_bras</joint_name>

        </plugin>
    </gazebo>
    ```

- Configuration du bridge ROS 2 dans le launch file:
    ```python
    robot_name = 'mon_robot'
    world_name = 'mon_monde'
    
    bridge = Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        arguments=[
            f'/world/{world_name}/model/{robot_name}/joint_state@sensor_msgs/msg/JointState[gz.msgs.Model',
        ],
        remappings=[
            (f'/world/{world_name}/model/{robot_name}/joint_state', '/joint_states'),
        ],
        output='screen'
    )
    ```

- Exemple de commande pour lire les valeurs des "joints":
    ```bash
    ros2 topic echo /joint_states
    ```    

### Plugin pilotage des joints en position



- Exemple adapté... à modifier avec vos valeurs:  

    ```xml
    <gazebo>
        <plugin
          filename="gz-sim-joint-position-controller-system"
          name="gz::sim::systems::JointPositionController">
            <joint_name>nom_du_1er_joint_de_mon_bras</joint_name>
            <topic>nom_du_1er_joint_de_mon_bras/cmd_pos</topic>
            <p_gain>100</p_gain>
            <i_gain>1</i_gain>
            <d_gain>10</d_gain>
        </plugin>
    </gazebo>

    <gazebo>
        <plugin
          filename="gz-sim-joint-position-controller-system"
          name="gz::sim::systems::JointPositionController">
            <joint_name>nom_du_2eme_joint_de_mon_bras</joint_name>
            <topic>nom_du_2eme_joint_de_mon_bras/cmd_pos</topic>
            <p_gain>100</p_gain>
            <i_gain>1</i_gain>
            <d_gain>10</d_gain>
        </plugin>
    </gazebo>
    ```

- Configuration du bridge ROS 2 dans le launch file:
    ```python
    bridge = Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        arguments=[
            '/nom_du_1er_joint_de_mon_bras/cmd_pos@std_msgs/msg/Float64]gz.msgs.Double',
            '/nom_du_2eme_joint_de_mon_bras/cmd_pos@std_msgs/msg/Float64]gz.msgs.Double',
        ],
        output='screen'
    )
    ```

- Exemple de commande pour piloter un joint en position (consigne maintenue):  
    ```bash
    ros2 topic pub /nom_du_1er_joint_de_mon_bras/cmd_pos std_msgs/msg/Float64 "{data: 1.5}"
    ros2 topic pub /nom_du_2eme_joint_de_mon_bras/cmd_pos std_msgs/msg/Float64 "{data: -0.8}"
    ```