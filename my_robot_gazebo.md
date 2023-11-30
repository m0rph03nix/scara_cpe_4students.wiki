# Créer mon propre robot (partie 2 - Gazebo)
~4h

A cette étape, vous avez un modèle URDF valide. Il s'agit maintenant de :
- Le lancer dans gazebo
- Compléter le(s) fichier(s) `*.gazebo.xacro` afin de :
    - "Motoriser" les "joints" en faisant appel à des plugins
    - Définir les propriétés des matériaux
        - Couleurs ( :warning: les couleurs de l'URDF ne sont pas prises en compte sous gazebo)
        - Coefficients de friction


## Plugins Gazebo

```xml

```

## Tâches :pencil2:

### Lancement de la base sous Gazebo

- [ ] Launch

- [ ] Ajoutez `mobile_base.gazebo.xacro` et complétez-le avec :
    - [ ] Le plugin [gazebo_ros_diff_drive](https://docs.ros.org/en/ros2_packages/rolling/api/gazebo_plugins/generated/classgazebo__plugins_1_1GazeboRosDiffDrive.html) (les balises ROS ne sont pas nécessaires). [Autre exemple](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Diff-drive)  

    - Les couleurs et éventuellement, pour les pièces en contact avec le sol, les coefficients de friction (mu1, mu2). Exemple : 
        ```xml
        <gazebo reference="swivel_wheel_link">
            <material>Gazebo/Orange</material>
            <mu1 value="0.01" />
            <mu2 value="0.01" />
        </gazebo>
        ```


- [ ] ... :heavy_exclamation_mark: LES TÂCHES NE SONT PAS ENCORE TOUTES LISTÉES 



### Ajout du bras sous Gazebo






- [ ] Créez / Complétez `arm.xacro` avec votre bras et liez le à `base_link` dans `arm_standalone.xacro` 


- [ ] Ajoutez `arm.gazebo.xacro` et complétez-le avec :
    - [ ] Le plugin []()


- [ ] ... :heavy_exclamation_mark: LES TÂCHES NE SONT PAS ENCORE TOUTES LISTÉES 

