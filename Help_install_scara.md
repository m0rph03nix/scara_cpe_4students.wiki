# Installation du robot scara_cpe

## Description du matériel

![scara_cpe](https://github.com/m0rph03nix/scara_cpe_4students/blob/master/img/scara_cpe_photo.jpg)  


Le scara_cpe est un bras robotisé qui est une version simplifiée d'un robot industriel SCARA. Le robot est composé de :

- 2 moteurs dynamixel AX-12A (ID : 1 et 2) avec un baudrate à 1000000  
- 4 pièces imprimées en PLA  
- 1 équerre en acier (pour maintenir le robot avec un boîtier d'ordinateur ou un support d'écran)  
- 1 électroaimant, pour détecter et saisir des pièces de monnaie (testé avec des pièces de 1, 2 et 5 centimes)  
- 1 carte électronique pour piloter un électroaimant en tant qu'actionneur et en tant que capteur inductif.  

## Branchement moteurs

Branchez le dongle USB en passant par la [carte hub d'alimentation](https://www.generationrobots.com/fr/400867-smps2dynamixel.html). Reliez ensuite ce dernier aux moteurs et à l'alimentation 12V.  

![](images/material/wiring.png)  

## Logiciels moteurs

Clonez les 3 paquets ci-dessous comme il suit :  

```yaml
├── src
│   │── Sx_Gy_NOM1_NOM2  
│   │   ├── img # Dossier avec toutes vos impressions d'écran / illustrations
│   │   │   ├── **/*.png **/*.jpg ... 
│   │   ├── prelims # Dossier avec activités préliminaires
│   │   │   ├── TF2 # Dossier avec le tuto TF2
│   │   │   ├── URDF # Dossier avec le tuto URDF
│   │   ├── my_robot # Dossier contenant des paquets ROS 
│   │   │   ├── <nom_robot>_description # Paquet ROS de description de votre robot
│   │   │   ├── <nom_robot>_bringup # Paquet ROS de lancement de votre robot 
│   │   ├── scara_cpe_4students
│   │── dynamixel_hardware
│   │── dynamixel-workbench
```

```bash
# dans src
git clone https://github.com/ROBOTIS-GIT/dynamixel-workbench.git -b humble-devel
# dans src
git clone https://github.com/m0rph03nix/dynamixel_hardware.git -b humble
# AU même niveau que 'my_robot'
git clone https://github.com/m0rph03nix/scara_cpe_4students.git -b ros2-template

```

Retournez dans votre workspace et compilez, puis sourcez.  



## Branchement effecteur

à venir ...

## Logiciel effecteur

à venir ...

