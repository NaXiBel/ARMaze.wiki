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

Suivre le tutoriel suivant : https://computingabdn.com/softech/compile-opencv-in-windows-using-mingw/
Le suivre jusqu'au (3) inclus du Step-by-step makefile generation procedure with CMake.

Une fois la configuration achevée (après qu'on ait appuyé sur "configure" une première fois) s'assurer que les points suivants soient satisfaits : 

* ENABLE_PRECOMPILED_HEADERS décoché
* WITH_IPP & WITH_TBB & WITH_MFMS décochés
* CMAKE_INSTALL_PREFIX = [chemin absolu du dossier release, par exemple : D:/opencv/opencv-3.1.0/release/] 