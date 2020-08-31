Ce que j'ai fais aujourd'hui :
  1) Setup de la base de données mysql (par défaut -> SQLite, mais comme on va travailler avec mysql autant la mettre en place)
    1.1) Utilisation de Laragon -> Oui, j'ai utilisé Laragon juste pour mysql, c'est possible !!!
      1.1.1) Clicker sur l'engrenage (paramètre)
      1.1.2) Aller dans "Services & Ports"
      1.1.3) Laisser seulement mysql cocher
      => utiliser Laragon va nous faciliter les choses, car ça évite de créer un nouveau container docker pour mysql. En plus les outils d'accès sont déjà fournis (HeidiSQL, ...).
  2) Installation du "mysqlclient" pour communiquer avec une base de données MySQL
    => cette partie est merdique, car j'ai eu beaucoup de problème mais j'ai trouvé une solution. Si vous n'y arriver pas, on le fera ensemble.
    2.1) Aller sur le site https://www.lfd.uci.edu/~gohlke/pythonlibs/#mysql-python et descendre jusqu'à la section "mysqlclient"
    2.2) Télécharger le bon fichier selon la version de python installer (sinon ça fonctionne pas !!)
      => J'ai python 3.8.1 et j'ai télécharger le fichier "mysqlclient‑1.4.6‑cp38‑cp38‑win32.whl"
    2.3) Vérifier que "wheel" est installer avec "pip install wheel" (je vous laisse vous documenter sur wheel si vous êtes intéressé, j'ai pas regarder en détail ce qu'il fait)
    2.4) Installer "mysqlclient" avec "pip install [path to file]"
  3) Ajout de la configuration de la base de données MySQL fichier du projet
    => normalement c'est déjà fait (comme je l'ai fait) mais je vous explique quand même ce que j'ai fait
    3.1) Dans "settings.py" remplacer le 'default' sous "DATABASES" avec notre base de données
    ```
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.mysql',
            'NAME': 'csruby_database',
            'USER': 'root',
            'PASSWORD': '',
            'HOST': '127.0.0.1',
            'PORT': '3306',
        }
		'default_sqlite': {
            'ENGINE': 'django.db.backends.sqlite3',
            'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
        },
    }
    ```
    => Django permet d'avoir plusieurs base de données. Dans notre cas on ne vas utiliser que la MySQL, mais il est conseillé de laisser le 'default'. J'ai laisser l'ancier default, mais je l'ai juste renommé
  4) Créer la base de données
    4.1) Lancer votre outil préférer (j'ai utiliser HeidiSQL)
    4.2) Se connecter au serveur MySQL
    4.3) Ajouter une nouvelle base de données nommé : csruby_database
    4.4) Choisir l'encodage 'utf8_general_ci'
  5) Lancer les migrations pour avois les tables de tables de bases avec "python manage.py migrate"
  => comme MySQL est notre BDD par défaut, pas besoin de la spécifier avec "migrate"

Voilà le résumer de ce que j'ai fait. Je vous demandes de le reproduire (sauf partie 3) chez vous. J'ai (enfin) trouvé un tutoriel pour mettre en place le CI/CD avec les githubs actions pour django et c'est ce que je vais faire aujourd'hui. Si vous avez des questions, n'hésiter pas à m'appeler ou me demander par message.
