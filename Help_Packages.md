# Aide sur les contenus des paquets ROS


## Création de paquets

[Rappels...](https://docs.ros.org/en/foxy/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html)

## Ajouter le contenu de dossiers (urdf, fichiers de config, launch files, ...) dans l'install d'un projet

- Dans `CMakeLists.txt` pour les paquets `--build-type ament_cmake` :

```cmake
install(
  
  DIRECTORY 
    include 
    launch 
    config 
    urdf

  DESTINATION 
    share/${PROJECT_NAME}
)
```

- Dans `setup.py` pour les paquets `--build-type ament_python` :

```python
data_files=[
  ...
  (os.path.join('share', package_name, 'launch'), glob(os.path.join('launch', '*launch.[pxy][yma]*'))),
  (os.path.join('share', package_name), glob('config/*')),
  (os.path.join('share', package_name), glob('urdf/*')),
],
```


## Fichiers Launch

[Bonne référence sur le sujet](https://roboticscasual.com/tutorial-ros2-launch-files-all-you-need-to-know/)  
