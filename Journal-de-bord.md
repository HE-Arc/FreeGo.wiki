# Journal de bord - FreeGo WebApp (n° 220) - Kevin Laipe

## Lundi 15.02.21

### Séance de démarrage avec MM. Grunenwald (superviseur),  Pedretti (expert) et Christe
A l'issue de la séance, il est convenu que les premières tâches à faire sont:

 - Mettre en place l'environnement de travail (lancer le code localement)
 - Tester le travail de M. Christe afin de démarrer la reprise du projet
 - Rédiger un cahier des charges ainsi qu'un planning
 - Relire les [directives sur les TB](https://gitlab-etu.ing.he-arc.ch/isc/documentation/projet-p3-et-bachelor/-/wikis/home)
 - Organiser une séance avec les mandantes à la fin de la semaine du 22 au 26 avec une préversion du cahier des charges et planning afin de l'adapter et/ou le faire valider
 
Les **séances de suivi hebdomadaires** sont fixées pour le moments aux **mardis matin 10h**.
Le projet dure **12 semaines**.

### Lecture des directives sur les TB - Point importants supplémentaires
- Garder les intervenants du projet en CC lors des échanges de mails
- Proactivité et vérification de l'avancement selon planning
- Importance de la doc et du journal de bord

### Début de mise en place de l'environnement de travail
`pip install -r requirements.txt` ne trouve pas la version 4.4.0 de djangorestframework-simplejwt
https://github.com/SimpleJWT/django-rest-framework-simplejwt/issues/315 
et Pillow 7.1.1 non plus https://stackoverflow.com/questions/60590809/cannot-pip-install-pillow-7-on-python-3-9

**A faire pour la prochaine**:
 - [x] Refaire le setup de l'environnement avec python 3.8 au lieu de 3.9


## Mardi 16.02.21

### Mise en place de l'environnement de travail
Il faut effectivement utiliser Python 3.8 (3.8.7 dans mon cas) et pas python 3.9. **pipenv** est préféré comme gestionnaire de packages et d'environnements virtuels, à la place des classiques **pip** et **venv**.
Je peux lancer l'application sans encombre en local.

### Un peu de [lecture](https://realpython.com/pipenv-guide/) sur pipenv
Le principal avantage de pipenv par rapport à pip + venv est qu'il résout les (sous-)dépendances. Si un projet requiert deux dépendances (d1 et d2, se trouvant dans le `requirements.txt`) qui ont elles-mêmes une (sous-)dépendance commune (d3, *pas* dans le `requirements.txt`) mais pas la même version, ça pose soucis parce qu'on devrait s'embêter à ajouter une version de d3 (une sous-dépendance) satisfaisant d1 et d2 dans le `requirements.txt`. Et si d3 a elle-même d'autres dépendances... c'est vite l'enfer.

### Comportement erratique de l'application déployée sur le serveur Free Go
En voulant tester la version "live" ([https://application-freego.ch/#!](https://application-freego.ch/#!)). La connexion timeout sur desktop (firefox et chrome). Sur smartphone (android) ça m'affiche d'abord la page "you are offline" (après un temps de chargement anormalement long), la navigation marche - i.e. je peux accéder aux pages [https://application-freego.ch/home](https://application-freego.ch/home), [https://application-freego.ch/list](https://application-freego.ch/list), etc. via les boutons de la navbar. Par contre si je tape les urls précédentes directement dans la barre d'adresse du navigateur, ça ne marche pas. Il y a également du texte blanc qui est affiché (en "sur-impression") sur les pages et qui ne devraient pas être là.

**Suite:** 
 - [ ] Tour d'horizon du projet avec Gaël afin de me montrer ce qui marche ou non actuellement (mercredi 17.02 à 10h)
 - [ ] Continuer le cahier des charges avec les infos de Gaël
