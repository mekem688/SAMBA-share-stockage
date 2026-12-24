# Partage de fichiers Samba sous Ubuntu

Ce guide décrit la mise en place et la vérification d’un partage SMB sur un
réseau local, avec un poste Windows comme client. Il reprend la topologie et
les vérifications visibles dans les captures du laboratoire.

> **Adresses montrées dans les captures :** Ubuntu/Samba `192.168.1.128`,
> Windows Server `192.168.1.129`. Les adresses peuvent changer selon le réseau.
> Les commandes ci-dessous utilisent `mekem` comme compte Samba et
> `partage` comme nom de partage. Adaptez-les à votre environnement.

## Architecture du laboratoire

![Topologie du laboratoire Samba](docs/images/topologie-samba.svg)

Le serveur Ubuntu et les clients sont connectés au même réseau local. La
capture de l’architecture montre également une VM Windows Server (`.129`), une
VM Ubuntu (`.128`) et des clients recevant une adresse par DHCP. Dans VMware,
le mode **Bridged / VMnet0** place les VM sur le réseau physique ; assurez-vous
que les règles du réseau autorisent les communications entre les machines.

## 1. Installer Samba sur Ubuntu

Ouvrir un terminal sur Ubuntu :

```bash
sudo apt update
sudo apt install samba smbclient
```

- `sudo` exécute la commande avec les privilèges administrateur.
- `apt update` actualise l’index des paquets.
- `apt install` installe le service Samba et le client de diagnostic `smbclient`.

Vérifier l’adresse IP du serveur :

```bash
ip -brief address
```

Repérer l’adresse de l’interface connectée au LAN (par exemple
`192.168.1.128/24`). Pour une configuration stable, réserver cette adresse
dans le serveur DHCP ou configurer une adresse statique adaptée au réseau.

## 2. Préparer le compte et le dossier partagé

Samba s’appuie sur un compte local Linux. Vérifier que `mekem` existe :

```bash
id mekem
```

Si le compte n’existe pas, le créer (ne pas exécuter cette commande s’il existe
déjà) :

```bash
sudo adduser mekem
```

Créer le répertoire de partage et donner accès à ce compte :

```bash
sudo mkdir -p /srv/samba/partage
sudo chown mekem:mekem /srv/samba/partage
sudo chmod 2770 /srv/samba/partage
```

- `mkdir -p` crée le chemin, y compris ses répertoires parents.
- `chown` attribue le dossier à l’utilisateur et au groupe `mekem`.
- `chmod 2770` accorde tous les droits au propriétaire et au groupe, aucun aux
  autres, et conserve le groupe du dossier pour les nouveaux fichiers.

Créer le mot de passe Samba (il peut être différent du mot de passe Linux) :

```bash
sudo smbpasswd -a mekem
```

Saisir le mot de passe demandé. Ce compte et ce mot de passe seront utilisés
depuis Windows.

## 3. Déclarer le partage

Sauvegarder la configuration avant de la modifier :

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo nano /etc/samba/smb.conf
```

Ajouter à la fin de `/etc/samba/smb.conf` :

```ini
[partage]
   path = /srv/samba/partage
   browseable = yes
   read only = no
   guest ok = no
   valid users = mekem
   create mask = 0660
   directory mask = 2770
```

`[partage]` est le nom utilisé dans le chemin réseau Windows. `valid users`
limite l’accès au compte autorisé ; `guest ok = no` impose une authentification.
Les masques définissent les permissions des nouveaux fichiers et dossiers.
Dans `nano`, enregistrer avec **Ctrl+O**, **Entrée**, puis quitter avec
**Ctrl+X**.

### Partage personnel facultatif

La capture du lecteur `Y:` montre un partage nommé `mekem` contenant les
répertoires personnels. Pour exposer les dossiers personnels des utilisateurs,
Samba peut utiliser la section spéciale suivante. Elle est facultative :
ajoutez-la aussi à `smb.conf` si vous voulez retrouver ce partage.

```ini
[homes]
   comment = Dossiers personnels
   browseable = no
   read only = no
   guest ok = no
   valid users = %S
   create mask = 0600
   directory mask = 0700
