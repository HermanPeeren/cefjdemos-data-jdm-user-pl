<!--
{
    "source": "https://docs.joomla.org/How_do_you_block_direct_hot_linking_to_image_files_using_htaccess%3F",
    "title": "Blokowanie hotlinkowania obraz\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Definicja

Hotlinkowanie to praktyka umieszczania na jednej stronie internetowej odnośnika do obrazu znajdującego się w artykule na innej stronie internetowej. Może to być bardzo przydatna praktyka. Ta strona korzysta z wielu obrazów, które w rzeczywistości znajdują się na stronie docs.joomla.org. Oszczędza to czas i wysiłek potrzebne do tworzenia zrzutów ekranu, a także przepustowość tej strony. Mogą jednak wystąpić problemy z prawami autorskimi i możesz chcieć uniemożliwić wykorzystywanie obrazów w ten sposób.

Opisana tutaj metoda korzysta z pliku *.htaccess*, który jest funkcją serwera Apache. Inne serwery internetowe mogą udostępniać inne metody zapobiegania hotlinkowaniu.

## Instrukcje

Umieść poniższy kod w pliku *.htaccess* katalogu głównego.
```
<IfModule mod_rewrite.c>
    RewriteEngine on
    RewriteCond %{HTTP_REFERER} !^$
    RewriteCond %{HTTP_REFERER} !^http(s)?://(www\.)?yourdomain.com [NC]
    RewriteCond %{HTTP_REFERER} !^http(s)?://(www\.)?google.com [NC]
    RewriteRule \.(jpg|jpeg|png|gif|webp|svg)$ - [NC,F,L]
</IfModule>
```

### Wyjaśnienie

* Pierwsza dyrektywa RewriteCond zezwala na bezpośrednie żądania przy użyciu adresu URL — bez nagłówka referer.
* Druga dyrektywa RewriteCond zezwala na żądania z własnej domeny. Flaga *\[NC\]* oznacza *No Case*, czyli dopasowywanie zarówno wielkich, jak i małych liter.
* Trzecia dyrektywa RewriteCond zezwala na żądania z Google, dzięki czemu obrazy nadal mogą pojawiać się w wynikach wyszukiwania. Możesz dodać podobne wiersze dla dowolnych innych stron, którym chcesz zezwolić.
* Dyrektywa RewriteRule blokuje żądania plików obrazów ze wszystkich domen, na które wcześniej nie zezwolono. Flaga F nakazuje przeglądarce zwrócić nagłówek Forbidden (403). L oznacza ostatnią regułę.

### Blokowanie hotlinkowania z określonych domen

Aby zatrzymać hotlinkowanie tylko z określonych domen, takich jak *myspace.com*,
*blogspot.com* i *livejournal.com*, jednocześnie zezwalając innym stronom na
hotlinkowanie obrazów, użyj poniższego kodu:

```
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteCond %{HTTP_REFERER} ^http(s)?://(.+\.)?myspace\.com/ [NC,OR]
    RewriteCond %{HTTP_REFERER} ^http(s)?://(.+\.)?blogspot\.com/ [NC,OR]
    RewriteCond %{HTTP_REFERER} ^http(s)?://(.+\.)?livejournal\.com/ [NC]
    RewriteRule \.(jpg|jpeg|png|gif|webp|svg)$ - [NC,F,L]
</IfModule>
```

Możesz dodać dowolną liczbę różnych domen. Każdy wiersz *RewriteCond* z wyjątkiem ostatniego powinien kończyć się flagami *\[NC,OR\]*. *NC* oznacza ignorowanie wielkości liter. *OR* oznacza „Or Next”, czyli dopasowanie tego wiersza **lub** następnego wiersza. Ostatnia dyrektywa *RewriteCond* pomija flagę *OR*, aby zakończyć dopasowywanie po ostatniej dyrektywie *RewriteCond*.

*Przetłumaczone przez openai.com*