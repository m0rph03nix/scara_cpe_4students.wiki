# Créer mon propre robot (partie 2 - Gazebo)
~4h  
  
## Intro  

A cette étape, vous avez un modèle URDF valide. Il s'agit maintenant de :
- Le lancer dans gazebo
- Compléter le(s) fichier(s) `*.gazebo.xacro` afin de :
    - "Motoriser" les "joints" en faisant appel à des plugins
    - Définir les propriétés des matériaux
        - Couleurs ( :warning: les couleurs de l'URDF ne sont pas prises en compte sous gazebo)
        - Coefficients de friction


## Aide

[C'est par ici](Help_Gazebo_Plugins)

## Tâches :pencil2:

### Lancement de la base sous Gazebo

- [ ] Tapez `gz sim` dans votre terminal. Créez un "monde" sous Gazebo. Amusez-vous mais ne chargez pas trop. Ne mettez rien au centre pour pouvoir accueillir le robot. Enregistrez votre config dans un fichier `.sdf` (ou `.world` l'ancien format) à mettre dans votre paquet. Par la suite, gazebo sera lancé depuis le launch file.
 

- [ ] Créez/complétez `mobile_base.gazebo.xacro` (à 'include' dans votre xacro principal) et complétez-le avec :
    - [ ] [Le plugin](Help_Gazebo_Plugins)

    - Les couleurs et éventuellement, pour les pièces en contact avec le sol, les coefficients de friction (mu, mu2). Exemple : 
        ```xml
        <gazebo reference="swivel_wheel_link">
            <!-- Couleur du matériau, ici orange -->
            <material>
                <ambient>1.0 0.5 0.0 1.0</ambient>
                <diffuse>1.0 0.5 0.0 1.0</diffuse>
                <specular>0.5 0.5 0.5 1.0</specular>
            </material>
            
            <!-- Friction -->
            <surface>
                <friction>
                    <ode>
                        <mu>0.01</mu>
                        <mu2>0.01</mu2>
                    </ode>
                </friction>
            </surface>
        </gazebo>
        ```  

- [ ] Créez un fichier Launch pour un lancement avec Gazebo de votre robot dans le monde créé précédement. Appelez ce launcher `mobile_base_sim.launch.py`. Pour cela vous pouvez adapter [l'exemple dans la rubrique d'aide](Help_Launch). 




### Création du bras


- [ ] Créez / Complétez `arm.xacro` avec la description urdf du bras que vous soulez réaliser. Liez-le à `base_link` dans un autre fichier nommé `arm_standalone.xacro`.  

    :bulb: Il doit y avoir un et un seul `base_link` par robot. Si on veut utiliser le bras seul ou sur une base mobile, une des possibilités (celle proposée dans cette tâche), est de définir le `base_link` en-dehors du fichier xacro définissant le bras, afin de le "fixer" où on veut : Seul (standalone), ou sur la base mobile qui a déjà un `base_link`.  

- [ ] Créez le launchfile `arm_standalone.launch.py` qui puisse charger le model urdf `arm_standalone.xacro` avec `robot_state_publisher` (cf [aide](Help_Robot_Model) ) (Rviz lancé séparément )  

### Ajout du bras sous Gazebo

- [ ] Ajoutez `arm.gazebo.xacro` et complétez-le avec :
    - [ ] Les couleurs (material)
    - [ ] [Les plugins](Help_Gazebo_Plugins) permettant de voir l'état du bras ainsi et de le piloter.

- [ ] Créez le launchfile `arm_standalone_sim.launch.py` qui permet de charger le bras sous gazebo

- [ ] Créez le launchfile `<nom_de_votre_robot>_sim.launch.py` qui permet de charger le model complet du robot sous gazebo. Pour cela, vous ajouterez les xacro associés au bras à votre xacro principal.


