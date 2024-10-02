# Créer mon propre robot
~4h


Imaginez un robot constitué d'une base mobile et d'un bras articulé. Ce robot doit être simple et réalisable... alors ne vous emballez pas trop ! Aussi, il faut lire tout ce qui suis avant de commencer.

## Voici quelques exigences :

- Contraintes sur le robot

    - :santa: Trouvez lui un petit nom (sans accents ni majuscules, et pas trop long). On s'en servira pour nommer les paquets  

    - :car: La base mobile fonctionnera en "differential drive", comme un turtlebot  

    - :muscle: Le bras aura au moins 2 joints (R)


    - :art: Dois contenir des éléments visuels géométriques et au moins un fichier mesh (stl, obj, ...). Voir sites d'impression 3D comme [thingiverse](https://www.thingiverse.com/)



- Contraintes d’organisation du code et des fichiers :

    - :computer: dans votre dossier `my_robot` le  paquet `<nom du robot>_description` avec `ros2 pkg create` (+ options...). Dans ce paquet créez un dossier `urdf`
    
    - :bookmark_tabs: Découpez votre URDF en plusieurs fichiers tel que [décrit plus loin](#détails-des-fichiers-urdf) (vous devrez toutefois commencer par une version initiale en un seul fichier)

    - :memo: Dans votre paquet `<nom du robot>_description` ajoutez un dossier `launch`et créez-y un fichier `mobile_base.launch.py` que vous compléterez dans l'objectif d'afficher votre URDF sous Rviz. Pour cela, vous ajouterez également à votre paquet `<nom du robot>_description`, un dossier `config` contenant un fichier `<nom du robot>.rviz`. Ce dernier sera chargé par `mobile_base.launch.py`. Suivra, selon le même principe, les fichiers `arm_standalone.launch.py` et `<nom du robot>.launch.py`.  



## Détails des fichiers URDF

```yaml
├── urdf
│   ├── arm.gazebo.xacro            # Contient les 'couleurs' et 'plugins' du bras pour Gazebo
│   ├── arm.xacro                   # Contient le bras seul (sans link nommé `base_link`)
│   ├── arm_standalone.xacro        # Appelle arm.xacro en le liant à `base_link` par un joint "fixed" 
│   ├── common.xacro                # Contient la définition des couleurs et macros  
│   ├── mobile_base.gazebo.xacro    # Contient les 'couleurs' et 'plugins' de la base pour Gazebo
│   ├── mobile_base.xacro           # Contient la base mobile seule
│   ├── <nom du robot>.xacro        # Inclusion de tous les éléments du robot + joint de liaison de la base au bras

```

## Tâches :pencil2:
- [ ] Trouvez un nom à votre robot :blush:

- [ ] Créez le paquet

- [ ] Créez __UN__ fichier urdf très minimaliste (exemple tuto?) et testez le avec `ros2 launch 
urdf_tutorial display.launch.py model:=/path/to/file.urdf`

- [ ] Créez le launchfile `mobile_base.launch.py` qui puisse charger le model urdf avec `robot_state_publisher` (cf [aide](Help_Robot_Model) ). Lancez-le launch file et Rviz séparément. Cherchez manuellement comme afficher "Robot Model" et "TF". Vous constaterez que les joints non "fixed" ont un problème, car aucune valeure de la position courante des joints n'est publiée. Temporairement vous pouvez ajouter ce noeud au LaunchFile pour renseigner les valeurs de joints avec des sliders :  
    ```python
        # Node for joint_state_publisher_gui to control joints with sliders
        Node(
            package='joint_state_publisher_gui',
            executable='joint_state_publisher_gui',
            name='joint_state_publisher_gui',
            output='screen',
            parameters=[{'use_sim_time': use_sim_time}],
        ),
    ```
    :warning: Veillez à renseigner les nouveaux dossiers (ou fichiers) dans votre paquet (cf [Contenus des paquets ROS](Help_Packages))

- [ ] Enregistrez la configuration de Rviz dans `config/<nom du robot>.rviz`. Dans le fichier launch, ajoutez maintenant aussi le lancement de  Rviz avec en argument le chargement de ce fichier de config.   
    :warning: Veillez à renseigner les nouveaux dossiers (ou fichiers) dans votre paquet (cf [Contenus des paquets ROS](Help_Packages))

- [ ] Dans votre unique fichier URDF, définissez visuellement votre base mobile (hors bras) et testez

- [ ] Commencez à scinder votre URDF en plusieurs fichier `xacro` tel que [défini ici](#détails-des-fichiers-urdf) (sans gazebo pour l'instant). Passer à xacro nécessite aussi de [modifier votre launchfile](Help_Robot_Model) (sauf si déjà fait initialement en xacro bien-sûr). Vous trouverez [ici](Help_Robot_Model#inclure-des-fichiers-xacro) un exemple pour votre fichier xacro principal.  

- [ ] Complétez les balises nécessaires à Gazebo dans les fichiers déjà en place (ne pas créer les fichiers avec extension gazebo) tel que vous l'avez vu dans le [tuto](https://docs.ros.org/en/humble/Tutorials/Intermediate/URDF/Adding-Physical-and-Collision-Properties-to-a-URDF-Model.html) : 
    - [ ] `<collision>`. Mettez par défaut la même chose qu'en `<visual>`. Puis trouvez sous Rviz comment afficher la zone de collision.  
    - [ ] `<inertial>`. Vous pouvez écrire des macros (dans `common.xacro`) pour les formes géométriques que vous utlisez. Pour mieux comprendre l'attribut `<inertia>` dans `<inertial>`, cliquez [ici](https://en.wikipedia.org/wiki/List_of_moments_of_inertia#List_of_3D_inertia_tensors).  

- [ ] Ajoutez à `mobile_base.xacro` un link `base_footprint` (parent "vide") qui soit la projection au sol de `base_link` (fils). Exemple [ici](https://automaticaddison.com/coordinate-frames-and-transforms-for-ros-based-mobile-robots/). 

Avant de passer à la [suite](my_robot_gazebo), n'oubliez pas de mettre des vues de votre robot (visual, collision, ...) dans votre compte-rendu.





