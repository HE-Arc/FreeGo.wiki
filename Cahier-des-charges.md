# Cahier des charges - FreeGo WebApp (projet n° 220) - version 0.1 (pas validée)

## Situation initiale
FreeGo est une association neuchâteloise à but non lucratif qui à comme objectifs d'aider les personnes en situations de précarité, ainsi que de diminuer le gaspillage alimentaire.

Pour ce faire, ils mettent à disposition des frigos, mis en place grâce à des soutiens (entreprises, privés, sponsors, etc.), où il est possible de  donner les invendus ou de faire des dons alimentaires.

L'application développée dans le cadre de ce projet doit faciliter la gestion des frigos pour les bénévoles et promouvoir leur accès aux personnes en ayant besoin.

## Buts visés
Reprendre le développement de l'application FreeGo afin de répondre aux nouvelles demandes et assurer la maintenabilité de l'application.

### Objectifs principaux
* Séparer le backend (Django) du frontend (VueJS) en adaptant et optimisant l’API déjà existante
* Mettre à jour le service permettant de réserver des repas. Ajouter une étape où l’utilisateur peut dire qu’il a récupéré la nourriture qu’il à précédemment réservé. Le personnel de l’association pourra ensuite valider le fait que le repas à bien été récupéré
* Ajouter un rôle « Bénévole » afin de mieux définir qui a accès à quoi
* Ajouter une feuille de suivi du nettoyage des frigos (date et visa de la personne ayant nettoyé le frigo)
* Remplacer la liste des aliments par une liste de "menus" + photos du contenu du frigo
* Documenter le projet en profondeur afin de faciliter l'ajout de nouvelles fonctionnalité par des développeurs futurs

### Objectifs secondaires
* Améliorer l'expérience utilisateur en affichant par exemple le nombre de menus réservés et en améliorant le confort de navigation en général
* Investiguer le problème d'échange de mail du bouton "nous contacter" (nature du problème, conséquences et mesures à prendre)
* Améliorer le système de notifications et sa configuration
* Analyser et éventuellement répondre aux autres demandes des mandantes