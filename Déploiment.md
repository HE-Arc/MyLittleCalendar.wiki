# Prérequis

* _Rubis_ et doit être installé.
* Authentification par clé _SSH_ sur le serveur.
* Avoir le code source sur un dépôt.
* Avoir _git bash_ sur sa machine.

# Installation de capistrano & bundle

Ouvrir un _git bash_ et taper les commandes suivantes à la racine du projet afin de créer un fichier _Gemfile_:

```
source 'https://rubygems.org
gem 'capistrano
```

Installation de _bundle_:

```
bundle install
cap install
cap -T
```

# Configuration

Naviguer jusqu'à `config/deploy.rb` et ajouter le nom de l'application ainsi que l'adresse du dépôt:

```
set :application, "MyLittleCalendar"
set :repo_url, "https://github.com/HE-Arc/MyLittleCalendar.git"
```

Naviguer ensuite jusqu'à `config/deploy/production.rb` pour configurer le serveur, l'utilisateur, le rôle ainsi que le chemin de déploiement:

```
server "mlc.srvz-webapp.he-arc.ch", user: "poweruser", roles: %w{app db web}, port: 2241
set :deploy_to, "/var/www/#{fetch(:application)}"
```

# Déploiment

Afin de déployer l'application, lancer la commande suivante:

`cap production deploy`

# Configuration serveur

Il faut d'abord se connecter au serveur par _SSH_:

`ssh -p 2241 poweruser@srvz-webapp.he-arc.ch`

Création d'un environnement virtuel:

`python3.6 -m venv /home/poweruser/www/MyLittleCalendar/shared/env/ `

Modifier le fichier `uwsgi.ini` avec _nano_ par exemple. Pour sauver un fichier avec nano:

```
CTRL-X: sauver
Y: confirmer
ENTER: confirmer nom du fichier
```

voici le code à ajouter dans le fichier:

```
; Application should exist within a virtualenv.
chdir=/var/www/MyLittleCalendar/current/mylittlecalendar/
virtualenv=/var/www/MyLittleCalendar/shared/env/
module=mylittlecalendar.wsgi:application
```




Ensuite il faut indiquer au serveur _nginx_ où se trouvent les fichiers statiques afin qu'il puisse charger le _CSS_. Pour cela, naviguer jusqu'au fichier `nginx.conf` et ouvrir le fichier avec _nano_ par exemple (CTRL-X ):

`nano /home/poweruser/www/config/nginx.conf`

À la fin de celui-ci avant la dernière accolade ajouter le code suivant:

```
location /static {
    alias /home/poweruser/www/MyLittleCalendar/current/mylittlecalendar/home/static/;
}
```

il faut également modifier le fichier `settings.py` de votre application:

`nano /home/poweruser/www/MyLittleCalendar/current/mylittlecalendar/mylittlecalendar/settings.py`

Commencer par ajouter l'adresse de l'application:

`ALLOWED_HOSTS = ['mlc.srvz-webapp.he-arc.ch',]`

Puis modifier les paramètres de connexion à la base de données:

```
DATABASES = {
  'default': {
    'ENGINE': 'django.db.backends.mysql',
    'NAME': os.environ.get('GROUPNAME'),
    'USER': os.environ.get('GROUPNAME', 'root'),
    'PASSWORD': os.environ.get('PASSWORD', ''),
    'HOST': os.environ.get('MYSQL_HOST', 'localhost'),
    'PORT': os.environ.get('MYSQL_PORT', '3306'),
    'OPTIONS': {
      'charset': 'utf8mb4'
    }
  }
}
```

Une fois cela fait, il ne manque plus qu'à appliquer les changements en exécutant les commandes suivantes:

```
sudo sv reload uwsgi
sudo nginx -s reload
```

Le projet devrait se lancer normalement en se rendant à l'adresse suivante [https://mlc.srvz-webapp.he-arc.ch/](https://mlc.srvz-webapp.he-arc.ch/)
