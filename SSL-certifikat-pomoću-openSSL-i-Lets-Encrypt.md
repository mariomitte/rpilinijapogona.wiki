# Izvor
[pythonprogramming.net](https://pythonprogramming.net/django-web-server-https-lets-encrypt-ssl/)

# Pripremanje RPi3
> sudo apt-get update

> sudo apt-get upgrade

> cd /home/pi/linijapogona/

# 1. Preuzimanje Lets Encrypt
`git clone https://github.com/letsencrypt/letsencrypt`

> cd letsencrypt

# 2. Zaustavi nginx server
`service nginx stop`

# 3. Izradi certifikat
> zamijeni rpilinijapogona.com sa vlastitim imenom web stranice

`./letsencrypt-auto certonly --standalone -d rpilinijapogona.com`

# 4. Nadopuni nginx server
> /etc/nginx/sites-available/linijapogona.conf

> `sudo service nginx restart`

`ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;`
`ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;`

```bash
server {
	#listen 80 default_server;
	#listen [::]:80 default_server ipv6only=on;
	listen 443 ssl;
	server_name <WEB_STRANICA.COM>;
	ssl_certificate /etc/letsencrypt/live/<WEB_STRANICA.COM>/fullchain.pem;
	ssl_certificate_key /etc/letsencrypt/live/<WEB_STRANICA.COM>/privkey.pem;
}
```
```bash
server {
	listen 80;
	server_name example.com;
	return 301 https://$host$request_uri;
}
```
