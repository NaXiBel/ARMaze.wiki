Télécharger OpenCV https://sourceforge.net/projects/opencvlibrary/files/opencv-win/

(version utilisée 3.4.3)

Extraire les fichiers / installer. 

## Lancer Visual Studio : 
- Copier les dll suivantes dans le dossier projet : 
* _opencv\build\x64\vc15\bin\opencv_world343.dll_ 
* _opencv\build\x64\vc15\bin\opencv_world343d.dll_ 
- Copier les lib suivantes dans le dossier projet : 
* _opencv\build\x64\vc15\lib\opencv_world343.lib_ 
* _opencv\build\x64\vc15\lib\opencv_world343d.lib_ 

Dans visual studio : 
* clic droit sur le projet concerné > propriétés > éditeur de lien > entrée > dans "dépendances supplémentaires", ajouter les 2 bibliothèques : **opencv_world343.lib** et **opencv_world343d.lib**.

* ajouter le répertoire _opencv\build\include_ : clic droit sur le projet concerné > propriétés > C/C++ > dans "Autres répertoires include", ajouter le répertoire