```

Avec cette section, le compte `mekem` accède à son dossier personnel via
`\\192.168.1.128\mekem`. Ne partagez pas le dossier personnel d’un compte à
tout le réseau.

![Configuration de la section homes dans smb.conf](docs/images/captures/01-configuration-samba.png)

*Capture 1 — Exemple de configuration `[homes]` dans `smb.conf`.*

## 4. Vérifier et démarrer le service

Valider la syntaxe avant d’appliquer la configuration :

```bash
testparm
```

`testparm` analyse `smb.conf` et signale les erreurs de configuration. Puis
activer Samba au démarrage et redémarrer le service :

```bash
sudo systemctl enable smbd
sudo systemctl restart smbd
sudo systemctl status smbd --no-pager
```

- `enable` configure le démarrage automatique.
- `restart` recharge la configuration en redémarrant le service.
- `status` doit indiquer `active (running)` ; c’est l’état visible sur la
  capture du terminal Ubuntu.

![État actif du service smbd sur Ubuntu](docs/images/captures/02-service-samba-actif.png)

*Capture 2 — `smbd` est activé et son état est `active (running)`.*

Si le pare-feu UFW est actif, autoriser SMB sur le réseau de confiance :

```bash
sudo ufw status
sudo ufw allow from 192.168.1.0/24 to any app Samba
```

Remplacer `192.168.1.0/24` par le sous-réseau réel. La règle limite l’accès SMB
aux machines de ce LAN ; ne pas exposer les ports SMB directement sur Internet.

## 5. Tester depuis Ubuntu

Afficher les partages annoncés par le serveur :

```bash
smbclient -L //localhost -U mekem
```

Ouvrir une session sur le partage :

```bash
smbclient //localhost/partage -U mekem
```

Dans l’invite `smb: \>`, utiliser `ls` pour lister le contenu et `exit` pour
quitter. Une demande de mot de passe est normale.

## 6. Se connecter depuis Windows

Dans l’Explorateur de fichiers, saisir dans la barre d’adresse :

```text
\\192.168.1.128\partage
```

À l’invite d’identification, entrer l’utilisateur Samba `mekem` et le mot de
passe créé avec `smbpasswd`. La capture Windows montre l’accès au partage et le
dossier `dossier top secret`. Celui-ci est un nom de dossier visible dans la
capture, pas une preuve de chiffrement ou de protection supplémentaire.

![Fenêtre Windows de saisie des identifiants réseau](docs/images/captures/03-authentification-windows.png)

*Capture 3 — Saisir le compte Samba et son mot de passe. Ne pas activer l’accès
invité non sécurisé pour contourner l’avertissement Windows.*

Après authentification, l’Explorateur affiche le contenu du partage :

![Contenu du partage Samba ouvert depuis Windows](docs/images/captures/04-partage-windows.png)

*Capture 4 — Exemple du dossier `dossier top secret` dans `partage`. Le nom du
dossier ne remplace pas les permissions ni l’authentification.*

Pour associer des lettres de lecteur dans **Invite de commandes** ou
**PowerShell** :

```powershell
net use Z: \\192.168.1.128\partage /user:mekem *
net use Y: \\192.168.1.128\mekem /user:mekem *
```

L’astérisque `*` demande le mot de passe de façon interactive au lieu de
l’inscrire dans la commande. `Z:` correspond au partage `partage` ; `Y:`
correspond au partage personnel facultatif `[homes]`. Pour ne connecter que le
partage `partage`, exécuter uniquement la première commande.

![Lecteurs réseau Y et Z visibles dans Ce PC](docs/images/captures/05-lecteurs-reseau.png)

*Capture 5 — Les lecteurs réseau `Y:` (`mekem`) et `Z:` (`partage`) apparaissent
dans l’Explorateur Windows.*

Le lecteur personnel `Y:` donne accès au dossier de l’utilisateur :

![Contenu du lecteur réseau personnel mekem](docs/images/captures/06-partage-personnel.png)

*Capture 6 — Exemple du contenu du partage personnel `mekem` sur `Y:`.*

![Étapes de vérification et accès Windows](docs/images/acces-windows.svg)

Vérifier les connexions ou les supprimer :

```powershell
net use
net use Z: /delete
net use Y: /delete
```

## 7. Dépannage rapide

| Symptôme | Vérification |
|---|---|
| Le serveur est introuvable | Vérifier l’IP (`ip -brief address`), la connexion réseau et le mode bridged VMware. Depuis Windows : `Test-NetConnection 192.168.1.128 -Port 445`. |
| Le partage n’apparaît pas ou la connexion est refusée | Sur Ubuntu, lancer `testparm`, puis `sudo systemctl status smbd --no-pager` et vérifier UFW avec `sudo ufw status`. |
| Le mot de passe est refusé | Vérifier le nom du compte, puis réinitialiser le mot de passe Samba avec `sudo smbpasswd mekem`. |
| Accès refusé à un fichier | Vérifier les permissions Linux avec `ls -ld /srv/samba/partage` et les options `valid users`, `read only` et `path` dans `smb.conf`. |
| Windows bloque une connexion invitée | Utiliser un compte et un mot de passe Samba comme ci-dessus. Ne pas activer l’ouverture de session invitée non sécurisée pour contourner l’avertissement Windows. |

Consulter les derniers journaux du service en cas d’échec :

```bash
sudo journalctl -u smbd -n 50 --no-pager
```

## Récapitulatif des commandes serveur

```bash
sudo apt update
sudo apt install samba smbclient
sudo mkdir -p /srv/samba/partage
sudo chown mekem:mekem /srv/samba/partage
sudo chmod 2770 /srv/samba/partage
sudo smbpasswd -a mekem
testparm
sudo systemctl enable smbd
sudo systemctl restart smbd
sudo systemctl status smbd --no-pager
```
