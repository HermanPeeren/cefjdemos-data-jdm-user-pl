<!--
{
    "source": "https://docs.joomla.org/Setting_up_Apache,_PHP_and_MySQL_manually",
    "title": "R\u0119czna konfiguracja Apache, PHP i MySQL",
    "description": " ",
    "author": ""
}
-->

## Przegląd

Poniżej przedstawiono krótki przegląd czynności potrzebnych do skonfigurowania
Apache, PHP i MySQL w środowisku Windows, a także odwołania do różnych
powiązanych narzędzi służących do obsługi większości zadań związanych z Joomla!.

Aby instrukcja była jasna i zwięzła, przyjmujemy, że wszędzie tam, gdzie
nie podajemy wyraźnych instrukcji, zostaną zastosowane domyślne ścieżki
konfiguracji bez ich modyfikowania.

### Ostrzeżenie

Jeśli na komputerze są już zainstalowane gotowe pakiety AMP:

- Powrót do pakietu AMP będzie trudny. Różne instalacje, które wykonamy
  poniżej, nadpiszą wartości w rejestrze i wprowadzą ogólne zmiany w
  środowisku. (Dotyczy to co najmniej środowiska PC/Windows).
- Jeśli konieczne jest zachowanie jakiejkolwiek konfiguracji (Apache, MySQL
  lub PHP) albo danych (istniejących witryn i powiązanych baz danych), przed
  podjęciem prób wykonania tych instrukcji należy utworzyć odpowiednie kopie
  zapasowe.

(wymaga rozszerzenia o konkretne wskazówki dotyczące sposobu wykonania
powyższych czynności...)

## Konfiguracja MySQL

1.  Pobierz odpowiedni <a href="https://dev.mysql.com/downloads/mysql/"
    rel="nofollow noreferrer noopener">instalator MySQL</a> dla swojej platformy.
2.  Rozpocznij instalację i wybierz niestandardową ścieżkę instalacji.
3.  Przejdź przez cały proces instalacji i kliknij przycisk Zakończ.
4.  Zostanie wyświetlony *Kreator konfiguracji instancji
    MySQL*.
    1.  Upewnij się, że wybrano opcję *Konfiguracja standardowa*,
        a następnie kliknij przycisk Dalej.
    2.  Jeśli MySQL jest już zainstalowany, może zostać wyświetlony komunikat
        *Usługa systemu Windows o nazwie MySQL już istnieje. Odinstaluj
        poprawnie tę usługę lub wybierz inną nazwę dla nowej usługi.* W takim
        przypadku wybierz alternatywną nazwę usługi.
    3.  W następnym oknie zaznacz opcję *Uwzględnij katalog Bin w zmiennej
        PATH systemu Windows*. Dzięki temu będzie można uzyskać dostęp do
        różnych narzędzi MySQL z poziomu wiersza poleceń.
    4.  W następnym oknie będzie można utworzyć hasło dla użytkownika root
        MySQL, czyli użytkownika o najwyższym poziomie dostępu do serwera.
    5.  W ostatnim oknie wszystkie skonfigurowane dotychczas zmiany zostaną
        zapisane po naciśnięciu przycisku *Wykonaj*, a usługa systemu Windows
        dla tej instancji zostanie uruchomiona.

### Uwagi

1.  Aby instrukcja była możliwie jak najbardziej przystępna, pominięto szereg
    scenariuszy konfiguracji instancji MySQL, takich jak możliwość przeniesienia
    plików bazy danych.
2.  MySQL jest domyślnie instalowany w trybie STRICT, co może powodować
    występowanie błędów podczas korzystania z rozszerzeń lub aplikacji, które
    nie uwzględniają tego trybu.

### Zasoby MySQL

- <a href="https://www.heidisql.com/" class="external text"
   rel="nofollow noreferrer noopener">HeidiSQL</a> Łatwy w obsłudze i
  rozszerzalny, rozwijany bez przerwy, pełny zamiennik phpMyAdmin.
- <a href="https://dev.mysql.com/downloads/workbench/"
  class="external text"
  rel="nofollow noreferrer noopener">MySQL Workbench</a> Różne narzędzia,
  wśród których przydatny jest Administrator pomagający konfigurować
  instancję MySQL. Wymaga
  <a href="https://dotnet.microsoft.com/en-us/" class="external text"
   rel="nofollow noreferrer noopener">.NET Framework</a>.
- <a href="https://www.phpmyadmin.net/" class="external text"
   rel="nofollow noreferrer noopener">phpMyAdmin</a> Potężny internetowy
  klient MySQL do zarządzania wszystkim, co dotyczy MySQL.
- <a href="https://dev.mysql.com/doc/" class="external text"
   rel="nofollow noreferrer noopener">dokumentacja
  MySQL</a>

## Konfiguracja Apache

1.  <a href="https://httpd.apache.org/download.cgi" class="external text"
     rel="nofollow noreferrer noopener">Pobierz wybrany
    instalator</a>.
