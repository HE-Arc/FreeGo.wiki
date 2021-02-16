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
