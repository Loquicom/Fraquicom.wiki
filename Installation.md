## Raccourcis
1. [Mise en place des fichiers](#mise-en-place-des-fichiers)
2. [Paramétrage du framework](#paramétrage-du-framework)
3. [Première mise en route](#première-mise-en-route)

***

## Mise en place des fichiers
Télécharger la dernière version du framework (ou d'une variante) [ici](https://github.com/Loquicom/Fraquicom/releases)  
Extraire les fichiers dans la racine du site l'arborescence devrait être la suivante :

**Racine**
* application
* assets
* system
* fraquicom.ini
* index.php

Le dossier **_application_** est le dossier avec le code de votre projet  
Le dossier **_assets_** contiendras tous les images, fichier css, fichier js, ... du projet  
Le dossier **_system_** est le dossier contenant les fichier nécessaire au bon fonctionnement. Il est fortement recommandé de ne **pas modifier les fichiers**, pour éviter de rendre inutilisable le framework  
Le fichier **_fraquicom.ini_** est le fichier de paramétrage du framework pour l'installation  
Le fichier **_index.php_** est le fichier qui permet de chargé le framework au chargement d'une page. **Ne pas le supprimer ou le modifier**, pour éviter de rendre inutilisable le framework  

***

## Paramétrage du framework
Lors du téléchargement du framework le dossier application ne contient qu'un index.html et un .htaccess  
Pour le remplir il faut d'abord parametrer le fichier fraquicom.ini

Il y a deux catégorie dans le fichier :  

**_Mode_** :  
* mvc -> Indiquer si l'on utilise une architecture mvc ou non pour le projet, pour l'activer mettre la valeur on, pour le désactiver n'importe quelle autre valeur 

**_Route_** :  
* routage_asset -> Indique si le framework s'occupe aussi de router les URL vers les assets. Si activé il est possible d'activer asset_security dans le fichier de config route.php

**_Root_** :  
* fileroot -> Le chemin sur le serveur depuis ma racine du site  
* webroot -> L'url de l'index du site  
Il est conseillé de laisser vide fileroot et webroot et de laisser le framework déterminé seul les valeurs

**Attention**  
A chaque modification du fichier fraquicom.ini le framework régénéré le dossier application. Un dossier _backup est crée avec le contenue de l'ancien dossier application. Si il existait déjà un dossier _backup sont contenue est ecrasé

Une fois le fichier fraquicom.ini correctement remplie effectué simplement une requete sur le fichier index.php pour générer le contenue du dossier application et finir de paramétrer le framework

Pour savoir comment modifier et sans régénérer le dossier application aller voir dans [Modification](https://github.com/Loquicom/Fraquicom/wiki/Modification/)

Normalement après cette étape le framework est installé et fonctionnel mais pas encore totalement paramétré pour votre application 

***

## Première mise en route
Une fois le dossier application généré celui-ci contient un dossier config avec quatre fichiers :  
* config.php
* database.php
* load.php
* route.php  

Ce sont les quatre fichiers de configuration de l'application

**_config.php_** :  
Paramètre généraux du framework. Le mode debug pour afficher ou non les erreurs, la liste des emails des developpeurs, la version et le nom de l'application, et le nom de la session

**_database.php_** :  
Les informations de connexion à la base de données, ainsi que la possibilité d'indiquer un prefix pour les tables de la base

**_load.php_** :  
Indiquer les fichiers à charger au chargement du framework. Le all permet de charger tous les fichiers d'un type

**_route.php_** :  
Indique le fichier a charger comme page d'index, la page pour les erreurs 404, l'activation ou non de l'url unique pour les assets (asset_security), ainsi que les règles de routage de l'application

Il est tous à fait possible d'ajouter d'autre fichier de config et de les charger soit au démarage dans le fichier load.php, soit après avec le [Loader]() du framework  

***

[Suivant (Modification)](https://github.com/Loquicom/Fraquicom/wiki/Modification/)