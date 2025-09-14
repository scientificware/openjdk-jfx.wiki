# Windows 10


# Linux

- Open a terminal in the folder where you want to clone the repository.
![screenshot_20180705_071147](https://user-images.githubusercontent.com/19194678/42303924-dfda33a2-8023-11e8-8ae3-af811c438225.png)
- Installer Git comme indiqué dans le Tutoriel Installation Git.
- Créer trois dossiers dans `Documents` : 
  - `openjdk-sources` qui contiendra le clone du répertoire.
  - `openjdk-compile-tests` qui contiendra les programmes de test.
- Se placer dans le dossier `openjdk-sources` pour effectuer les tâches suivantes :
- Vérifier la configuration de git :
  ```
  git config -l

  user.name=Guy Abossolo Foh - ScientificWare
  user.email=info@scientificware.com
  core.editor=kwrite




  user.name=Guy Abossolo Foh - ScientificWare
  user.email=info@scientificware.com
  core.editor=kwrite
  core.repositoryformatversion=0
  core.filemode=true
  core.bare=false
  core.logallrefupdates=true
  remote.origin.url=https://github.com/openjdk/jdk.git
  remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
  branch.master.remote=origin
  branch.master.merge=refs/heads/master
  ```
  - Vérifier que le nom d'utilisateur est également bien renseigné.
  - Vérifier que l'adresse mail est également bien renseignée.
  - Vérifier que l'éditeur est kwrite.
  - Sinon les configurer comme indiqué dans Installation Git.
- Cloner le dépôt master.
  Se placer dans le dossier `openjdk-sources` et saisir
  - Clone the official repository
    ```git clone https://github.com/openjdk/jdk.git```
  - Or clone your repository with your adress
    ```git clone https://github.com/scientificware/jdk.git```
- A ce stade le dépôt que nous venons de créer localement doit contenir qu'une seule branche, la branche `master` :
  ```
  git branch
  * master
  ```
  L'astérique indique que c'est le cas et que nous sommes bien positionné sur cette branche.
- List the current configured remote repository for your fork. Dans le cas d'un clone du dépôt d'adresse `https://github.com/openjdk/jdk.git` , on a :
  ````
  git remote -v
  origin  https://github.com/openjdk/jdk.git (fetch)
  origin  https://github.com/openjdk/jdk.git (push)
  ````
- Modifier le lien vers le dépôt d'origine.
  ```
  git remote set-url origin https://github.com/scientificware/jdk.git
  ```
- Rétablir l'ancien le lien vers le dépôt d'origine.
  ```
  git remote set-url origin https://github.com/openjdk/jdk.git

- Specify a new remote upstream repository that will be synced with the fork.
  ```
  git remote add upstream https://github.com/scientificware/jdk.git
  ```
- Vérifier que ce nouveau dépôt distant est bien ajouté à la configuration du dépôt :
  ```
  git config -l
  user.email=info@scientificware.com
  core.editor=kwrite
  core.repositoryformatversion=0
  core.filemode=true
  core.bare=false
  core.logallrefupdates=true
  remote.origin.url=https://github.com/openjdk/jdk.git
  remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
  branch.master.remote=origin
  branch.master.merge=refs/heads/master
  remote.upstream.url=https://github.com/scientificware/jdk.git
  remote.upstream.fetch=+refs/heads/*:refs/remotes/upstream/*
  ```
- Verify the new upstream repository you've specified for your fork.
  ```
  git remote -v
  origin  https://github.com/openjdk/jfx.git (fetch)
  origin  https://github.com/openjdk/jfx.git (push)
  upstream        https://github.com/scientificware/jfx.git (fetch)
  upstream        https://github.com/scientificware/jfx.git (push)
  ```
- Clone a branche from the origin
  ```
  git checkout --track origin/develop
  origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
  upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)
  upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)
  ```

- Cloner tous les dépôts du projet.

- Cloner les dépôts au cas par cas.
  ```git checkout --track origin/develop```

- Delete the branch named : `WebCorePatch2018062102_work`
  ```
  git branch -D WebCorePatch2018062102_work
  ```

- Mettre à jour la branche `master` du PC à partir du `master` du dépôt de référence.
  - Vérifier dans quelle branche on se trouve : `git branch`
  - Si ce n'est pas la branche `master` : `git checkout master`
  - Vérifier à nouveau dans quelle branche on se trouve : `git branch`
  - Si c'est la branche `master` : `git pull origin master`

- Mettre à jour du `master` de mon dépot sur le serveur distant à partir du `master` du PC :
  - Vérifier dans quelle branche on se trouve : `git branch`
  - Si ce n'est pas la branche `master` : `git checkout master`
  - Vérifier à nouveau dans quelle branche on se trouve : `git branch`
  - Si c'est la branche `master` : `git push upstream master`

- Mettre à jour la branche de travail sur laquelle on se trouve avec le `master` local.
  - mettre à jour la branche locacle avec la branche distante : `git pull upstream ...`
  - `git merge master -m 'Merge master'`

- Comparer la branche sur laquelle on se trouver avec la branche `git diff upstream/scientificware-patch-003-CSS-add_4_8_digits_hex_coded_color` du dépôt distant désigné par `upstream`  
  - `git diff upstream/scientificware-patch-003-CSS-add_4_8_digits_hex_coded_color`

- Comparer la branche sur laquelle on se trouve avec la branche distante, seulement au niveau des fichiers `java` : 
  - `git diff origin/master *.java`

# Etablir une communication SSH avec GitHub

Document de référence pour GitHub : [Authentification](https://docs.github.com/fr/authentication)
1. GitHub -> Settings -> Ajouter la clé publique : le contenu du fichier id_public_key_20241130 dans `.ssh`
1. Se placer dans le répertoire racine de l'utilisateur.
   1. Si le fichier de clé publique n'existe pas 
      1. `$ ssh-keygen -t ed25519 -C "your_email@example.com"`
      1. `cat ~/.ssh/id_public_key_20241130.pub`
      1. `ls -al ~/.ssh`
   1. Sinon étalir la connexion avec GitHub:
      1. `eval "$(ssh-agent -s)"`
      1. `ssh-add ~/.ssh/id_public_key_20241130`
1. Modifier l'URM upstream pour pouvoir utiliser SSH : `git remote set-url upstream git@github.com:scientificware/jdk.git
`
1. `git push upstream scientificware-patch-002-CSS-add_missing_named_color`

Notes : 

La commande **`eval "$(ssh-agent -s)"`** est utilisée sous Linux (et autres systèmes Unix) pour démarrer un **agent SSH** et configurer les variables d'environnement nécessaires pour que votre session shell puisse communiquer avec cet agent.

### Explication détaillée :

- **`ssh-agent`** :
  C'est un programme qui gère les clés privées SSH en mémoire. Il évite de devoir saisir votre phrase secrète (passphrase) à chaque fois que vous utilisez une clé SSH.

- **`ssh-agent -s`** :
  Cette option démarre l'agent SSH et affiche des commandes shell pour définir les variables d'environnement `SSH_AUTH_SOCK` et `SSH_AGENT_PID`. Ces variables permettent à d'autres programmes (comme `ssh` ou `git`) de communiquer avec l'agent.

- **`eval`** :
  La commande `eval` exécute les commandes générées par `ssh-agent -s` dans votre shell actuel. Sans `eval`, les variables d'environnement ne seraient pas définies dans votre session en cours.

### À quoi ça sert ?
- **Ajouter des clés SSH** :
  Une fois l'agent démarré, vous pouvez ajouter vos clés privées avec `ssh-add ~/.ssh/id_rsa` (par exemple). L'agent retient la clé déchiffrée en mémoire, ce qui évite de ressaisir la phrase secrète à chaque utilisation.

- **Faciliter les connexions SSH** :
  Utile pour automatiser les connexions SSH (par exemple avec Git, Ansible, ou des scripts).

### Exemple d'utilisation :
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/ma_cle_privee
```
Après cela, vos connexions SSH utiliseront l'agent pour authentifier automatiquement.

### Remarque :
- L'agent SSH reste actif jusqu'à la fermeture de votre session shell ou jusqu'à ce que vous le tuiez manuellement (`ssh-agent -k`).
- Sous la plupart des distributions modernes, l'agent SSH est souvent démarré automatiquement au login.

Vous utilisez souvent cette commande dans un contexte particulier (Git, serveurs distants, etc.) ?



# Compilation
1. Installer
   |Name|Package Name|Description|
   |----|----|----|
   |make|`make`|A GNU tool which simplifies the build process for users​|
   |clang|`clang`|A C language family front-end for LLVM​|
   |gcc|`gcc`|GNU Compiler Collection​ ﻿ |
   |gcc++|`gcc-c++`| C++ support for gcc​|       
   |Autoconf|`autoconf`|A GNU tool for automatically configuring source code​|
   |Fontconfig|`lib64fontconfig-devel`| Font configuration and customization library​|
   |CUPS|`lib64cups2-devel`|CUPS printing system - development environment|
   |X11|`lib64xtst-devel`|Development files for libxtst​|
   |ALSA|`lib64alsa2-devel`|Advanced Linux Sound Architecture|
   |Xrandr|`lib64xrandr-devel`||
   - java 23+
     - Télécharger jdk-24.0.2
     - L'extraire dans le dossier `/home/Documents/jdk-24.0.2`
     - Et mettre à jour la variable d'environement de manière provisoire avec `export JAVA_HOME=$HOME/Documents/jdk-24.0.2`
1. Puis lancer : `make reconfigure` ou `./configure` 
1. Puis `make images`
1. Si un message d'erreur apparait lancer `make clean` puis reprendre à l'étape précédente.
1. Enfin lancer les tests `make run-test-tier1`.
1. Si un message annonce l'absence de `jtreg` alors :
   - Télécharger jtreg à l'adresse : [GitHub OpenJDK jtreg](https://github.com/openjdk/jtreg/tags)
   - l'extraire dans le dossier `Documents/jtreg-jtreg-7.5-1` par exemple.
   - Se rendre dans ce dossier : `cd /home/scientificwaredev/Documents/jtreg-jtreg-7.5-1`
   - Lancer la commande : `sh make/build.sh --jdk /home/scientificwaredev/Documents/jdk-24.0.2`
   - Copier le contenu de `Documents/jtreg-jtreg-7.5-1/build/images/jtreg` dans `/home/scientificwaredev/Documents/jtreg`
   - Relancer la configuration avec la commande : `make reconfigure` ou `bash configure --with-jtreg=/home/scientificwaredev/Documents/jtreg`
   - Exemple : Dans le deux cas se placer dans le répertoire racine contenant `jdk`.
     - Executer `jtreg` avec comme JDK à tester le JDK par défaut :
       `/home/scientificwaredev/Documents/jtreg/bin/jtreg /home/scientificwaredev/Documents/openjdk-sources/jdk/test/jdk/javax/swing/text/html/bug8314731.java`
     - Executer `jtreg` avec comme JDK à tester `/home/scientificwaredev/Documents/openjdk-sources/jdk/build/linux-x86_64-server-release/jdk/`:
       `/home/scientificwaredev/Documents/jtreg/bin/jtreg -jdk /home/scientificwaredev/Documents/openjdk-sources/jdk/build/linux-x86_64-server-release/jdk/  /home/scientificwaredev/Documents/openjdk-sources/jdk/test/jdk/javax/swing/text/html/bug8314731.java`
1. Pour commiter des modifications, utiliser : `git gui`
   - Cliquer sur le logo du fichier pour l'indexer.
   - Compléter le champ des commentaires.
   - Puis commiter.   
     ![Screenshot_20220919_035354](https://user-images.githubusercontent.com/19194678/190938915-9e21e291-5cc5-4dd1-b868-a73f788d1a55.png)

# Écrire un test jtrep
- Test de régression pour JDK : [Regression Test Harness for the JDK: jtreg](https://openjdk.org/jtreg/)
- Fonctionnement de JTreg : [An Introduction to jtreg](https://openjdk.org/projects/code-tools/jtreg/intro.html)
- Tag de JTreg : [The JDK Test Framework: Tag Language Specification](https://openjdk.org/jtreg/tag-spec.html) 