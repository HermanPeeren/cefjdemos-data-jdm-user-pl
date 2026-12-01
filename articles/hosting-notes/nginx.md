<!--
{
    "source": "https://docs.joomla.org/Nginx",
    "title": "Nginx",
    "description": " ",
    "author": ""
}
-->

<a href="http://nginx.org/"
rel="nofollow noreferrer noopener">Nginx</a> to lekki serwer WWW,
który obsługuje
<a href="https://en.wikipedia.org/wiki/Nginx"
rel="nofollow noreferrer noopener">około 33%</a> serwerów WWW
we wszystkich domenach. Jeśli nie masz konkretnych wymagań, które
wymagałyby ciężkiego serwera WWW, takiego jak Apache, znacznie lepszym
wyborem będzie Nginx.

Poniżej znajdują się instrukcje dotyczące uruchomienia Joomla! za pomocą
<a
href="https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/"
rel="nofollow noreferrer noopener">przykładu PHP FastCGI</a>.

## Instalacja Nginx

W systemie Ubuntu uruchom *aptitude install Nginx*. W przypadku innych
dystrybucji uruchom odpowiedni menedżer pakietów lub odwiedź <a
href="https://www.nginx.com/resources/wiki/start/topics/tutorials/install/"
rel="nofollow noreferrer noopener">stronę instalacji Nginx</a>.

## Instalacja PHP FastCGI

W systemie Ubuntu przeczytaj <a
href="https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/"
rel="nofollow noreferrer noopener">przykład PHP FastCGI</a>.

W Gentoo PHP będzie działać jako usługa FastCGI (FPM), więc serwer Nginx
będzie uruchamiać PHP jako osobny proces:

    # echo "dev-lang/php gd gd2 curl simplexml tokenizer dom tidy sqlite xml fpm cgi" >> /etc/portage/package.use
    # emerge php

Domyślne ustawienia PHP-FPM są odpowiednie dla większości serwerów. W
przypadku specjalnych konfiguracji odwiedź
<a href="http://php.net/manual/en/install.fpm.php"
rel="nofollow noreferrer noopener">stronę PHP FPM</a>.

## Konfiguracja Nginx

Pliki konfiguracyjne Nginx znajdują się w:

- `/etc/nginx/sites-available/` w systemie Ubuntu (dla witryn działających na
  danej instancji Nginx)
- `/etc/nginx/nginx.conf` w systemach Gentoo i Raspbian (Debian zoptymalizowany
  dla Raspberry Pi)

Poniżej znajduje się przykładowy plik konfiguracyjny Nginx, *joomla.conf*,
który można ponownie wykorzystać dla wszystkich witryn obsługiwanych przez
Nginx.

    server {
      listen 80;
        server_name YOUR_DOMAIN;
        server_name_in_redirect off;

        access_log /var/log/nginx/localhost.access_log;
        error_log /var/log/nginx/localhost.error_log info;

        root PATH_ON_SERVER;
        index index.php index.html index.htm default.html default.htm;
        # Support Clean (aka Search Engine Friendly) URLs
        location / {
            try_files $uri $uri/ /index.php?$args;
        }

        # add global x-content-type-options header
        add_header X-Content-Type-Options nosniff;

        # deny running scripts inside writable directories
        location ~* /(images|cache|media|logs|tmp)/.*\.(php|pl|py|jsp|asp|sh|cgi)$ {
            return 403;
            error_page 403 /403_error.html;
        }

        location ~ \.php$ {
          fastcgi_pass  127.0.0.1:9000;
          fastcgi_index index.php;
          include fastcgi_params;
          fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
          include /etc/nginx/fastcgi.conf;
        }

        # caching of files
        location ~* \.(ico|pdf|flv)$ {
            expires 1y;
        }

        location ~* \.(js|css|png|jpg|jpeg|gif|swf|xml|txt)$ {
            expires 14d;
        }

    }

Zwróć uwagę na kilka kwestii:

1.  Parametr *fastcgi_pass* jest ustawiony na *127.0.0.1:9000*,
    co odpowiada portowi, na którym skonfigurowano nasłuchiwanie FPM.
    Oznacza to, że procesy PHP można uruchamiać na osobnych serwerach. W
    systemie Gentoo konfigurację tę można znaleźć w pliku
    */etc/php/fpm-php5.3/php-fpm.conf/*.
2.  Nie zapomnij zastąpić powyższych wartości YOUR_DOMAIN i PATH_ON_SERVER
    odpowiednio do swojej domeny i ścieżki Joomla na serwerze.

## Obsługa GZip

Jeśli potrzebujesz obsługi kompresji GZip, dodaj poniższą sekcję do sekcji
*http* głównego pliku konfiguracyjnego Nginx:

    gzip on;
    gzip_http_version 1.1;
    gzip_comp_level 6;
    gzip_min_length 1100;
    gzip_buffers 4 8k;
    gzip_types text/plain application/xhtml+xml text/css application/xml application/xml+rss text/javascript application/javascript application/x-javascript
    gzip_proxied any;
    gzip_disable "MSIE [1-6]\.";

## Źródła

- <a href="https://wiki.gentoo.org/wiki/Nginx"
rel="nofollow noreferrer noopener">Nginx w Gentoo</a>
- <a href="https://kevinworthington.com/nginx-for-windows/"
  rel="nofollow noreferrer noopener">Nginx dla systemu Windows</a>
- <a
  href="https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview"
  rel="nofollow noreferrer noopener">Nginx w Ubuntu</a>
- <a
  href="https://www.debianadmin.com/howto-install-nginx-webserver-in-debian.html"
  rel="nofollow noreferrer noopener">Nginx w Debianie</a>
- <a href="https://www.php.net/manual/en/install.fpm.php"
  rel="nofollow noreferrer noopener">Instalacja i konfiguracja PHP-FPM</a>
- <a
  href="https://docs.nginx.com/nginx/admin-guide/web-server/compression/"
  rel="nofollow noreferrer noopener">Kompresja i dekompresja</a>
- <a href="https://www.nginx.com/blog/creating-nginx-rewrite-rules/"
  rel="nofollow noreferrer noopener">Tworzenie reguł przepisywania NGINX</a>
- <a href="http://nginx.org/en/docs/http/request_processing.html"
  rel="nofollow noreferrer noopener">Jak Nginx przetwarza żądanie</a>

*Przetłumaczone przez openai.com*