2.  Uruchom kreatora instalacji i przechodź przez kolejne kroki, aż
    dotrzesz do okna Server Information. W odpowiednich polach podaj
    poniższe wartości, zachowując podaną kolejność, chyba że masz
    szczególne wymagania dotyczące konfiguracji serwera WWW:
    1.  localhost,
    2.  localhost oraz
    3.  admin@localhost
3.  Przejdź przez kolejne kroki kreatora, który zainstaluje i uruchomi
    serwer WWW Apache jako usługę systemu Windows.
4.  Na pasku stanu systemu Windows zobaczysz teraz różowe pióro z
    zielonym przyciskiem odtwarzania, wskazujące, że Apache działa.
    Wpisz w przeglądarce adres
    <a href="http://localhost/"
    rel="nofollow noreferrer noopener">http://localhost/</a>, a
    powinna wyświetlić się strona informująca, że wszystko działa.
5.  Przejdźmy teraz do lokalizacji, w której zainstalowano Apache,
    zazwyczaj jest to *C:\Program Files\Apache Software
    Foundation\Apache2.2*, i przejrzyjmy różne katalogi:
    1.  *bin* — zawiera różne pliki binarne, z których niektóre
        wymieniono poniżej. Aby uzyskać dostęp do tych aplikacji, z
        których większość obsługuje się za pomocą wiersza poleceń,
        musimy dodać ścieżkę do katalogu *bin* do globalnej zmiennej
        PATH. W tym celu kliknij prawym przyciskiem myszy ikonę Mój
        komputer \> Właściwości \> Zaawansowane \> Zmienne
        środowiskowe, a na liście Zmienne systemowe znajdź i wybierz
        zmienną PATH, kliknij Edytuj i dodaj średnik na końcu, jeśli
        jeszcze go tam nie ma, a następnie bezwzględną ścieżkę do
        katalogu bin. Zamknij okno Właściwości systemu, zatwierdzając
        zmiany.
        1.  *httpd.exe* — sam serwer WWW Apache, który podczas obsługi
            tylu jednoczesnych żądań klientów, ile wymaga dyrektywa
            MaxClients, jest uruchamiany w postaci wielu procesów
            potomnych;
        2.  *ab.exe* — narzędzie do testów wydajności dołączone do
            Apache, umożliwiające sprawdzenie, jak dobrze aplikacja może
            działać w jednostce czasu
    2.  *conf* — folder zawierający różne pliki konfiguracyjne, z
        których w naszym przypadku najbardziej interesujące są:
        1.  *httpd.conf* — w tym pliku znajduje się większość dyrektyw
            serwera; dla ułatwienia dostępu należy skojarzyć typ plików
            *.conf* z wygodnym w użyciu edytorem, czyli czymkolwiek
            innym niż domyślny Notatnik.
        2.  *extra\httpd-vhosts.conf* — zawiera dyrektywy umożliwiające
            używanie lokalnego serwera jako hosta wirtualnego, czyli
            uruchamianie kilku serwerów na komputerze. Jednym z
            zastosowań jest sytuacja, w której podczas tworzenia
            aplikacji chcesz odwzorować rzeczywistą domenę, nad którą
            pracujesz, na jej lokalną kopię. Możesz to zrobić,
            wprowadzając niewielkie zmiany w tym pliku. Omówimy to
            dokładniej poniżej.
    3.  *htdocs* — domyślny katalog główny serwera WWW; jest to miejsce,
        na które wskazuje adres
        <a href="http://localhost/"
        rel="nofollow noreferrer noopener">http://localhost/</a>, czyli
        o ile nie zmienisz tej konfiguracji w opisanym powyżej pliku
        *httpd.conf*.
    4.  *logs* — dzienniki dostępu i błędów, przydatne podczas
        rozwiązywania różnych problemów związanych z serwerem, a nawet
        aplikacją

### Zasoby Apache

- <a href="https://httpd.apache.org/docs/current/" class="external text"
   rel="nofollow noreferrer noopener">Dokumentacja referencyjna
   Apache</a>

## Konfiguracja PHP

1.  <a href="https://windows.php.net/download/" class="external text"
     rel="nofollow noreferrer noopener">Pobierz PHP</a>
    i wybierz zazwyczaj VC6 x86 Thread Safe w formacie ZIP. Poszczególne
    opcje dotyczą sposobu kompilacji kodu źródłowego PHP do postaci
    binarnej i prawdopodobnie nie musisz się nimi teraz przejmować.
2.  Utwórz folder o nazwie PHP w katalogu C:\Program Files\\ (lub w
    innym miejscu, w którym znajduje się katalog programów).
3.  Znajdź pobrany plik ZIP, przenieś go do nowo utworzonego folderu i
    rozpakuj bezpośrednio do tego folderu.
4.  Dodajmy teraz ścieżkę PHP do globalnej zmiennej PATH, postępując
    zgodnie z powyższą instrukcją.

### Konfigurowanie PHP

Konfiguracja sprowadza się do edycji pliku *php.ini*. Przykładowy plik
dla różnych scenariuszy znajduje się już w folderze PHP. Zmieńmy nazwę
*php.ini-development* na *php.ini* i otwórzmy go w ulubionym edytorze
tekstu. Typowe wartości do dostosowania są następujące, a wszystkie te
zmienne są szczegółowo opisane w pliku *php.ini*. (Należy pamiętać, że
jest to ustawienie obowiązujące dla całego serwera i dotyczące wszystkich
projektów.):

