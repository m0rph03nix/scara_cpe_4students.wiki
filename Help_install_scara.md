# Installation du robot scara_cpe

## Branchement moteurs

Branchez le dongle USB en passant par la [carte hub d'alimentation](https://www.generationrobots.com/fr/400867-smps2dynamixel.html). Reliez ensuite ce dernier aux moteurs et à l'alimentation 12V.  

![](images/material/wiring.png)  

## Logiciels moteurs

Clonez les 3 pacquets ci-dessous comme il suit :  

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

git clone git@github.com:ROBOTIS-GIT/dynamixel-workbench.git -b humble-devel

git clone git@github.com:m0rph03nix/dynamixel_hardware.git -b humble

git clone https://github.com/m0rph03nix/scara_cpe_4students.git -b ros2-template


```

Retournez dans votre workspace et compilez, puis sourcez.  



## Branchement effecteur

à venir ...

## Logiciel effecteur

à venir ...

