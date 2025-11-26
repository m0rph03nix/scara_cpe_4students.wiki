
# Aide fichier Launch

## Référence en ligne

[Bonne référence sur le sujet](https://roboticscasual.com/tutorial-ros2-launch-files-all-you-need-to-know/)  


## Fichier Launch pour Gazebo avec un monde

```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.substitutions import FindPackageShare
from launch_ros.actions import Node
import xacro

def generate_launch_description():
    
    pkg_name = 'scara_cpe_description'
    file_subpath = 'urdf/scara_cpe.urdf.gazebo.xacro'
    
    world_subpath = 'config/test.sdf'  
    xacro_file = os.path.join(get_package_share_directory(pkg_name), file_subpath)
    robot_description_raw = xacro.process_file(xacro_file).toxml()
    
    # Configuration
    use_sim_time = LaunchConfiguration('use_sim_time', default='true')
    world = LaunchConfiguration('world')
    
    # Positions de spawn
    spawn_x = LaunchConfiguration('spawn_x', default='0.0')
    spawn_y = LaunchConfiguration('spawn_y', default='0.0')
    spawn_z = LaunchConfiguration('spawn_z', default='0.5')
    spawn_yaw = LaunchConfiguration('spawn_yaw', default='0.0')
    
    # Configure the node
    node_robot_state_publisher = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        output='screen',
        parameters=[{
            'robot_description': robot_description_raw,
            'use_sim_time': use_sim_time
        }]
    )
    
    # Get world for Gazebo Harmonic
    world_file = os.path.join(get_package_share_directory(pkg_name), world_subpath)
    
    # Arguments
    declare_world_cmd = DeclareLaunchArgument(
        name='world',
        default_value=world_file,
        description='Full path to the world model file (SDF format) to load'
    )
    
    declare_use_sim_time_cmd = DeclareLaunchArgument(
        name='use_sim_time',
        default_value='true',
        description='Use simulation time'
    )
    
    declare_spawn_x_cmd = DeclareLaunchArgument(
        name='spawn_x',
        default_value='0.0',
        description='X coordinate for robot spawn position'
    )
    
    declare_spawn_y_cmd = DeclareLaunchArgument(
        name='spawn_y',
        default_value='0.0',
        description='Y coordinate for robot spawn position'
    )
    
    declare_spawn_z_cmd = DeclareLaunchArgument(
        name='spawn_z',
        default_value='0.5',
        description='Z coordinate for robot spawn position'
    )
    
    declare_spawn_yaw_cmd = DeclareLaunchArgument(
        name='spawn_yaw',
        default_value='0.0',
        description='Yaw angle for robot spawn orientation'
    )
    
    # Lancer Gazebo Harmonic avec ros_gz_sim
    gazebo = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            PathJoinSubstitution([
                FindPackageShare('ros_gz_sim'),
                'launch',
                'gz_sim.launch.py'
            ])
        ]),
        launch_arguments={
            'gz_args': ['-r ', world],  # -r pour auto-start
            'on_exit_shutdown': 'true'
        }.items()
    )
    
    # Spawn du robot avec ros_gz_sim
    spawn_entity = Node(
        package='ros_gz_sim',
        executable='create',
        arguments=[
            '-name', 'scara_cpe',
            '-topic', 'robot_description',
            '-x', spawn_x,
            '-y', spawn_y,
            '-z', spawn_z,
            '-Y', spawn_yaw,
        ],
        output='screen'
    )
    
    # Bridge ROS 2 <-> Gazebosim
    # Adaptez les topics selon votre robot
    robot_name = 'scara_cpe'
    world_name = 'test_world'  # Doit correspondre au nom dans votre fichier .sdf
    
    bridge = Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        arguments=[
            # Clock (obligatoire)
            '/clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock',
            
            # Joint states (format Gazebosim)
            f'/world/{world_name}/model/{robot_name}/joint_state@sensor_msgs/msg/JointState[gz.msgs.Model',
            
            # Ajoutez d'autres topics selon vos besoins:
            # - Commandes: '/cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist',
            # - Odométrie: '/odom@nav_msgs/msg/Odometry@gz.msgs.Odometry',
            # - Caméra: '/camera/image_raw@sensor_msgs/msg/Image@gz.msgs.Image',
        ],
        remappings=[
            # Remapper les topics Gazebo longs vers des topics ROS standards
            (f'/world/{world_name}/model/{robot_name}/joint_state', '/joint_states'),
        ],
        parameters=[{'use_sim_time': use_sim_time}],
        output='screen'
    )
    
    # Run the node
    return LaunchDescription([
        # Arguments
        declare_world_cmd,
        declare_use_sim_time_cmd,
        declare_spawn_x_cmd,
        declare_spawn_y_cmd,
        declare_spawn_z_cmd,
        declare_spawn_yaw_cmd,
        
        # Nodes
        gazebo,
        node_robot_state_publisher,
        spawn_entity,
        bridge,
    ])

```