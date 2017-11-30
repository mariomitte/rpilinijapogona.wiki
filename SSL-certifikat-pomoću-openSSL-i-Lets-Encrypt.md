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

Minimalni zahtjevi za nginx server

```bash
server {
	listen 80 default_server;
	#listen [::]:80 default_server ipv6only=on;
	listen 443 ssl;
	server_name <WEB_STRANICA.COM>;
        keepalive_timeout   70;

	ssl_certificate /etc/letsencrypt/live/<WEB_STRANICA.COM>/fullchain.pem;
	ssl_certificate_key /etc/letsencrypt/live/<WEB_STRANICA.COM>/privkey.pem;
        ssl_protocols       TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers         HIGH:!aNULL:!MD5;
}
```

Prema tutorijalu na [nginx.org](http://nginx.org/en/docs/http/configuring_https_servers.html) slijedi konačna datoteka za nginx server aplikacije Linija pogona

```bash
upstream linijapogona_server {
  # fail_timeout=0 means we always retry an upstream even if it failed
  # to return a good HTTP response (in case the Unicorn master nukes a
  # single worker for timing out).
  server unix:/home/pi/run/gunicorn.sock fail_timeout=0;
}

server {
    listen 80;
    server_name rpilinijapogona.ddns.net;
    keepalive_timeout   70;

    client_max_body_size 25M;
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

server {
        listen 443;
        ssl on;
        ssl_certificate /etc/letsencrypt/live/rpilinijapogona.ddns.net/fullchain.pem;        # path to your cacert.pem
        ssl_certificate_key /etc/letsencrypt/live/rpilinijapogona.dnns.net/privkey.pem;    # path to your privkey.pem
        server_name seafile.example.com;
        ssl_session_timeout 5m;
        ssl_session_cache shared:SSL:5m;

        # Diffie-Hellman parameter for DHE ciphersuites, recommended 2048 bits
        ssl_dhparam /etc/nginx/dhparam.pem;

        # secure settings (A+ at SSL Labs ssltest at time of writing)
        # see https://wiki.mozilla.org/Security/Server_Side_TLS#Nginx
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:DHE-RSA-CAMELLIA256-SHA:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-SEED-SHA:DHE-RSA-CAMELLIA128-SHA:HIGH:!aNULL:!eNULL:!LOW:!3DES:!MD5:!EXP:!PSK:!SRP:!DSS';
        ssl_prefer_server_ciphers on;

        proxy_set_header X-Forwarded-For $remote_addr;

        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";
        server_tokens off;

        location / {
            proxy_pass         http://linijapogona_server;
            proxy_set_header   Host $host;
            proxy_set_header   X-Real-IP $remote_addr;
            proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header   X-Forwarded-Host $server_name;
            proxy_set_header   X-Forwarded-Proto https;

            access_log      /home/pi/logs/nginx-access.log;
            error_log       /home/pi/logs/nginx-error.log;

            proxy_read_timeout  1200s;

            client_max_body_size 0;
        }
```