# Utilisation de Markdown pour les Rapports Techniques

## Introduction
Markdown est un langage de balisage léger, idéal pour rédiger des documents contenant du code, comme des rapports techniques.

## Mise en forme 
````bash
# Titre 
## Sous titre
- Point A
- Point B 
- Point C
`[Mon super lien](url du lien)``
## Sous titre 2
- [] Tâche à réaliser
- [x] Tâche effectuée
````
<div style="border: 1px solid; margin: 10px;">

# Titre 
## Sous titre
- Point A
- Point B 
- Point C
- [Mon super lien](url du lien)

## Tâches   
- [ ] Tâche à réaliser
- [x] Tâche effectuée

</div>

## Ajout de Captures d'Écran
`![Alt text](url_de_l'image)`pour insérez des captures d'écran afin d’illustrer les résultats.


## Intégration de lignes de commande
````bash
```bash
# Mes lignes de commande ici
```
````

## Intégration de Code Python
````bash
```python
# Mon code python ici
```
````

## Intégration graphiques
````bash
```mermaid
flowchart TD
    A[Start] --> B{Is it?}
    B -->|Yes| C[OK]
    C --> D[Rethink]
    D --> B
    B ---->|No| E[End]
```
````
```mermaid
flowchart TD
    A[Start] --> B{Is it?}
    B -->|Yes| C[OK]
    C --> D[Rethink]
    D --> B
    B ---->|No| E[End]
```

## Ajouter des emoji :blush: 
[Liste des emoji](https://gist.github.com/rxaviers/7360908)
