<!--
{
    "source": "https://docs.joomla.org/Installing_Joomla!_using_BitNami_Joomla!_stack",
    "title": "Instalacja Bitnami",
    "description": " ",
    "author": ""
}
-->

## Wstęp

**UWAGA:** Pakiet BitNami Joomla! nie jest już dostępny jako samodzielny instalator.
Jest on obecnie dostarczany jako: 1) instancja w chmurze, 2) kontener — Kubernetes
lub Docker, albo 3) maszyna wirtualna. Maszyna wirtualna będzie działać w systemie
operacyjnym na hiperwizorze, takim jak Virtual Box lub VMware Player.
Nadal zawiera wszystkie wymagane zależności, tak jak samodzielny instalator.

Opcja 1 poniżej nie ma już zastosowania. Ponadto w opcji 2 pakiet BitNami Lamp Stack,
opisany niżej, jest dostarczany w chmurze lub jako maszyna wirtualna. W każdym
przypadku Bitnami ułatwia uzyskanie wydajnej i kompletnej lokalnej instalacji Joomla!.

Najnowszą wersję pakietu Bitnami dla Joomla! dla systemów Windows, Linux i Mac można
pobrać ze strony <a href="http://bitnami.org/stack/joomla"
rel="nofollow noreferrer noopener">http://bitnami.org/stack/joomla</a>.

**Wymagana aktualizacja!**

BitNami Joomla! Stack to kompleksowy instalator, który ułatwia instalację
Joomla na komputerze. Jest bezpłatny, łatwy w użyciu i samowystarczalny.
Oznacza to, że zawiera i automatycznie konfiguruje każdy element
oprogramowania (zależność) niezbędny do uruchomienia Joomla w celach
programistycznych lub produkcyjnych, w tym Apache HTTP Server, MySQL
i PHP.

## Opcja 1: Joomla! Stack (zalecana)

