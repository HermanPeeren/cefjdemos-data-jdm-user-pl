<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "Konfiguracja Dockera",
    "description": " ",
    "author": ""
}
-->

## Konfigurowanie lokalnego środowiska Joomla za pomocą Dockera

Uruchomienie Joomla na komputerze wymaga czterech rzeczy: 
- pobrania i skonfigurowania serwera WWW **Apache** lub **nginx**, 
- usługi bazy danych, takiej jak **MySQL** lub **MariaDB**, 
- oczywiście potrzebny jest także **PHP** 
- oraz **Joomla.** 

Aby wszystkie te różne elementy mogły się ze sobą komunikować, większość
z nas korzysta z pakietów oprogramowania, takich jak **XAMPP**, **Laragon** lub **FlyEnv**.

Tradycyjne konfiguracje mogą jednak łatwo prowadzić do konfliktów portów lub
sytuacji, w których serwery baz danych z niewiadomych przyczyn odmawiają
uruchomienia. Gdy lokalny serwer ulega awarii, możesz zostać zmuszony do
ręcznego pobierania i ponownego instalowania całych witryn Joomla tylko po to,
aby przetestować pojedynczy PR, potencjalnie tracąc swoją pracę podczas
naprawiania błędu. Pochłania to cenny czas, a poprawki są zazwyczaj tylko
tymczasowymi rozwiązaniami.

