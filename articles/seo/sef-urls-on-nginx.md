<!--
{
    "source": "https://docs.joomla.org/Enabling_Search_Engine_Friendly_(SEF)_URLs_on_Nginx",
    "title": "Adresy URL SEF w Nginx",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Przyjazne dla wyszukiwarek (SEF), czytelne dla ludzi lub czyste adresy URL to adresy URL, które mają sens zarówno dla ludzi, jak i wyszukiwarek, ponieważ wyjaśniają ścieżkę do konkretnej strony, do której prowadzą. Joomla! może tworzyć i analizować adresy URL w dowolnym formacie, w tym adresy URL SEF. Nie zależy to od przepisywania adresów URL wykonywanego przez serwer internetowy, więc działa nawet wtedy, gdy Joomla! działa na serwerze innym niż Apache z modułem mod_rewrite. Adresy URL SEF mają określony, stały wzorzec, ale użytkownik może zdefiniować krótki opisowy tekst (alias) dla każdego segmentu adresu URL.

Wewnętrznie lokalna część adresu URL SEF (część występująca po nazwie domeny) jest nazywana trasą. Tworzenie i przetwarzanie adresów URL SEF jest zatem określane jako routing, a odpowiedni kod nazywany jest routerem.

Ten artykuł dotyczy adresów URL SEF w popularnym, otwartoźródłowym serwerze internetowym Nginx.

## Kroki dla serwerów NginX¶

- Dodaj następujący kod do konfiguracji serwera (vhost) w pliku nginx.conf:

```
    # Support Clean (aka Search Engine Friendly) URLs
    location / {
       try_files $uri $uri/ /index.php?$args;
    }
```

- Jeśli powyższe rozwiązanie nie działa, dodaj następujący kod do konfiguracji serwera w pliku nginx.conf: (Działało to z nginx 1.4.6 na Ubuntu.)
```
    server {
      ....
      location / {
      expires 1d;

      # Enable joomla SEF URL's inside Nginx
      try_files $uri $uri/ /index.php?$args;
      }
      ....
    }
```

- Zaloguj się do zaplecza i otwórz konfigurację globalną
- Włącz opcję **Przyjazne adresy URL dla wyszukiwarek** i zapisz ustawienia. Ta opcja konwertuje adresy URL z natywnego formatu Joomla! do formatu SEF. Sprawdź, czy witryna działa poprawnie. Adresy URL powinny teraz wyglądać tak: `http://www.example.com/index.php/the-­news/1-­latest­-news/1­-welcome­-to­-joomla`. Jeśli witryna nie działa poprawnie, zobacz [Dlaczego witryna przestaje poprawnie działać po włączeniu SEF (przyjaznych adresów URL dla wyszukiwarek)?](https://docs.joomla.org/Why_does_your_site_get_messed_up_when_you_turn_on_SEF_(Search_Engine_Friendly_URLs)%3F)
- Włącz opcję **Używaj Apache mod_rewrite / przepisywania adresów URL** i zapisz ustawienia. Ta opcja używa funkcji Apache mod_rewrite w celu usunięcia części *index.php* z adresu URL. Sprawdź, czy witryna działa poprawnie. Adresy URL powinny teraz wyglądać tak: `http://www.example.com/the-­news/1­-latest-­news/1-­welcome-­to­-joomla`. Jeśli ta opcja powoduje błędy, zobacz [Jak sprawdzić, czy mod rewrite jest włączony na serwerze](https://docs.joomla.org/How_to_check_if_mod_rewrite_is_enabled_on_your_server). Jeśli nie jest włączony i masz dostęp do pliku `apache/conf/httpd.conf`, otwórz ten plik i sprawdź, czy wiersz `LoadModule rewrite_module modules/mod_rewrite.so` nie jest zakomentowany. W razie potrzeby usuń znak komentarza z tego wiersza i uruchom ponownie serwer Apache. Jeśli nie można włączyć *mod_rewrite*, pozostaw tę opcję wyłączoną. Nie ma znaczenia, czy pozostawisz zmienioną nazwę pliku `.htaccess`.
- *Jeśli uważasz, że jest to konieczne*, włącz opcję **Dodaj przyrostek do adresów URL** i *zapisz ustawienia*. Ta opcja dodaje `.html` na końcu adresów URL. Istnieją różne opinie na temat tego, czy jest to konieczne, a nawet przydatne. Wydaje się, że wyszukiwarki nie zwracają uwagi na to, czy adresy URL kończą się na `.html`, czy nie.
- Otwórz menedżera dodatków i włącz dodatek **System - SEF**. Ten dodatek dodaje obsługę SEF do odnośników w artykułach Joomla. Działa bezpośrednio na kodzie HTML i nie wymaga specjalnego znacznika.

*Przetłumaczone przez openai.com*