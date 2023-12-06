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

- [ ] 

- [ ] Copiez le fichier `scara_sim.launch.py` et nommez-le `scara.launch.py`. Modifier le fichier de sorte à :
    - [ ] 