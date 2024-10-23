# Contrôleurs et interfaces  

Cette partie est **indépendante** des parties précédentes afin d'éviter de trainer de potentiels problèmes et surtout afin d'avoir un robot réel avec son jumeau numérique.

Commencez par [installer le robot scara](Help_install_scara)

## Intro

- [ ] Renseignez-vous sur [ros2_control](https://control.ros.org/master/doc/getting_started/getting_started.html) (déjà installé) et écrivez avec vos propres mots, en français, à quoi ça sert ! Vous pouvez reprendre dans votre README des shémas de la docs.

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

:bulb: Si ce n'est pas encore fait, je vous suggère vivement d'installer le plugin VSCode `ROS` (Microsoft). Il vous permettra d'avoir l'auto-complétion lorsque vous codez (pour vérifier que ça fonctionne, vos imports python doivent avoir une couleure bleue).  


## Robot réel

- [ ] Ouvez le fichier `scara_cpe.ros2_control.xacro` et complétez-le à partir :
    - des infos du [repo](https://github.com/m0rph03nix/dynamixel_hardware) de dynamixel_hardware
    - des infos que vous constatez sur le système (nom du device USB, [IDs moteurs](Help_install_scara.md#description-du-matériel), ...)

- [ ] Copiez le fichier `scara_sim.launch.py` et nommez-le `scara.launch.py`. Modifier le fichier de sorte à :

    - [ ] Supprimer ce qui est relatif à gazebo 

    - [ ] Lancer le noeud `ros2_control_node` du paquet `controller_manager` en y chargeant le `robot_description` ainsi que la config des controlleurs que vous trouverez dans `config/scara_controller.yaml` (cf internet)

    - [ ] Lancer le noeud `spawner` du paquet `controller_manager` en y chargeant le controlleur `joint_state_broadcaster` (cf internet).  


    - [ ] Lancer le noeud `spawner` du paquet `controller_manager` en y chargeant le controlleur `scara_cpe_group_controller` (cf internet).      

    - [ ] Lancer le noeud `robot_state_publisher` du paquet `robot_state_publisher` en y chargeant le `robot_description`

    - [ ] Lancer le noeud `rviz2` du paquet `rviz2` en y chargeant un fichier rviz de config   


- [ ] Une config moveit se trouve dans `scara_cpe_moveit2`. Lancez `move_group.launch.py` déjà présent dans ce paquet. Lancez dans un autre terminal `scara.launch.py`.


- [ ] Dans Rviz et son plugin Moveit, allez dans le menu déroulant "Goal state", mettez "Left" ou "Right" et cliquez sur "Plan & Execute".


## Cinématique inverse (optionnel)

A défaut d'utiliser Moveit, on va implémenter une cinématique inverse. Vos fichiers seront créés dans le paquet `scara_cpe_examples`. Vos programmes pourront être testé à minima sur Gazebo et idéalement sur le robot Réel.

- [ ] Commencez par relever (inscrire dans README) dans le fichier world les coordonnées (X,Y) de chaque "points" (A,B,C et D)

- [ ] Écrivez le programme `test_ikpy.py` qui permet à l'effecteur de se déplacer en boucle entre les coordonnées ci-dessous en cinématique inverse à partir de la librairie [ikpy](https://github.com/Phylliade/ikpy)  

    ```mermaid
    flowchart LR
    A --> B
    B --> A
    ```

- [ ] Écrivez le programme `ik_modrob.py` qui permet à l'effecteur de se déplacer aux coordonnées ci-dessous en cinématique inverse à partir de vos équations écrites en modélisation des robots (S8). Attention toutefois, cette équation est valable à partir du premier "joint revolute". Aussi, les repères n'ont pas la même orientation dans "modélisation des robots" et dans le cadre de ce TP.  

    ![image équations](https://raw.githubusercontent.com/wiki/m0rph03nix/scara_cpe_4students/images/1.4_MGI_%C3%A9quation.png)



## Écriture du plugin ros2_control pour la carte électro-aimant (optionnel)

- [ ] Expliquez le fonctionnement de l'électro-aimant à partir du [code suivant](https://github.com/m0rph03nix/scara_cpe_4students/blob/master/scara_cpe_robot/src/emagnet_student.cpp) (C++ ROS1)


Questions bonus :

- [ ] Écrivez un plugin matériel pour cette carte à partir de [cette vidéo](https://www.youtube.com/watch?v=be-5DPuDtO8)


- [ ] Attrapez des pièces de monnaies :)