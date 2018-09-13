# Mingw
Lien : https://sourceforge.net/projects/mingw-w64/files/latest/download
* Installer

Architecture : x86_64

Threads : posix

* Ajouter le dossier bin aux $PATH

# CMake
Installer CMake (https://cmake.org/download/)

# Opencv (3.4.3)
Télécharger l'exécutable OpenCV sur https://opencv.org/releases.html

# Compiler la bibliothèque pour le compilateur mingw avec CMake

Suivre le tutoriel suivant : https://computingabdn.com/softech/compile-opencv-in-windows-using-mingw/

Le suivre jusqu'au (3) inclus du Step-by-step makefile generation procedure with CMake.

Une fois la configuration achevée (après qu'on ait appuyé sur _**"configure"**_ une première fois) s'assurer que les points suivants soient satisfaits : 

* ENABLE_PRECOMPILED_HEADERS décoché
* WITH_IPP & WITH_TBB & WITH_MFMS décochés
* CMAKE_INSTALL_PREFIX = [chemin absolu du dossier release, par exemple : D:/opencv/opencv-3.1.0/release/]

Ensuite réappuyer sur _**"Configure"**_ et ensuite _**"Generate"**_

Ensuite se positionner dans le dossier release et entrez la commande suivante : 

`mingw32-make -j4`

La compilation devrait durer une dizaine à une vingtaine de minutes.

Une fois cela fait, allez dans les Variables d'environnement windows, ajouter au Path un nouveau chemin pointant vers _[chemin opencv]/release/bin_. 

# Compiler un fichier test

Ensuite faire un fichier test avec un code opencv de base. 

La commande pour compiler est la suivante : 

`g++ -ID:\opencv\opencv-3.1.0\build\include\ -LD:\opencv\opencv-3.1.0\release\lib -g -o binary  test.cxx`
`-lopencv_core343 -lopencv_imgproc343 -lopencv_highgui343 -lopencv_imgcodecs343`


 