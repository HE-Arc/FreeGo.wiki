---
title: Rapport continue
tags: HE-Arc, Bachelor
---

# Rapport continu
## Discussion initial
Lors de la première réunion du projet nous avons parlé des avancés de notre vision du projets qui concordait. Il m'a néanmoins suggérés quelques sujets à approfondir.

Deux demandes m'ont été faites pour la suite du projet:
* Faire se rapport, qui est un rapport continue tout au long du projet avec mes réflection sur le projet
* Rendre d'ici 2-3 semaines une première ébauche de rapport avec toutes les décisions prises.

**Gestion des droits utilisateurs**
<font color="red">TODO</font>

**Progressive Web App**
Nous avons parlé d'une alternative aux PWA qui est électrons. Certain site comme slack ont un site web, qui est lié à l'application desktop, qui est lié à l'application mobile. Après quelque recherche nous avons trouvé que celui-ci utilise Electron. Electron est un framework qui permet de créer des applications desktop mutliplateforme avec du javascript, du css et du html. Cependant l'application ne marche pas sur mobile ce qui était la requête principale des mandentes.

**Notifications**
Il existe Web Push Notifications, qui permet de aux utilisateurs d'activer les mis-à-jours en temps opportun des sites qu'ils aiment et vous permettent de les réengager efficacement avec un contenu personnalisé et pertinent.

**Code barre**
<font color="red">TODO</font>

**GeoLocalisation et cartes**
Il existe [OpenLayers](https://openlayers.org/) qui permet de créer des cartes avec différents style. Il permet directement aussi d'utiliser la géolocalisation du téléphone pour centrer la carte sur nous. Pour différents style de cartes, il existe [MapTiler](https://maptiler.fr/cloud/), mais attention celui est payant à partir de 100'000 requêtes par mois. 

Tarifs:


|              | Free            | Flex            | Unlimited         |
|:------------ |:--------------- |:--------------- |:----------------- |
| Requête      | jusqu'à 100'000 | jusqu'à 500'000 | jusqu'à 5'000'000 |
| Prix mensuel | Gratuit         | 18 EUR          | 225 EUR           |


## Fonctionnalités
### Consommateur
* Accéder au FreeGo
* Réservé du contenu
* S'abonner à un FreeGo
* Notifications lors de la modifications d'un FreeGo
* Cartes interractive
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
* Notifications si date dépassé

### Admin
* Accepter un FreeGo
* Supprimer un FreeGo
* Créer un FreeGo

## Interface graphique V1
Première version des interfaces graphiques. Elles ont été pensé comme pour des applications mobiles avec la possibilité de vaviguer dans le site avec des boutons en bas de page.

Page principale du site, c'est un compte rendu du reste du site:  
![](https://i.imgur.com/D7GMUkF.png)

La liste de tous les FreeGo disponibles. On peut grâce à la barre de recherche, trouver un FreeGo spécifiques:  
![](https://i.imgur.com/sCN6oKt.png)

Cartes ou l'on peut trouvé les FreeGo à proximité:   
![](https://i.imgur.com/hRIgHU5.png)

Chaque FreeGo peut être ajouté aux favoris, on peut trouver la liste des favoris sous cet onglet:  
![](https://i.imgur.com/gtynbHE.png)

Toutes les informations liées au comptes, au dons, au contacte, etc. sont disponible dans cet onglet:  
![](https://i.imgur.com/lu7bacc.png)

Lorsqu'on clique sur un FreeGo, on peut voir tout les aliments qui sont disponibles et si on le souhaite réservé des élements:  
![](https://i.imgur.com/pYtnVd1.png)