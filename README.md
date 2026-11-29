# MY SIMPLE BACKUP

<img src="Bundle/AppIcon.png" width="128" alt="MY SIMPLE BACKUP">

**[Français](#fr)** · **[English](#en)**

---

<a id="fr"></a>

## Français

Application macOS native (SwiftUI, macOS 13 Ventura ou plus récent) qui sauvegarde de façon
incrémentale les dossiers Documents, Images, Musique et Vidéos vers un disque externe et, en
option, vers iCloud Drive dans une archive chiffrée, ainsi que la liste des applications
installées. Aucune dépendance : ni Python, ni Homebrew, ni rsync.

*Imaginé à Nantes par DrixLab - Développé par Claude dans les nuages*

- **Copie incrémentale** : seuls les fichiers nouveaux ou modifiés (taille ou date) sont copiés ;
  permissions, dates et attributs étendus (étiquettes Finder…) sont conservés. Chaque fichier est
  écrit dans un fichier temporaire puis renommé : une copie interrompue ne laisse jamais de
  fichier tronqué.
- **Option de suppression** des fichiers absents du Mac, avec garde-fous : rien n'est supprimé
  si un dossier source est illisible ou vide, ni en dehors de la destination.
- **Sauvegarde vers iCloud Drive** (option) : archive compressée et chiffrée par votre mot de
  passe, incrémentale, restaurable à une date choisie ; possible même sans disque externe
  (voir [Sauvegarde iCloud](#icloud-fr)).
- **Fichiers d'origine jamais modifiés** : ils sont uniquement lus, et une destination située
  dans un dossier sauvegardé (ou le contenant) est refusée.
- **Suivi** : progression en octets, annulation, mise en veille empêchée pendant la sauvegarde,
  avertissement si Photos, Musique ou iMovie sont ouverts ou si l'accès complet au disque manque.
- **Journal et historique** : détail par élément (fichiers copiés, éléments non copiés) et
  historique des sauvegardes passées (⌘Y).
- **Français ou anglais**, au choix dans l'application.

<p align="center"><img src="docs/capture-fr.png" width="480" alt="Fenêtre de MY SIMPLE BACKUP en français"></p>

<a id="icloud-fr"></a>

### Sauvegarde iCloud

Cochez « Sauvegarder aussi dans iCloud (chiffré) » puis, dans **Réglages…**, choisissez un dossier
dans iCloud Drive (par exemple « MY SIMPLE BACKUP » à sa racine) et définissez le mot de passe
des archives. Ensuite, chaque sauvegarde fait d'abord la copie vers le disque externe s'il est
branché, puis l'envoi vers iCloud.

- **Incrémentale** : la première sauvegarde de chaque dossier envoie une archive complète, les
  suivantes uniquement les fichiers ajoutés ou modifiés, ainsi que la liste des suppressions.
  Aucune nouvelle archive complète n'est faite automatiquement ; le bouton « Repartir d'une
  archive complète » des réglages en refait une et supprime les anciennes une fois la nouvelle
  terminée, ce qui libère l'espace iCloud des fichiers supprimés et des anciennes versions.
- **Chiffrée** : format Apple Archive (`.aea`), compressé et chiffré en AES-256 avec une clé
  dérivée de votre mot de passe. Les noms de fichiers n'apparaissent pas en clair dans iCloud ;
  seule la liste des applications (`applications.txt`) y est envoyée en clair.
- **Première sauvegarde longue** : elle envoie tout ; selon le volume et le débit montant, elle
  peut durer des heures, voire plusieurs jours (300 Go à 10 Mbit/s : environ 3 jours). Le Mac
  doit rester allumé et connecté ; une sauvegarde interrompue reprend l'élément en cours depuis
  le début. Les suivantes, qui n'envoient que les changements, sont bien plus rapides.
- **Sans encombrer le Mac** : l'archive est écrite par morceaux d'environ 1 Go ; chaque morceau
  est libéré du Mac dès qu'iCloud l'a reçu. La sauvegarde n'est notée « Terminée » qu'une fois
  tout envoyé ; sans réseau, le journal indique « En attente d'iCloud ».
- **Restauration** : le bouton **Restaurer…** permet de choisir un dossier, puis l'état à une
  date donnée. La restauration se fait toujours dans un nouveau dossier, jamais par-dessus des
  fichiers existants. Seuls les morceaux nécessaires sont téléchargés, un par un ; un morceau
  endommagé ne fait perdre que ses fichiers, qui sont signalés.

Le mot de passe est conservé dans le trousseau de ce Mac (non synchronisé). **Notez-le en lieu
sûr : sans lui, les archives sont définitivement illisibles**, et personne, pas même Apple, ne
peut le retrouver. Le changer fait repartir chaque dossier d'une nouvelle archive complète : une
sauvegarde ne mélange jamais deux mots de passe.

Limites : la restauration nécessite un Mac (format Apple Archive) ; un dossier iCloud ne doit
servir qu'à un seul Mac ; l'espace utilisé compte dans votre stockage iCloud.

### Avertissement

L'utilisation de cette application se fait **à vos propres risques et en toute connaissance de
cause**. Le développeur ne pourra en aucun cas être tenu responsable d'une perte de données, ni de
tout autre dommage, direct ou indirect, résultant de son utilisation. Testez-la d'abord sur des
données sans importance, n'activez l'option de suppression qu'en connaissance de cause, gardez
le mot de passe des archives iCloud en lieu sûr, et conservez si possible une autre sauvegarde de vos données importantes (Time Machine, par exemple).

### Compilation

Prérequis : un Mac sous macOS 13 ou plus récent, avec **Xcode 15** ou plus récent. Aucun autre
outil n'est nécessaire.

```bash
git clone https://github.com/DRIXLAB/MY_SIMPLE_BACKUP.git
cd MY_SIMPLE_BACKUP
bash build.sh --open
```

Le script lance les tests, compile avec Swift Package Manager, puis assemble et signe
`dist/MY SIMPLE BACKUP.app`. Options :

| Option | Effet |
|---|---|
| `--install` | Copie l'application dans /Applications |
| `--open` | Lance l'application après la compilation |
| `--debug` | Compilation en mode debug |
| `--skip-tests` | Ne lance pas les tests |

En cas d'échec, les erreurs sont affichées et les journaux complets se trouvent dans `build/`.
Les tests seuls se lancent avec `swift test`.

### Signature et accès complet au disque

L'application doit obtenir l'**accès complet au disque** pour copier la photothèque et les
bibliothèques Musique et iMovie : Réglages Système › Confidentialité et sécurité › Accès complet
au disque → ajouter « MY SIMPLE BACKUP ». L'application affiche un bandeau avec un raccourci vers
ce réglage tant que l'accès n'est pas accordé.

macOS rattache cet accès à la signature de l'application. `build.sh` utilise automatiquement un
certificat « Developer ID Application » ou « Apple Development » présent dans le trousseau (ou
celui indiqué par `SIGN_IDENTITY="…"`) ; sans certificat, l'application est signée localement
et l'accès doit être redonné après chaque compilation. Un certificat gratuit s'obtient dans
Xcode › Réglages › Comptes (ajouter un Apple ID), puis « Gérer les certificats… » › + ›
Apple Development.

### Licence

Ce programme est un logiciel libre distribué sous les termes de la
[licence publique générale GNU, version 3](LICENSE) (GPL-3.0) : vous pouvez le redistribuer
et le modifier selon ces termes. Il est fourni sans aucune garantie.

---

<a id="en"></a>

## English

Native macOS app (SwiftUI, macOS 13 Ventura or later) that incrementally backs up the Documents,
Pictures, Music and Movies folders to an external disk and, optionally, to iCloud Drive as an
encrypted archive, along with the list of installed applications. No dependencies: no Python, no
Homebrew, no rsync.

*Imagined in Nantes by DrixLab - Developed by Claude in the clouds*

- **Incremental copy**: only new or modified files (size or date) are copied; permissions, dates
  and extended attributes (Finder tags…) are preserved. Each file is written to a temporary file
  and then renamed: an interrupted copy never leaves a truncated file behind.
- **Deletion option** for files no longer on the Mac, with safeguards: nothing is deleted if a
  source folder is unreadable or empty, nor outside the destination.
- **Backup to iCloud Drive** (optional): compressed archive encrypted with your password,
  incremental, restorable to a chosen date; works even without an external disk
  (see [iCloud backup](#icloud-en)).
- **Original files never modified**: they are only read, and a destination located inside a
  backed-up folder (or containing one) is refused.
- **Monitoring**: progress in bytes, cancellation, sleep prevented during the backup, warning if
  Photos, Music or iMovie are open or if Full Disk Access is missing.
- **Log and history**: per-item details (files copied, items not copied) and history of past
  backups (⌘Y).
- **French or English**, selectable in the app.

<p align="center"><img src="docs/capture-en.png" width="480" alt="MY SIMPLE BACKUP window in English"></p>

<a id="icloud-en"></a>

### iCloud backup

Check “Also back up to iCloud Drive” then, in **Settings…**, choose a folder in iCloud Drive (for
example “MY SIMPLE BACKUP” at its root) and set the archive password. From then on, each backup
first copies to the external disk if it is connected, then uploads to iCloud.

- **Incremental**: the first backup of each folder uploads a full archive, later ones only the
  added or modified files, plus the list of deletions. No new full archive is ever made
  automatically; the “Start over from a full archive” button in the settings makes one and deletes
  the old ones once the new one is complete, freeing the iCloud space used by deleted files and
  old versions.
- **Encrypted**: Apple Archive format (`.aea`), compressed and encrypted with AES-256 using a key
  derived from your password. File names never appear in clear in iCloud; only the application
  list (`applications.txt`) is uploaded unencrypted.
- **Long first backup**: it uploads everything; depending on the size and the upload speed, it can
  take hours or even several days (300 GB at 10 Mbit/s: about 3 days). The Mac must stay on and
  connected; an interrupted backup restarts the current item from the beginning. Later backups,
  which only upload changes, are much faster.
- **Without filling up the Mac**: the archive is written in parts of about 1 GB; each part is
  removed from the Mac as soon as iCloud has received it. The backup is only marked “Completed”
  once everything is uploaded; without a network, the log shows “Waiting for iCloud”.
- **Restore**: the **Restore…** button lets you choose a folder, then its state at a given date.
  Restoring always goes into a new folder, never over existing files. Only the needed parts are
  downloaded, one at a time; a damaged part only loses its own files, which are reported.

The password is kept in this Mac's keychain (not synced). **Write it down somewhere safe: without
it, the archives can never be read**, and nobody, not even Apple, can recover it. Changing it
starts each folder over from a new full archive: a backup never mixes two passwords.

Limitations: restoring requires a Mac (Apple Archive format); an iCloud folder must be used by a
single Mac only; the space used counts against your iCloud storage.

### Disclaimer

You use this app **at your own risk and with full knowledge of the consequences**. The developer
cannot be held liable under any circumstances for any data loss, or for any other direct or
indirect damage, resulting from its use. Test it first on unimportant data, only enable the
deletion option if you understand what it does, keep the iCloud archive password somewhere
safe, and whenever possible keep another backup of
your important data (Time Machine, for example).

### Build

Requirements: a Mac running macOS 13 or later, with **Xcode 15** or later. No other tool is
needed.

```bash
git clone https://github.com/DRIXLAB/MY_SIMPLE_BACKUP.git
cd MY_SIMPLE_BACKUP
bash build.sh --open
```

The script runs the tests, builds with Swift Package Manager, then assembles and signs
`dist/MY SIMPLE BACKUP.app`. Options:

| Option | Effect |
|---|---|
| `--install` | Copies the app to /Applications |
| `--open` | Launches the app after the build |
| `--debug` | Debug build |
| `--skip-tests` | Skips the tests |

If the build fails, the errors are displayed and the full logs are in `build/`. Run the tests
alone with `swift test`. The build script's own messages are in French.

### Signing and Full Disk Access

The app needs **Full Disk Access** to copy the Photos library and the Music and iMovie libraries:
System Settings › Privacy & Security › Full Disk Access → add “MY SIMPLE BACKUP”. The app shows a
banner with a shortcut to this setting until access is granted.

macOS ties this access to the app's signature. `build.sh` automatically uses a
“Developer ID Application” or “Apple Development” certificate found in the keychain (or the one
given with `SIGN_IDENTITY="…"`); without a certificate, the app is signed locally and access must
be granted again after each build. A free certificate can be obtained in Xcode › Settings ›
Accounts (add an Apple ID), then “Manage Certificates…” › + › Apple Development.

### License

This program is free software distributed under the terms of the
[GNU General Public License, version 3](LICENSE) (GPL-3.0): you can redistribute it and/or modify
it under these terms. It comes with no warranty.
