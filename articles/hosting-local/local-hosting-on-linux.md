<!--
{
    "source": "https://docs.joomla.org/No_original_yet",
    "title": "Lokalne hostowanie w systemie Linux",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Ten artykuł dotyczy hostowania Joomla na osobistym komputerze z systemem Linux
do celów testowych i programistycznych. Omawiane wersje systemu Linux należą
do rodziny Debian-Ubuntu, a konkretnie Linux Mint. Inne dystrybucje są podobne,
ale mają inną składnię poleceń i inne lokalizacje plików.

Należy zainstalować zestaw pakietów oprogramowania, często określany jako stos
LAMP. Litery odnoszą się do systemów Linux, Apache, MySQL i PHP. Oprogramowanie
można instalować za pomocą graficznego interfejsu użytkownika (GUI) lub
wiersza poleceń w oknie terminala. Są to różne sposoby korzystania z Menedżera
pakietów Synaptic.

## Instalowanie Apache za pomocą GUI

W menu systemowym, oznaczonym logo LM, wybierz Administracja / Menedżer
pakietów Synaptic. Zostanie wyświetlony monit o hasło. Wprowadź hasło logowania,
aby otworzyć GUI. W prawym górnym rogu znajduje się przycisk `Search`. Wybierz
go, wpisz **apache**, a następnie wybierz `Search`. Zaznacz pole wyboru
`apache2`, a na wyskakującej etykiecie wybierz `Mark for Installation`. Kolejne
okno wyskakujące wyświetli listę dodatkowych pakietów wymaganych do obsługi
Apache. Wybierz `Mark`:

![menedżer pakietów Synaptic](../../../en/images/hosting-local/local-hosting-on-linux/01-synaptic-package-manager-gui.png)

Wybierz przycisk `Apply` na górnym pasku narzędzi, a następnie przycisk `Apply`
w oknie dialogowym podsumowania. Apache zostanie zainstalowany i skonfigurowany,
a proces zakończy się wyświetleniem okna dialogowego **Changes Applied**.
Wybierz `Close`.

Możesz potwierdzić, że Apache jest zainstalowany i działa, otwierając
przeglądarkę — w nowej instalacji Linux Mint jest to domyślnie Firefox — i
wpisując **localhost** w pasku adresu URL. Powinna zostać wyświetlona strona
domyślna Ubuntu Apache2:

![strona domyślna Apache](../../../en/images/hosting-local/local-hosting-on-linux/02-apache-default-page.png)

Strona zawiera przydatne informacje o lokalizacjach plików, które później mogą
nie być tak łatwo dostępne, dlatego warto wydrukować tę stronę na papierze lub
zapisać ją jako plik PDF.

## Instalowanie PHP za pomocą CLI

Prawdopodobnie najlepiej zainstalować PHP za pomocą wiersza poleceń. Jednym
z powodów jest to, że w chwili pisania tego tekstu Menedżer pakietów Synaptic
oferuje tylko PHP8.1, chociaż PHP8.2 jest dostępne już od jakiegoś czasu i można
je zainstalować z repozytorium zewnętrznego. Dobry opis tej procedury znajduje
się w tym samouczku, w sekcjach Quickstart
i Detailed.

Najpierw zamknij graficzny interfejs Menedżera pakietów Synaptic, a następnie
otwórz okno terminala i wprowadź poniższe polecenia, jedno po drugim:

```bash
sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt install php8.2 php8.2-cli php8.2-{bz2,curl,mbstring,intl}
sudo apt install php8.2-fpm
sudo a2enconf php8.2-fpm
sudo systemctl reload apache2
```

W przeglądarce sprawdź, czy domyślna strona localhost nadal działa.

## Instalowanie MySQL lub MariaDB

W internecie można znaleźć informacje na temat każdego z tych pakietów baz danych.
MySQL jest tradycyjnym wyborem, ale został przejęty przez firmę Oracle i obecnie
jest mniej popularny. MariaDB to zamiennik Open Source, który można stosować
bezpośrednio, oferujący dodatkowe funkcje. Oba rozwiązania działają z Joomla! 5,
ale przejście z jednego na drugie nie jest łatwe. Tabele trzeba wyeksportować
i zaimportować. Joomla! 5 wymaga określonych minimalnych wersji, które Linux Mint
oferuje za pośrednictwem Menedżera pakietów Synaptic.

Otwórz graficzny interfejs Menedżera pakietów Synaptic i wyszukaj mysql-server lub
mariadb-server. Zaznacz pole wyboru elementu kończącego się na -server. Wybierz
`Mark for Installation`, a następnie `Apply` na górnym pasku narzędzi. Możesz
otworzyć panel szczegółów, aby zobaczyć, co dzieje się podczas instalacji.
Po zakończeniu wybierz `Close`.

Możesz sprawdzić, czy baza danych działa, wpisując `mysql` w wierszu poleceń.
Dotyczy to zarówno MySQL, jak i MariaDB. Powinien zostać wyświetlony komunikat
o błędzie `Access denied`, co jest prawidłowe, ponieważ wskazuje, że instalacja
bazy danych faktycznie działa.

## Instalacja phpMyAdmin

phpMyAdmin to narzędzie GUI do zarządzania bazami danych, którego będziesz potrzebować do tworzenia i zarządzania bazami danych. W graficznym interfejsie Menedżera pakietów Synaptic wyszukaj **phpmyadmin**. Zaznacz jego pole wyboru i wybierz `Mark for Installation`. Po pobraniu pojawi się monit o wybranie `Webserver to reconfigure automatically`. Zaznacz pole wyboru `apache2`, a następnie przycisk `Next`. Na kolejnym ekranie konfiguracji pozostaw zaznaczone pole wyboru `Configure database...` i wybierz `Next`.

Wybierz hasło aplikacji dla użytkownika phpmyadmin. Test: w przeglądarce wpisz localhost/phpmyadmin w pasku adresu URL. Powinien pojawić się ekran logowania phpMyAdmin. Używając nazwy użytkownika phpmyadmin i hasła wprowadzonego podczas instalacji, będzie można się zalogować. Nie będzie jednak można tworzyć żadnych baz danych! Aby rozwiązać ten problem, należy jako root edytować plik konfiguracyjny w oknie terminala:

```bash
sudo nano /etc/phpmyadmin/config.inc.php
```

Znajdź dwa wiersze zawierające // $cfg['Servers'][$i]['AllowNoPassword'] = TRUE;
i usuń początkowe ukośniki, aby je odkomentować. Obydwa!

Następnie zaloguj się do mysql z wiersza poleceń, utwórz nowego użytkownika i nadaj temu użytkownikowi wszystkie uprawnienia:
```bash
sudo mysql
CREATE USER 'admin'@'localhost' IDENTIFIED BY '';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;
exit
```

Następnie wróć do phpMyAdmin i spróbuj zalogować się z nazwą użytkownika **admin** i bez hasła. Powinny być widoczne wszystkie bazy danych oraz powinna być możliwość tworzenia nowych baz danych.

## Priorytet pliku indeksu

Domyślną lokalizacją stron internetowych w Ubuntu/Linux Mint jest /var/www/html. Jeśli wyświetlisz zawartość tego katalogu, zobaczysz, że zawiera on plik index.html z treścią domyślnej strony Ubuntu Apache2. Utwórz w tym katalogu plik o nazwie index.php z następującą zawartością:

```php
<?php echo phpinfo();
```

Odśwież localhost. Nic się nie zmieni! Wpisz **localhost/index.php** w pasku adresu URL, a zobaczysz stronę zawierającą informacje o wersji PHP. To zachowanie jest kontrolowane przez domyślną konfigurację Apache, którą można zmienić, włączając moduł Apache `dir` i edytując jego konfigurację:

```bash
sudo a2enmod dir
sudo nano /etc/apache2/mods-enabled/dir.conf
```

Przenieś index.php na początek listy. Następnie uruchom ponownie Apache:

```bash
sudo systemctl restart apache2
```

Tym razem, używając samego **localhost** w pasku adresu URL, powinieneś zobaczyć zawartość pliku index.php, czyli stronę z informacjami o PHP.

## Wirtualne hosty

W domyślnej instalacji systemu Linux pliki systemowe znajdują się w katalogu głównym (/), a pliki danych użytkownika w katalogu domowym (/home/myusername). Stanowi to potencjalny problem, ponieważ domyślny użytkownik Apache, www-data, może nie mieć odpowiednich uprawnień do tworzenia plików w przestrzeni plików użytkownika. Najlepszym rozwiązaniem jest utworzenie wirtualnych hostów.

Najpierw potrzebny jest moduł, który umożliwia Apache przełączanie użytkownika i grupy odpowiednio dla każdego użytkownika:

```bash
sudo apt-get install libapache2-mpm-itk
sudo a2enmod mpm_itk
```

Następnie utwórz kopię domyślnego pliku konfiguracji witryny i edytuj ją:

```bash
cd /etc/apach2/sites-available
sudo cp 000-default.conf username.localhost.conf
sudo nano username.localhost.conf
```

Domyślny plik konfiguracji witryny zawiera komentarze wyjaśniające jego zawartość. Zostały one pominięte na poniższej ilustracji. Odkomentuj wiersz ServerName i zmień wszystkie wystąpienia `username` na własną nazwę użytkownika.

```xml
<VirtualHost *:80>
        ServerName username.localhost
        ServerAdmin webmaster@localhost
        DocumentRoot /home/username/public_html
        <IfModule mpm_itk_module>
                AssignUserId username username
        </IfModule>
        <Directory /home/username/public_html/ >
                Options Indexes FollowSymLinks
                AllowOverride None
                Require all granted
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Włącz nową witrynę i uruchom ponownie Apache:

```bash
sudo a2ensite username.localhost
sudo systemctl reload apache
```

Dodaj wpis w pliku /etc/hosts, aby dodać wpis dla nowego wirtualnego hosta. W przeciwnym razie przeglądarka będzie szukać go w internecie.

```bash
sudo nano /etc/hosts
```

Po zakończeniu będzie to wyglądać mniej więcej tak:

```bash
127.0.0.1       localhost
127.0.0.1       username.localhost
127.0.1.1       hostname

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

**Hostname:** Jest to nazwa nadana komputerowi podczas instalacji systemu Linux. Wkrótce będzie potrzebna. Możesz ją zmienić, jeśli chcesz — najlepiej jednak najpierw zapoznać się z informacjami na ten temat i dopiero potem to zrobić.

Jeśli wszystko pójdzie pomyślnie, po przejściu do adresu URL w postaci username.localhost zobaczysz listę katalogów katalogu public_html. Publiczne wyświetlanie list katalogów jest uznawane za złą praktykę, stanowi zagrożenie bezpieczeństwa i zwykle jest zabronione przez inne ustawienie konfiguracji Apache. Jednak w przypadku osobistej witryny na prywatnym komputerze używanym do programowania i testowania jest to bardzo przydatne. W różnych podkatalogach można skonfigurować wiele różnych witryn. Na przykład witryny Joomla 4 i Joomla 5, tablice ogłoszeń, wiki i tak dalej. Gdy masz wiele witryn testowych, trudno zapamiętać nazwy wszystkich podkatalogów!

## Dostęp do sieci domowej

Jeśli masz inny komputer w swojej sieci domowej, prawdopodobnie również zechcesz
uzyskać z niego dostęp do swojej witryny Linux. Aby to umożliwić, potrzebujesz
kolejnego wirtualnego hosta. Skopiuj i edytuj właśnie utworzony plik:

```bash
cd /etc/apache2/sites-available
sudo cp username.localhost.conf username.conf
sudo nano username.conf
```

Zmień ServerName z username.localhost na username.hostname, a następnie
włącz nową witrynę wirtualną i uruchom ponownie Apache.

```bash
sudo a2ensite username
sudo apachectl restart
```

Przejdź do innego komputera w sieci domowej i edytuj jego osobisty plik hosts.
Na przykład na komputerze Mac edytuj plik /private/etc/hosts i dodaj
na dole następujący wiersz:

```bash
192.168.178.20 username.hostname www.username.hostname
```

Gdzie 192.168.178.20 to adres IP Twojego komputera z systemem Linux.

Teraz na drugim komputerze powinno być możliwe uzyskanie dostępu do serwera
internetowego na komputerze z systemem Linux przez wpisanie username.hostname
w pasku adresu URL przeglądarki.

## Uwagi dotyczące partycji

Oprogramowanie zainstalowane za pomocą Menedżera pakietów Synaptic zwykle znajduje się
w głównym katalogu systemu Linux (/). Dane użytkownika są przechowywane w katalogu
domowym (/home). W prostej instalacji katalogi te znajdują się na tej samej fizycznej
partycji dysku.

W bardziej złożonej instalacji, na przykład z opcją uruchamiania różnych
systemów operacyjnych (Windows lub Linux) albo różnych wersji tego samego
systemu operacyjnego, katalog główny i dane użytkownika często znajdują się na
oddzielnych partycjach. Umożliwia to dostęp do tych samych danych użytkownika
z każdego systemu operacyjnego.

Jest jednak pewien problem: witryna Joomla znajdująca się w katalogu
/home/username potrzebuje danych bazy danych, które zwykle znajdują się w katalogu
głównym, a konkretnie w /var/lib/mysql. Możesz przenieść katalog danych
MySQL/MariaDB do lokalizacji dostępnej dla obu systemów operacyjnych — w partycji
/home albo na oddzielnej partycji. Ten samouczek opisuje, jak
zmienić katalog danych MySQL
w systemach Ubuntu i Debian Linux. Należy to zrobić dla każdego systemu operacyjnego,
ale nie zostało to tutaj omówione.

*Przetłumaczone przez openai.com*