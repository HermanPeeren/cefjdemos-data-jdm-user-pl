<!--
{
    "source": "https://docs.joomla.org/Enabling_Search_Engine_Friendly_(SEF)_URLs_on_Apache",
    "title": "Adresy URL SEF w Apache",
    "description": " ",
    "author": ""
}
-->

## Sprawdzanie, czy plik .htaccess jest włączony

Sprawdź, czy konfiguracja Apache zezwala na nadpisywanie ustawień za pomocą pliku .htaccess. Musisz
upewnić się, że nadpisywanie jest włączone, w przeciwnym razie plik .htaccess w głównym
katalogu Joomla! zostanie zignorowany lub spowoduje błąd. W sekcji pliku konfiguracji
wirtualnego hosta lub w głównym pliku konfiguracji (`httpd.conf`)
musisz mieć coś podobnego do poniższego przykładu,
włączającego nadpisywanie:

```bash
<Directory "/home/user/public_html">
  AllowOverride All
</Directory>

<Directory "/path/to/htdocs">
  AllowOverride All Options=[an option],[an option],...
</Directory>
```

Istnieją inne sposoby sprawdzenia, czy plik `.htaccess` jest włączony, jeśli nie masz
dostępu do plików konfiguracyjnych witryny. Więcej informacji znajdziesz w
[poradniku dotyczącym pliku .htaccess](http://httpd.apache.org/docs/current/howto/htaccess.html) 
na stronie internetowej *Apache Software Foundation*.

## Instrukcja krok po kroku

Poniżej znajdują się instrukcje krok po kroku. Postępuj zgodnie z nimi w kolejności,
w której zostały przedstawione. Jeśli któryś krok zakończy się niepowodzeniem, **nie** przechodź
dalej, dopóki problem nie zostanie rozwiązany.

1.  Zmień nazwę pliku `htaccess.txt` w folderze głównym Joomla! na `.htaccess`.
2.  *Ten krok może nie być konieczny.* Otwórz plik `.htaccess` w edytorze tekstu.
    Usuń komentarz z `RewriteBase /` (usuń pierwszy znak, \#). Jeśli
    Joomla jest zainstalowana we własnym folderze, wpisz nazwę folderu Joomla
    po ukośniku. Na przykład: `RewriteBase /yourjoomlafolder`.
3.  Zaloguj się do zaplecza i otwórz konfigurację globalną.
4.  Włącz opcję **Używaj mod_rewrite Apache / przepisywania adresów URL**
    i *zapisz*. Ta opcja wykorzystuje funkcję Apache *mod_rewrite*,
    aby usunąć część „index.php” z adresu URL.

    Sprawdź, czy witryna działa prawidłowo. Adresy URL powinny teraz wyglądać tak:

        `http://www.example.com/the-­news/1­-latest-­news/1-­welcome-­to­-joomla`

    Jeśli ta opcja powoduje błędy, zapoznaj się z artykułem
    [Jak sprawdzić, czy mod rewrite jest włączony na serwerze](https://docs.joomla.org/How_to_check_if_mod_rewrite_is_enabled_on_your_server).

    - Jeśli nie jest włączony i masz dostęp do pliku
      `apache/conf/httpd.conf`, otwórz ten plik i sprawdź, czy wiersz
      `LoadModule rewrite_module modules/mod_rewrite.so` nie jest poprzedzony znakiem komentarza.
      W razie potrzeby usuń znak komentarza z tego wiersza i uruchom ponownie
      serwer WWW Apache.
    - Jeśli nie można włączyć *mod_rewrite*, pozostaw tę opcję wyłączoną. Nie ma
      znaczenia, czy pozostawisz zmienioną nazwę pliku `.htaccess`.
5.  *Jeśli uważasz, że jest to konieczne*, włącz opcję **Dodaj przyrostek do adresów URL**
    i *zapisz*. Ta opcja dodaje `.html` na końcu adresów URL. Istnieją
    różne opinie na temat tego, czy jest to konieczne lub nawet przydatne.
    Wydaje się, że wyszukiwarki nie zwracają uwagi na to, czy adresy URL kończą się na `.html`,
    czy nie.
6.  Otwórz menedżera dodatków i włącz dodatek **System - SEF**. Ten
    dodatek dodaje obsługę SEF do odnośników w artykułach Joomla. Działa
    bezpośrednio na kodzie HTML i nie wymaga specjalnego znacznika.

*Przetłumaczone przez openai.com*