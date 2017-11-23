> Alati za linijapogona u proizvodnji: PostgreSQL, Nginx, Gunicorn, Supervisord

> Podrazumijeva se da je OS platforma verzija Debiana(Linux) i da postoji DNS račun koji će preusmjeravati `request` na router a `port forwarding` na RPi3 spojen na router WiFi ili kabelom

> Port forwarding postaviti prema uputama proizvođača routera.

> Preporuka je postaviti DDNS na routeru - osigurava da će pri svakoj promjeni IP adrese routera DNS ime preusmjeravati na ispravnu adresu
***
# 1. Provjera ažuriranja i nadogradnja
* `sudo apt-get update`
* `sudo apt-get upgrade`
***
# 2. Baza podataka(DATABASE) - Preuzimanje `postgreSQL` i potrebnih biblioteka
> Default: SQLite3 - nije potrebno mijenjati ukoliko ne postoje zahtjevi

> Postavke baze podataka: `role:linijapogona, role_pass:linijapogona, superuser:n, createdb:n, new_role:n`
* `sudo apt-get install postgresql postgresql-contrib`
* `sudo apt-get install postgresql postgresql-contrib`
* Kreiranje korisnika i baze podataka:
    * `sudo su - postgres`
    * `createuser --interactive -P`
    * `createdb --owner linijapogona linijapogona_db`
    * Logout postgres: `logout`
***
# 3. Povezivanje Django sa postgreSQL bazom podataka
* Preuzimanje adaptera `sudo apt-get install libpq-dev python3-dev` i instalacija `pip3 install psycopg2`
* Uređivanje `settings.py` datoteke
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'linijapogona_db',
        'USER': 'linijapogona',
        'PASSWORD': 'linijapogona',
        'HOST': 'localhost',
        'PORT': '',                      # default
    }
}
```
```python
ALLOWED_HOSTS = ['*'] # RPi3 adresa ili localhost ime 
```
* Izvesti promjene: python3 manage.py migrate
***
# 4. Preuzimanje sock servera
> Podrazumijeva se kako se nalazimo u direktoriju `/home/pi/linijapogona/`
* Preuzimanje: `pip3 install gunicorn`
* Testirati novi server: `gunicorn linijapogona.wsgi:application --bind <ip_adresa_RPi3>:<port>`
***
# 5. Skripta za socket server
* Kreirati datoteku `gunicorn_start.bash` u direktoriju `/home/pi/`
```bash
#!/bin/bash

NAME="linijapogona_app"                           # Naziv aplikacije
DJANGODIR=/home/pi/rpilinijapogona                   # Radni direktorij aplikacije
SOCKFILE=/home/pi/run/gunicorn.sock               # Server gunicorn.sock komunicira sa unix sock
USER=pi                                           # RPi3 korisnik
GROUP=pi                                          # RPi3 korisnik koji pripada grupi
NUM_WORKERS=3                                     # Kreiraj koliko procesa
DJANGO_SETTINGS_MODULE=linijapogona.settings      # Koristi Django postavke
DJANGO_WSGI_MODULE=linijapogona.wsgi              # WSGI modul

echo "Zapocinjem $NAME kao `whoami`"

# Kreiraj sock direktorij ako ne postoji
RUNDIR=$(dirname $SOCKFILE)
test -d $RUNDIR || mkdir -p $RUNDIR

# Start Django Unicorn

exec gunicorn ${DJANGO_WSGI_MODULE}:application \
  --name $NAME \
  --workers $NUM_WORKERS \
  --user=$USER --group=$GROUP \
  --bind=unix:$SOCKFILE \
  --log-level=debug \
  --log-file=-
```
* po završetku uređivanja datoteke pohraniti i postaviti kao izvršnu datoteku pomoću `chmod`
> `sudo chmod u+x gunicorn_start.bash`
> Pokretanje skripte `./gunicorn_start.bash`
***
# 6. Pokretanje socket servera pri svakom pokretanju RPi3
* Preuzimanje usluge za nadgledanje procesa: `sudo apt-get install supervisor`
* Kreiranje datoteke za nadgledanje procesa `linijapogona.conf` u direktoriju `/etc/supervisor/conf.d/`
```bash
[program:linijapogona]
command = /home/pi/gunicorn_start.bash                       ; Pokretanje skripte za server
user = pi                                                    ; Kao korisnik
stdout_logfile = /home/pi/logs/gunicorn_supervisor.log       ; Pohrani server obavijesti u log direktoriju
redirect_stderr = true                                       ; Pohrani stderr u ist log
environment=LANG=hr_HR.UTF-8,LC_ALL=hr_HR.UTF-8              ; Postavi UTF-8 kao izvorni jezik
```
* Kreiranje log direktorija kao `/home/pi/logs/` i datoteke `gunicorn_supervisor.log`
* Korištenje procesa za nadgledanje procesa:
    * sudo supervisorctl reread
    * sudo supervisorctl update
    * sudo supervisorctl start/stop/restart linijapogona
    * sudo supervisorctl status linijapogona
***
# 7. Nginx server(web poslužitelj)
> kreirati konfiguracijsku datoteku u `/etc/nginx/sites-available/`

> konfiguracijska datoteka je aktivna kada se premjesti u `/etc/nginx/sites-enabled/`, npr. `sudo ln -s /etc/nginx/sites-available/linijapogona.conf /etc/nginx/sites-enabled/linijapogona.conf`, na ovaj način dovoljno je na samo jednom mjestu uređivati datoteku za server
```bash
upstream linijapogona_server {
  # fail_timeout=0 means we always retry an upstream even if it failed
  # to return a good HTTP response (in case the Unicorn master nukes a
  # single worker for timing out).
  server unix:/home/pi/run/gunicorn.sock fail_timeout=0;
}

server {

    listen   80;
    server_name <your domain name>;

    client_max_body_size 4G;
    access_log /home/pi/logs/nginx-access.log;
    error_log /home/pi/logs/nginx-error.log;

    location /static/ {
        alias   /home/pi/static/;
    }

    location /media/ {
        alias   /home/pi/media/;
    }

    location / {

        # an HTTP header important enough to have its own Wikipedia entry:
        #   http://en.wikipedia.org/wiki/X-Forwarded-For
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;


        # enable this if and only if you use HTTPS, this helps Rack
        # set the proper protocol for doing redirects:
        # proxy_set_header X-Forwarded-Proto https;

        # pass the Host: header from the client right along so redirects
        # can be set properly within the Rack application
        proxy_set_header Host $http_host;

        # we don't want nginx trying to do something clever with
        # redirects, we set the Host: header above already.
        proxy_redirect off;

        # set "proxy_buffering off" *only* for Rainbows! when doing
        # Comet/long-poll stuff.  It's also safe to set if you're
        # using only serving fast clients with Unicorn + nginx.
        # Otherwise you _want_ nginx to buffer responses to slow
        # clients, really.
        # proxy_buffering off;

        # Try to serve static files from nginx, no point in making an
        # *application* server like Unicorn/Rainbows! serve static files.
        if (!-f $request_filename) {
            proxy_pass http://linijapogona_server;
            break;
        }
    }

    # Error pages
    error_page 500 502 503 504 /500.html;
    location = /500.html {
        root /home/pi/static/;
    }
}
```
* Korištenje nginx servera:
    * `sudo service nginx start`
    * `sudo service nginx restart`
    * `sudo service nginx status`
***