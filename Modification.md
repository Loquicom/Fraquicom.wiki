## Raccourcis
1. [Régénération des paramètres de l'installation](#régénération-des-paramètres-de-linstallation)
2. [Remise à zéro](#remise-à-zéro)
3. [Mise à jour](#mise-a-jour)

***

## Régénération des paramètres de l'installation
Deux méthodes sont possibles :  

**_Méthode 1 : Sans régénérer le dossier application_**  
Supprimer simplement le fichier .htaccess situé à la racine et les fichiers propres à l'installation se générerons de nouveau. Cette méthode est pratique pour modifier le chemin du site suite à un changement d'organisation ou d'url (à condition d'avoir laissé les champs de root vide dans le fichier fraquicom.ini

**_Méthode 2 : En régénérant le dossier application_**  
Il suffit juste de modifier le fichier fraquicom.ini pour tous régénérer (dossier application et fichiers propres à l'installation). Une sauvegarde du contenue de l'ancien dossier application seront mis dans le dossier _backup à la racine

***

## Remise à zéro
Pour remettre le framework à zero il y a trois étape : 
1. Supprimer tous le contenue du dossier application (seul un fichier index.html et .htaccess peuvent être laissé dedans)
2. Supprimer le fichier .htaccess à la racine du site
3. Supprimer le fichier local.php dans system/config/

Après ces trois opération le framework est totalement réinitialisé. Pour [l'installation](https://github.com/Loquicom/Fraquicom/wiki/Installation/) veuillez vous référer à la rubrique correspondante

***

## Mise à jour
Pour mettre à jour Fraquicom il suffit de remplacer le dossier system et le index.php à la racine du framework.  
Attention les mises à jours majeurs du framework peuvent modifier ou supprimer des fonctionnalités, pensez donc bien à faire une sauvegarde du projet avant toutes mise à jour du framework 

***

[Précédent (Installation)](https://github.com/Loquicom/Fraquicom/wiki/Installation/) - [Retour à l'accueil](https://github.com/Loquicom/Fraquicom/wiki) - [Suivant (Présentation)](https://github.com/Loquicom/Fraquicom/wiki/Présentation)