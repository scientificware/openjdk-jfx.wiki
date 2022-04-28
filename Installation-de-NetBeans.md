![logo_appache_netbeans](https://user-images.githubusercontent.com/19194678/50519061-5272e600-0ab9-11e9-9794-6e8b85006c2b.png)
- Télécharger la dernière version : à partir du site [Apache NetBeans](https://netbeans.apache.org/)
- Vérification d'intégrité du fichier téléchargé avec : `certutil`
- ⚠️ Sous Windows, pour éviter tout problème d'encodage lors des commits, repérer le nom et le chemin d'accès choisis lors de l'installation. Dans le fichier etc/netbeans.conf rajouter `-J-Dfile.encoding=UTF-8` dans liste des options, pour obtenir. 
      ```
      ...
      netbeans_default_options="-J-Dfile.encoding=UTF-8 -J-XX:+UseStringDeduplication ...
      ...
      ````
  - Sous Windows, le fichier se trouve en suivant un chemin du type `C:\Program Files\NetBeans-13\netbeans\etc>`. Pour modifier le fichier vous pouvez utiliser Bloc-notes/NodePad :
    - (Bloc-notes) Dans l'écran de démarrage de Windows 11, chercher l'application Bloc-notes, cliquer droit sur l'icône et l'exécuter en tant qu'administrateur.
    - (NotePad) Ouvrir un PowerShell en mode administrateur et lancer la commande : `notepad netbeans.conf`.
  - Sous Linux, le fichier se trouve dans `.../netbeans/etc` (Mais en principe le problème ne se pose pas, l'encodage est déjà souvent par défaut UTF-8)


# Windows 11 :
- Sous windows :`Get-FileHash Apache-NetBeans-12.5-bin-windows-x64.exe -Algorithm SHA512 | Format-List`
  - Valeurs acceptées pour le paramètre `-Algorithm` : `SHA1`, `SHA256`, `SHA384`, `SHA512`, `MD5`.
  - Sortie sur la console pour la commande donnée en exemple ci-dessus :
  ```
  Algorithm : SHA512
  Hash      : C298E62B9FE1937DE773972455E03CD756832ED9835E3C07CE25750C4EFEE5052D1B6F5C46D4ACBCF03778CCD696540D999E194924F5BE1E93E8DA12ED69DC2B
  Path      : C:\Users\ScientificWare\Downloads\Apache-NetBeans-12.5-bin-windows-x64.exe
  ```
- Utilisation de Get-FileHash 
  ```
  Get-FileHash
     [-Path] <String[]>
     [[-Algorithm] <String>]
     [<CommonParameters>]
  ```

  ```
  Get-FileHash
     [-LiteralPath] <String[]>
     [[-Algorithm] <String>]
     [<CommonParameters>]
  ```

  ```
  Get-FileHash
     [-InputStream] <Stream>
     [[-Algorithm] <String>]
     [<CommonParameters>]
  ```

- Double-clic pour lancer l'installation.

- Enfin sous Windows, veillez à forcer l'éxécution de la JVM (Java Virtual Machine) en mode `utf-8` :

⚠️ La commande `certutil` semble ne plus fonctionner sous PowerShell.
- Sous windows : `certutil.exe -hashfile Apache-NetBeans-12.0-bin-windows-x64.exe SHA512`
- Utilisation de certutil :
  ```
  Utilisation :
  CertUtil [Options] -hashfile FichierEntrée [AlgorithmeHachage]
  Générer et afficher le hachage de chiffrement sur un fichier
  
  Options :
    -Unicode          -- Écrire la sortie redirigée au format Unicode
    -gmt              -- Afficher les heures GMT
    -seconds          -- Afficher le temps en secondes et millisecondes
    -v                -- Opération en mode détaillé
    -privatekey       -- Afficher les données de mot de passe et de clé privée
    -pin Code PIN             -- Code PIN de la carte à puce
    -sid WELL_KNOWN_SID_TYPE  -- SID numérique
              22 -- Système local
              23 -- Service local
              24 -- Service réseau
  
  Algorithmes de hachage : MD2 MD4 MD5 SHA1 SHA256 SHA384 SHA512
  ```
# Linux :
- Télécharger la dernière version : à partir du site [Apache NetBeans](https://netbeans.apache.org/)
- Vérification d'intégrité du fichier téléchargé avec :
  - En ligne de commande : md5sum, sha1sum, sha256sum, sha512sum
    > Exemple : `sha512sum Apache-NetBeans-12.1-bin-linux-x64.sh`
    - utilisation de sha512sum :
      ```
      Usage: sha512sum [OPTION]... [FILE]...
      Print or check SHA512 (512-bit) checksums.
      
      Sans FICHIER ou quand FICHIER est -, lire l'entrée standard.
      
        -b, --binary         read in binary mode
        -c, --check          lire les sommes SHA512 à partir des FICHIERs et les vérifier
            --tag            créer une somme de contrôle de type BSD
            --color          print with colors
        -t, --text           lire en mode texte (par défaut)
        Note: There is no difference between binary and text mode option on GNU system.
      
      The following five options are useful only when verifying checksums:
            --ignore-missing  don't fail or report status for missing files
            --quiet          don't print OK for each successfully verified file
            --status         don't output anything, status code shows success
            --strict         exit non-zero for improperly formatted checksum lines
        -w, --warn           warn about improperly formatted checksum lines
      
            --help     afficher l'aide et quitter
            --version  afficher des informations de version et quitter
      
      The sums are computed as described in FIPS-180-2.  When checking, the input
      should be a former output of this program.  The default mode is to print a
      line with checksum, a space, a character indicating input mode ('*' for binary,
      ' ' for text or where binary is insignificant), and name for each FILE.
      
      Aide en ligne de GNU coreutils : <http://www.gnu.org/software/coreutils/>
      Signalez les problèmes de traduction de « sha512sum » à : <traduc@traduc.org>
      Full documentation at: <http://www.gnu.org/software/coreutils/sha512sum>
      or available locally via: info '(coreutils) sha2 utilities'
      ```
  - Un mode fenêtre, clic droit sur le fichier, Propriétés, Sommes de contrôle.
- Clic droit à nouveau sur le fichier, Propriétés, Droits d'accès puis cocher la case "est exécutable".
- Double-clic pour lancer l'installation.