# MySql
* Personnellement, j'ai utilisé Laragon pour mysql, mais vous pouvez continuer avec xampp ou autre.
  * Si vous utilisez Laragon, il est recommandé de désactiver apache et de ne laisser que mysql activé (cliqué sur l'engrenage, ports, ...).
  * Créer une base de donnée (je l'ai appelé freego_db)
* Il faut installer mysqlclient pour communiquer avec une base de données mysql
  * Aller sur le site : https://www.lfd.uci.edu/~gohlke/pythonlibs/#mysql-python et descendre jusqu'à mysqlclient
  * Télécharger le fichier "mysqlclient‑1.4.6‑cp38‑cp38‑win32.whl"
  * Installer wheel avec "pip install wheel"
  * Installer mysqlclient avec pip install [path to file]
* Ensuite dans settings.py, il faut modifier la partie DATABASE = ... en fonction des ports et du nom de la base de données que vous avez donnée.
* Lancer la migration "python manage.py migrate"