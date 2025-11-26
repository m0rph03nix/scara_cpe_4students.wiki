
# Instructions pour les TPs

## Environnement de travail

Les PCs de l'école permettent le bon fonctionnement du TP sous Linux. Si vous avez votre propre ordinateur, préparez l'environnement de travail en cliquant sur [Installer son ordi](Help_Laptop_install) que vous retrouverez dans l'aide (menu à droite).

## Organisation des groupes de travail :two_men_holding_hands:
- 1 ou 2 personnes max par groupe
- groupes renseignés au prof au début de la première séance (les groupes restent les mêmes pour toute la durée du module)
- Le travail doit être `push` (à minima) à chaque fin de séance sur le repo git créé par le prof



## Consignes générales de rendu :outbox_tray:


### Comptes-rendus :memo:

Chaque TP doit reprendre le fichier markdown (*.md) du sujet pour en faire un compte-rendu avec :
- extraits de code pertinents et les lignes de commande associées
- impressions d'écran pertinentes
- et surtout conclusions pertinentes (en français) sur la base du code des impressions d'écran

Ces comptes-rendus doivent pouvoir vous aiguiller rapidement... en examen par exemple ! Ils seront placés dans les dossiers adéquats (cf ci-dessous) avec le nom `README.md`. Si besoin, voir [aide Markdown](Markdown).


### Gestion des fichiers :bookmark_tabs:


Les fichiers seront rendus avec l'arborescence suivante sur un repo git (GitLab) généré par le prof pour votre binôme : 

```yaml
├── img # Dossier avec toutes vos impressions d'écran / illustrations
│   ├── **/*.png **/*.jpg ... 
├── prelims # Dossier avec activités préliminaires
│   ├── TF2 # Dossier avec le tuto TF2
│   ├── URDF # Dossier avec le tuto URDF
├── my_robot # Dossier contenant des paquets ROS 
│   ├── <nom_robot>_description # Paquet ROS de description de votre robot
│   ├── <nom_robot>_bringup # Paquet ROS de lancement de votre robot 


```

Par conséquent, afin de respecter cette arborescence sans prise de tête, mettez-la en place tout de suite. Allez dans le dossier `src` de votre workspace ROS et faites les étapes suivantes : 
- clonez votre repo git 
- allez dans le repo (cd `<nom du repo>`)
- créez l'arborescence (avec mkdir) sans créer pour l'instant les répertoires des paquets ROS (ce sera fait plus tard avec `ros2 pkg create`)

Cette arborescence sera complétée ultérieurement avec d'autres éléments.


