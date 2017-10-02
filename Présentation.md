## Raccourcis
1. [Routage URL](#routage-url)
2. [Session](#session)
3. [Class Fraquicom](#class-fraquicom)
4. [Class Config](#class-config)
5. [Class Loader](#class-loader)

***

## Routage URL
Fraquicom utilise un système de routage sur l'url qui varie en fonction du mode

**_MVC_** :  
Dans ce mode l'url se dépose de la façon suivante :  
http://monsite.com/Controller/methode/param-1/param-2/.../param-n  
Si l'utilisateur rentre juste le nom du site il seras redirigé sur le controller d'accueil du fichier de configuration application/config/route.php (`$route['index'] = 'Controller'` ou `$route['index'] = 'Controller/methode'`).  
Si juste le controller est indiqué, la méthode index de ce dernier est chargé.

**_Non MVC_** :  
Dans ce mode l'url se dépose de la façon suivante :  
http://monsite.com/Dossier-1/Dossier-2/.../Dossier-n/fichierPHP  
Si l'utilisateur rentre juste le nom du site il seras redirigé sur le fichier PHP d'accueil du fichier de configuration application/config/route.php (`$route['index'] = 'fichier'` ou `$route['index'] = 'Dossier/.../Dossier/fichier'`).

Il est aussi possible de définir ses propres règles de routage dans le fichier de config route.php  

Le controller et les fichiers sont chargés à l'aide le la [class Loader](#class-loader) disponible dans la class Fraquicom

***

## Session
La session est automatiquement démarrée par le framework et accessible depuis la variable `$_S`.    
Si il y a un nom de session indiqué dans le fichier de config alors `$_S` donneras sur un sous tableau de session. Il est fortement recommandé de ne jamais utilisé `$_SESSION` et de toujours passer par `$_S` ou la bibliothèque Session.  
La bibliothèque Session ajoute des fonctionnalité supplémentaire et une gestion facilité de cette dernières.

**Attention**, il existe trois clefs qui peuvent être présente en session, et qu'il ne faut jamais supprimer ou remplacer. Ces clefs sont _fc_id (toujours présent dans le session), _fc_temp, et fc_flash (presnet uniquement si la bibliothèque est chargée)

***

## Class Fraquicom
La class Fraquicom est la class principale du framework, les class FC_Model, FC_Controller et FC_Object (qui sont les class de bases utilisé pour tous les models, controllers, objects) héritent toutes de celle-ci. Pour les fichier php en mode non mvc elle est aussi disponible dans la variable `$fc`. Il est de toutes façon possible de récupérer une instance depuis n'importe où avec la fonction `get_instance()`.

La class Fraquicom gère : 
* Le chargement de fichier / class à l'aide de la [class Loader](#class-loader)
* L'accès au fichier de config à l'aide la [class Config](#class-config)
* L'utilisation des méthodes des objets / models / controllers / bibliothèque 
* L'accès a $_POST et $_GET

**_Loader_** :  
Toutes les fonction de la class Loader sont disponible dans l'attribut load (`$this->load` ou `$fc->load`)

**_Config_** :  
Toutes les fonction de la class Config sont disponible dans l'attribut load (`$this->config` ou `$fc->config`)

**_Utilisation des class_** :  
Pour utiliser les différents type de class il suffit d'utiliser la méthode portant leur nom  
(pour un controller `$this->controller(nomController)`, pour un objet `$this->object(nomObjet)`  
Le nom n'est pas sensible à la casse.  
Il est aussi possible d'appeler une class directement comme un attribut de Fraquicom. Les class pouvant être appeler sont celle des bibliothèque, des models (pour le mode mvc), et des objects (pour le mode non mvc). Si une bibliothèque et un model/object portent le même nom c'est la bibliothèque qui seras retourné en priorité (`$this->image` retourneune instance de la  bibliothèque image ou du model/object image).  
Il y a une particularité pour la bibliothèque ou le model/object appelé database, `$this->db` fonctionne aussi pour plus de rapidité

**_POST et GET_** :  
Il est toujours possible d'accéder au valeur de `$_POST` et `$_GET` directement, cependant la class Fraquicom propose une alternative à travers les méthode post (`$this->post()`) et get (`$this->get()`). Ces fonctions prennent autant de paramètre que de clef nécessaire (`$this->post('clef1', 'clef2, 'clef3')` correspond à `$_POST['clef1']['clef2']['clef3']`) et retourne la valeur ou false si elle ne sont pas présente dans le tableau  
**Le multi clef est en cours de déploiement**

La documentation de toutes les méthodes de ces class sont disponible dans leurs fichiers : 
* Fraquicom : system/fc_class/Fraquicom.php
* Config : system/class/Config.php
* Loader : system/class/Loader.php

***

## Class Config
La class config permet d'accéder aux valeurs dans les fichiers de config chargé.  
Pour ce faire elle dispose d'une méthode `get()`. Comme les méthodes post et get de Fraquicom elle prend autant de paramètre que de clef nécessaire pour accéder à la valeur.
Il est aussi possible d'accéder à une valeur simple (une seul clef) comme a un attribut (`$this->config->clef` depuis la class Fraquicom)

***

## Class Loader
La class Loader permet de charger les fichiers et les class du projet.  
Pour ce faire chaque types de fichier/class possèdent une méthode portant son nom permettant de charger le fichier (model pour les models, controller pour les controllers, object pour les class, library pour les bibliothèques). Ces métohde s’appellent depuis la class Fraquicom `$this->load->controller(nomController)`.
  
Il aussi possible de charger des fichiers php (mode non mvc) ou des vues (mode mvc) pour ce faire il faut utiliser les fonctions file et view (`$this->load->file(nom)` ou `$this->load->view(nom)`). Ces méthodes peuvent prendre jusqu'à trois paramètres. Le premier est le nom du fichier/vue, le second un tableau de paramètre qui seras convertir ne variable pour le fichier/vue (`array('var' => 'val')` devient `$val = 'var'` dans le fichier), et le troisième paramètre indique si il faut retourner le contenue du fichier pour le mettre dans une variable ou l'afficher (par défaut la valeur est à false et le contenue est afficher).  

Il aussi possible de charger des fichiers d'helpers qui contiennent des fonctions utilise sur un thème avec la méthode helper (`$this->load->helper(nomHelper)`).  

Le nom passer en paramètres doit être celui du fichier et de la class (dans le cas d'un model, d'un controller, d'un objet, et d'une bibliothèque), avec la même casse.  
Si l'utilisateur à ajouter un helper ou une bibliothèque portant le même nom qu'une déjà présente dans le framework, sin fichier seras chargé en priorité.  
En cas d'erreur lors du chargement une LoaderException seras émise.  
Enfin voici le chemin ou doivent être placé les fichiers pour être chargés : 
* Controller : application/controller/
* Model : application/model/
* View : application/view/
* Object : application/class/
* File : application/
* Library : application/library/
* Helper : application/helper/

Il est possible d'utiliser des sous dossier pour tous ces type de fichier sauf les controllers qui sont chargés à partir de l'url, à cause du découpage efféctuée sur celle-ci

***

[Précédent (Modification)](https://github.com/Loquicom/Fraquicom/wiki/Modification/) - [Suivant (MVC et non MVC)](https://github.com/Loquicom/Fraquicom/wiki/MVC-et-non-MVC)