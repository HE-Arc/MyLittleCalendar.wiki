# Prérequis

* Python 3.6 installé.
* Virtualenv installé.
* Wamp installé (utiliser par l'équipe, mais un équivalent est possible).

# Installation

Cloner le dépôt git suivant [https://github.com/HE-Arc/MyLittleCalendar.git](https://github.com/HE-Arc/MyLittleCalendar.git).

À la racine du projet ouvrir une invite de commande et créer un environnement virtuel puis l'activer:

```
python -m venv mlcenv
mlcenv\Scripts\activate
```

Installer les _requirements_

`pip install -r requirements.txt`

Création d'une base de données avec comme nom `db_mlc` (utiliser par exemple PHPMyAdmin).

Dans l'invite de commande, aller dans `mylittlecalendar` et lancer les migrations:

```
python manage.py makemigrations
python manage.py migrate
```

Lancer le serveur et accéder à la page par [http://localhost:8000/](http://localhost:8000/):

`python manage.py runserver`

