# Quels leaks gérer

### ctr+C
pas besoin de gérer les leaks car on a pas le droit aux fonctions signal() / sigaction()

### bonus : mlx_mouse_hide
A priori la fonction mlx_mouse_hide créé des leaks still reachable