- *max_execution_time* - gdy masz skrypty, których wykonywanie trwa zbyt długo,
  a serwer zwraca różne nieoczekiwane wyniki, które — jak sądzisz — wynikają
  z niemożności przeprowadzenia całego procesu
- *memory_limit*
- *error_reporting*
- *display_errors*
- *log_errors* - zmienna, na którą należy zwrócić uwagę w środowiskach
  produkcyjnych
- *upload_tmp_dir*
- *upload_max_filesize*
- *extension_dir' - aby uniknąć komplikacji, wskażemy katalog, w którym znajdują się
  poniższe rozszerzenia, usuwając komentarz przy tej zmiennej i przypisując
  jej bezwzględną ścieżkę do folderu. Pełny wiersz powinien wyglądać
  następująco*
    extension_dir = "C:\Program Files\PHP\ext"

- Sekcja rozszerzeń dynamicznych zawiera różne dodatkowe moduły, które
  chcesz załadować, a zakomentowane wpisy dotyczą tych, które są
  dostarczane wraz z PHP i znajdują się w katalogu *ext* w folderze PHP.
  Jeśli chcesz aktywować dowolne z nich, po prostu usuń oznaczenie komentarza,
  tak jak należy to zrobić w przypadku następujących rozszerzeń:
  - php_curl.dll
  - php_gd2.dll
  - php_mbstring.dll
  - php_mysql.dll
  - php_mysqli.dll
  - php_pdo.dll
  - php_pdo_mysql.dll
  - php_xsl.dll
- session.save_path

### Konfigurowanie Apache do współpracy z PHP

Teraz, gdy skonfigurowaliśmy PHP tak, aby działało zgodnie z naszymi
oczekiwaniami, przejdźmy do Apache i zróbmy to samo.

- Otwórz plik *httpd.conf* i w sekcji „Dynamic Shared Object (DSO) Support”
  dodaj następujące dyrektywy. (Jeśli umieściłeś folder PHP w innym miejscu,
  odpowiednio zmień poniżej ścieżkę do pliku php5apache2_2.dll.):
    LoadModule php5_module "C:/Program Files/PHP/php5apache2_2.dll"
    AddType application/x-httpd-php .php

- W dyrektywie DirectoryIndex dodaj *index.php* i *index.htm* jako możliwe
  pliki do wyświetlenia po zażądaniu katalogu, jak pokazano poniżej:
    DirectoryIndex index.html index.htm index.php

- Na końcu pliku dodaj następujący wiersz, który wskaże lokalizację pliku
  *php.ini*
    PHPIniDir "C:/Program Files/PHP"

### Ponowne uruchamianie i testowanie PHP

Po wprowadzeniu dowolnej zmiany w pliku *php.ini*, *httpd.conf* lub
innych plikach konfiguracyjnych należy ponownie uruchomić Apache, aby
zobaczyć efekt zmian. Uruchommy więc ponownie Apache za pomocą narzędzia
Apache Monitor, które można znaleźć na pasku stanu systemu Windows. Miejmy
nadzieję, że nie pojawią się żadne okna dialogowe, a Apache Monitor będzie
nadal działać, wskazując zielony stan.

Teraz sprawdzimy, czy PHP działa. Przejdź do katalogu głównego dokumentów
serwera WWW (w przypadku domyślnej instalacji jest to *C:\Program Files\Apache Software
Foundation\Apache2.2\htdocs*) i dodaj plik o nazwie *phpinfo.php* z
następującą zawartością:

Spowoduje to wyświetlenie strony zawierającej informacje o konfiguracji PHP
oraz o różnych modułach/rozszerzeniach, które są obecnie załadowane. Wpisz
w przeglądarce adres
<a href="http://localhost/phpinfo.php"

rel="nofollow noreferrer noopener">http://localhost/phpinfo.php</a>.

### Instalowanie i konfigurowanie *xdebug*

1.  Wpisz w przeglądarce adres
    <a href="https://xdebug.org/wizard" class="external text"
     rel="nofollow noreferrer noopener">Kreator instalacji Xdebug</a>. Ta strona
    pomoże Ci znaleźć odpowiednią wersję Xdebug.
2.  Skopiuj całą zawartość strony *phpinfo*, którą wcześniej uruchomiliśmy,
    wklej ją do pola tekstowego i postępuj zgodnie z podanymi instrukcjami,
    aby przeprowadzić instalację.

### Zasoby XDebug

- <a href="https://www.php.net/docs.php" class="external text"
   rel="nofollow noreferrer noopener">Podręcznik PHP</a>
  Doskonała i aktualna dokumentacja zawierająca wartościowe dodatkowe
  komentarze użytkowników. Dostępne są wersje do pobrania.
- 
  <a href="https://xdebug.org/docs/" class="external text"
  rel="nofollow noreferrer noopener">Dokumentacja Xdebug 3</a>

*Przetłumaczone przez openai.com*