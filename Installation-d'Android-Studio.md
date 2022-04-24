![logo_android_studio](https://user-images.githubusercontent.com/19194678/95673693-577c2900-0bab-11eb-942c-f52112aa6b56.png)

# Windows 10 :
Télécharger Android Studio à partir du site [android.com](https://developer.android.com/studio/)

# Linux :

- Vérifier si GNU C Library (glibc) 2.19 ou une version supérieure est installée (Dernière version en date sur Mageia 2.29).
- Télécharger Android Studio à partir du site [android.com](https://developer.android.com/studio/)


Android Studio

INSTALLATION INSTRUCTIONS
===============================================================================
  0. Pour une mise à jour renommer le dossier android-studio déjà présent dans le dossier de l'ancienne installation (ici /home/scientificwaredev). Le renommer en utilisant en prefixe le numéro de l'ancienne version (par exemple android-studio_4.2.2)

  1. Unpack the Android Studio distribution archive that you downloaded where you wish to install the program. We will refer to this
     location as your {installation home}.
     Emplacement choisi : /home/scientificwaredev (le Dossier Personnel)

  2. To start the application, open a console, cd into "{installation home}/bin" and type:

       ./studio.sh

     This will initialize various configuration files in the configuration directory:
     ~/.config/Google/AndroidStudio2021.1.

  3. [OPTIONAL] Add "{installation home}/bin" to your PATH environment
     variable so that you can start Android Studio from any directory.

  4. [OPTIONAL] To adjust the value of the JVM heap size, create a file studio.vmoptions
     (or studio64.vmoptions if using a 64-bit JDK) in the configuration directory
     and set the -Xms and -Xmx parameters. To see how to do this,
     you can reference the vmoptions file under "{installation home}/bin" as a model
     but do not modify it, add your options to the new file.

  [OPTIONAL] Change the location of the "config" and "system" directories
  ------------------------------------------------------------------------------

  By default, Android Studio stores all your settings in the
  ~/.config/Google/AndroidStudio2021.1 directory
  and uses ~/.local/share/Google/AndroidStudio2021.1 as a data cache.
  To change the location of these directories:

  1. Open a console and cd into ~/.config/Google/AndroidStudio2021.1

  2. Create a file idea.properties and set the idea.system.path and idea.config.path variables, for example:

     idea.system.path=~/custom/system
     idea.config.path=~/custom/config

  NOTE: Store the data cache ("system" directory) on a disk with at least 1 GB of free space.


Enjoy!

-Android Studio Development Team

### Installation et Mise à jour d'`adb` (Android Debug Bridge).
- ⚠️ `adb` n'est pas disponible par défaut dans l'installation d'Android Studio. L'application fait partie du `SDK Platform-Tools` package. Procéder en utilisant le protocole de mise à jour ci-dessous et en sélectionnant `Android SDK Command-Line Tools (latest)`.
- Il est arrivé qu'un message indiquant que `adb` était obsolète s'affiche.
- Apparemment, la mise à jour d'`adb` n'est pas automatique lorsqu'on télécharge un nouveau SDK.
- File > Settings > Appearance & Behavior > Androit SDK > (onglet) SDK Tools > (coher) Show Package Details.
- Dans Android SDK Build-Tools cocher le deux dernières versions stables pour le SDK qui a généré l'avertissement d'obsolescence.

### Adapter la barre d'outils.
- File > Settings > Appearance & Behavior > Menus and Toolbars > Main Tool Bar
- Ajouter à partir du Menu Principal (Main Menu), les actions Undo, Redo, Find et Replace.

### Emulateur, problème d'accès à internet.
Après l'installation du paquet `SDK platform Android 10.0(Q) API Level 29 revision 4` l'émulateur n'avait plus d'accès à internet.
Le constat a été fait en testant l'application Games.
- L'application n'accédait pas a internet et renvoyait l'erreur : `net::ERR_INTERNET_DISCONNECTED`.
- Les permissions d'accès internet dans l'`AndroidManifest.xml` étaient bien faites.

Comment le problème a-t-il été résolu ? 
- L'application Games arrive à accéder à internet maintenant avec la version 29 du SDK ! 😊 J'ai fait quelques manip juste pour vérifier certains paramètres mais sans vraiment rien changer :
  - Android Studio > File > Settings > System Settings > HTTP Proxy 
  - Cocher "Auto-detect proxy settings" > Apply > Check connection avec `http://google.fr`.
  - Relancer l'application Games. C'est là ce moment que j'ai vu que cela fonctionnait.
 - Re-cocher "No Proxy"

- Je n'ai pas essayé mais on peut aussi déclarer "No proxy dans l'émulateur" : les point de suspension en bas dans la barre verticale à droite de l'émulateur (more) > Settings > Onglet Proxy :
  - Décocher "Use Android Studio HTTP proxy settings"
  - Cliquer sur Apply.
  - Si cela fonctionne, essayer de remettre les paramètres initiaux.