<!--
{
    "source": "https://docs.joomla.org/",
    "title": "Hosting lokalny z XAMPP",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

XAMPP to łatwy w instalacji pakiet zawierający serwer WWW Apache,
PHP, XDEBUG oraz bazę danych MySQL. Umożliwia utworzenie środowiska
potrzebnego do uruchomienia Joomla! na lokalnym komputerze. Najnowsza
wersja XAMPP jest dostępna w witrynie
[Apache Friends](https://www.apachefriends.org/index.html). Pliki do pobrania
są dostępne dla systemów Linux, Windows i Mac OS X. Pobierz pakiet
dla swojej platformy.

*Ważna uwaga dotycząca XAMPP i Skype'a:* Apache i Skype używają
portu 80 jako alternatywnego portu dla połączeń przychodzących. Jeśli używasz
Skype'a, przejdź do panelu Narzędzia-Opcje-Zaawansowane-Połączenie i odznacz
opcję *Używaj portów 80 i 443 jako alternatywnych dla połączeń przychodzących*.
Jeśli Apache uruchamia się jako usługa, zajmie port 80 przed uruchomieniem Skype'a
i nie wystąpi żaden problem. Dla bezpieczeństwa wyłącz jednak tę opcję w Skype'ie.

## Instalacja

Instalacja na dowolnej platformie jest bardzo prosta — użyj instalatora. Nie istnieje
właściwa instrukcja ani podręcznik dotyczący XAMPP. Dokumentacja ma postać często
zadawanych pytań (FAQ), do których odsyłacze znajdują się na stronie pobierania.

### Instalacja w systemie Windows

W systemie Windows zaleca się zainstalowanie XAMPP w katalogu „c:\xampp” (a nie w
„c:\program files”). Jeśli tak zrobisz, Joomla! (oraz foldery wszystkich innych
lokalnych witryn) będzie znajdować się w folderze „c:\xampp\htdocs”. (Zgodnie z
konwencją cała zawartość witryn znajduje się w folderze „htdocs”.)

Jeśli masz wiele serwerów HTTP (takich jak IIS), możesz zmienić port nasłuchiwania
XAMPP. W pliku \apache\conf\httpd.conf zmodyfikuj wiersz Listen 80 na
Listen \[portnumber\] (np. „Listen 8080”).

<div class="alert alert-info">

### Samouczek Joomla Community Magazine

Szczegółowy samouczek dotyczący instalacji XAMPP w systemie Windows, wraz z
Joomla 4 Beta, Joomla Patch Testerem i Gitem, znajdziesz w tym [artykule Joomla Community Magazine](https://magazine.joomla.org/all-issues/june-2020/github-installing-git).
</div>

Aby zainstalować XDebug: [XAMPP - konfiguracja XDebug dla PHP 8](https://odan.github.io/2020/12/03/xampp-xdebug-setup-php8.html)

### Instalacja w systemie Linux

#### Instalacja XAMPP

Na stronie pobierania dostępny jest instalator xampp-linux-x64-8.2.12-0-installer.run,
gdzie 8.2.12 to najnowsza wersja. Uruchom plik instalatora, aby zainstalować Apache2,
MySQL i PHP.

Po instalacji użyj następujących poleceń, aby uruchamiać i zatrzymywać usługi:
```sh
    sudo /opt/lampp/lampp start
    sudo /opt/lampp/lampp stop
```

#### Testowanie lokalnego serwera XAMPP

Otwórz przeglądarkę i przejdź do adresu

    http://localhost

Plik index.php przekieruje Cię do

    http://localhost/xampp

Znajdziesz tam instrukcje dotyczące zmiany domyślnych
nazw użytkowników i haseł. Na komputerze, który nie udostępnia plików w Internecie
ani w sieci LAN, zmiana wartości domyślnych jest kwestią osobistej decyzji.

#### Pobieranie Joomla

* Pobierz najnowszy plik zip instalacyjny Joomla
* Rozpakuj go na dysku twardym
* Połącz się z localhost za pomocą klienta FTP Domyślne
* Utwórz folder dla Joomla na serwerze localhost
* Prześlij przez FTP rozpakowane pliki instalacyjne Joomla do nowo utworzonego folderu Joomla.

##### Ważne:

- Instalacja XAMPP ustawia prawidłowego właściciela plików i uprawnienia.
- Użycie **polecenia CHOWN** **spowoduje problemy z właścicielem plików w XAMPP**.
- **Używanie programu Nautilus** do modyfikowania folderów/plików na localhost
  **spowoduje problemy z właścicielem plików w XAMPP**.

#### Informacje o bazie danych

- Host: localhost
- Domyślna nazwa bazy danych: test
- Domyślny użytkownik bazy danych: root
- Domyślne hasło: **brak** domyślnego hasła.
- Hasło administratora: wybierz samodzielnie.

Początkującym użytkownikom zaleca się zainstalowanie przykładowych danych.

Po instalacji usuń katalog instalacyjny i przejdź w przeglądarce do adresu:
`http://localhost/yournewjoomlafolder` lub
`http://localhost/yournewjoomlafolder/administrator`.

#### Tworzenie odsyłacza w menu Ubuntu

##### Tworzenie interfejsu graficznego XAMPP połączonego z menu Ubuntu

Otwórz terminal i wpisz

    sudo nano /usr/share/applications/xampp-control-panel.desktop

Następnie skopiuj poniższą zawartość do edytora nano i zapisz plik.

    [Desktop Entry]
    Encoding=UTF-8
    Name=XAMPP Control Panel
    Comment=Start and Stop XAMPP
    Exec=gksudo "python /opt/lampp/share/xampp-control-panel/xampp-control-panel.py"
    Icon=/usr/share/icons/Tango/scalable/devices/network-wired.svg
    Terminal=false
    Type=Application
    Categories=GNOME;Application;Network;
    StartupNotify=true

Jeśli panel sterowania nie uruchomi się, spróbuj uruchomić polecenie Exec
bezpośrednio w terminalu:

    gksudo "python /opt/lampp/share/xampp-control-panel/xampp-control-panel.py"

Jeśli otrzymasz błąd:

    Error importing pygtk2 and pygtk2-libglade

Zainstaluj brakujące biblioteki:

    sudo apt-get install python-glade2

#### Debuger PHP XDebug

Pakiet XAMPP dla systemu Linux nie zawiera debugera PHP XDebug.
Aby zainstalować XDebug w systemie Debian lub Ubuntu:

- Zainstaluj pakiet *build-essential*:

    sudo apt-get update
    sudo apt-get install build-essential
    sudo apt-get install autoconf

- Pobierz [pakiet deweloperski](http://www.apachefriends.org/en/xampp-linux.html)
dla używanej wersji XAMPP i wypakuj go do istniejącej instalacji:

    sudo tar xvfz xampp-linux-devel-1.7.7.tar.gz -C /opt

- Zbuduj XDebug:

    wget http://xdebug.org/files/xdebug-2.1.3.tgz
    tar xzf xdebug-2.1.3.tgz
    cd xdebug-2.1.3/
    /opt/lampp/bin/phpize

Po wykonaniu tych czynności w konsoli pojawi się następujący wynik…

    Configuring for:
    PHP Api Version:         20090626
    Zend Module Api No:      20090626
    Zend Extension Api No:   20090626

    ./configure --with-php-config=/opt/lampp/bin/php-config
    make
    sudo make install

Następnie wynik będzie wyglądał tak — sprawdź określony katalog.

    Installing shared extensions:     /opt/lampp/lib/php/extensions/no-debug-non-zts-20090626/

Utwórz folder w folderze tymczasowym, w którym będą przechowywane dane
generowane przez XDebug:

    sudo mkdir /opt/lampp/tmp/xdebug
    sudo chmod a+rwx -R /opt/lampp/tmp/xdebug

Alternatywne sposoby instalacji:

Zainstaluj za pomocą biblioteki rozszerzeń PHP (PECL) dołączonej do
xampp:

    sudo /opt/lampp/bin/pecl install xdebug

W systemie Ubuntu/Debian możesz zainstalować za pomocą:

    apt-get install php5-xdebug

(ostrzeżenie: spowoduje to również zainstalowanie Apache i PHP z repozytoriów apt).

##### Ostrzeżenie dla użytkowników systemów 64-bitowych

Podczas kompilowania XDebug lub instalowania go za pomocą apt-get
podczas (ponownego) uruchamiania xampp pojawi się błąd:

    /opt/lampp/lib/php/extensions/no-debug-non-zts-20090626/xdebug.so: wrong ELF class: ELFCLASS64

Dzieje się tak, ponieważ xampp działa w wersji 32-bitowej, a XDebug jest
w wersji 64-bitowej. Aby rozwiązać ten problem, utwórz plik xdebug.so na
komputerze 32-bitowym albo pobierz go z:

    http://code.activestate.com/komodo/remotedebugging/

Pobierz plik: „PHP Remote Debugging Client” dla „Linux (x86)”
Wypakuj zawartość pliku na komputerze — to skompresowane archiwum
zawiera kilka folderów z numerami wersji, np.: 4.4, 5.0, 5.1 … 5.3
i tak dalej. Przejdź do folderu z najwyższym numerem wersji lub do tego,
który działa w Twoim przypadku, a następnie ręcznie skopiuj plik
„xdebug.so” do następującej lokalizacji, zastępując istniejący plik, jeśli
jest to konieczne:

    /opt/lampp/lib/php/extensions/no-debug-non-zts-20090626/

Pamiętaj, że ta lokalizacja może być inna na Twoim komputerze.

### Instalacja w systemie Mac OS X

System Mac OS X zawiera serwer Apache dostępny od razu po instalacji, ale
większość programistów woli korzystać ze zintegrowanych narzędzi i
możliwości konfiguracji oferowanych przez XAMPP.

Podobnie jak w przypadku większości programów na komputerach Mac,
instalacja jest bardzo prosta. Odwiedź witrynę [Apache Friends](https://www.apachefriends.org/)
i pobierz instalator (xampp-osx-8.2.4-0-installer.dmg). Kliknij dwukrotnie
pobrany instalator, aby rozpocząć proces instalacji.

Aby uruchomić serwer, otwórz aplikację „XAMPP Control.app” i naciśnij
przycisk uruchamiania znajdujący się obok Apache.

#### Drobne problemy

Na tym etapie wielu użytkowników komputerów Mac ma pewne trudności
podczas próby skonfigurowania kolejnej instancji Apache na swoim
komputerze. Jeśli nie możesz uruchomić Apache w XAMPP, masz dwie możliwości:
**Możesz zmienić port nasłuchiwania XAMPP.** W pliku
\Applications\XAMPP\xamppfiles\etc\httpd.conf zmodyfikuj wiersz
„Listen 80” na Listen \[portNumber\]. Na przykład:

    Listen 8080

**Możesz zmienić port nasłuchiwania preinstalowanego serwera Apache.**
W Finderze przejdź do „/etc” (CMD+SHIFT+G); stamtąd będzie można
poruszać się po normalnie ukrytych plikach Apache. Znajdź folder
o nazwie Apache2 i edytuj plik „http.conf”. Zmodyfikuj wiersz
„Listen 80” na Listen \[portNumber\]. Na przykład:

    Listen 8080

*Uwaga: Jeśli zdecydujesz się zmienić port preinstalowanego serwera Apache,
może być konieczne ponowne uruchomienie komputera, aby zmiany zaczęły
obowiązywać. Aby zmodyfikować te pliki, musisz również uwierzytelnić się
jako administrator.*

### Testowanie instalacji XAMPP

Po zainstalowaniu XAMPP i uruchomieniu usługi Apache za pomocą narzędzia
XAMPP Control Panel możesz ją przetestować, otwierając przeglądarkę i
przechodząc do adresu `http://localhost`. Powinien pojawić się ekran
powitalny XAMPP podobny do przedstawionego poniżej.

![Strona startowa xampp](../../../en/images/hosting-local/local-hosting-with-xampp/01-local-hosting-xampp.png)

Wybierz w górnym menu odnośnik `phpinfo()`. Spowoduje to wyświetlenie
długiego ekranu z informacjami o konfiguracji PHP, jak pokazano poniżej.

![Strona z informacjami o wersji php xampp](../../../en/images/hosting-local/local-hosting-with-xampp/02-local-hosting-xampp-php.png)

W tym momencie XAMPP jest pomyślnie zainstalowany. Zwróć uwagę na pozycję
*Loaded Configuration File*. W następnej sekcji będziemy edytować ten plik,
aby skonfigurować XDebug.

*Przetłumaczone przez openai.com*

