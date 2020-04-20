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