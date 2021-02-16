# Lancement d'une application Django

1. Se rendre dans le dossier du projet
2. Dans un invite de commande : venv\Scripts\activate
3. Installer les dépendances avec la commande : pip install -r requirements.txt
4. Aller dans le dossier de l'application que vous voulez lancer.
5. python manage.py migrate
6. python manage.py runserver


# Sur le serveur

remplacer la commande du point 5) par : manage.py migrate --settings=freego.settings.production_settings

remplacer la commande du point 6) par : manage.py runserver --settings=freego.settings.production_settings

# Arborescence du projet
* freego
  * settings
    * local_settings.py pour le développement
    * production_settings.py pour le déploiement
    * common_settings.py, les paramètres globaux
  * urls : les routes vers les différents app que nous allons utiliser
* fridge
  * migrations : les migrations effectuées
  * static : tous les fichiers static, StyleSheet, fichier JavaScript, images, etc.
  * Tests : les tests unitaires.
  * views : toutes les Views, séparées ici en plusieurs fichiers.
  * forms : les classes Form sont en lien avec les Models et permettent de faciliter la création de formulaires.
  * models : les différents Models nécessaires à notre application.
  * serializers : classe pour sérialiser nos Models, surtout utilisé par le Django REST framework.
* manage.py : fichier utile pour lancer les migrations et le serveur en local

## Lancer l'application avec pipenv
Allez dans le fichier settings et créer un fichier `local_settings.py` en copiant `local_settings.example.py`
il faut remplacer paramètres les valeures manquantes:

```python
SECRET_KEY = '<SECRET_KEY >'

EMAIL_HOST = '<EMAIL_HOST >'
EMAIL_HOST_USER = '<EMAIL_HOST_USER >'
EMAIL_HOST_PASSWORD = '<EMAIL_HOST_PASSWORD >'
EMAIL_PORT = '<EMAIL_PORT >' 
```


Pour générer une variable `SECRET_KEY` vous pouvez utiliser ce site: https://djecrety.ir/.
Pour les variables en rapport avec les mails il est conseillés de ce faire un compte Mailtrap(https://mailtrap.io/). Après avoir créer une adresse, sous la partie intégration vous pouvez choisir entre différents langages et frameworks et Django est disponible. Vous n'avez donc plus qu'à recopier le code généré.

Ensuite dans le dossier parent, il faut faire:
```shell
pipenv install
pipenv run python manage.py makemigrations
pipenv run python manage.py migrate
pipenv run python manage.py runserver
pipenv run python manage.py compilemessages
```

## Installer l'applicaton
Étant donnée que l'application est une Progressive Web App (PWA) elle est installable. Si vous être sur Android, un bouton vous proposant de l'installer devrait apparaître tout seul après un peu de navigation. Si vous êtes sur IOS, il vous faut cliquer sur le bouton du milieux, ensuite sélectioner l'option, sur l'écran d'accueil.

## Test de l'application
Pour pouvoir testes pleinement l'application, il est recommandé de ce créer un compte, puis un Free Go. Pour valider la création d'un Free Go, vous pouvez utiliser le compte admin:

```
username = admin  
password = admin
```

Il vous suffit ensuite d'aller sous la partie Administration.


Pour éviter de faire toutes ces manipulations vous pouvez aussi allez sur le serveur de l'école:
https://freego.srvz-webapp.he-arc.ch/