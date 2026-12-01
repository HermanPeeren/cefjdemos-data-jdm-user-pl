<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "Laragon dla systemu Windows",
    "description": " ",
    "author": ""
}
-->

## Konfigurowanie lokalnego środowiska Joomla za pomocą Laragon

Laragon to lekkie narzędzie dla systemu Windows, które obsługuje Apache, MySQL i
PHP w ramach jednej prostej instalacji. Bez plików konfiguracyjnych, bez ręcznej
konfiguracji — wystarczy pobrać, uruchomić i rozpocząć tworzenie/testowanie Joomla. Zobacz ten artykuł
w Joomla Community Magazine: [Laragon: The Effortless, High-Performance
AMP Server for Windows](https://magazine.joomla.org/all-issues/october-2025/laragon-the-effortless,-high-performance-amp-server-for-windows).

Ten przewodnik przeprowadzi Cię od zera do działającej lokalnej witryny Joomla i
obejmuje również drobną niedogodność interfejsu w najnowszej wersji, którą łatwo naprawić,
gdy już wiadomo, co się dzieje.

### Pobieranie i instalowanie Laragon

Aby rozpocząć, przejdź do oficjalnej [strony pobierania
Laragon](https://laragon.org/download). Pobierz pełną wersję Laragon
(obecnie v8.6.1), ponieważ zawiera wszystko, czego potrzebujesz (między innymi Apache,
MySQL i najnowsze wersje PHP), od razu po instalacji.
Możesz również pobrać bezpośrednio [instalator](https://github.com/leokhoa/laragon/releases/download/8.6.1/laragon-wamp.exe).

Po pobraniu pliku `.exe` kliknij go dwukrotnie, aby rozpocząć
instalację.

**Uwaga dotycząca programu Windows Defender:** Ponieważ Laragon jest zaawansowanym
narzędziem deweloperskim, funkcja Windows Defender SmartScreen może zablokować jego uruchomienie i wyświetlić
niebieski ekran ostrzegawczy. Jest to normalne — po prostu kliknij **Więcej informacji**,
a następnie kliknij przycisk **Uruchom mimo to**, który pojawi się na dole.

![ostrzeżenie dotyczące ochrony podczas instalacji laragon](../../../en/images/hosting-local/laragon-setup-windows/01-laragon-setup-windows-protected-warning.png)

Przejdź przez kreator instalacji. Ustawienia domyślne są w zupełności wystarczające,
ale zwróć uwagę na te dwa ważne szczegóły:

1.  **Lokalizacja docelowa:** Pozostaw folder instalacyjny jako
    `C:\laragon`. Zainstalowanie programu głęboko w folderze `Program Files` lub
    `Documents` może później czasami powodować problemy z uprawnieniami.
2.  **Opcje instalacji:** Upewnij się, że pole wyboru **Automatyczne hosty wirtualne** jest
    zaznaczone. Ta funkcja nadaje lokalnej witrynie Joomla przejrzysty adres
    (np. `http://myjoomla.test`) zamiast surowego adresu IP.

![opcje instalacji laragon](../../../en/images/hosting-local/laragon-setup-windows/02-laragon-setup-options.jpg)

Po zakończeniu instalacji uruchom ponownie komputer. (Kreator instalacji
poprosi Cię o wykonanie tej samej czynności)

### Uruchamianie serwera i uprawnienia zapory

Otwórz Laragon z menu Start i kliknij przycisk **Uruchom wszystko**.

Ponieważ uruchamiasz serwer lokalny po raz pierwszy, system Windows musi
sprawdzić, czy jest on bezpieczny. Zobaczysz wyskakujące monity Zapory Windows Defender
z prośbą o zezwolenie na dostęp do sieci dla usług takich jak **Apache HTTP
Server**, **MySQL** i **Mailpit**.

- Po prostu kliknij **Zezwalaj na dostęp** w każdym z tych monitów.

Po udzieleniu zezwoleń Laragon uruchomi lokalne środowisko. Będziesz wiedzieć,
że wszystko działa, gdy w oknie Laragon pojawią się numery portów Apache i MySQL.

### Niedogodność „Już uruchomiony” (i jak ją naprawić)

Po zakończeniu pracy możesz kliknąć „Zatrzymaj wszystko”, aby wyłączyć Apache
i MySQL, a następnie kliknąć „X” w prawym górnym rogu, aby zamknąć
okno Laragon.

Problem polega na tym, że kliknięcie „X” nie wyłącza całkowicie
Laragon. Program nadal działa po cichu w tle. Jeśli spróbujesz ponownie otworzyć
aplikację Laragon z menu Start lub pulpitu, w prawym dolnym rogu ekranu zobaczysz
żółte ostrzeżenie z komunikatem:
**„Laragon jest już uruchomiony!”**

![powiadomienie o tym, że laragon jest już uruchomiony](../../../en/images/hosting-local/laragon-setup-windows/03-laragon-setup-already-running-notice.png)

**Pułapka:** Jeśli klikniesz „X” na tym małym żółtym ostrzeżeniu, aby je zamknąć,
główne okno Laragon również zniknie, przez co całkowicie stracisz dostęp do panelu
sterowania. (Uwaga: od czasu do czasu może również pojawić się wyskakujące okno z licencją,
które powoduje podobne zawieszenie interfejsu).

**Rozwiązanie:** Jeśli interfejs zniknie lub się zawiesi, wystarczy wymusić zamknięcie
procesu działającego w tle i rozpocząć od nowa. To bardzo proste:

1.  Naciśnij `Ctrl + Shift + Esc` na klawiaturze, aby otworzyć **Menedżera
    zadań systemu Windows**.
2.  Wyszukaj **Laragon** na liście uruchomionych procesów.
3.  Kliknij go prawym przyciskiem myszy i wybierz **Zakończ zadanie**.

To wszystko! Proces działający w tle i powodujący problem został bezpiecznie zakończony. Możesz
teraz otworzyć Laragon z menu Start, a program załaduje się prawidłowo,
umożliwiając kliknięcie „Uruchom wszystko” bez żadnych błędów.

### Obsługa wyskakujących okien licencyjnych (ekranów „Nag”)

Laragon jest bezpłatny do użytku w celach niekomercyjnego tworzenia
i testowania bez konieczności zakupu licencji. Jednak po pewnym czasie
korzystania z aplikacji prawdopodobnie pojawi się monit „Klucz licencyjny”
zachęcający do wsparcia projektu.

Ponieważ korzystasz z wersji bezpłatnej, możesz po prostu zamknąć te
ekrany, ale należy spodziewać się określonej sekwencji:

1.  Główne okno **Klucz licencyjny** pojawi się nad interfejsem Laragona.
    Kliknij tekst **Zamknij** lub „X”.<br>
    ![okno klucza licencyjnego konfiguracji laragona](../../../en/images/hosting-local/laragon-setup-windows/04-laragon-setup-license-key-window.png)

2.  Natychmiast po jego zamknięciu pojawi się drugie wyskakujące okno
    **Ostrzeżenie**, przypominające, że Laragon działa bez licencji.
    Kliknij **OK** lub „X”.<br>
    ![ostrzeżenie o braku licencji w konfiguracji laragona](../../../en/images/hosting-local/laragon-setup-windows/05-laragon-setup-no-license-warning.png)

3.  Po zamknięciu tego drugiego ostrzeżenia Laragon może automatycznie
    otworzyć przeglądarkę internetową i przekierować Cię na stronę
    `https://laragon.org/key`. Możesz po prostu zamknąć tę kartę przeglądarki.
4.  Po powrocie do interfejsu Laragona i kliknięciu **Uruchom wszystko**,
    aby ponownie uruchomić serwer, może być konieczne ponowne przejście
    przez dokładnie te same dwa wyskakujące okna.

Po zamknięciu ich po raz drugi wyskakujące okna znikną i będziesz mieć
pełną swobodę korzystania z Laragona!

*(Uwaga: Jeśli w dowolnym momencie podczas wyświetlania tych okien
interfejs Laragona zawiesi się i przestanie reagować na kliknięcia,
pamiętaj o użyciu skrótu `Ctrl + Shift + Esc` do otwarcia Menedżera zadań,
opisanego w poprzednim kroku, aby zakończyć proces działający w tle
i rozpocząć od nowa)*

### Tworzenie bazy danych dla Joomla

Przed zainstalowaniem Joomla potrzebujesz pustej bazy danych do
przechowywania jego danych. Laragon zawiera wbudowany menedżer baz danych
o nazwie HeidiSQL, więc wszystko, czego potrzebujesz, jest już dostępne.

1.  Upewnij się, że usługi Laragona są uruchomione (kliknij
    **Uruchom wszystko**).
2.  Kliknij przycisk **Baza danych** w głównym interfejsie Laragona.
3.  Otworzy się okno Menedżera sesji. Laragon automatycznie uzupełni
    domyślne dane logowania lokalnego (Użytkownik: `root`, Hasło:
    *\[pozostaw puste\]*).
4.  Kliknij przycisk **Otwórz** na dole.<br>    
    **Rozwiązywanie problemów: błąd „Access denied for user 'root'@'localhost'”
    : ** Jeśli po kliknięciu przycisku **Otwórz** natychmiast pojawi się
    błąd nieudanego połączenia, nie martw się! Zwykle oznacza to, że w tle
    działa inny program MySQL (np. XAMPP lub MySQL Workbench), który blokuje
    Laragonowi dostęp do portu bazy danych (port 3306).<br>
    ![rozwiązywanie problemów z dostępem w konfiguracji laragona](../../../en/images/hosting-local/laragon-setup-windows/06-laragon-setup-troubleshooting.jpg)

    **Rozwiązanie:**
    1.  Naciśnij klawisz Windows, wpisz **Usługi** i naciśnij Enter.
    2.  Przewiń listę w dół, aby znaleźć **MySQL**, **MySQL80** lub **MariaDB**.
    3.  Kliknij prawym przyciskiem myszy uruchomioną usługę i wybierz
        **Zatrzymaj**.
    4.  Wróć do Laragona, kliknij **Zatrzymaj wszystko**, a następnie
        **Uruchom wszystko**, po czym spróbuj ponownie kliknąć **Otwórz**
        w Menedżerze sesji. Połączenie powinno zostać nawiązane bez błędu.
5.  Po pomyślnym połączeniu i przejściu do menedżera baz danych HeidiSQL
    spójrz na kolumnę po lewej stronie. Kliknij prawym przyciskiem myszy
    nazwę serwera (zwykle oznaczoną jako `Laragon.MySQL` lub `127.0.0.1`).
6.  Najedź kursorem na **Utwórz nowy** i wybierz **Baza danych**.
7.  Pojawi się małe okno dialogowe. Wpisz prostą nazwę bazy danych w polu
    „Nazwa” (na przykład: `joomla_dev`). Możesz pozostawić listę rozwijaną
    „Sortowanie” z ustawieniem domyślnym.
8.  Kliknij **OK**.

Nowa baza danych pojawi się na liście po lewej stronie. To wszystko!
Możesz teraz całkowicie zamknąć okno menedżera baz danych.

### Przygotowanie plików Joomla

Teraz, gdy serwer i baza danych są gotowe, czas umieścić pliki Joomla
na swoim miejscu. Sposób wykonania tego kroku zależy wyłącznie od tego,
co chcesz osiągnąć dzięki tej lokalnej konfiguracji:

**Metoda 1: Tworzenie standardowej witryny** Jeśli chcesz po prostu
zbudować witrynę lub przetestować rozszerzenia, potrzebujesz standardowej
stabilnej wersji.

- Przejdź do oficjalnej [strony pobierania Joomla](https://downloads.joomla.org) 
  i pobierz najnowszy plik `.zip` **Full Package**.

**Metoda 2: Testowanie PR społeczności (testowanie poprawek)** Jeśli chcesz
pomóc społeczności, testując poprawki i Pull Requesty, potrzebujesz
gotowego pakietu zawierającego absolutnie najnowszy kod.

- **Nightly Build:** Pobierz najnowszy plik `.zip` Nightly Build ze strony
  [Nightly Builds](https://developer.joomla.org/nightly-builds.html).
  Pakiety te są generowane każdej nocy i doskonale nadają się do użycia
  z komponentem Joomla Patch Tester.
- **Gotowy pakiet PR:** Alternatywnie, jeśli testujesz konkretny PR na
  GitHubie, przewiń na dół strony PR, kliknij
  **Show all checks** i znajdź odnośnik **Download Prebuilt packages**.
  ![odnośnik gotowego pakietu w konfiguracji Laragon](../../../en/images/hosting-local/laragon-setup-windows/07-laragon-setup-prebuilt-package-link.png)

**Metoda 3: Współtworzenie kodu Core** Jeśli planujesz pisać kod i
wysyłać własne Pull Requesty, potrzebujesz surowego, nieskompilowanego
kodu źródłowego.

- Sklonuj [repozytorium Joomla CMS na GitHubie](https://github.com/joomla/joomla-cms)
  bezpośrednio do środowiska Laragon za pomocą Gita.
- *Ważne:* Surowy klon z GitHuba nie uruchomi się od razu — musisz
  otworzyć Terminal Laragona i uruchomić `composer install` oraz `npm ci`
  w swoim folderze, aby zbudować zależności PHP oraz zasoby CSS/JS. (Ponieważ
  zainstalowano pełną wersję Laragona, Composer i NPM są
  już zainstalowane w systemie).

### **Umieszczanie plików w Laragonie:**

Niezależnie od wybranej metody uruchomienie plików w Laragonie
wygląda dokładnie tak samo:

1.  Otwórz interfejs Laragona i kliknij przycisk **Root**. Spowoduje to
    automatyczne otwarcie folderu `C:\laragon\www` na komputerze.
2.  W folderze `www` utwórz nowy folder dla swojego projektu. Nazwa folderu
    powinna być prosta, zapisana małymi literami i bez spacji (na przykład:
    `joomla_dev` lub `joomla_pr_test`).
3.  Umieść pliki Joomla w tym nowym folderze. (Jeśli pobrano plik
    `.zip` w ramach metody 1 lub 2, wypakuj całą jego zawartość bezpośrednio
    do tego folderu. Jeśli korzystasz z Gita w ramach metody 3, sklonuj
    repozytorium do tego folderu).
4.  Ponieważ podczas instalacji włączono opcję „Auto virtual hosts”,
    Laragon automatycznie wykorzystuje nazwę folderu do utworzenia lokalnego
    adresu internetowego. Folder o nazwie `joomla_dev` będzie więc dostępny
    w przeglądarce pod adresem `http://joomla_dev.test`.
    <br>
    **Wskazówka: utrzymuj porządek w środowiskach:** Dobrym pomysłem jest
    utworzenie różnych folderów dla różnych wersji Joomla lub konkretnych
    testów PR (np. jednego folderu o nazwie `joomla5_stable` i drugiego
    o nazwie `joomla4_dev`). Laragon bez problemu uruchomi je wszystkie
    jednocześnie, każde z własnym, czystym adresem `.test`, zapobiegając
    pomieszaniu kodu i baz danych!
    <br>
    ![foldery projektów w konfiguracji Laragon](../../../en/images/hosting-local/laragon-setup-windows/08-laragon-setup-project-folders.png)

## Uruchamianie instalatora Joomla

Masz już bazę danych, a pliki Joomla znajdują się w nowym
folderze (na przykład `C:\laragon\www\joomla_dev`). Teraz czas
zainstalować Joomla!

**Kluczowy krok: przeładuj Apache!** Jeśli Laragon był już uruchomiony
podczas tworzenia nowego folderu projektu, nie wie jeszcze, że ten folder
istnieje.

- Otwórz interfejs Laragona.

- Kliknij przycisk **„Reload”** w prawym górnym rogu. *(Wymusza to
  przeskanowanie folderu `www` przez Laragon i wygenerowanie nowego adresu
  `http://joomla_dev.test`).*

**Dokończenie konfiguracji:**

1.  Otwórz przeglądarkę internetową i wpisz automatycznie wygenerowany adres
    URL projektu (np. `http://joomla_dev.test`).
2.  Powinna natychmiast wyświetlić się strona instalatora internetowego Joomla.
3.  Wybierz język i wprowadź nazwę swojej witryny Joomla.
4.  Skonfiguruj konto Super User (pamiętaj dane logowania, ponieważ
    będą potrzebne do uzyskania dostępu do panelu administracyjnego Joomla!).
5.  Na ekranie **Konfiguracja bazy danych** wprowadź dane dostępowe do
    bazy danych Laragona utworzonej wcześniej:
    - **Typ bazy danych:** `MySQLi` (domyślnie)
    - **Nazwa hosta:** `localhost`
    - **Nazwa użytkownika:** `root`
    - **Hasło:** *\[Pozostaw to pole całkowicie puste\]*
    - **Nazwa bazy danych:** Dokładna nazwa wpisana wcześniej w HeidiSQL
      (np. `joomla_dev`).
    ![ustawienia bazy danych instalatora Joomla w konfiguracji Laragon](../../../en/images/hosting-local/laragon-setup-windows/09-laragon-setup-joomla-installer-database.png)

6.  Kliknij **Install Joomla.**

Po zakończeniu działania paska postępu zobaczysz komunikat o pomyślnym
zakończeniu — możesz teraz kliknąć **Open Site**, aby wyświetlić swoją
działającą lokalną witrynę, lub **Open Administrator**, aby zalogować się
do zaplecza Joomla.

To wszystko — lokalna witryna Joomla działa i jest gotowa do użycia.

*Przetłumaczone przez openai.com*