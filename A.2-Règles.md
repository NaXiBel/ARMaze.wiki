# Règles du projet

* Le labyrinthe est dessiné sur une feuille cartonnée de format A4
* L'espace vide est blanc
* Les murs sont des segments noirs
* Les points de départ et d’arrivée sont représentés par des formes différentes (carré et triangle)
* Une bille apparaît au point de départ, et doit parvenir au point d’arrivée. Elle est bloquée par les murs.
* Les mouvements de la bille se fait par inclinaison de la feuille cartonnée
* L'initialisation : 
  * Détection des bords du labyrinthe
  * Détection des obstacles
  * Détection des points de début et de fin
  * Génération des objets détectés sous unity
* Une fois l'initialisation réalisée, on ne récupère que l'orientation de la feuille pour bouger la balle
* Fin de la partie lorsque l'utilisateur est arrivé au point final

* Les obstacles du labyrinthe ne touchent pas le contour de la feuille

