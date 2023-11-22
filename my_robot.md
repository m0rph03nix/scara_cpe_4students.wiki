# Créer mon propre robot
~4-8h


Imaginez un robot constitué d'une base mobile et d'un bras articulé. Ce robot doit être simple et réalisable... alors ne vous emballez pas trop !

Voici quelques exigences :

- Contraintes sur le robot

    - :santa: Trouvez lui un petit nom (sans accents et pas trop long). On s'en servira pour nommer les paquets  

    - :car: La base mobile fonctionnera en "differential drive", comme un turtlebot  

    - :muscle: Le bras aura au moins 2 joints (R)

    - 

- Contraintes d’organisation du code et des fichiers :

    - :computer: dans votre dossier `my_robot` le  paquet `<nom du robot>_description` avec `ros2 pkg create`. Dans ce paquet créez un dossier `urdf`
    
    - :bookmark_tabs: Découpez votre URDF en plusieurs fichiers tel que décrit plus loin (vous pouvez toutefois commencer par une version de test en un fichier)

    - Dans votre paquet `<nom du robot>_description` ajoutez un dossier `launch`et créez-y un fichier `display.launch.py` que vous compléterez dans l'objectif d'afficher votre URDF sous Rviz. Pour cela, vous ajouterez également à votre paquet `<nom du robot>_description`, un dossier `config` contenant un fichier `<nom du robot>.rviz`. Ce dernier sera chargé par `display.launch.py`.





# T

```bash 
ros2 launch urdf_tutorial display.launch.py model:=/path/to/your/file/my_robot.urdf
```