<!--
{
    "source": "https://docs.joomla.org/J4.x:Joomla_CLI_Installation",
    "title": "Instalacja Joomla za pomoc\u0105 CLI",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

System CMS Joomla jest zwykle instalowany za pomocą interfejsu przeglądarki internetowej. Jednak
doświadczeni użytkownicy mogą chcieć zainstalować Joomla za pomocą poleceń w interfejsie
terminala. Umożliwia to szybkie wdrażanie wielu instancji Joomla.

## Wymagania systemowe

Joomla wymaga PHP, bazy danych i serwera internetowego. Najnowsze
informacje o obsługiwanym oprogramowaniu oraz minimalnych i zalecanych
wersjach można znaleźć na stronie
<a href="https://manual.joomla.org/docs/next/get-started/technical-requirements/"
rel="noreferrer noopener">Wymagania techniczne</a>.

Instalację można przeprowadzić na dwa różne sposoby:

1.  Instalacja ręczna
2.  Automatyczna instalacja sterowana skryptem

## Instalacja ręczna

Instalacja ręczna zapewnia dobrą kontrolę nad procesem instalacji. Każdy
krok jest widoczny w terminalu i można go przerwać za pomocą `Ctrl+C` w przypadku
wprowadzenia nieprawidłowej wartości.

### Kroki do wykonania

1.  Prześlij plik instalacyjny zip lub tar na serwer internetowy.
2.  Rozpakuj plik zip lub tar.
3.  Zmień nazwę rozpakowanego folderu i przenieś go do odpowiedniego miejsca w
    głównym katalogu dokumentów serwera internetowego.
4.  Przejdź do folderu zawierającego kod Joomla i uruchom następujące
    polecenie:<br>
    `php installation/joomla.php install`
5.  Zostaną wyświetlone monity dotyczące parametrów wymaganych podczas instalacji, jak w
    poniższym przykładowym przebiegu:
```bash
php installation/joomla.php install

Install Joomla
==============

Checking system requirements...OK
Collecting configuration...

 Enter the name of your Joomla site:
 > J51
 Enter the real name of your Super User:
 > John Doe
 Set the username for your Super User account:
 > johndoe
 Set the password for your Super User account:
 >
 Enter the email address of the website Super User:
 > johndoe@example.com
 Database type. Supported: mysql, mysqli, pgsql [mysqli]:
 >
 Database host [localhost]:
 >
 Database username:
 > j4
 Database password:
 >
 Database name [joomla_db]:
 > j51
 Prefix for the database tables [u5dke_]:
 >
 Encryption for the database connection. Values: 0=None, 1=One way, 2=Two way [0]:
 >
 Relative or absolute path to the public folder []:
 >
OK
Validating DB connection...OK
Creating and populating the database...OK
Writing configuration.php and additional setup ...OK
Deleting /installation folder...OK
 [OK] Joomla has been installed
```

Po pomyślnym ukończeniu działania skryptu nowa witryna będzie dostępna
w przeglądarce internetowej.

### Uwagi

*   Zwracaj szczególną uwagę na wprowadzane dane. W skrypcie nie można cofnąć się do poprzedniego kroku. Jeśli dane są nieprawidłowe, skrypt należy przerwać.
*   Nazwa witryny Joomla pojawia się na pasku tytułu Administratora, dlatego powinna być krótka i wyróżniająca się. Można ją później zmienić.
*   Prawdziwe imię i nazwisko Superużytkownika można później zmienić.
*   Nazwa użytkownika konta Superużytkownika nie powinna być podobna do nazwy *admin*. Jest to potencjalnie niebezpieczne, ponieważ haker może ją łatwo odgadnąć.
*   Hasło użytkownika musi mieć 12 znaków.
*   Domyślnym typem bazy danych jest *mysqli*. Obsługiwane typy baz danych to MySQL (mysql) i PostgreSQL (pgsql), a także typy zgodne, takie jak MariaDB.
*   Hostem bazy danych jest niemal zawsze `localhost`. Adres IP
    lub nazwę hosta należy wprowadzić tutaj tylko wtedy, gdy odpowiedzialny
    serwer bazy danych jest zainstalowany na innym hoście. Użytkownik terminala musi jednak mieć uprawnienia do zapisu na wybranym hoście. Informacje te można uzyskać od dostawcy internetu (ISP).
*   Nazwa użytkownika bazy danych zwykle różni się od nazwy Superużytkownika.
*   Hasło do bazy danych Joomla niemal zawsze różni się od hasła Superużytkownika.
*   Domyślna nazwa bazy danych to `joomla_db`, ale często używane są także inne nazwy.
*   Prefiks tabel bazy danych jest ustawiany jako losowy ciąg pięciu znaków. Wartość ta służy do oddzielenia tabel Joomla od innych tabel znajdujących się w bazie danych, jeśli jest ona używana także przez inne aplikacje.
*   Ustawienie szyfrowania połączenia z bazą danych jest rzadko używane. Jeśli dostawca internetu (ISP) nie zaleci inaczej, pozostaw tę wartość domyślną [0].

## Automatyczna instalacja sterowana skryptem

Instalacja Joomla jest kontrolowana przez plik *joomla.php* znajdujący się w
podfolderze *installation* po rozpakowaniu pakietu Joomla. Każdy
język programowania umożliwiający wywoływanie i wykonywanie plików PHP pozwala
utworzyć skrypt automatyzujący niezbędne przygotowania i właściwą instalację
za pomocą niestandardowych zmiennych. Listę parametrów można uzyskać za pomocą
następującego polecenia:
```bash
php installation/joomla.php help install
```

Oto przykład skryptu powłoki o nazwie jinstall.sh umieszczonego w głównym folderze Joomla
utworzonym na potrzeby prostej instalacji Joomla:
```
#!/bin/bash

php installation/joomla.php install \
--site-name=SITE-NAME \
--admin-user=ADMIN-USER \
--admin-username=ADMIN-USERNAME \
--admin-password=ADMIN-PASSWORD \
--admin-email=johndoe@example.com \
--db-type=mysqli \
--db-host=localhost \
--db-user=j51 \
--db-pass=Garbage1n0ut \
--db-name=j51 \
--db-prefix=xyz12_ \
--db-encryption=0 \
--public-folder=j51
```

Po ustawieniu jego uprawnień na 700 można łatwo wywołać skrypt
z wiersza poleceń za pomocą `./jinstall.sh`, a Joomla zostanie zainstalowana dosłownie
w mgnieniu oka. Skrypt można było edytować w celu zmiany wartości zastępczych lub
można je zmienić później po zalogowaniu się do Administratora.

Jeśli korzystasz z tego rozwiązania, pamiętaj, aby usunąć skrypt jinstall.sh lub przenieść go
poza drzewo witryny internetowej, aby móc użyć go później w innym miejscu. Folder instalacyjny
jest usuwany na końcu procesu instalacji. Dlatego ponowne uruchomienie skryptu jinstall.sh
nie powiedzie się.
*Przetłumaczone przez openai.com*