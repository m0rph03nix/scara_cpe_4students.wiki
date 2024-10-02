# Aide sur les models de robot




## Charger un model de robot avec robot_state_publisher

Avec un URDF, il suffit de suivre le [tuto](https://docs.ros.org/en/foxy/Tutorials/Intermediate/URDF/Using-URDF-with-Robot-State-Publisher.html#create-a-launch-file)... mais si on ajoute du xacro, il faut ouvrir le fichier xacro de la manière suivante :  

```python
robot_desc = xacro.process_file(xacro_file).toxml() # il faut du coup aussi import xacro
```

en lieu et place de :


```python
    with open(urdf, 'r') as infp:
        robot_desc = infp.read()
```

Exemple dans son contexte :  

```python
    # Specify the name of the package and path to xacro file within the package
    pkg_name = 'scara_cpe_description'
    file_subpath = 'urdf/scara_cpe.urdf.xacro'


    # Use xacro lib to process the file
    xacro_file = os.path.join(get_package_share_directory(pkg_name),file_subpath)
    robot_desc = xacro.process_file(xacro_file).toxml()
    rviz_config = os.path.join(get_package_share_directory(pkg_name), "config", "scara_cpe.rviz")



    return LaunchDescription([

        DeclareLaunchArgument(
            'use_sim_time',
            default_value='false',
            description='Use simulation (Gazebo) clock if true'),

        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            name='robot_state_publisher',
            output='screen',
            parameters=[{'use_sim_time': use_sim_time, 'robot_description': robot_desc}])

    ])    
```


## Inclure des fichiers xacro

- fichier `mon_robot.xacro` :  


    ```xml
    <?xml version="1.0"?>
    <robot name="mon_robot" xmlns:xacro="http://www.ros.org/wiki/xacro">

        <xacro:include filename="arm.gazebo.xacro" />    
        <xacro:include filename="arm.xacro" />
        <xacro:include filename="common.xacro" />
        <xacro:include filename="mobile_base.gazebo.xacro" />    
        <xacro:include filename="mobile_base.xacro" />

        <joint name="mobile_base_arm_joint" type="fixed">
            <parent link="base_link" />
            <child link="arm_base_link" />
            <origin xyz="0.4 0 ${base_height}" rpy="0 0 0" />
        </joint>

    </robot>
    ```