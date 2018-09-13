Télécharger OpenCV https://sourceforge.net/projects/opencvlibrary/files/opencv-win/

(version utilisée 3.4.3)

Extraire les fichiers / installer. 

## Lancer Visual Studio : 
- Copier les dll : _opencv\build\x64\vc15\bin\opencv_world343.dll_ et _opencv\build\x64\vc15\bin\opencv_world343d.dll_ dans le dossier projet 
- Copier les lib : _opencv\build\x64\vc15\lib\opencv_world343.lib_ et _opencv\build\x64\vc15\lib\opencv_world343d.lib_ dans le dossier projet. 

Ensuite dans visual studio, faire clique droit sur le projet (dans la solution) , puis propriétés, éditeur de lien, entrée, puis dans "dépendances supplémentaires" il faut ajouter les 2 bibliothèques : **opencv_world343.lib** et **opencv_world343d.lib**.

Pour finir il faut ajouter le répertoire  _opencv\build\include_. Pour cela faire clique droit sur le projet (dans la solution), puis propriétés, C/C++, puis dans "Autres répertoires include" ajouter le répertoire