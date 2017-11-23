> Alati za linijapogona u proizvodnji: PostgreSQL, Nginx, Gunicorn, Virtualenv, Supervisord

> Podrazumijeva se da je OS platforma verzija Debiana(Linux) i da postoji DNS račun koji će preusmjeravati `request` na router a `port forwarding` na RPi3 spojen na router WiFi ili kabelom

> Port forwarding postaviti prema uputama proizvođača.

> Preporuka je postaviti DDNS na routeru - osigurava naziv domene za uređaj(router) koji može mijenjati svoju IP adresu na mreži.
***
1. Provjera ažuriranja i nadogradnja
* `sudo apt-get update`
* `sudo apt-get upgrade`
***
2. Baza podataka(DATABASE) - Preuzimanje `postgreSQL` i potrebnih biblioteka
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