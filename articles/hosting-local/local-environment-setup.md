<!--
{
    "source": "https://docs.joomla.org/J4.x:Setting_Up_Your_Local_Environment",
    "title": "Konfiguracja \u015brodowiska lokalnego",
    "description": " ",
    "author": ""
}
-->

Od Joomla! 4 zmieniliśmy proces tworzenia. Nie jest już możliwe
sklonowanie repozytorium i uzyskanie działającej instalacji Joomla.
Stosujemy najlepsze praktyki i implementujemy proces kompilacji dla CMS-a.

## Skrócony przewodnik

Kroki konfiguracji środowiska programistycznego zależą od używanego
systemu operacyjnego. Nie możemy napisać dokumentacji dla każdego systemu
operacyjnego (OS), dlatego użyj swojej ulubionej wyszukiwarki, aby znaleźć
odpowiednią instrukcję.

### Potrzebne narzędzia

1.  PHP — zasadniczo takie samo, jak potrzebne do uruchomienia witryny Joomla, ale
    potrzebujesz wersji PHP CLI (interfejs wiersza poleceń). (Zobacz
    stronę [Konfigurowanie serwera LAMPP do programowania w PHP](https://docs.joomla.org/Special:MyLanguage/Configuring_a_LAMPP_server_for_PHP_development "Special:MyLanguage/Configuring a LAMPP server for PHP development").)
2.  Composer — do zarządzania zależnościami PHP Joomla. Aby uzyskać pomoc
    przy instalacji Composera, przeczytaj dokumentację
    pod adresem <a href="https://getcomposer.org/doc/00-intro.md" class="external free"
    target="_blank"
    rel="nofollow noreferrer noopener">https://getcomposer.org/doc/00-intro.md</a>.
3.  Node.js — do kompilowania plików JavaScript i SASS Joomla. Aby uzyskać pomoc
    przy instalacji Node.js, postępuj zgodnie z instrukcjami dostępnymi
    pod adresem <a href="https://nodejs.org/en/" class="external free" target="_blank"
    rel="nofollow noreferrer noopener">https://nodejs.org/en/</a>. Uwaga:
    do zainstalowania Joomla potrzebny jest NodeJS 12 lub nowszy.
4.  Git — do zarządzania wersjami.

### Kroki konfiguracji środowiska lokalnego

1.  Sklonuj repozytorium
2.  Przełącz się na gałąź najnowszego wydania.
3.  Uruchom `composer install` (composer = menedżer pakietów dla PHP) z
    katalogu głównego repozytorium git. (Możesz dodać *--ignore-platform-reqs*, jeśli
    lokalnie nie masz zainstalowanego PHP-LDAP i go nie potrzebujesz.)
4.  Uruchom `npm ci` (npm = menedżer pakietów dla JavaScript, parametr „ci”
    oznacza „czystą instalację”) z katalogu głównego repozytorium git.
    (Uwaga: w tym celu potrzebujesz npm w wersji 10.1.0 lub nowszej.
    Uruchom `npm install -g npm@lts`, aby zaktualizować swoją wersję npm do
    wersji LTS.)

Użytkownicy systemów Linux i OSX mogą skonfigurować następujący alias bash, umieszczając
poniższy wpis w pliku *~/.bashrc*:

```
    alias jclean="rm -rf administrator/templates/atum/css; \
    rm -rf templates/cassiopeia/css; \
    rm -rf administrator/templates/system/css; \
    rm -rf templates/system/css; \
    rm -rf media/; \
    rm -rf node_modules/; \
    rm -rf libraries/vendor/; \
    rm -f administrator/cache/autoload_psr4.php; \
    rm -rf installation/template/css"
    alias jinstall="jclean; composer install; npm ci"
```

Spowoduje to usunięcie wszystkich skompilowanych plików w systemie i wykonanie
świeżej instalacji za pomocą jednego polecenia, przez wywołanie
`jinstall` w instalacji Joomla.

## Nieco dłuższy przewodnik

Joomla jest obecnie podobna do wielu innych narzędzi internetowych. Ma dużą część
napisaną w PHP i coraz więcej kodu JavaScript. Kodowanie w PHP nie wymaga
zbyt wielu przygotowań, natomiast JavaScript wymaga wielu narzędzi pomocniczych.
Głównym powodem jest to, że nikt nie pisze kodu w sposób, który byłby zrozumiały
dla każdej przeglądarki, dlatego kod musi być transpilowany, na przykład z ES6
do zgodnej wersji JavaScript. To samo dotyczy CSS. W Joomla używamy
SASS, który jest konwertowany do natywnego CSS, aby każda przeglądarka mogła go
zrozumieć. Wadą jest nieco bardziej skomplikowana konfiguracja środowiska
programistycznego, ale narzędzia ułatwiają kodowanie. Dzięki obserwatorom
i automatycznemu odświeżaniu przeglądarki możesz widzieć zmiany
w czasie rzeczywistym.

### PHP

Wystarczy uruchomić `composer install`, ponieważ zainstaluje on zależności PHP
zapisane w pliku *composer.lock*. Możesz wykonywać to polecenie dowolną liczbę razy.
Nowe pakiety zostaną zainstalowane tylko wtedy, gdy zmieni się plik
*composer.lock*. Nie uruchamiaj `composer update`, ponieważ spowoduje to
zaktualizowanie wszystkich pakietów do nowszych wersji oraz aktualizację
pliku *composer.lock*.

**Uwaga:** Może być konieczne uruchomienie `composer install` z opcją
`--ignore-platform-reqs`, aby zignorować wymagania platformy
określone w Composerze. Dotyczy to sytuacji, gdy nie masz zainstalowanego
rozszerzenia LDAP dla PHP.

### Skrypty Node/npm

Node.js zawiera menedżera pakietów o nazwie NPM (pod pewnymi względami podobnego
do Composera). NPM ma polecenie `run`, a my przygotowaliśmy kilka skryptów,
aby ułatwić Ci pracę. Po zmianie plików JS lub SASS musisz uruchamiać
polecenia w katalogu głównym repozytorium. Wcześniej trzeba było raz uruchomić
`npm ci`, aby zainstalować zależności.

#### npm run build:css (do Joomla 6.1)

Skompiluje pliki SASS do CSS, a także utworzy pliki zminimalizowane.

#### npm run build:js (do Joomla 6.1)

Skompiluje i transpiluje pliki JavaScript do właściwego formatu oraz utworzy
pliki zminimalizowane.

#### Od Joomla 6.2 używaj następujących poleceń:

- npm run build -- -n <extension> aby przebudować określone rozszerzenie 
- uruchom npm run builders-list, aby znaleźć nazwę rozszerzenia
- npm run build -- --all aby przebudować wszystko

## Możliwe problemy

Podczas uruchamiania polecenia composer install mogą wystąpić następujące błędy

```
    Problem 1
        - Installation request for joomla/ldap 2.0.0-beta -> satisfiable by joomla/ldap[2.0.0-beta].
        - joomla/ldap 2.0.0-beta requires ext-ldap * -> the requested PHP extension ldap is missing from your system.
    Problem 2
        - Installation request for symfony/ldap v5.1.5 -> satisfiable by symfony/ldap[v5.1.5].
        - symfony/ldap v5.1.5 requires ext-ldap * -> the requested PHP extension ldap is missing from your system.
```

Rozwiązaniem jest uruchomienie polecenia composer install z opcją
`--ignore-platform-reqs`, aby zignorować wymagania platformy
określone w Composerze. Dzieje się tak, jeśli nie masz zainstalowanego
rozszerzenia LDAP dla PHP.

```
    composer install --ignore-platform-reqs
```

Jeśli pojawi się błąd logowania, taki jak pokazany poniżej, usuń
plik `administrator/cache/autoload_psr4.php`.

![Ekran błędu logowania do Joomla 4](../../../en/images/hosting-local/local-environment-setup/01-joomla-4-login-error-screen.png)

*Przetłumaczone przez openai.com*