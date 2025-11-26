# Usage de MoveIt! pour les bras  

## Intro  

### Choix technologiques concernant MoveIt! dans ce module
MoveIt est un logiciel open-source largement utilisé dans la robotique pour la planification de mouvements. Il fait partie de l'écosystème de ROS.  

Moveit a laissé la place à Moveit2 suite au passage de ROS à ROS2. Moveit existe avec une API python (en plus de l'API par défaut en C++) nommée moveit_commander. L'API python pour MoveIt2 s'appelle `moveit_py` et son développement a démarré après ROS humble. On retrouve `moveit_py` dans la version à partir de la version `jazzy`, ou en `rolling`, c'est à dire la version en cour de développement. 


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

- Dans l'onglet `Robot Poses` mettez au moins les 2 poses suivantes :
    - `home` avec les valeurs par défaut
    - `bend` avec toutes les valurs différentes des valeurs apr défaut

![](images/SetupAssist2/6.png)

- Dans l'onglet `End Effectors`, mettez un nom d'effecteur. Il est recommandé de mettre le même nom que le dernier link de la chine cinématique du bras. Dernier link que vous renseignerez également dans le champs `Parent Link usually part of the arm`

![](images/SetupAssist2/7.png)

- Dans l'onglet `Passive Joints`, basculez les articulations qui ne concernent pas le bras dans la catégorie `Passive joints` :  

![](images/SetupAssist2/8.png)

- Dans l'onglet `ROS 2 Controllers`, cliquez juste sur le bouton `Auto ...`

![](images/SetupAssist2/9.png)

- Dans l'onglet `MoveIt Controllers`, cliquez juste sur le bouton `Auto ...`

![](images/SetupAssist2/10.png)

- Dans l'onglet `Perception`, on pourrait définir une camera 3D par exemple, mais pour le TP nous laisserons `None` 

![](images/SetupAssist2/11.png)

- Dans l'onglet `Author Information`, il est obligatoire de laisser ses coordonnées, sinon on ne peut pas générer le paquet. De plus j'impose pour le rendu qu'il y ait le nom prénom et mail CPE de la personne qui a créé le paquet.

![](images/SetupAssist2/12.png)

- Dans l'onglet `Configuration Files`, cliquez sur `Browse` pour selectionnez le dossier qui sera votre nouveau paquet ROS. **A côté** de votre dossier `<nom_de_votre_robot>_description`, créez un dossier `<nom_de_votre_robot>_moveit_config` et selectionnez le :  

![](images/SetupAssist2/13.png)

- Pour finir, cliquez sur `Generate Package` puis `Exit Setup Assistant` :  

![](images/SetupAssist2/14.png)

- :warning: Bug fix ROS2 humble (corrigé en Jazzy). Dans le fichier `joint_limits.yaml` présent dans le dossier `config` de ce nouveau paquet, changez les nombre entiers en décimaux (e.g. `0` -> `0.0` )

![](images/SetupAssist2/14b.png)

## 2. Déplacer le bras au travers du plugin moveit de Rviz

- Compilez et sourcez votre workspace

- Lancez le fichier demo.launch.py qui se trouve dans le nouveau paquet :  

- Rviz se lance avec votre robot et une "sphere" bleu cyan à extremité du bras (à l'emplacement du dernier link de la chaine cinématique)

- Essayer de déplacer la sphere en maintenant le click sur elle et en déplaçant la souris... cela ne fonctionne probablement pas, car vous demandez une pose (position + orientation) que votre bras ne peut probablement pas atteindre avec son nombre de degrés de libertés. Cliquez maintenant sur la checkbox `Approx IK Solutions`, puis réessayez.

![](images/SetupAssist2/15.png)

- Si votre bras (orange, qui correspond à la consigne) s'est bien déplacé, cliquez sur `Plan & Execute`. Vous devriez voir votre bras se déplacer vers son homologue orange représentant la consigne

- Dans les "Displays" de Rviz, désactivez/activez/analysez :memo: les attributs suivants de `MotionPlanning` :  
  - `Scene Robot` -> `Show Robot Visual` 
  - `Planning Request` -> `Query Goal State`
  - `Planned Path` -> `Show Robot Visual`


![](images/SetupAssist2/16.png)



## 3. Réaliser un code simple de déplacement du bras 

Ceci est optionnel pour cette année. Faites dabord la [section suivante](https://github.com/m0rph03nix/scara_cpe_4students/wiki/ros2_control).  

```python
#!/usr/bin/env python3
from moveit.planning import MoveItPy
from moveit.core.robot_state import RobotState
import rclpy

def main():
    rclpy.init()
    
    # Créer l'interface MoveIt
    moveit = MoveItPy(node_name="moveit_py_demo")
    
    # Obtenir le planning component (cf nom du "Planning Group" donné dans "setup assistant")
    arm = moveit.get_planning_component("arm_group")
    
    # Définir une pose cible (cf nom donné dans "Robot Poses" dans "setup assistant")
    arm.set_goal_state(configuration_name="home")
    
    # Planifier
    plan_result = arm.plan()
    
    if plan_result:
        # Exécuter
        robot = moveit.get_robot()
        robot.execute(plan_result.trajectory)
    
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

Tentez de faire un mouvement en cinématique inverse.






















