# Parametres

`version`: `1` ou `2`, `1` par défaut => conserve le comportement actuel.

`group`: nom du groupe à retourner, nécessaire pour les base layers.

`catalog`: `true` ou `false`, `false` par défaut, utiles pour les détection d'erreurs.

`min_levels`: nombre mimimum de niveaux, si pas respecter génère une erreur.

# Format
```
{
    items: [], // Liste des themes, ou les layers dans le cas ou l'on demande les baselayers
    errors: [] // Liste des éventuelles erreurs
}
```

# Theme
```
{

    "name": "Administration",
    "functionalities": {},
    "children": [],
    "icon": ...
}
```
