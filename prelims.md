# Activités préliminaires
~4h

## Tuto TF (TF2)

- Suivez le [tutoriel officiel des TF](https://docs.ros.org/en/humble/Tutorials/Intermediate/Tf2/Tf2-Main.html#learning-tf2). Uniquement la partie **Learning TF2** en python.

- N'oubliez pas de suivre les instructions données pour les comptes-rendus

## Tuto URDF

- Suivez le [tutoriel officiel URDF](https://docs.ros.org/en/humble/Tutorials/Intermediate/URDF/URDF-Main.html). 


### :heavy_exclamation_mark: Erreurs dans le tuto : 


#### Fichiers mesh

- Syntaxe pour intégrer un fichier mesh : 
 
```xml
  <link name="link2" >

    <visual>
	  <origin xyz="0 0 0" rpy="0 0 0" />  
      <geometry>
        <mesh filename="file://$(find nom_du_paquet)/urdf/nom_du_fichier.stl" scale="1 1 1"/>
      </geometry>
    </visual>
```