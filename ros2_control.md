# contrôleurs et interfaces

Commencez par [installer le robot scara](Help_install_scara)

## Intro

- [ ] Renseignez-vous sur [ros2_control](https://control.ros.org/master/doc/getting_started/getting_started.html) et écrivez avec vos propres mots, en français, à quoi ça sert ! Vous pouvez reprendre dans votre README des shémas de la docs.

## Gazebo

- [ ] Lancez le robot sous Gazebo avec les commandes suivantes :  

    ```bash

    ros2 launch scara_cpe_moveit2 move_group.launch.py use_sim_time:=true

    ros2 launch scara_cpe_description scara_sim.launch.py 

    ```

- [ ] Constatez sont déplacement avec la commande suivante :  

    ```bash

    ros2 topic pub -1 /scara_cpe_group_controller/joint_trajectory trajectory_msgs/msg/JointTrajectory  '{header: {frame_id: base_link}, joint_names: [shoulder_1_joint, shoulder_2_joint], points: [  {positions: {0.8,0.6}} ]}'

    ```

- [ ] Constatez le contenus des balises `<ros2_control>` dans le fichier `scara_cpe.ros2_control.gazebo.xacro`. Copiez-collez le code dans votre README (avec les balises xml) et commentez-le.  


- [ ] Ecrivez un code python permettant de faire la même chose que la commande ci-dessus. Pour cela créez un paquet à côté de `scara_cpe_description` appelé `scara_cpe_examples`, et placez-y votre code. Ce dernier devra en boucle alterner d'une position à une autre, avec un mouvement d'une durée de 3 secondes.  


## Robot réel

- [ ] Ouvez le fichier `scara_cpe.ros2_control.xacro` et complétez-le à partir :
    - des infos du [repo](https://github.com/m0rph03nix/dynamixel_hardware)
    - des infos que vous constatez sur le système (nom du device USB, nombre de moteurs, ...)

- [ ] Copiez le fichier `scara_sim.launch.py` et nommez-le `scara.launch.py`. Modifier le fichier de sorte à :

    - [ ] Lancer le noeud `ros2_control_node` du paquet `controller_manager` en y chargeant le `robot_description` ainsi que la config des controlleurs que vous trouverez dans `config/scara_controller.yaml` (cf internet)

    - [ ] Lancer le noeud `spawner` du paquet `controller_manager` en y chargeant le controlleur `joint_state_broadcaster` (cf internet).  


    - [ ] Lancer le noeud `spawner` du paquet `controller_manager` en y chargeant le controlleur `scara_cpe_group_controller` (cf internet).      

    - [ ] Lancer le noeud `robot_state_publisher` du paquet `robot_state_publisher` en y chargeant le `robot_description`

    - [ ] Lancer le noeud `rviz2` du paquet `rviz2` en y chargeant un fichier rviz de config   