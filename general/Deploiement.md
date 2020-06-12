# Déploiement
Nous avons utilisé Capistrano pour le déploiement. Pour l'installer et le configurer correctement, nous avons suivi le workshop en classe ainsi que ces slides [ici](https://slides.com/osaris/deploiement-applis-web-2020?token=Ca2YfhZy#/12).

## Local
### Mise en place
Suivi des slides indiqués ci-dessus.
### A chaque mise à jour
* Pull de la branche à déployer
* Se mettre en console linux avec la commande `bash`
* `cap production deploy BRANCH=branch` avec branch, la branche voulue

## Serveur
### Connexion au serveur
* `ssh poweruser@freego.srvz-webapp.he-arc.ch -p1430`

### Mise en place
* Suivi des slides ci-dessus
* Changements dans la config uwsgi :
    * chdir=/var/www/freego/current/
    * virtualenv=/var/www/freego/shared/env
    * module=freego.wsgi:application
* Recharger uwsgi : `sudo sv reload uwsgi`
* Changements dans la config nginx :

    ![](https://i.imgur.com/sZj0Zaf.png)
* Redémarrer nginx : `sudo sv restart nginx`
* Création de l'environnement virtuel avec `python3.6 -m venv /var/www/freego/shared/env/`
* Lancer le venv : `source /var/www/freego/shared/env/bin/activate`
* Installer les bibliothèques prérequises : `/var/www/freego/shared/env/bin/pip install -r /var/www/freego/current/requirements.txt`

### A chaque mise à jour
* Supprimer le fichier de logs de uwsgi :
    * `cd /var/www/logs`
    * `sudo rm uwsgi.log`
* Recherger uwsgi : `sudo sv reload uwsgi`
* Lancer l'environnement virtuel : `source /var/www/freego/shared/env/bin/activate`
* Lancer les migrations :
    * `cd /var/www/freego/current`
    * `python3.6 manage.py makemigrations`
    * `python3.6 manage.py migrate`
### Accéder à mysql
* Se connecter : `mysql --host $MYSQL_HOST --user $GROUPNAME --password`
* Entrer le mot de passe, on peut l'afficher avec `echo $PASSWORD`