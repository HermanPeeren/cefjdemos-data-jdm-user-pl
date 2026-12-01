<!--
{
    "source": "https://docs.joomla.org/Adding_www_to_a_url",
    "title": "Dodawanie www do adresu URL",
    "description": " ",
    "author": ""
}
-->

## Wyrażenia regularne Apache .htaccess

Aby zastosować proste rozwiązanie, dodaj poniższy kod do pliku `.htaccess`:

```bash
    RewriteEngine On
    RewriteCond %{HTTP_HOST} !^(www\.example\.com)?$ [NC]
    RewriteRule (.*) https://www.example.com/$1 [R=301,L]
```

W tym przypadku adres URL w postaci `https://example.com/index.php?item=1` zostanie
przekierowany do `https://www.example.com/index.php?item=1`.

W powyższym przykładzie:

* `RewriteCond` definiuje warunek testowy.
* `%{HTTP_HOST}` używa zmiennej hosta z żądania (example.com).
* `!` oznacza NIE, a `^` oznacza POCZĄTEK — czyli adres nie zaczyna się od www.example.com
* `(` i `)` przechwytują wszystko, co znajduje się między nawiasami, do użycia jako odwołanie wsteczne.
* `\` zamienia następny znak z kontrolnego na rzeczywisty znak
* `.` zwykle oznacza dowolny znak, ale poprzedzona przez \ oznacza kropkę.
* `?` sprawia, że dopasowanie jest opcjonalne
* `$` oznacza KONIEC (opcjonalnego dopasowania).
* `[NC]` oznacza No Case, czyli nieuwzględnianie wielkości liter.
* `RewriteRule` jest poprawna, jeśli adres URL nie zaczyna się od www.
* `(.*)` to wzorzec — w tym przypadku pojedynczy znak powtórzony 0 lub więcej
    razy, oznaczający część ścieżki adresu URL. Jest przechwytywany jako $1.
* `https://www.example.com/` to zamiennik części adresu URL zawierającej hosta.
* `$1` to przechwycona ścieżka.
* `[]` zawiera flagi — instrukcje określające, co należy zrobić.
* `R=301` to instrukcja nakazująca wysłanie nagłówka Moved Permanently.
* `L` oznacza Last in set — ponieważ znaleziono dopasowanie, należy zignorować wszystkie kolejne reguły.

Bardziej kompletne rozwiązanie, które jednocześnie naprawia kilka innych
problemów związanych z kanonizacją:

    RewriteEngine On
    #
    RewriteCond %{THE_REQUEST} ^[A-Z]{3,9}\ /([^/]+/)*index\.html?\ HTTP/
    RewriteRule ^(([^/]+/)*)index\.html?$ http://www.example.com/$1 [R=301,L]
    #
    RewriteCond %{THE_REQUEST} !^POST
    RewriteCond %{THE_REQUEST} ^[A-Z]{3,9}\ /([^/]+/)*index\.php\ HTTP/
    RewriteCond %{SERVER_PORT}>s ^(443>(s)|[0-9]+>s)$
    RewriteRule ^(([^/]+/)*)index\.php$ http%2://www.example.com/$1 [R=301,L]
    #
    RewriteCond %{HTTP_HOST} !^(www\.example\.com)?$
    RewriteRule (.*) http://www.example.com/$1 [R=301,L]

Jeśli chcesz zrozumieć, co to wszystko oznacza, możesz przeczytać
następujące artykuły:

* [Wprowadzenie do Apache mod_rewrite](https://httpd.apache.org/docs/2.4/rewrite/intro.html)
* [Wprowadzenie do przekierowań .htaccess](https://www.danielmorell.com/guides/htaccess-seo/redirects/introduction-to-redirects)

*Przetłumaczone przez openai.com*