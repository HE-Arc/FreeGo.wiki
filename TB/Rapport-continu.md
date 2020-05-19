# Rapport continu

- [Rapport continu](#rapport-continu)
  - [Discussion initial](#discussion-initial)
    - [Gestion des droits utilisateurs](#gestion-des-droits-utilisateurs)
    - [Progressive Web App](#progressive-web-app)
    - [Notifications](#notifications)
    - [Code-barres](#code-barres)
    - [Géolocalisation et cartes](#g%c3%a9olocalisation-et-cartes)
      - [OpenLayers](#openlayers)
      - [Google](#google)
      - [Mapbox](#mapbox)
    - [Hébergements](#h%c3%a9bergements)
  - [Fonctionnalités](#fonctionnalit%c3%a9s)
    - [Consommateur](#consommateur)
    - [Producteur](#producteur)
    - [Admin](#admin)
  - [Interface graphique V1](#interface-graphique-v1)
  - [Séance 05.03.2020](#s%c3%a9ance-05032020)
  - [Diagramme UML](#diagramme-uml)
    - [Diagramme d'activité](#diagramme-dactivit%c3%a9)
    - [Diagramme d'activité](#diagramme-dactivit%c3%a9-1)
    - [Diagramme de classe](#diagramme-de-classe)
    - [Diagramme de classe 2](#diagramme-de-classe-2)
    - [Diagramme de séquence](#diagramme-de-s%c3%a9quence)
    - [Use case](#use-case)
  - [Discussion du 10.04.2020](#discussion-du-10042020)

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