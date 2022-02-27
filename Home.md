# Introduction
Nous souhaitons réaliser une API capable de recevoir des fichiers et de les convertir, optimiser, transformer dans un autre format. 

# Description du besoin 
Dans une phase 1, l’API devra:

* L’api doit p ouvoir fonctionner sans authentification, cependant il faudrait quand meme implémenter une gestion d’utilisateur anonyme
* L’utilisateur devra pouvoir lister les types de conversion possible d’un format A vers un format B.
* L’utilisateur devra pouvoir passer des options à la conversion afin d’alterer le fichier selon sont besoin. Exemple: Dans le cas d’une image, convertir de bmp vers jpeg et diminuer la résolution du document.
* L’API doit pouvoir supporter comme source de données:
    * Le desktop ou mobile de l’utilisateurs
    * Des url
    * Des stockage Azure ou AWS
* Pour un utilisateur anonyme, l’API doit limiter la taille du téléchargement à 25MB et le nombre de conversion à 5 par jour

Dans une phase 2, l’API devra:

* Permettre à l’utilisateur de créer un compte
* Permettre à l’utilisateur d’importer sa propre solution de stockage (Exemple copier vers du Amazon S3)
* Un utilisateur avec un compte pourra avoir accès à son fichier pendant 24h
* Upload en batch

# Description du besoin technique de l’API

* L’API doit supporter des clients REST et GraphQL
* L’API doit être documenter
* L’API doit être scalable
* Pour des raisons de performance et de coût, la solution devra être designer de tel sorte que:
    * Les tâches de conversion soit asynchrone et utiliser des service serverless
    * Un nombre maximum de tâche concurrent doit être défini afin de controler les processus qui s’execute
    * Les tiers de storage rapide ne sont utilisé que pendant la durée de la conversion
    * Les fichiers seront convervé dans un tier de stockage cold après leur conversion
    * Les fichiers doivent être purgé du stockage après 30 minutes
    * Les entrées de la base de données reliés au fichier 30 minutes ou 24h?!

# Contraintes de developpement

* Langage .NET 6
* Entity Framework 6
* Utiliser des standard de developpement de l’industrie 
* Le code doit être testé
* L’infrastructure doit être deployé avec Terraform
* Le code doit être deployé par Azure Pipelines connecté à Github
* Préparer un diagramme de séquence haut niveau pour les différents flux de travail
# Fonctionnalités
## Utilisateur

* Gestion des utilisateurs anonymes - P1
* Authentification par réseau sociaux (Facebook, Google, Microsoft, Github) - P2

## Conversion de fichiers
* Archives

* Audio
    * WAV to MP3

* Video

* Image

* Document

* Présentation

## Optimisation de fichiers

* Image 
    * Web optimization

* Video
    * Mobile optimization
## Création d’archives
* Zip
* Tar

## Fusionner des fichiers
* PDF

# Architecture au niveau

 ![Schéma architecture Azure](images/Architecture-Haut-Niveau-Cloudverter.png)