# Règles du projet

* Le labyrinthe est dessiné sur une feuille cartonnée
* L'espace vide est blanc
* Les murs sont des segments noirs
* Les points de départ et d’arrivée sont représentés par des formes différentes (carré et triangle)
* Une bille apparaît au point de départ, et doit parvenir au point d’arrivée. Elle est bloquée par les murs.
* Les mouvements de la bille se fait par inclinaison de la feuille cartonnée

* Une fois l'initialisation réalisée, on ne récupère que l'orientation de la feuille pour bouger la balle
  * Toutes les formes ont déjà été instanciées