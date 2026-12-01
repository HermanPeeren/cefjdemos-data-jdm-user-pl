<!--
{
    "source": "https://docs.joomla.org/Visual_Studio_Code_Primer",
    "title": "Wprowadzenie do Visual Studio Code",
    "description": " ",
    "author": ""
}
-->

## VS Code — popularne bezpłatne IDE

Z Wikipedii:

> Visual Studio Code, często nazywany również VS Code, to edytor
> kodu źródłowego stworzony przez firmę Microsoft dla systemów Windows,
> Linux i macOS. Jego funkcje obejmują obsługę debugowania,
> wyróżnianie składni, inteligentne uzupełnianie kodu, fragmenty kodu,
> refaktoryzację kodu oraz wbudowaną obsługę Git. Użytkownicy mogą
> zmieniać motyw, skróty klawiaturowe i preferencje, a także instalować
> rozszerzenia dodające dodatkowe funkcje.

## Instalacja

Domyślna strona witryny VS Code zawiera rozwijaną listę dla każdej
obsługiwanej platformy. Najprawdopodobniej Twoja platforma jest już
wybrana. Wystarczy więc pobrać i zainstalować program, aby rozpocząć
pracę.

### Rozpoczęcie pracy

Strona VS Code *Rozpoczęcie pracy* zawiera kilka elementów *Start*,
listę elementów *Ostatnie* oraz krótką listę *Samouczków*. Jeśli
dopiero zaczynasz korzystać z VS Code, warto je obejrzeć. Zajmują tylko
kilka minut.

