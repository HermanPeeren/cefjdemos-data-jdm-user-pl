<!--
{
    "source": "https://docs.joomla.org/Installing_Joomla_on_a_Raspberry_Pi",
    "title": "Instalacja Raspberry Pi",
    "description": " ",
    "author": ""
}
-->

## Przedmowa

**Uwaga: Ten dokument nie jest jeszcze kompletny ani w pełni przetestowany.**

<a href="https://www.raspberrypi.org/"
rel="nofollow noreferrer noopener">Raspberry Pi</a> to
mały komputer jednopłytkowy, który został pierwotnie opracowany w celu promowania
nauczania podstaw informatyki w szkołach i krajach rozwijających się.
Dzięki swojej wszechstronności stał się bardzo popularny i jest używany jako
odtwarzacz multimedialny, mały samodzielny serwer itp. Można używać go jako serwera WWW
i zainstalować na nim Joomla!. Na tej stronie pokazano, jak uruchomić witrynę Joomla!
na Raspberry Pi.

## Sprzęt

- **Raspberry Pi w wersji 3 Model B** — dostępne są różne modele
  Raspberry Pi. Można używać większości modeli wyposażonych w port Ethernet
  (typy Model B). Jednak ze względu na wydajność użyjemy najnowszej wersji
  z największą ilością pamięci RAM.
- **Karta micro SD** — na system operacyjny, serwer WWW i Joomla.
  (Raspberry Pi w wersji 3 Model B używa kart micro SD, inne wersje mogą
  korzystać ze standardowych kart SD)
- **Zasilacz 5 V (1 A)** — aby zasilać Raspberry Pi, należy
  przekształcić napięcie sieciowe (230 V lub 110 V) na 5 V. Raspberry Pi
  potrzebuje około 1 A, a być może więcej, jeśli podłączysz do niego
  urządzenia USB.
- standardowy **kabel Ethernet** — do podłączenia RPi do lokalnej
  sieci / routera / Internetu.

## Instalacja systemu operacyjnego

System operacyjny Raspbian to wersja systemu Debian Linux specjalnie
skompilowana dla Raspberry Pi. Dostępne są dwie wersje
<a href="https://www.raspberrypi.com/software/"
rel="nofollow noreferrer noopener">Raspbiana</a>: **Raspbian
Jessie with Pixel Lite** (wersja ze środowiskiem graficznym PIXEL oparta na Debianie
Jessie) oraz **Raspbian Jessie Lite** (minimalna wersja oparta na Debianie
Jessie). Ponieważ używamy Raspberry Pi jako serwera WWW dla Joomla, nie
będziemy potrzebować interfejsu graficznego.

**Pobierz** <a href="https://www.raspberrypi.org/downloads/raspbian/"
rel="nofollow noreferrer noopener">Raspbian Jessie Lite</a> i rozpakuj
pobrany plik, np. **2016-09-23-raspbian-jessie-lite.zip** (306
MB) do pliku **2016-09-23-raspbian-jessie-lite.img** (1,4 GB).

Teraz musimy skopiować plik .img na kartę (micro) SD. Można użyć
narzędzia z interfejsem graficznym, takiego jak
<a href="https://unetbootin.github.io/"
rel="nofollow noreferrer noopener">UNetbootin</a> (dla
Windows, Mac OS X i Linuxa), lub wykonać to z poziomu wiersza poleceń).

**Zachowaj ostrożność**, zapisując obraz dysku *.img* na innym dysku. Jeśli
wskażesz niewłaściwy dysk docelowy, nadpiszesz go plikiem *.img*,
co sprawi, że dysk stanie się bezużyteczny, powodując utratę danych.

### Windows

W terminalu (CMD) sprawdź, które urządzenie odpowiada karcie SD, i
wykonaj coś takiego:

```
    dd bs=1M if=c:\temp\2016-09-23-raspbian-jessie-lite.img od=[the device of your SD Card]
```

Zobacz także <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/windows.md"
rel="nofollow noreferrer noopener">Installing Operating System Images
using Windows</a>

### Apple OSX

Sprawdź, którego urządzenia używa karta SD. W naszym przypadku jest to *disk1s1*
i w Terminalu wykonamy:

```
    sudo dd bs=1M if=~/Downloads/2016-09-23-raspbian-jessie-lite.img of=/dev/disk1s1
```

