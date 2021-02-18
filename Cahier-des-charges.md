# Cahier des charges - FreeGo WebApp (projet n° 220) - version 0.2 (pas validée)

## Situation initiale
FreeGo est une association neuchâteloise à but non lucratif qui à comme objectifs d'aider les personnes en situations de précarité, ainsi que de diminuer le gaspillage alimentaire.

Pour ce faire, ils mettent à disposition des frigos, mis en place grâce à des soutiens (entreprises, privés, sponsors, etc.), où il est possible de  donner les invendus ou de faire des dons alimentaires.

L'application développée dans le cadre de ce projet doit faciliter la gestion des frigos pour les bénévoles et promouvoir leur accès aux personnes en ayant besoin.

## Buts visés
Reprendre le développement de l'application FreeGo afin de répondre aux nouvelles demandes et assurer la maintenabilité de l'application.

Les objectifs principaux et secondaires sont listés par ordre de priorité.

### Objectifs principaux
1. Séparer le backend (Django) du frontend (VueJS) en adaptant et en optimisant l’API déjà existante (voir la section "Contraintes")
2. Ajouter un rôle « Bénévole » afin de mieux définir qui a accès à quoi
3. Ajouter une feuille de suivi du nettoyage des frigos (date et visa de la personne ayant nettoyé le frigo)
4. Mettre à jour le service permettant de réserver des repas. Ajouter une étape où l’utilisateur peut dire qu’il a récupéré la nourriture qu’il à précédemment réservé. Le personnel de l’association pourra ensuite valider le fait que le repas à bien été récupéré
5. Remplacer la liste des aliments par une liste de "menus" + photos du contenu du frigo
6. Documenter le projet en profondeur afin de faciliter l'ajout de nouvelles fonctionnalité par des développeurs futurs

### Objectifs secondaires
1. Améliorer l'expérience utilisateur en affichant par exemple le nombre de menus réservés et en améliorant le confort de navigation en général
2. Améliorer le système de notifications et sa configuration
3. Analyser et éventuellement répondre aux autres demandes des mandantes
4. Investiguer le problème d'échange de mail du bouton "nous contacter" (nature du problème, conséquences et mesures à prendre)

## Contraintes
L'objectif principal n°1 (séparation du frontend et du backend) n'est pas une nouvelle fonctionnalité mais est toutefois d'un grand intérêt pour le futur de l'application. En effet, la réalisation de cette tâche simplifiera et accélèrera le développement de nouvelles fonctionnalités, rendra le projet plus facilement accessible à de nouveaux développeurs qui ne sont pas familiers du projet, et aidera à corriger d'éventuels bugs. C'est pourquoi cet objectif figure en haut de la liste.