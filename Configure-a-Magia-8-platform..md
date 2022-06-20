Informations concernant l'installation d'un pilote nvidia :
----
- [Mageia Forum : NVidia GeForce RTX 3050 not supported in Mageia 8](https://forums.mageia.org/en/viewtopic.php?f=23&t=14555)

- [Problème démarrage post installation](https://www.mageialinux-online.org/forum/topic-29244+probleme-demarrage-post-installation.php)
  > ...
  >
  >Si c'est la fenêtre graphique (cela expliquer pourquoi il y a plainte du serveur lancé), il faudrait regarder dans `/home/mon_user/` s'il existe un fihier `.Xauthority` (on peut essayer de le renommer/supprimer).
  >
  >`mon_user` est un exemple, il faut le remplacer par l'identifiant de l'utilisateur qui n'arrive pas à se connecter.
  >```
  >ls /home/mon_user/.Xauthority*
  >mv /home/mon_user/.Xauthority /home/mon_user/.Xauthority.old
  >```

Informations concernant la configuation de Mageia 7.0 pour la construction de OpenJDK
----

![logo_mageia](https://user-images.githubusercontent.com/19194678/49396256-fc6c8600-f738-11e8-8c9c-b1ad4719dec4.png)

Mageia package name | Description | Comments
---|---|---
lib64alsa2-devel| Development files for Advanced Linux Sound Architecture (ALSA)|  
lib64mesagl1-devel|Development files for Mesa (OpenGL compatible 3D lib)|  
lib64gstreamer1.0-devel|Libraries and include files for GStreamer streaming-media framework|  
lib64gstreamer-plugins-base1.0-devel|GStreamer Plugin Library Headers​|  
lib64jpeg-devel|Development tools for programs which will use the libjpeg library|  
lib64png-devel|Development tools for programs to manipulate PNG image format files|  
lib64x11-devel|Development files for libx11|  
lib64xml2-devel|Libraries, includes, etc. to develop XML and HTML applications|  
lib64xslt-devel|Libraries, includes, etc. to develop XML and HTML applications|  
lib64xt-devel|Development files for libxt|  
lib64xxf86vm-devel|Development files for libxxf86vm|  
pkgconfig|Pkgconfig helps make building packages easier |  
x11-proto-devel|Xorg X11 protocol specification headers |  
lib64ffmpeg-static-devel |Static library for the ffmpeg codec library |  
mercurial|A fast, lightweight distributed source control management system |
lib64gtk+2.0-devel|Development files for GTK+ (GIMP ToolKit) applications|  
lib64gtk+3.0-devel|Development files for GTK+ (GIMP ToolKit) applications |
lib64xtst-devel|Development files for libxtst|  
lib64udev-devel|udev library development files|  
lib64ffmpeg-static-devel|Static library for the ffmpeg codec library |  
gcc-c++|C++ support for gcc |  
  |. |  
  |**To build WebKit**|
bison|A GNU general-purpose parser generator |  
flex|A tool for creating scanners (text pattern recognizers) |  
gperf|A perfect hash function generator |  
ruby|Object Oriented Script Language |  
libstdc++-static-devel |Static libraries for C++ development |  