Zobacz także: <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/mac.md"
rel="nofollow noreferrer noopener">Installing Operating System Images on
MacOS</a>

### Linux

Podłączamy czytnik kart SD z kartą (micro) SD do komputera. Za pomocą
*dmesg* możemy znaleźć nazwę urządzenia karty SD. W naszym przypadku dmesg
wyświetla coś w rodzaju `[xxxxxx.xxxxxxx]  sdd: sdd1 sdd2`, co oznacza, że mamy
kartę SD z 2 partycjami. Nie zapisuj obrazu Raspbiana na partycji, lecz
na całym dysku **sdd**.

Użyjemy polecenia *dd* („Disk Dump”) do zapisania pliku wejściowego (*if*) do
pliku wyjściowego (*of*) przy użyciu określonego rozmiaru bloku (*bs*).

**Zachowaj ostrożność**: *dd* zapisuje na urządzeniu bez żadnego ostrzeżenia.
Dokładnie sprawdź, czy zapisujesz na właściwym urządzeniu! Jeśli
zapiszesz na niewłaściwym dysku, na zawsze zapamiętasz polecenie *dd* jako
„Disk Destroyer”.

```bash
    sudo dd if=~/Downloads/2016-09-23-raspbian-jessie-lite.img of=/dev/sdd bs=4M
```

Zobacz także <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/linux.md"
rel="nofollow noreferrer noopener">Installing Operating System Images on
Linux</a>

**OSTRZEŻENIE dotyczące wersji Raspbian Stretch** : aby serwer SSH działał
od momentu uruchomienia systemu, należy utworzyć pusty plik *ssh* na partycji
głównej.

## Łączenie Raspberry Pi z siecią LAN

Po zainstalowaniu systemu operacyjnego Raspbian na karcie SD:

- Włóż kartę micro SD do gniazda karty SD w Raspberry Pi.
- Podłącz kabel Ethernet do Raspberry Pi oraz do sieci lokalnej
  (podłącz go do naszego routera).
- Podłącz zasilacz 5 V do Raspberry Pi.

Uruchamianie Raspberry Pi zajmuje około 30 sekund. Musimy znaleźć
adres IP, aby połączyć się z nim za pomocą SSH. Możemy użyć różnych
sposobów:

- zalogować się do interfejsu internetowego routera i sprawdzić
  podłączone urządzenia;
- użyć telefonu komórkowego połączonego z routerem Wi-Fi za pomocą
  aplikacji do skanowania sieci o nazwie **Fing Overlook**;
- użyć polecenia takiego jak **nmap**. Zakładając, że nasz komputer ma
  adres IP **192.168.0**.25, możemy znaleźć wszystkie inne urządzenia w
  tym samym zakresie sieci, wykonując następujące polecenie:
```
    sudo nmap -sP 192.168.0/24
```