Dokumentacja VS Code jest dostępna z menu *Pomoc / Dokumentacja*.
Warto obejrzeć [filmy wprowadzające](https://code.visualstudio.com/docs/getstarted/introvideos).
Każdy z nich trwa od 2 do 6 minut i stanowi doskonałe wprowadzenie do
funkcji VS Code.

Oficjalna dokumentacja jest właściwym miejscem, jeśli chcesz znaleźć
konkretne informacje.

### Rozszerzenia VS Code

VS Code może być używany do pracy z dowolnym rodzajem tekstu, w tym z
wieloma językami programowania. Działa z JavaScriptem bez dodawania
rozszerzeń. Inne języki są wykrywane na podstawie kontekstu, więc jeśli
zaczniesz tworzyć i zapisywać kod PHP, prawdopodobnie pojawi się monit o
zainstalowanie pakietu PHP Support.

Kliknij ikonę *Rozszerzenia* na lewej stronie *Paska aktywności*, aby
zobaczyć, co zostało zainstalowane i co jest zalecane. Potrzebne będzie
rozszerzenie PHP Debug!

### Układ ekranu VS Code

Oto kilka terminów używanych w kolejnych instrukcjach:

- **Pasek aktywności** — wąski pasek po lewej stronie ekranu. Wybierz
  dowolną ikonę, aby otworzyć lub zamknąć główny pasek boczny.
- **Główny pasek boczny** — po otwarciu pokazuje szczegóły wybranej
  aktywności.
- **Pasek stanu** — znajduje się u dołu ekranu. Pokazuje, co się dzieje.
- **Panel** — obszar pod edytorami tekstu służący do wyświetlania
  innych informacji.

Wybierz ikonę układu w prawym górnym rogu, aby otworzyć lub zamknąć
dowolny z tych elementów.

## Tworzenie rozszerzenia Joomla

Aby utworzyć rozszerzenie, należy stworzyć plik zip, który można
zainstalować w działającej witrynie Joomla. Potrzebny jest więc folder
zawierający kod. Powinien on znajdować się w osobistej przestrzeni
plików na laptopie lub komputerze stacjonarnym używanym do lokalnego
tworzenia. Nie powinien znajdować się w drzewie witryny. Możesz na
przykład użyć folderu *~/jextensions* do przechowywania podfolderów dla
różnych rozszerzeń. Ja używam *~/git*, ponieważ jest krótki i łatwy do
wpisania, choć może to być mylące, ponieważ każdy podfolder korzysta z
oddzielnego repozytorium git.

### Przykładowy kod

Jeśli chcesz popracować nad przykładowym kodem, w serwisie GitHub
dostępne jest rozszerzenie o nazwie *mod_debugme*. Jak sugeruje nazwa,
jest to moduł zawierający kilka błędów. Oprócz kodu modułu znajduje się
tam plik *build.xml*, ilustrujący jeden ze sposobów automatyzacji
budowania na potrzeby testowania i tworzenia pliku zip.

Moduł jest przeznaczony do wyświetlania kilku najbliższych (domyślnie
3) wydarzeń (urodzin) z listy przechowywanej w tabeli bazy danych. Można
sobie wyobrazić wykorzystanie go w witrynie biurowej lub rodzinnej, w
oczekiwaniu na ciasto.

Najlepiej rozpocząć pracę, korzystając z poleceń git w wierszu poleceń.
Najpierw utwórz folder na kod, a następnie sklonuj zdalne
repozytorium:
```sh
    mkdir ~/git
    cd ~/git
    git clone https://github.com/ceford/j4xdemos-mod-debugme
```

Odpowiedź powinna pojawić się w ciągu zaledwie kilku sekund:
```sh
    Cloning into 'j4xdemos-mod-debugme'...
    remote: Enumerating objects: 23, done.
    remote: Counting objects: 100% (23/23), done.
    remote: Compressing objects: 100% (16/16), done.
    remote: Total 23 (delta 3), reused 23 (delta 3), pack-reused 0
    Unpacking objects: 100% (23/23), done.
```

Poświęć chwilę na przejrzenie zawartości folderu:
```sh
    cd j4xdemos-mod-debugme
    ls -al
    total 16
    drwxr-xr-x   6 ceford  staff   192  2 Sep 17:48 .
    drwxr-xr-x   3 ceford  staff    96  2 Sep 17:48 ..
    drwxr-xr-x  12 ceford  staff   384  2 Sep 17:48 .git
    -rw-r--r--   1 ceford  staff  1402  2 Sep 17:48 README.md
    -rw-r--r--   1 ceford  staff   927  2 Sep 17:48 build.xml
    drwxr-xr-x   8 ceford  staff   256  2 Sep 17:48 mod_debugme
```

Folder *.git* zawiera informacje o repozytorium. Plik *README.md* jest
dokumentem Markdown opisującym to repozytorium. Plik *build.xml* służy do
budowania rozszerzenia za pomocą zewnętrznego narzędzia Phing — opisanego
później. Folder *mod_debugme* zawiera kod rozszerzenia.

### Instalacja w Joomla

Skompresuj folder rozszerzenia, aby utworzyć instalowalny plik zip:
```sh
    zip -r mod_debugme.zip mod_debugme
```

Możesz teraz zainstalować plik zip w witrynie Joomla używanej do
testowania. Po instalacji musisz utworzyć moduł witryny i przypisać go
do pozycji modułu. Ponieważ jest to uszkodzony moduł, na czas pracy nad
nim możesz przypisać go do pozycji na *Wszystkich stronach*; możesz też
przypisać go do pozycji na pojedynczej stronie albo umieścić go w
artykule, który ma własną pozycję menu.

Po instalacji usuń plik zip.

### Włącz tryb debugowania

W konfiguracji globalnej Joomla ustaw opcję *Debugowanie systemu* na *Tak*,
a opcję *Raportowanie błędów* na *Maksymalne*.

Po otwarciu strony zawierającej moduł z błędem zobaczysz ślad stosu
informujący, gdzie wystąpił błąd.

![ślad stosu w VS Code](../../../en/images/test-installations/visual-studio-code-primer/01-vscode-primer-stack-trace.png)

Czasami błąd w kodzie znajduje się w pierwszym wierszu śladu stosu.
W przeciwnym razie, jeśli błąd wystąpił w kodzie biblioteki, na przykład
w wyniku przekazania nieprawidłowych danych do funkcji bazy danych, błąd
w kodzie może znajdować się niżej na liście wywołań funkcji.

## Otwórz folder rozszerzenia w VS Code

W VS Code użyj pozycji menu Plik / Otwórz folder, aby znaleźć i otworzyć
folder zawierający lokalną kopię kodu rozszerzenia *mod_debugme*.
Powinien zostać wyświetlony widok podobny do poniższego:

![widok folderu w VS Code](../../../en/images/test-installations/visual-studio-code-primer/02-vscode-primer-screen.png)

Problem może udać się zdiagnozować po prostu przez przeczytanie kodu.
W przypadku błędu *Nie znaleziono klasy „DebugHelper”* zauważysz, że kilka
wierszy wcześniej zakomentowano instrukcję *use*.
Zapomnienie o dodaniu instrukcji *use* jest częstym błędem podczas
wstępnego tworzenia kodu!

Napraw ten problem, a następnie ponownie skompresuj i zainstaluj moduł.
Ten krok staje się nieco uciążliwy, gdy występuje wiele problemów.
Właśnie w takich sytuacjach przydatne okazują się narzędzia do budowania.

## Phing

Phing to narzędzie wiersza poleceń dostępne na wszystkich platformach,
używane do budowania pakietów oprogramowania na podstawie instrukcji
zapisanych w pliku XML, domyślnie o nazwie build.xml. Podczas pracy
z kodem rozszerzeń można go użyć do dwóch celów:

- kopiowania zmienionych plików z folderu źródłowego rozszerzenia do
  odpowiednich miejsc w folderze witryny;
- generowania nowego pliku ZIP na potrzeby nowych instalacji.

Pobierz i zainstaluj Phing. Dostępne są również inne narzędzia do
budowania! Możesz zainstalować Phing we własnym folderze bin lub w
systemowym folderze bin. Musisz zapamiętać ścieżkę do kodu Phing. W tym
przykładzie jest to *~/bin/phing-latest.phar*. Możesz wypróbować go
z wiersza poleceń po przejściu do folderu zawierającego kod rozszerzenia:
```sh
    cd ~/git/j4xdemos-mod-debugme
    php ~/bin/phing-latest.phar
```

Odpowiedź:
```sh
    Buildfile: /Users/ceford/git/j4xdemos-mod-debugme/build.xml

    mod_debugme > main:
          ... Any copied files will be mentioned here
          [zip] Building zip: /Users/ceford/zips/mod_debugme.zip

    BUILD FINISHED

    Total time: 0.0863 seconds
```

## Zadania VS Code

Aby uruchamiać Phing z poziomu VS Code, musisz utworzyć plik *tasks.json*
w folderze *.vscode* znajdującym się w katalogu głównym folderu
*j4xdemos-mod-debugme*. Jeśli ten ostatni folder nie istnieje, najpierw
go utwórz. Następnie utwórz plik *tasks.json* i wprowadź następujący kod:
```json
    {
        // See https://go.microsoft.com/fwlink/?LinkId=733558
        // for the documentation about the tasks.json format
        "version": "2.0.0",
        "tasks": [
          {
            "label": "Build mod_debugme",
            "type": "shell",
            "command": "php ~/bin/phing-latest.phar",
            "windows": {
              "command": "php ~/bin/phing-latest.phar"
            },
            "group": "build",
            "presentation": {
              "reveal": "always",
              "panel": "shared"
            }
          }
        ]
    }
```

Użytkownicy systemu Windows muszą poprawić polecenie właściwe dla
systemu Windows. Teraz możesz zbudować rozszerzenie, używając menu
*Terminal / Uruchom zadanie kompilacji*. Wynik polecenia powinien pojawić
się w panelu Terminala pod obszarem edycji.
```sh
      *  Executing task: php ~/bin/phing-latest.phar

    Buildfile: /Users/ceford/git/gitdemo/j4xdemos-mod-debugme/build.xml

    mod_debugme > main:

          [zip] Nothing to do: /Users/ceford/zips/mod_debugme.zip is up to date.

    BUILD FINISHED

    Total time: 0.1031 seconds

     *  Terminal will be reused by tasks, press any key to close it.
```

Mogą pojawić się niezrozumiałe komunikaty o błędach. Najbardziej
prawdopodobną przyczyną są nieprawidłowe ścieżki do folderów w pliku
*build.xml* albo brak utworzonego folderu. To po prostu kolejny rodzaj
problemu wymagającego debugowania!

## Debugowanie

Pierwszy błąd powinno dać się naprawić przez analizę kodu. Bardziej
złożone problemy wymagają przechodzenia przez kod krok po kroku za pomocą
debuggera. Umożliwia to sprawdzanie zmiennych, aby upewnić się, że
zawierają oczekiwane wartości, na przykład podczas przekazywania
argumentów do funkcji bibliotecznych.

### Ustawienia *php.ini*

Aby skonfigurować debugowanie za pomocą Xdebug, musisz dodać kilka wpisów
na początku pliku *php.ini*.
```ini
    zend_extension="xdebug.so"
    xdebug.mode="debug"
    xdebug.client_port=9003
    xdebug.start_with_request = yes
```

Po zapisaniu zmian uruchom ponownie serwer Apache.

### Dodaj okno witryny

Folder rozszerzenia zawiera tylko kilka plików — są to ***źródła*** plików
zainstalowanych w witrynie. Debugowanie w czasie działania wymaga
ustawienia punktów przerwania w plikach ***witryny***, dlatego potrzebujesz
dostępu do tych plików. Możesz użyć menu *Plik / Dodaj folder do obszaru
roboczego...*, aby dodać folder witryny do obszaru roboczego. Istnieje
jednak duże prawdopodobieństwo, że zaczniesz modyfikować pliki witryny
zamiast plików źródłowych. Dlatego prawdopodobnie najlepiej otworzyć
osobne okno VS Code na potrzeby debugowania.

- **Otwórz nowe okno:** W menu VS Code wybierz *Plik / Nowe okno*,
  a następnie wybierz folder zawierający witrynę Joomla.
- **Otwórz folder:** W nowo otwartym oknie wybierz z menu VS Code opcję
  *Plik / Otwórz folder...*. Znajdź folder witryny i wybierz go. Na
  głównym pasku bocznym powinna pojawić się lista wszystkich plików
  witryny Joomla.

### Konfiguracja uruchamiania

Aby debugowanie faktycznie działało w VS Code, potrzebujesz konfiguracji
uruchamiania. W katalogu głównym witryny utwórz folder o nazwie *.vscode*
(zwróć uwagę na początkową kropkę), zawierający plik *launch.json* z
następującą zawartością:
```json
    {
        "configurations": [
            {
                "name": "Listen for XDebug",
                "type": "php",
                "request": "launch",
                "hostname": "0.0.0.0",
                "port": 9003,
                "stopOnEntry": true,
                "pathMappings": {
                    "/Users/ceford/Sites/j421rc2": "${workspaceFolder}"
                }
            }
        ]
    }
```

Pamiętaj, aby zastąpić element pathMappings w tym przykładzie rzeczywistą
wartością pathMappings używaną w Twojej witrynie. Element stopOnEntry
wstrzyma wykonywanie w pierwszym wierszu wykonanego kodu PHP.

### Debugowanie *mod_debugme*

Teraz możesz znaleźć i naprawić błędy w zainstalowanym module.

- **Znajdź kod modułu:** Znajdź pierwszy błąd w wierszu 16 pliku
  JROOT/modules/mod_debugme/mod_debugme.php.
- **Ustaw punkt przerwania:** Kliknij w obszarze po lewej stronie numeru 16. Po
  najechaniu pojawi się jasnoczerwona kropka, która po kliknięciu zmieni się
  w pełni czerwoną, wskazując, że ustawiono punkt przerwania.
- **Rozpocznij debugowanie:** Z menu VS Code wybierz *Run / Start Debugging*.
  W przeglądarce odśwież witrynę. Okno VS Code powinno pojawić się ponownie
  z zatrzymanym kodem w pierwszym wierszu pliku *index.php* witryny.
  U góry ekranu znajduje się kilka ikon służących do sterowania procesem
  debugowania. Ich znaczenie powinno być oczywiste. Jeśli nie, sprawdź je
  w sekcji Help / Documentation programu VS Code.
- **Kontynuuj:** Wybierz przycisk kontynuowania — kod będzie wykonywany aż do
  pierwszego punktu przerwania. Przeanalizuj kod, aby zobaczyć, na czym polega
  problem.
- **Najechanie:** Po najechaniu na zmienną, której przypisano wartość, pojawi
  się mała etykietka narzędzia podsumowująca atrybuty tej zmiennej. Dla zmiennych,
  którym nie przypisano wartości, etykietka narzędzia się nie pojawi.
- **Zmienne:** Lewa kolumna zawiera więcej informacji o stanie kodu w punkcie
  przerwania. Jest ich zbyt wiele, aby omówić je tutaj. Przeglądaj je
  w razie potrzeby!
- **Zatrzymaj debugowanie:** Najlepiej wybrać ikonę kontynuowania, ponieważ
  w przeciwnym razie strona internetowa zostanie wyświetlona jako pusta.
  Możesz też użyć przycisku zatrzymywania albo menu Run / Stop Debugging.

### Naprawianie błędu

**Pamiętaj:** Nie naprawiaj błędu w kodzie witryny! Napraw go w kodzie
źródłowym!

Napraw kod źródłowy, a następnie użyj opcji *Terminal / Run Build Task...*.

Uruchom ponownie debugowanie.

### Wskazówki

Kilka mniej oczywistych problemów:

- Naprawiasz pierwszy błąd, ale kod nadal zatrzymuje się w tym wierszu. Sprawdź
  plik mod_debugme.xml, aby zobaczyć, gdzie zdefiniowano źródło klas
  korzystających z przestrzeni nazw. Po naprawieniu kodu źródłowego musisz
  ponownie zainstalować plik zip albo usunąć plik
  *administrator/cache/autoload_psr4.php*. Gdy go brakuje, Joomla odbudowuje
  ten plik na podstawie plików manifestu. Jeśli jednak zawiera nieprawidłowy
  lub brakujący wpis, nie zostanie on naprawiony, dopóki rozszerzenie nie
  zostanie ponownie zainstalowane.
- Czasami trzeba ustawić punkt przerwania kilka wierszy przed wierszem,
  w którym występuje błąd, szczególnie jeśli chcesz sprawdzić wartości
  przekazywane do wywołań funkcji.
- Tabela *xxx.yyy\\debugme* nie istnieje. Ach tak, kod tworzący tabelę podczas
  instalacji i usuwający ją podczas odinstalowywania nigdy nie został utworzony.
  Musisz uruchomić zapytanie SQL w phpMyAdmin, korzystając z zawartości pliku
  *mod\\debugme.sql*. Pamiętaj, aby zmienić *\#\\* w nazwach tabel na prefiks
  swojej bazy danych. Jeśli nadal występują błędy, sprawdź nazwę tabeli
  w kodzie.

## Zrzut ekranu

Po naprawieniu wszystkiego możesz zobaczyć coś takiego:

![widok witryny modułu debugowanego w VS Code](../../../en/images/test-installations/visual-studio-code-primer/03-vscode-primer-debugme-fixed.png)

Dni ciasta?

## Odnośniki

Dokumentacja Joomla!: [Visual Studio Code](https://docs.joomla.org/Visual_Studio_Code) obejmuje również konfigurację innych narzędzi, takich jak CodeSniffer i PHPUnit.

*Przetłumaczone przez openai.com*