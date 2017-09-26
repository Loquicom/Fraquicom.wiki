## Raccourcis
1. [MVC ou non MVC](#mvc-ou-non-mvc)
2. [MVC](#mvc)
3. [Non MVC](#non-mvc)

***

## MVC ou non MVC
**Fraquicom** gère aussi bien les application adoptant une structure _MVC_ (Modèle Vue Contrôleur) que ceux n'adoptant pas structure spécifique.  
Pour ce faire l'arborescence du dossier application s'adapte au mode choisis et la class Fraquicom (et les class que gère cette dernière) fonctionne légèrement différemment selon le mode choisie.  
Les spécificité de chaque mode sont détaillé en dessous.  

***

## MVC
Pour plus d'information sur le MVC je vous laisse regarder [ici](https://fr.wikipedia.org/wiki/Modèle-vue-contrôleur).  
En mode MVC l'arborescence du dossier application est la suivante :  
* config
* controller
* helper
* library
* model
* view

**_config_** :  
Dossier contenant les fichiers de configs du framework plus ceux de l'utilisateur. Pour charger un fichier de config le code est `$this->load->config('nom')`.

**_controller_** :  
Dossier contenant les contrôleurs (qui sont des class). Toutes les contrôleurs doivent hériter de FC_Controller pour un bon fonctionnement de framework.  
Les class peuvent être chargées avec le code suivant `$this->load->controller('nom')` et utiliser avec `$this->controller('nom')->methode()`

**_helper_** :  
Dossier avec les fichiers d'helpers de l'utilisateur (ensemble de fonction sur un thème). Pour les charger le code est `$this->load->helper('nom')`.

**_library_** :  
Dossier avec les bibliothèques de l'utilisateur (class avec des fonctionnalités sur un thème). Pour les charger le code est `$this->load->library('nom')`, et pour les utiliser `$this->library('nom')->methode()`. Dans les bibliothèques pour utiliser la class fraquicom il faut récupérer une instance avec la fonction `get_instance()`.

**_model_** :  
Dossier contenant les modèles (qui sont des class). Toutes les modèles doivent hériter de FC_Model pour un bon fonctionnement de framework.  
Les class peuvent être chargées avec le code suivant `$this->load->model('nom')` et utiliser avec `$this->model('nom')->methode()`

**_view_** :  
Dossier avec les vues. Les vues peuvent être chargées avec `$this->load->view('nom' [, array('param' => 'val') [, retour = false]])`.  
Dans les vues (qui ne sont pas des class) $this est indisponible et remplacer par `$fc`

_Pour l'ajax voici deux possibilités : avoir un contrôleur ajax qui gère tous les ajax, ou dans les controller avoir des méthode qui gèrent l'ajax en rapport avec le domaine du contrôleur (ces fonction peuvent commencer par ajx\_ pour être facilement reconnaissable)_

***

## Non MVC
Le mode non MVC est plus libre dans la gestion des fichiers du projet cependant pour assurer le bon fonctionnement du framework et de de ces outils une structure simple à été mise en place. Cette structure permet une grande souplesse quand à sont utilisation et certain dossier ne sont mis qu'à titre de proposition pour l'organisation.  
L’arborescence du dossier application pour ce mode est le suivant :  
* ajax [Optionnel]
* class [Requis*]
* config [Requis]
* helper [Requis*]
* library [Requis*]  
* fichierExemple
* index.html [Requis\*\*]
* .htaccess [Requis\*\*]

\* _Les dossier marqués sont requis pour le fonctionnement optimal du framework l'absence des dossier helper, library et class ne permet l'importation de vos helpers et bibliothèques et class (à charger avec les méthodes helper, library et obect de [Loader](https://github.com/Loquicom/Fraquicom/wiki/Présentation#class-loader)). Cependant il est toujours possible d'utiliser ceux fournit avec le framework.  
Pour charger les fichiers sans ces dossiers la fonction file de Loader fonctionne parfaitement (**Attention** Les class ne seront plus instancié automatiquement)_

\*\* _Les fichiers index.html et .htaccess sont present uniquement pour la sécurité et éviter un accès direct aux fichiers en cas de problèmes avec le routage. Leur présence n'est pas requise pour le fonctionnement optimal du framework, mais il est fortement conseillé de ne pas les supprimer et de les ajouters dans chaque nouveaux dossiers crées_

Pour le cas du non MVC la plupart des utilisation de la class Fraquicom seront faites en dehors d'une class les exemple utiliserons donc la variable `$fc`, cependant dans une class c'est `$this` qu'il faut utiliser (si elle respecte bien les conditions du framework).

**_ajax_** :  
Dossier pour mettre le fichiers appelés en ajax.

**_class_** :  
Dossier pour mettre les class utilisées par l'application. Les class peuvent être chargées avec `$fc->load->object('nom')` et utilisé avec `$fc->object('nom')->methode()`.  
Toutes les class doivent hériter de FC_Object pour un bon fonctionnement et l'utilisation du `$this` de la class Fraquicom.

**_config_** :  
Dossier contenant les fichiers de configs du framework plus ceux de l'utilisateur. Pour charger un fichier de config le code est `$fc->load->config('nom')`.

**_helper_** :  
Dossier avec les fichiers d'helpers de l'utilisateur (ensemble de fonction sur un thème). Pour les charger le code est `$fc->load->helper('nom')`.

**_library_** :  
Dossier avec les bibliothèques de l'utilisateur (class avec des fonctionnalités sur un thème). Pour les charger le code est `$fc->load->library('nom')`, et pour les utiliser `$fc->library('nom')->methode()`. Dans les bibliothèques pour utiliser la class fraquicom il faut récupérer une instance avec la fonction `get_instance()`.

***

[Précédent (Présentation)](https://github.com/Loquicom/Fraquicom/wiki/Présentation) - [Suivant ()](https://github.com/Loquicom/Fraquicom/wiki/)