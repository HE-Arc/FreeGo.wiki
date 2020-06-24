# Rapport continu

- [Rapport continu](#rapport-continu)
  - [Discussion initial](#discussion-initial)
    - [Gestion des droits utilisateurs](#gestion-des-droits-utilisateurs)
    - [Progressive Web App](#progressive-web-app)
    - [Notifications](#notifications)
    - [Code-barres](#code-barres)
    - [Géolocalisation et cartes](#géolocalisation-et-cartes)
      - [OpenLayers](#openlayers)
      - [Google](#google)
      - [Mapbox](#mapbox)
    - [Hébergements](#hébergements)
  - [Fonctionnalités](#fonctionnalités)
    - [Consommateur](#consommateur)
    - [Producteur](#producteur)
    - [Admin](#admin)
  - [Interface graphique V1](#interface-graphique-v1)
  - [Séance 05.03.2020](#séance-05032020)
  - [Diagramme UML](#diagramme-uml)
    - [Diagramme d'activité](#diagramme-dactivité)
    - [Diagramme d'activité](#diagramme-dactivité-1)
    - [Diagramme de classe](#diagramme-de-classe)
    - [Diagramme de classe 2](#diagramme-de-classe-2)
    - [Diagramme de séquence](#diagramme-de-séquence)
    - [Use case](#use-case)
  - [Discussion du 10.04.2020](#discussion-du-10042020)
  - [Traduction](#traduction)
  - [Progressive Web App (PWA)](#progressive-web-app-pwa)
    - [Introduction](#introduction)
    - [Ajout de l’app pwa](#ajout-de-lapp-pwa)
    - [Web App Manifest](#web-app-manifest)
    - [Ajout du service worker à l’app](#ajout-du-service-worker-à-lapp)
    - [Indexed DB](#indexed-db)
  - [Gestion des abonnements aux freegos](#gestion-des-abonnements-aux-freegos)
  - [Vue.js](#vuejs)
    - [À la suite de la discussion avec M. Ducommun](#à-la-suite-de-la-discussion-avec-m-ducommun)
  - [Notifications](#notifications-1)
    - [Décisions](#décisions)
    - [Implémentations](#implémentations)

## Discussion initial

Lors de la première réunion du projet, nous avons parlé des avances de notre vision du projet qui concordait. Il m'a néanmoins suggéré quelques sujets à approfondir.

Deux demandes m'ont été faites pour la suite du projet:

* Faire ce rapport, qui est un rapport continue tout au long du projet avec mes réflexions sur le projet
* Rendre d'ici 2-3 semaines une première ébauche de rapport avec toutes les décisions prises.

### Gestion des droits utilisateurs

Django contient un système d'authentification des utilistateurs. Il permet de gérer les comptes utilisateurs, les groupes, les permissions et les sessions. Ils est aussi possible d'hériter de ses objets et ainsi de l'adapter à nos besoins.

liens : https://docs.djangoproject.com/en/3.0/topics/auth/


### Progressive Web App

Nous avons parlé d'une alternative aux PWA qui est électrons. Certain site comme slack ont un site Web, qui est lié à l'application desktop, qui est lié à l'application mobile. Après quelques recherches nous avons trouvé que celui-ci utilise Electron. Electron est un framework qui permet de créer des applications desktop multi-platforme avec du JavaScript, du Css et du html. Cependant, l'application ne marche pas sur mobile ce qui était la requête principale des mandantes.

### Notifications

Il existe Web Push Notifications, qui permet de aux utilisateurs d'activer les mis-à-jours en temps opportun des sites qu'ils aiment et vous permettent de les réengager efficacement avec un contenu personnalisé et pertinent.

### Code-barres

Je n'ai rien trouvé qui permettent de le faire.

### Géolocalisation et cartes
#### OpenLayers

Il existe [OpenLayers](https://openlayers.org/) qui permet de créer des cartes avec différent style. Il permet directement aussi d'utiliser la géolocalisation du téléphone pour centrer la carte sur nous. Pour différent style de cartes, il existe [MapTiler](https://maptiler.fr/cloud/), mais attention celui est payant à partir de 100'000 requêtes par mois.

Tarifs:

|              | Free            | Flex            | Unlimited         |
| :----------- | :-------------- | :-------------- | :---------------- |
| Requête      | jusqu'à 100'000 | jusqu'à 500'000 | jusqu'à 5'000'000 |
| Prix mensuel | Gratuit         | 18 EUR          | 225 EUR           |

#### Google
Une autre solutions est d'utiliser l'API de google [Google Maps Platform](https://cloud.google.com/maps-platform?hl=fr). Son principal désavantage est qu'elle est payante.

#### Mapbox
Permet de créer des map de très bonne qualité avec de l'intelligence artificiel intégré et la possibilité de naviguer dans la map avec de la réalité augmenté.

Tarifs:

|                          | <50'000        | <100'000        | <200'000        | <1'000'000        |
| :----------------------- | :------------- | :-------------- | :-------------- | :---------------- |
| Requête                  | jusqu'à 50'000 | jusqu'à 100'000 | jusqu'à 200'000 | jusqu'à 1'000'000 |
| Coûts pour 1000 requêtes | Gratuit        | $5              | $4              | $3                |

### Hébergements

Sur [Infomaniak](https://www.infomaniak.com/) le nom de domaine www.freego.ch est disponible pour 8.87 par ans.

## Fonctionnalités

### Consommateur

* Accéder au FreeGo
* Réservé du contenu
* S'abonner à un FreeGo
* Notifications lors de la modification d'un FreeGo
* Carte interactive
* Recherche de FreeGo
* Filtrer le contenu
* Icon pour le contenu
* Signaler du contenu pour règles d'hygiène
* Score
* Accéder à son compte
* Faire des dons

### Producteur

* Ajouter/retirer des produits
* Feuille d'inventaire
* Modifications de son FreeGo
* Notifications si date dépassée

### Admin

* Accepter un FreeGo
* Supprimer un FreeGo
* Créer un FreeGo

## Interface graphique V1

Première version des interfaces graphiques. Elles ont été pensées comme pour des applications mobiles avec la possibilité de naviguer dans le site avec des boutons en bas de page.

Page principale du site, c'est un compte rendu du reste du site:  
![](Images/Maquettes/Old/freego_index.png)

La liste de tous les FreeGo disponibles. On peut grâce à la barre de recherche, trouver un FreeGo spécifique:  
![](Images/Maquettes/Old/freego_list.png)

Cartes où l'on peut trouver les FreeGo à proximité:   
![](Images/Maquettes/Old/freego_map.png)

Chaque FreeGo peut être ajouté aux favoris, on peut trouver la liste des favoris sous cet onglet:  
![](Images/Maquettes/Old/freego_favorite.png)

Toutes les informations liées aux comptes, aux dons et au contacte, etc.sont disponible dans cet onglet:  
![](Images/Maquettes/Old/freego_other.png)

Lorsqu'on clique sur un FreeGo, on peut voir tous les aliments qui sont disponibles et si on le souhaite réserver des éléments:  
![](Images/Maquettes/Old/freego_foods.png)

## Séance 05.03.2020

* Référencer toutes les solutions, meme celle non garder.
* Appeler toutes les deux semaines au début.

## Diagramme UML
### Diagramme d'activité
![](Images/UML/FreeGo&#32;Activity&#32;Diagram.jpg)

### Diagramme d'activité
![](Images/UML/FreeGo&#32;Activity&#32;Diagram2.jpg)

### Diagramme de classe
![](Images/UML/FreeGo&#32;Class&#32;Diagram.jpg)

### Diagramme de classe 2
![](Images/UML/myapp_models.png)

### Diagramme de séquence
![](Images/UML/FreeGo&#32;Sequence&#32;Diagram.jpg)

### Use case
![](Images/UML/FreeGo&#32;Use&#32;Case&#32;Diagram.jpg)

## Discussion du 10.04.2020
Ce qui à été fait leurs plaît, une petite modifications à été demandé, c'est de pouvoir mettre des photos de la nourriture à la place des icones.

Ils ont aussi sugéré qu'on puisse créer des "menu", ainsi une classe menu qui peut contenur plusieurs élements de food serait pas mal.

## Traduction
Configuration du fichier settings :
Pour pouvoir utiliser la traduction il faut un peu modifier le fichier settings (common_settings.py dans mon cas).  
![](Images/Rapport-continu/traduction1.png)  
Il faut tout d’abord définir la langue utilisée dans le code (normalement déjà définit dans le fichier de base), il faut définir toutes les langues qui vont être traduite. Et finalement définir ou vont se trouver les fichiers de traductions.
Traduction dans les templates :
Django fourni des tags pour l’utilisation de la traduction, pour pouvoir les utiliser il suffit d’ajouter :  
![](Images/Rapport-continu/traduction2.png)  
Au début de votre fichier.
Ensuite il suffit d’ajouter le tag tans avec chaque texte  
![](Images/Rapport-continu/traduction3.png)  
Traduction dans les fichiers python :  
Il faut importer ugettext_lazy  
![](Images/Rapport-continu/traduction4.png)  
Puis ajouter un _ devant tous les fichiers à traduire.  
![](Images/Rapport-continu/traduction5.png)  
Génératation du fichier de traduction :  
Pour générer le fichier de traduction il faut lancer la commande  
python manage.py makemessages -l 'fr'  
Cette commande va générer un fichier .po ou vous pourrez traduire vos textes.  
Il faut ensuite lancer la commande  
python manage.py compilemessages  
Pour traduire votre sites.  

Lorsque j’ai lancé la commande makemessages j’ai eu une erreur qui disait que je n’avais pas GNU gettext. Pour l’ajouter sur windows il faut télécharger les fichier gettext-runtime et gettext-tools sur 
https://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/
On extrait ensuite le fichier bin/ de chaque dossier pour les mettres dans un nouveau gettext-utils, on place ce dossier dans C:\Program Files, et finalement on ajoute une variable d’environnement qui point sur le dossier bin.


## Progressive Web App (PWA)
Lien : 
* https://medium.com/beginners-guide-to-mobile-web-development/convert-django-website-to-a-progressive-web-app-3536bc4f2862
* https://codelabs.developers.google.com/codelabs/your-first-pwapp/#1

### Introduction

Les PWA fournissent une application installable sur mobile et desktop.
•	Fast & Reliable
•	Installable
•	Mobile & Desktop
### Ajout de l’app pwa
J’ai utilisé l’app pwa : https://github.com/silviolleite/django-pwa
pip install django-pwa
* On ajoute ensuite ‘pwa’ à INSTALLED_APPS dans les fichiers de settings (common_settings).
* On ajoute ensuite la ligne path(‘’, include(‘pwa.urls’)) à urlpatterns dans le fichier freego/urls.py. 
### Web App Manifest
Il s’agit d’un fichier JSON qui vous permets de contrôler l’apparence qu’aura l’app pour l’utilisateurs.  
Vous pouvez entre autres :
•	Dire à votre navigateur que votre app s’ouvre dans une fenêtre autonome
•	Définir la page que l’on souhaite ouvrir lorsqu’on ouvre l’app
•	Définir l’apparence de l’app sur votre bureau (nom et icone)
•	Définir un splash screen
•	Définir l’orientation de l’app (portrait ou paysage)
Ici on ne va pas le configurer dans un fichier JSON mais dans le fichier common_settings.py  
![](Images/Rapport-continu/common_settings.png)  
### Ajout du service worker à l’app
Avec le servie worker on va pouvoir ajouté les données au caches
On va ensuite créer un fichier serviceworker.js et le définir dans le fichier common_settings.py :
`PWA_SERVICE_WORKER_PATH = os.path.join(BASE_DIR, 'fridge/static/fridge/js', 'serviceworker.js')`
On utilise finalement des meta tags pour enregistrer le service worker.  
Vérification que le service worker est bien en train de tourner :  
 ![](Images/Rapport-continu/service-worker.png)  
On fixe un nom de cache et la listes des fichiers à mettre en caches, on peut aussi directement mettre des urls comme /fridge/list, /home, etc.  
![](Images/Rapport-continu/files_to_caches.png)  
![](Images/Rapport-continu/life_cycle_sw.png)  

Cycle de vie du Service worker :

*	install event : est déclencher lors de l’exécution du serviceworker et ne l’est normalement qu’une fois par service worker.
*	activate event : déclenché à chaque fois que le service worker est lancé. Le but est de remplacer les anciennes données par les nouvelles.
*	fetch event : va récupérer les données depuis le cache. Dans le cas si dessous s’il n’y a rien on va retourné le template ‘offline’
 
### Indexed DB
Indexed DB permet de gérer des bases de données en caches.

## Gestion des abonnements aux freegos
J'ai créée une tables qui lie un utilisateurs à un freego, ainsi si on veux connaitre nos abonnements on à juste à filtrer la table selon notre utilisateur.

## Vue.js
### À la suite de la discussion avec M. Ducommun
Deux manière d'utilisé Vue.js. Soit en l'intégrant au fichier html avec des cdn (pratique si on n'a besoins de vue.js que sur une petite partie du code). Soit en séparant le code en deux, une partie backend en django et une partie frontend avec Vue.js. Pour la partie django, il faudrait qu'elle soit restfull en utilisant djangorestframework.

Un autre avantage d'utiliser Vue.js est de pouvoir faire une PWA plus complète et plus facilement.

On peut continuer un seul serveur mais il faudra le paramétré différement (dans le cas ou on sépare le code en backend/frontend, sinon rien ne change)

Décision prises:
* Au début, utiliser vue.js uniquement pour la partie map et ensuite, si j'ai le temps, bien séparer le code en deux parties, backend et frontend en utilisant vue.js pour celle-ci.

## Notifications
Après quelques recherches, deux possibilités s'offre à moi:
* Web Push Notifications : notifications depuis le serveur, le client ne va pas faire de requête au serveur pour savoir s'il à de nouvelles notifications, mais c'est le serveur qui va l'avertir. Possibilité d'affiché ces nouvelles notifications dans la bar de notification du téléphone.
* Notification standard: C'est le client qui va demandé s'il à de nouvelle notification.

### Décisions
Les Web Push Notifications on l'avantage d'être plus proche d'une application native et de recevoir les notifications en temps réelle. Seulement il n'y a que très peut de doc sur l'implémentation de celle-ci avec django et c'est plus compliqué à mettre en place. Pour ses raisons j'ai décidé de d'abord partir sur des notifications standard et par la suite si j'ai le temps, j'implémenterez des web push notifications.

### Implémentations
Utilisation de l'app django *django-notifications* : https://github.com/django-notifications/django-notifications

Suivi des étapes du README pour ajouter l'app au projet.

Pour utilisé les notifications avec le django-rest-framework, implémenter la sérialisation dans serializers.py. Avec les champs : `fields = ['recipient', 'unread', 'target', 'verb']`

Dans les templates, j'ai utilisé Vue.js : 

```javascript
var app = new Vue({
  delimiters: ['[[', ']]'],
  el: '#app-base',
  data: () => ({
    notifications: [],
    user: null,
    unread_notifications: []
  }),
  mounted() {
    this.getNotifications()
  },
  methods: {
    getNotifications: function () {
      let api_url = "http://127.0.0.1:8000/api/notifications/";
      axios
        .get(api_url)
        .then(response => {
          this.notifications = response.data;
          this.unread_notifications = this.notifications.filter(notification => notification.unread == true);
          console.log(this.unread_notifications);
        })
        .catch(err => {
          console.log(err);
        })
    }
  }
});
```

On peut voir que j'ai modifié les délimiteurs pour `[[, ]]` afin qu'il n'y ai pas de problèmes avec les templates django. On va récupérer les notifications depuis le serveur avec `axios.get(...)` puis modifié les données.

On a ensuite plus qu'à l'utilisé dans le template avec `[[ notification ]]`