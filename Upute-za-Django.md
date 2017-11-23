# Pokretanje razvojnog servera
> Postaviti `DEBUG = True` u postavkama za Django server, koji se nalazi na `/home/pi/linijapogona/linijapogona/settings.py` kako bi Django server dohvatio datoteke pohranjene u `static` direktoriju

> Provjeriti ako se na lokaciji `/home/pi/` nalaze mape `static `i `media`

## Postavljanjem u direktorij `linijapogona` dostupna je skripta `manage.py` za rad sa Django serverom, potrebni su slijedeći koraci redom:
1. `python3 manage.py makemigrations pogon1`
2. `python3 manage.py migrate`
3. `python3 manage.py collectstatic`
4. `python3 manage.py createsuperuser` (user:linijapogona, email:<tvoja@mail.adresa>, pass:linijapogona)
5. `python3 manage.py runserver <ip_adresa_RPi3>:<port>`

> U internet pregledniku otvara se aplikacija na adresi <ip_adresa_RPi3>:<port> koja se zadaje sa `runserver` naredbom.

> Razvojni server omogućava brzo i jednostavno uočavanje grešaka, što uvelike olakšava razvoj aplikacije

> Razvojni server ne koristi se u proizvodnji. Pogledati Wiki `Linijapogona u proizvodnji`
