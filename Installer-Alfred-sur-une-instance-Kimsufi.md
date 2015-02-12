# Installer Alfred sur une instance Kimsufi

## Quel serveur Kimsufi choisir ?

Le modèle KS-3 à 14,99 € HT peut suffire amplement (dans un cadre d'utilisation standard) pour faire tourner Alfred : 
* CPU : Core™ i5-750
* Cores / Threads : 4c / 4t
* Freq. : 2.67 GHz+
* RAM : 16 Go
* Disq. : 2 To

## Installation

Voici les paramètres à définir lors de l'installation du serveur dans le backend Kimsufi : 

* Template : "Ubuntu Server 14.04 "Trusty Tahr" LTS (64 bits)"
* Sélectionner votre langue : "Anglais"
* Cocher "Installation personnalisée"

Schéma de partition :
* 1 primary ext4 / 20000 MB
* 2 primary ext4 /home Espace restant
* 3 primary swap swap 512 MB
* 4 primary ext4 /backups 500000 MB

_La partition `/backups` servira pour déposer les sauvegardes de Backup-manager._

Options :
* Hostname : alfred
* Cocher "Utilisez le noyau de la distribution"

## Manipulations manuelles sur le serveur

En tant que `root`,

```sh
$ apt-get update && apt-get dist-upgrade
$ adduser alfred
$ usermod -a -G sudo alfred
```

```sh
$ dpkg-reconfigure tzdata
# Geographic area: Europe
# Time zone: Paris
$ update-locale LANG="en_US.UTF-8"
$ update-locale LC_ALL="en_US.UTF-8"
```

Se déconnecter du serveur.  
Sur votre poste, [générer une clé SSH](http://pkoin.github.io/2014/06/26/arretez-d-utiliser-la-meme-cle-ssh-privee-partout.html) pour vous connecter à l'utilisateur `alfred`.
Ajouter cette clé à l'utilisateur `alfred` depuis votre poste grâce à la commande `ssh-copy-id`.

## Provisionnement du serveur

Cf. [README](https://github.com/Ochelys/alfred#sur-un-serveur-de-production)