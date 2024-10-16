# Usage de MoveIt! pour les bras  

## Intro  

### Choix technologiques concernant MoveIt! dans ce module
MoveIt est un logiciel open-source largement utilisé dans la robotique pour la planification de mouvements. Il fait partie de l'écosystème de ROS.  

Moveit a laissé la place à Moveit2 suite au passage de ROS à ROS2. Moveit existe avec une API python (en plus de l'API par défaut en C++) nommée moveit_commander. L'API python pour MoveIt2 s'appelle `moveit_py` et son développement a démarré après ROS humble. On retrouve `moveit_py` dans la version `rolling` de ROS2, c'est à dire la version en cour de développement. 

Nous utiliserons donc dans ce module une API non officielle de moveit2 en python, afin de ne pas alourdir ce module avec du C++.

### Etapes avec MoveIt! dans ce module

Dans cette partie nous allons :
1. Utiliser `moveit_setup_assistant` pour générer un paquet ROS de commande du bras de votre robot
2. Déplacer le bras au travers du plugin moveit de Rviz
3. Réaliser un code simple de déplacement du bras 

## 1. Utiliser MoveIt Setup Assistant pour générer un paquet ROS de commande du bras de votre robot

- Mettez dans votre bashrc `export LC_NUMERIC=C.utf8`. Cela permet de dire aux programmes qui sont lancés, que les virgules sont matérialisées par des points ('.') et non par des ',' comme cela est le cas pour les configurations françaises.  

- Fermez vos terminaux et réouvrez-les (ou sourcez .bashrc dans tout vos terminaux)  

- Lancez l'assistant de création de paquet :  

```bash
    ros2 launch moveit_setup_assistant setup_assistant.launch.py
```

- Clickez sur Create New MoveIt Configuration Package  

- Cliquez sur `Browse` et selectionnez votre URDF (xacro), puis cliquez sur Load Files :  

![](images/SetupAssist2/1.png)

- Dans l'onget `Self-Collisions`, cliquez sur `Generate Collision Matrix`. Expliquez en une phrase l'interêt de cette étape (réponse au dessus du bouton) :  

![](images/SetupAssist2/2.png)

- Dans l'onglet `Planning Groups`,  
    - Renseignez le nom du groupe de plannification. Cela pourrait être nimporte quel nom, mais pour la suite nous allons mettre `arm_group`.  
    - Renseignez le solveur cinématique utilisé. Nous utiliserons `KDLKinematicsPlugin`

![](images/SetupAssist2/3.png)

- Toujours dans l'onglet `Planning Groups`,  
    - Ajoutez une chaine cinématique
    - Ajoutez les articulations non fixe qui servent à bouger le bras
    - Ajoutez les corps qui concernent le bras

![](images/SetupAssist2/4.png)

- 


























Passez à [la partie suivante](ros2_control)  