Ta metoda zakłada, że masz już zainstalowane środowisko
(**W**indows/**L**inux/**M**ac)...**AMP** (Apache HTTP Server, MySQL i
PHP).

### Instalowanie Joomla! Stack

Niezależnie od używanego systemu operacyjnego (Windows / Linux /
Mac) proces instalacji jest taki sam.

Pobierz najnowszą wersję Joomla! Stack ze
<a href="http://bitnami.org/stack/joomla"
rel="nofollow noreferrer noopener">strony internetowej BitNami</a>.

Znajdź pobrany instalator (nazwa pliku będzie podobna do
bitnami-joomla-VERSION-linux-installer.run. Kliknij dwukrotnie ikonę, aby
uruchomić instalator.

Jeśli używasz systemu Linux, najpierw musisz nadać plikowi uprawnienia do
wykonywania, używając następującego polecenia:

chmod +x /path/to/bitnami-joomla-VERSION-linux-installer.run

<img src="https://docs.joomla.org/images/a/a0/Joomla_welcome2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Konfiguracja Joomla Bitnami lampstack" />

Kliknij „Next”.

<img src="https://docs.joomla.org/images/5/5f/Joomla_components2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Komponenty Joomla Bitnami lampstack" />

Wybierz komponenty, które chcesz zainstalować. Jeśli nie masz pewności,
pozostaw zaznaczone komponenty domyślne. Po zakończeniu kliknij „Next”.

<img src="https://docs.joomla.org/images/0/0a/Joomla_directory2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Katalog instalacyjny Joomla Bitnami lampstack" />

Teraz instalator zapyta, gdzie chcesz zainstalować program. Podaj
lokalizację, w której chcesz zainstalować Joomla! stack BitNami, a następnie
kliknij „Next”.

<img src="https://docs.joomla.org/images/3/3c/Joomla_userdata2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Konto administratora Joomla Bitnami lampstack" />

Podana tutaj nazwa użytkownika i hasło zostaną użyte do utworzenia konta
administratora w Joomla! Po zakończeniu kliknij „Next”.

<img src="https://docs.joomla.org/images/8/8b/Joomla_sitename2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Nazwa witryny Joomla Bitnami lampstack" />

Wpisz nazwę, której chcesz używać dla swojej witryny Joomla, a następnie kliknij „Next”.

<img src="https://docs.joomla.org/images/d/dd/JoomlaReadytoinstall2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Joomla Bitnami lampstack gotowy do instalacji2" />

Instalator umożliwia skonfigurowanie konta e-mail, aby Joomla! mogła
wysyłać powiadomienia pocztą e-mail. Kliknij „Next”.

<img src="https://docs.joomla.org/images/9/9d/JoomlaCopyingfiles2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Kopiowanie plików Joomla Bitnami lampstack" />

Poczekaj chwilę, aż instalator skopiuje pliki i skonfiguruje instalację
Joomla!.

<img src="https://docs.joomla.org/images/e/ea/Joomlafinalscreen2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Końcowy ekran Joomla Bitnami lampstack" />

Joomla! jest teraz skonfigurowana i gotowa do użycia. Kliknij „Finish”, aby uruchomić
aplikację.

<img src="https://docs.joomla.org/images/8/8d/JoomlaManager.png"
decoding="async" data-file-width="784" data-file-height="586"
width="784" height="586" alt="Zarządzanie serwerami Joomla Bitnami lampstack" />

Korzystanie z narzędzia do zarządzania jest łatwe i umożliwia uruchamianie
oraz zatrzymywanie serwerów Apache i MySQL.

<img
src="https://docs.joomla.org/images/7/73/Joomlaapplicationscreen2.png"
decoding="async" data-file-width="982" data-file-height="729"
width="982" height="729" alt="Ekran aplikacji Joomla" />

Bazą danych Joomla! można łatwo zarządzać za pomocą phpMyAdmin.

<img src="https://docs.joomla.org/images/f/f3/JoomlaphpMyAdmin.png"
decoding="async" data-file-width="982" data-file-height="751"
width="982" height="751" alt="Ekran phpMyAdmin" />

## Opcja 2: BitNami LAMPStack i Joomla!

### Czym jest BitNami LAMPStack?

BitNami LAMPStack to bezpłatny, łatwy w instalacji pakiet zawierający
wszystkie elementy oprogramowania (zależności) niezbędne do skonfigurowania
i uruchomienia środowiska LAMP (Apache, MySQL i PHP dla systemu Linux) na
potrzeby programistyczne lub produkcyjne. Jest samodzielny, nie modyfikuje
systemu i można go łatwo odinstalować. Najnowszą wersję BitNami LAMPStack dla
systemu Linux można pobrać ze strony
<a href="http://bitnami.org/stack/lampstack"
rel="nofollow noreferrer noopener">http://bitnami.org/stack/lampstack</a>.
Dostępne są również <a href="http://bitnami.org/stack/wampstack"
rel="nofollow noreferrer noopener">wersja dla systemu Windows</a>
oraz <a href="http://bitnami.org/stack/mampstack"
rel="nofollow noreferrer noopener">wersja dla systemu OS X</a>.

Niezależnie od używanego systemu operacyjnego (Windows / Linux /
Mac) proces instalacji jest taki sam.

### Instalowanie BitNami LAMPStack

Znajdź instalator pobrany przed chwilą ze strony BitNami (nazwa pliku
będzie podobna do
bitnami-lampstack-VERSION-linux-installer.run). Kliknij dwukrotnie ikonę,
aby uruchomić instalator.

<img src="https://docs.joomla.org/images/1/14/Lampstack_welcome.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Powitanie BitNami lampstack" />

Kliknij „Forward”.

<img src="https://docs.joomla.org/images/7/78/Lampstack_directory.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Katalog BitNami lampstack" />

Teraz instalator zapyta, gdzie chcesz zainstalować program. Wybierz
lokalizację na swoim komputerze i po zakończeniu kliknij „Forward”.

<img src="https://docs.joomla.org/images/2/22/Lampstack_passwd.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Hasło BitNami lampstack" />

Wpisz hasło użytkownika root MySQL. Będzie to hasło użytkownika „root”
bazy danych.

<img
src="https://docs.joomla.org/images/7/72/LampstackReadytoinstall.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="BitNami lampstack gotowy do instalacji" />

Instalator jest teraz gotowy do rozpoczęcia procesu instalacji. Kliknij
„Forward”.

<img src="https://docs.joomla.org/images/1/19/LampstackCopyingfiles.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Kopiowanie plików BitNami lampstack" />

Poczekaj chwilę, aż instalator skopiuje pliki i skonfiguruje instalację
LAMPStack.

<img src="https://docs.joomla.org/images/b/bc/Lampstackfinalscreen.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Ekran końcowy BitNami lampstack" />

BitNami LAMPStack jest teraz skonfigurowany i gotowy do użycia. Kliknij
„Finish”, aby uruchomić aplikację.

### Ręczna instalacja Joomla!

Postępuj zgodnie z instrukcjami przedstawionymi w artykule Instalowanie
Joomla.

*Przetłumaczone przez openai.com*