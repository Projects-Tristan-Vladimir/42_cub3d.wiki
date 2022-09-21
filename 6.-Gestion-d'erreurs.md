Créer une liste exhaustive des erreurs possibles par section du programme et les agrémenter d'exemples. Doit nous servir de base pour la gestion des cas d'erreurs dans notre programme

# Parsing du fichier d'entrée

## Validité de la carte

Donner des exemples de cartes valides et invalides. Créer ensuite ces exemples dans un dossier maps, avec des maps valides et des maps invalides

Voir si ce repo peut nous aider à tester plein de maps : https://github.com/humblEgo/cub3D_map_tester

## Validité des arguments

Le cas ci-dessous est une erreur car il y a 2x un paramètre
```
NO ./path_to_the_north_texture
NO ./path_to_the_north_texture
SO ./path_to_the_south_texture
WE ./path_to_the_west_texture
EA ./path_to_the_east_texture
```