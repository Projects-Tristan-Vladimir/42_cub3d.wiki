Exemple de parsing de fichier fait pour le bsq : https://github.com/Tristanczk/Piscine_42/tree/main/bsq (les fonctions en question sont dans le fichier file_parsing.c).
La map passée devait avoir la structure suivante :
 - un nombre indiquant le nombre de lignes de la map
 - un caractère représentant les espaces vides
 - un caractère représentant les obstacles
 - un caractère indiquant le caractère à utiliser pour représenter le plus grand carré que l'on peut trouver sur la map (objectif du BSQ)

La map est invalide si:
 - Le nombre de ligne indiqué et le nombre réel ne correspondent pas (même dans le cas de lignes vides à la fin)
 - Les infos indiqués n'ont pas la structure voulue ou s'il y a des doublons dans les caractères utilisés
 - Les lignes de la carte ne font pas toutes la même longueur
 - Les caractères de la carte ne sont pas exclusivement des caractères "vide" ou "obstacle"