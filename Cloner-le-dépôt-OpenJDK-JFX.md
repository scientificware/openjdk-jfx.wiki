# Windows 10


# Linux

- Open a terminal in the folder where you want to clone the repository.
![screenshot_20180705_071147](https://user-images.githubusercontent.com/19194678/42303924-dfda33a2-8023-11e8-8ae3-af811c438225.png)
- Créer un nouveau dossier dans `Documents` par exemple `openjfx-sources`.
- Se placer dans le dossier `openjfx-sources` pour effectuer les tâches suivantes :
- Vérifier la configuration de git :
  ```
  git config -l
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
  - Vérifier que l'éditeur est kwrite. Pour l'éditeur KWrite ne pas oublier de vérifier qu'il est configuré pour ne pas ajouter d'espace en fin de fichier et que les espaces additionnels sont bien supprimés lors de l'enregistrement: Configuration - Configurer l'éditeur - Ouvrir/Enregister. Puis configurer comme sur la capture d'écran ci-dessous.
    ![Screenshot_20220911_125656](https://user-images.githubusercontent.com/19194678/189524114-526e7203-c418-4778-9db0-330ba79a4d2c.png)
  - Sinon les configurer comme indiqué dans Git en Vrac.
- Cloner le dépôt master.
  - Clone the official repository
    ```git clone https://github.com/openjdk/jfx.git``` 
  - Or clone your repository with your adress
    ```git clone https://github.com/scientificware/jfx.git```
- A ce stade le dépôt que nous venons de créer localement doit contenir qu'une seule branche, la branche `master` :
  ```
  git branch
  * master
  ```
  L'astérique indique que c'est le cas et que nous sommes bien positionné sur cette branche.
- List the current configured remote repository for your fork. Dans le cas d'un clone du dépôt d'adresse `https://github.com/openjdk/jfx.git` , on a :
  ````
  git remote -v
  origin  https://github.com/openjdk/jfx.git (fetch)
  origin  https://github.com/openjdk/jfx.git (push)
  ````
- Modifier le lien vers le dépôt d'origine.
  ```
  git remote set-url origin https://github.com/scientificware/jfx.git
  ```
- Rétablir l'ancien le lien vers le dépôt d'origine.
  ```
  git remote set-url origin https://github.com/openjdk/jfx.git

- Specify a new remote upstream repository that will be synced with the fork.
  ```
  git remote add upstream https://github.com/scientificware/jfx.git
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
  remote.origin.url=https://github.com/openjdk/jfx.git
  remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
  branch.master.remote=origin
  branch.master.merge=refs/heads/master
  remote.upstream.url=https://github.com/scientificware/jfx.git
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