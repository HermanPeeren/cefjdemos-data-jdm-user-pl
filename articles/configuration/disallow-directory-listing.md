<!--
{
    "source": "https://docs.joomla.org/How_do_you_block_directory_scans_using_htaccess%3F",
    "title": "Wy\u0142\u0105cz wy\u015bwietlanie zawarto\u015bci katalog\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Tło

Domyślnie na serwerze internetowym Apache katalog, który nie zawiera pliku
indeksu zdefiniowanego w konfiguracji (index.html lub index.php), wyświetli
listę wszystkich plików i podkatalogów znajdujących się w tym katalogu. Może to
być przydatne na osobistym serwerze testowym, ale na działającym serwerze
produkcyjnym stanowi poważne zagrożenie bezpieczeństwa.

W przeszłości powszechną praktyką było umieszczanie pustego pliku index.html we
wszystkich katalogach Joomla, aby zapobiec pojawieniu się tego problemu na
nieprawidłowo skonfigurowanych serwerach. Obecnie nie jest to już konieczne.
Oczekuje się prawidłowej konfiguracji serwera — w plikach konfiguracyjnych
serwera lub w poszczególnych plikach .htaccess. Preferowane jest pierwsze
rozwiązanie, ponieważ ma zastosowanie do wszystkich witryn na serwerze.

Jednak witryny w środowisku hostingu współdzielonego mogą wymagać, aby każda
witryna modyfikowała konfigurację serwera za pomocą plików .htaccess. Serwer
musi być skonfigurowany z ustawieniem
„AllowOverride Options” lub „AllowOverride All”, aby włączyć nadpisywanie
ustawień w plikach .htaccess.

## Korzystanie z pliku .htaccess

Dostarczony z Joomla plik htaccess.txt może być używany na serwerach Apache po
zmianie jego nazwy lub skopiowaniu go do pliku .htaccess. Zawiera on wiele
ustawień chroniących witryny Joomla przed atakami hakerów. Wśród nich znajdują
się następujące ustawienia zapobiegające wyświetlaniu zawartości katalogów:

```
Options -Indexes

## No directory listings
<IfModule mod_autoindex.c>
    IndexIgnore *
</IfModule>
```

## Testowanie witryny

Jednym ze sposobów przetestowania witryny jest wpisanie adresu URL folderu z
obrazami w pasku adresu przeglądarki: `https://yourdomain.com/images/`. Ponieważ
folder z obrazami zazwyczaj nie zawiera pliku index.html ani index.php, powinna
wyświetlić się całkowicie pusta strona. Jeśli zobaczysz listę wszystkich plików
i folderów, oznacza to, że nie zapobiegasz skanowaniu katalogów w żadnej części
swojej witryny. Napraw to!

*Przetłumaczone przez openai.com*