Może ono wyświetlić następujące szczegóły:

    Starting Nmap 6.47 ( http://nmap.org ) at 2016-10-22 17:42 CEST
    Nmap scan report for 192.168.0.35
    Host is up (0.00042s latency).
    MAC Address: 42:42:42:42:42:42 (Raspberry Pi Foundation)

Aby zalogować się do naszego Raspberry Pi, użyjemy polecenia **ssh**.

```
    ssh pi@192.168.0.35
```

Przy pierwszym połączeniu zostanie wyświetlony komunikat podobny do następującego:

    The authenticity of host '192.168.0.35 (192.168.0.35)' can't be established.
    ECDSA key fingerprint is 42:42:42:42:42:42:42:42:42:42:42:42:42:42:42:42.
    Are you sure you want to continue connecting (yes/no)?

Wybierzemy **Yes**

    Warning: Permanently added 192.168.0.35 (ECDSA) to the list of known hosts.
    pi@192.168.0.35's password:

i użyjemy *domyślnego hasła*: *raspberry*, po pomyślnym
zalogowaniu zostanie wyświetlony następujący komunikat:

    The programs included with the Debian GNU/Linux system are free software;
    the exact distribution terms for each program are described in the
    individual files in /usr/share/doc/*/copyright.

    Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
    permitted by applicable law.
    pi@raspberrypi:~ $

Możemy skonfigurować Raspberry Pi za pomocą interfejsu tekstowego, używając:

    sudo raspi-config

### Narzędzie konfiguracji oprogramowania Raspberry Pi (raspi-config)

Za pomocą tego narzędzia konfiguracyjnego zmienimy tylko następujące ustawienia.

#### 1 Rozszerzenie systemu plików

Domyślnie ilość miejsca na karcie SD jest taka sama jak rozmiar pliku
.img o wielkości 1,4 GB, którego użyto do utworzenia karty SD dla
Raspberry Pi. Za pomocą tej opcji można wykorzystać pozostałą ilość miejsca.

#### 2 Zmiana hasła użytkownika

Ze względów bezpieczeństwa najlepiej jak najszybciej **zmienić domyślne hasło**
„raspberry”.

#### 3 Opcje uruchamiania

Chcemy, aby Raspberry Pi uruchamiało się do konsoli tekstowej.

##### B2 Automatyczne logowanie do konsoli — konsola tekstowa, automatyczne logowanie jako użytkownik „pi”

#### 9 Opcje zaawansowane

##### A3 Podział pamięci

Ponieważ będziemy używać Raspberry Pi jako serwera bez głowy, bez
podłączania go do monitora, możemy zmniejszyć ilość pamięci używanej
przez GPU z 64 do **16**.

#### 5 Opcje umiędzynarodowienia

##### I2 Zmiana strefy czasowej

Zmienimy strefę czasową na naszą własną strefę czasową (np. Europe/Amsterdam).

Po wprowadzeniu wszystkich zmian uruchomimy ponownie Raspberry Pi i
zalogujemy się ponownie za pomocą nowego hasła.

    ssh pi@192.168.0.35

Teraz nadszedł czas, aby zainstalować całą resztę.

## Aktualizacja oprogramowania

Przed zainstalowaniem czegokolwiek innego:

- **zaktualizujemy** listę wersji oprogramowania ze wszystkich
  zewnętrznych repozytoriów
    sudo apt-get update

- **zaktualizujemy** całe zainstalowane oprogramowanie
    sudo apt-get upgrade

**Aktualizowanie listy wersji oraz całego oprogramowania to czynności,
które należy wykonywać regularnie.**

## Serwer WWW Nginx

Szybką i lekką alternatywą dla serwera WWW Apache jest
coraz bardziej popularny serwer WWW **Nginx**.

### Instalacja Nginx

Zainstalujemy nginx i wszystkie zależności (czyli oprogramowanie,
którego nginx potrzebuje do działania), używając polecenia

    sudo apt-get install nginx

Otrzymamy komunikat podobny do tego:

    Reading package lists... Done
    Building dependency tree
    Reading state information... Done
    The following extra packages will be installed:
     fontconfig-config fonts-dejavu-core libfontconfig1 libgd3 libjbig0 libtiff5 libvpx1 libxpm4 libxslt1.1 nginx-common nginx-full
    Suggested packages:
     libgd-tools fcgiwrap nginx-doc ssl-cert
    The following NEW packages will be installed:
     fontconfig-config fonts-dejavu-core libfontconfig1 libgd3 libjbig0 libtiff5 libvpx1 libxpm4 libxslt1.1 nginx nginx-common nginx-full
    0 upgraded, 12 newly installed, 0 to remove and 0 not upgraded.
    Need to get 3,550 kB of archives.
    After this operation, 8,666 kB of additional disk space will be used.
    Do you want to continue? [Y/n] y

Wybierając „y”, nginx i wszystkie wymagane pakiety zostaną
zainstalowane.

Możesz sprawdzić instalację za pomocą przeglądarki. Przejdź do adresu
IP swojego Raspberry Pi, w naszym przypadku
<a href="http://192.168.0.35/"
rel="nofollow noreferrer noopener">http://192.168.0.35/</a> Powinniśmy
zobaczyć komunikat podobny do tego:

    Welcome to nginx on Debian!
    If you see this page, the nginx web server is successfully installed and working on Debian. Further configuration is required.
    For online documentation and support please refer to nginx.org
    Please use the reportbug tool to report bugs in the nginx package with Debian.
    However, check existing bug reports before reporting a  new bug.
    Thank you for using debian and nginx.

#### Uruchamianie i zatrzymywanie Nginx

Po instalacji Nginx zostanie automatycznie uruchomiony. Możesz:

- Zatrzymać Nginx: sudo service nginx stop
- Uruchomić Nginx: sudo service nginx start
- Uruchomić ponownie Nginx: sudo service nginx restart

### Konfiguracja Nginx

#### Globalna konfiguracja Nginx

W globalnej konfiguracji Nginx możemy skonfigurować domyślne buforowanie
itp. Raspberry Pi 3 korzysta z 64-bitowego **czterordzeniowego**
procesora ARM Cortex-A53 o częstotliwości 1,2 GHz. Jeśli masz wcześniejszą
wersję z mniejszą liczbą rdzeni CPU, powinieneś użyć polecenia

    sudo nano /etc/nginx/nginx.conf

aby zmienić wartość „worker_processes” tak, by odpowiadała liczbie
procesorów w Twoim urządzeniu. Domyślnie jest ona skonfigurowana jako

    worker_processes 4;

więc w przypadku Raspberry Pi 3 nie musisz jej zmieniać.

Po zmianie konfiguracji Nginx lub konfiguracji domeny wirtualnej
musisz wykonać polecenie

    sudo nginx reload

aby zmiany zaczęły obowiązywać.

#### Domeny wirtualne

Możliwe jest uruchamianie wielu witryn Joomla na tym samym serwerze za
pomocą domen wirtualnych.

Umieść każdą witrynę w osobnym katalogu w domyślnym katalogu głównym
serwera WWW /var/www/, na przykład:

- /var/www/example.com/
- /var/www/voorbeeld.nl/
    sudo mkdir /var/www/example.com
    sudo mkdir /var/www/voorbeeld.nl

Dla każdej witryny utworzymy domenę wirtualną, która jest w zasadzie
plikiem tekstowym zawierającym informacje właściwe dla domeny:

- /etc/nginx/sites-available/example.com
    server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/example.com;

    access_log /var/log/nginx/example.com.access_log;
    error_log /var/log/nginx/example.com.error_log info;

    location / {
      index index.php index.html index.htm;
      }
    }

- /etc/nginx/sites-available/voorbeeld.nl
    server {
    listen 80;
    server_name voorbeeld.nl www.voorbeeld.nl;
    root /var/www/voorbeeld.nl;

    access_log /var/log/nginx/voorbeeld.nl.access_log;
    error_log /var/log/nginx/voorbeeld.nl.error_log info;

    location / {
      index index.php index.html index.htm;
      }
    }

Musimy włączyć każdą witrynę, tworząc dowiązanie z katalogu
/etc/nginx/sites-enabled/ do domeny wirtualnej w katalogu
„sites-available”. Tworzymy dowiązanie symboliczne dla każdej domeny
wirtualnej:

    sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/example.com
    sudo ln -s /etc/nginx/sites-available/voorbeeld.nl /etc/nginx/sites-enabled/voorbeeld.nl

Aby konfiguracja domeny wirtualnej zaczęła obowiązywać, wykonujemy polecenie

    sudo nginx reload

a gdy wszystko zostanie poprawnie skonfigurowane, otrzymamy odpowiedź:

    Reloading nginx configuration: nginx.

## Baza danych

Możemy zainstalować MariaDB lub MySQL — Joomla będzie działać z
oboma systemami. Zainstalujmy MariaDB za pomocą polecenia:

    sudo apt-get install mariadb-server

Podczas instalacji musisz dodać hasło dla użytkownika **root**.
Utwórzmy **hasło do bazy danych**, na przykład
**correcthorsebatterystaple**.

Na koniec zwiększmy bezpieczeństwo naszej instalacji MariaDB, usuwając
konta root dostępne spoza lokalnego hosta, konta anonimowych użytkowników
oraz testową bazę danych. Możemy to zrobić za pomocą polecenia

    mysql_secure_installation

## PHP

W przypadku PHP zainstalujemy **php-fpm** (FastCGI Process Manager),
który działa jako demon i odbiera żądania Fast/CGI. Ponadto
zainstalujemy **php5-mysql**, który jest modułem umożliwiającym
połączenia z bazami danych MySQL bezpośrednio ze skryptów PHP.

nowsze php7 należy zainstalować za pomocą

    sudo apt-get install php-fpm php-mysql

Teraz musimy poinformować Nginx, że powinien używać php-fpm dla plików .php.
Dodajemy kilka wierszy do naszych domen wirtualnych:

    sudo nano /etc/nginx/sites-available/example.com

dodaj:

    location ~ \.php$ {
    fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
    fastcgi_index index.php;
    include fastcgi_params;
    }

Przetestuj to, tworząc następujący plik PHP

    sudo nano /var/www/example.com/test.php

Używamy przeglądarki, aby sprawdzić, czy widzimy stronę konfiguracji PHP pod adresem
<a href="http://192.168.0.35/example.com/test.php"
rel="nofollow noreferrer noopener">http://192.168.0.35/example.com/test.php</a>

## Joomla!

- do zrobienia
```
    sudo wget https://github.com/joomla/joomla-cms/releases/download/3.6.3/Joomla_3.6.3-Stable-Full_Package.zip
    sudo unzip -x Joomla_3.6.3-Stable-Full_Package.zip
```

## Łączenie Raspberry Pi z Internetem

Chcemy, aby osoby w Internecie mogły odwiedzać naszą witrynę Joomla na
naszym Raspberry Pi. Aby to zrobić, musimy **skonfigurować nasz
router internetowy**, tak aby przekierowywał cały **przychodzący ruch** na
porcie 80 **do naszego Raspberry Pi**.

Użyj przeglądarki internetowej, aby połączyć się z interfejsem WWW routera. Router
zwykle znajduje się pod pierwszym adresem w zakresie adresów IP, w naszym
przypadku pod adresem 192.168.0.1. W routerze konfigurujemy **przekierowanie
portów**:

- Zewnętrzny adres IP: 0.0.0.0
- Zewnętrzny port początkowy: 80
- Zewnętrzny port końcowy: 80
- Wewnętrzny adres IP: 192.168.0.35 ( = nasze Raspberry Pi)
- Wewnętrzny port początkowy: 80
- Wewnętrzny port końcowy: 80
- Protokół: TCP

Upewnij się, że jest ono włączone.

Jeśli wszystko działa poprawnie, powinieneś zobaczyć własną witrynę Joomla
na Raspberry Pi, odwiedzając swój zewnętrzny adres IP (znajdź
swój zewnętrzny adres IP za pomocą narzędzia takiego jak
<a href="http://www.whatsmyip.org/"
rel="nofollow noreferrer noopener">whatsmyip.org</a>).

### Korzystanie z nazwy domeny

Załóżmy, że nasz zewnętrzny adres IP to 42.42.42.42. Załóżmy również,
że zarejestrowaliśmy nazwę domeny example.com. Chcielibyśmy udostępniać
naszą witrynę Joomla na Raspberry Pi odwiedzającym
example.com. Jeśli rejestrator naszej domeny umożliwia nam
konfigurowanie serwera **Domain Name System (DNS)**, będziemy musieli
utworzyć **rekord MX** w DNS, który będzie wskazywał naszą
**nazwę domeny na** nasz **adres IP** 42.42.42.42. Pamiętaj, że może minąć
do 24 godzin, zanim wszyscy dostawcy Internetu przekierują ruch swoich
klientów do skonfigurowanego rekordu MX.

### Statyczny adres IP

Większość routerów będzie nadal przypisywać ten sam wewnętrzny adres IP
Twojemu Raspberry Pi. Czasami lepiej jest skonfigurować Raspberry Pi tak, aby
używało statycznego adresu IP:

    sudo nano /etc/network/interfaces

zmień

    iface eth0 inet static

na

    iface eth0 inet static
    address 192.168.0.35
    netmask 255.255.255.0
    gateway 192.168.0.1

Brama to adres IP routera. Możesz ją również znaleźć za pomocą

    route

# Linki zewnętrzne

- <a href="https://raspberrypi.org"
  rel="nofollow noreferrer noopener">Raspberry Pi Foundation</a> (RPF) -
  oficjalna witryna i fora
- <a href="http://elinux.org/RaspberryPiBoard"
rel="nofollow noreferrer noopener">Raspberry Pi Wiki</a>,
  wspierana przez RPF
- Nagranie prezentacji
  <a href="https://youtu.be/u2MFQCoexD0"
  rel="nofollow noreferrer noopener">Joomla na Raspberry
  Pi (z Nginx)</a> podczas Joomladay Germany 2013 w Norymberdze, Niemcy

*Przetłumaczone przez openai.com*