**Przejście na Dockera ([Dowiedz się więcej o Dockerze](https://docs.docker.com/get-started/))** 
Dzięki Dockerowi możesz
całkowicie pominąć ręczną konfigurację. Zamiast instalować serwery WWW
bezpośrednio na komputerze, wystarczy napisać jeden plik z „przepisem”.
Docker automatycznie pobierze, odizoluje i połączy wszystko w tle. Jeśli coś
się zepsuje, nie musisz ponownie instalować całej konfiguracji — wystarczy
ponownie uruchomić kontener.

W tym przewodniku poznasz najprostszy sposób na uruchomienie lokalnego
środowiska Joomla za pomocą Dockera, dzięki czemu spędzisz mniej czasu na
naprawianiu serwerów, a więcej na współtworzeniu projektu.

### Wymagania wstępne

Przed rozpoczęciem musisz mieć zainstalowaną tylko jedną rzecz: **Docker Desktop**.

- Pobierz go ze strony [**docker.com**](https://www.docker.com/) i uruchom
  instalator
- W systemie Windows pozostaw zaznaczoną opcję „Use WSL 2 instead of Hyper-V” —
  przyspiesza ona działanie
- Otwórz Docker Desktop i poczekaj, aż w lewym dolnym rogu pojawi się zielony
  status **Silnik uruchomiony**.

![Docker Desktop](../../../en/images/hosting-local/docker-setup/01-docker-setup-desktop.png)

To wszystko.

### Plik docker-compose.yml

Gdy potrzebujesz, aby wiele usług komunikowało się ze sobą — takich jak serwer
WWW (Apache/Nginx), PHP i baza danych (MySQL/MariaDB) — używasz specjalnego pliku
orkiestracji o nazwie `docker-compose.yml`. Plik ten pełni funkcję schematu
projektu, definiując wszystkie wymagane usługi oraz sposób ich współpracy.
(Oficjalny obraz Joomla dla Dockera jest w rzeczywistości oparty na obrazie PHP
i Apache. Oznacza to, że korzystając tylko z tego jednego obrazu Joomla,
otrzymujesz razem PHP, Apache i Joomla).

Najpierw utwórz na komputerze nowy folder dla projektu (na przykład na
pulpicie utwórz folder o nazwie `joomla-docker`).

W tym folderze utwórz nowy plik tekstowy i nadaj mu dokładnie tę nazwę:

    docker-compose.yml

Otwórz ten plik w dowolnym edytorze tekstu (takim jak VS Code lub Notatnik),
wklej dokładnie poniższy kod i zapisz plik:

```
    services:
      joomla:
        image: joomla:latest
        ports:
          - "8080:80"
        environment:
          - JOOMLA_DB_HOST=db
          - JOOMLA_DB_USER=joomla
          - JOOMLA_DB_PASSWORD=joomlapass
          - JOOMLA_DB_NAME=joomladb
        depends_on:
          - db
      db:
        image: mariadb:10.11
        environment:
          - MYSQL_ROOT_PASSWORD=rootpass
          - MYSQL_DATABASE=joomladb
          - MYSQL_USER=joomla
          - MYSQL_PASSWORD=joomlapass
        volumes:
          - db_data:/var/lib/mysql
    volumes:
      db_data:
```

### Uruchamianie środowiska

Otwórz terminal (lub PowerShell w systemie Windows), przejdź do folderu
`joomla-docker` i uruchom:

```
    docker compose up -d
```

Przy pierwszym uruchomieniu Docker pobierze obrazy Joomla i MariaDB, co może
potrwać minutę lub dwie, zależnie od szybkości połączenia internetowego.
Później każde kolejne uruchomienie będzie niemal natychmiastowe, jak widać
poniżej.

![Wynik uruchomienia docker w terminalu](../../../en/images/hosting-local/docker-setup/02-docker-setup-terminal-transcript.png)

### Instalator Joomla

Otwórz przeglądarkę i przejdź do `http://localhost:8080`. Powinien pojawić się
ekran instalacji Joomla.

![Konfiguracja instalatora Joomla — nazwa witryny](../../../en/images/hosting-local/docker-setup/03-docker-setup-joomla-installer-sitename.png)

Na pierwszym ekranie wprowadź nazwę witryny i dane administratora.

![Dane logowania instalatora Joomla](../../../en/images/hosting-local/docker-setup/04-docker-setup-joomla-installer-login-data.png)

Po przejściu do ekranu **Konfiguracja bazy danych** większość osób napotyka
problem:

**Nie wpisuj `localhost` jako nazwy hosta.**

Ponieważ baza danych działa we własnym kontenerze, Joomla potrzebuje nazwy
usługi kontenera — nie localhost. Użyj dokładnie następujących wartości:

- **Typ bazy danych:** MySQLi
- **Nazwa hosta:** `db`
- **Nazwa użytkownika:** `joomla`
- **Hasło:** `joomlapass`
- **Nazwa bazy danych:** `joomladb`

![Konfiguracja bazy danych w instalatorze Joomla](../../../en/images/hosting-local/docker-setup/05-docker-setup-joomla-installer-database-config.png)

Przeklikaj kolejne kroki, zakończ instalację i gotowe.

Po zakończeniu pracy na dany dzień uruchom `docker compose stop`, aby
wstrzymać kontenery i zwolnić pamięć. Przy następnym uruchomieniu witryna
będzie dokładnie w miejscu, w którym ją zostawiono.

------------------------------------------------------------------------

### Typowe problemy

- **Strona pod adresem localhost:8080 nie ładuje się od razu po uruchomieniu:** Kontener
  bazy danych potrzebuje kilku sekund na zakończenie inicjalizacji. Odczekaj
  30 sekund i odśwież stronę.
- **Port 8080 jest już używany:** Zmień `"8080:80"` na `"8081:80"` w pliku
  compose i uzyskaj dostęp pod adresem `localhost:8081`.
- **Kontenery zostały uruchomione, ale Joomla wyświetla błąd bazy danych:** Sprawdź
  ponownie, czy wartość pola Nazwa hosta w instalatorze to `db`, a nie
  `localhost`.

### Porada eksperta: dostęp do plików Joomla na potrzeby programowania

Obecnie witryna Joomla działa, ale rzeczywiste pliki PHP są ukryte
wewnątrz kontenera Docker. Jeśli chcesz współtworzyć Joomla,
testować PR-y lub pisać własne wtyczki, potrzebujesz tych plików na
swoim komputerze, aby móc otworzyć je w VS Code lub ulubionym edytorze.

Aby zsynchronizować pliki z kontenera z lokalnym dyskiem twardym,
wystarczy dodać dwie linie (`volumes: `) i (`- ./site_joomla:/var/www/html`)
do sekcji `joomla` w pliku `docker-compose.yml`, jak pokazano poniżej:

```yml
services:
  joomla:
    image: joomla:latest
    ports:
      - "8080:80"
    volumes:
      - ./site_joomla:/var/www/html
    # ... (rest of your settings)
```

**Co to robi:** 

Następnym razem, gdy uruchomisz `docker compose up -d`, Docker automatycznie
utworzy folder o nazwie `site_joomla` obok pliku compose. Następnie
skopiuje do tego folderu całe jądro Joomla (w tym panel administratora,
komponenty i szablony).

![Eksplorator IDE z instalacją Joomla w Dockerze](../../../en/images/hosting-local/docker-setup/06-docker-setup-ide-explorer.png)

Wszelkie zmiany kodu wprowadzone w tym folderze na komputerze zostaną natychmiast
zaktualizowane w uruchomionym kontenerze! Możesz teraz w pełni rozpocząć lokalne
programowanie.

### Dodatkowa porada 1: testowanie określonych wersji Joomla i PHP

Podczas testowania PR-ów opiekunowie projektu często poproszą Cię o
przetestowanie określonych wersji PHP. W przypadku XAMPP obniżenie lub
podwyższenie wersji PHP jest koszmarem. W przypadku Dockera zajmuje to dwie sekundy.

Zamiast używać `image: `**`joomla:latest`** w pliku
**`docker-compose.yml`**, możesz określić dokładne wersje za pomocą tagów. Na
przykład, jeśli musisz przetestować **Joomla 5.2** na **PHP 8.3**, po prostu
zmień tę jedną linię na: **`image: joomla:5.2-php8.3-apache`**

Uruchom ponownie **`docker compose up -d`**, a Docker natychmiast zamieni
środowisko serwera. Wszystkie dostępne tagi wersji znajdziesz na
<a href="https://hub.docker.com/_/joomla" class="ng-star-inserted"
target="_blank" rel="noopener" data-hveid="0"
data-ved="0CAAQ_4QMahgKEwjl8vi347CTAxUAAAAAHQAAAAAQkgI">oficjalnej stronie Joomla
w Docker Hub</a>.

### Dodatkowa porada 2: dodawanie phpMyAdmin

Jeśli korzystasz z **XAMPP**, możesz tęsknić za wizualnym
interfejsem do przeglądania bazy danych. Możesz łatwo dodać **phpMyAdmin** do
swojej konfiguracji, dodając nowy **blok usługi** na końcu pliku
**`docker-compose.yml`**:

```yml
    phpmyadmin:
        image: phpmyadmin/phpmyadmin:latest
        ports:
          - "8081:80"
        environment:
          - PMA_HOST=db
        depends_on:
          - db
```

Uruchom ponownie kontenery, a następnie uzyskasz dostęp do phpMyAdmin, przechodząc
w przeglądarce pod adres **http://localhost:8081**. Zaloguj się, używając **`joomla`**
jako nazwy użytkownika i **`joomlapass`** jako hasła.

*Przetłumaczone przez openai.com*

