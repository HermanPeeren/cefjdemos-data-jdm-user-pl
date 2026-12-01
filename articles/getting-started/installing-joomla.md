<!--
{
    "source": "https://docs.joomla.org/J4.x:Installing_Joomla",
    "title": "Instalowanie Joomla",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Pierwsza instalacja Joomla! jest bardzo łatwa. Po wykonaniu
wstępnych czynności, skonfigurowaniu środowiska hostingowego i utworzeniu
bazy danych wbudowany instalator internetowy Joomla skonfiguruje nową witrynę
w zaledwie kilka minut. Wcześniejsze czynności:

### Konfiguracja hostingu

Jeśli nie skonfigurowano jeszcze środowiska hostingowego, należy zrobić to
teraz — na usłudze hostingowej lub na komputerze lokalnym.

Ponadto niektóre ustawienia PHP muszą mieć wartości wystarczające do
zainstalowania Joomla. Ustawienia te zwykle znajdują się w pliku
konfiguracyjnym *php.ini* lub *user.ini* na serwerze. W przypadku hostingu
współdzielonego należy skontaktować się z dostawcą hostingu, aby dowiedzieć się,
jak zmienić te ustawienia, jeśli jest to możliwe. Jeśli pracujesz na serwerze
lokalnym, na przykład z użyciem
XAMPP, albo korzystasz z
VPS-a lub serwera dedykowanego, ustawienia te nie powinny Cię ograniczać
i możesz ustawić je samodzielnie.

Minimalne wartości w pliku *php.ini* przedstawiono poniżej:

- *memory_limit:* 256M
- *upload_max_filesize:* 64M
- *post_max_size:* 64M
- *max_execution_time:* 30

Można pracować z niższymi wartościami upload_max_filesize i
post_max_size, ale większe rozszerzenia nie będą mogły zostać przesłane,
co spowoduje nieprzewidywalne problemy.

### Konfiguracja bazy danych

Jeśli nie skonfigurowano jeszcze bazy danych, należy zrobić to teraz. Zostało to
opisane w samouczku [Hosting cPanel](jdocmanual?article=user/hosting/cpanel-hosting) dotyczącym usługi hostingowej
cPanel. Dostępny jest również samouczek *Tworzenie bazy danych dla Joomla!*,
który obejmuje metody dla serwera lokalnego i phpMyAdmin.

Należy zanotować podstawowe informacje o bazie danych potrzebne po rozpoczęciu
właściwej instalacji Joomla.

- Lokalizacja bazy danych, zwykle *localhost*, nawet w przypadku usługi hostingowej.
  Może to być konkretny serwer dostawcy, np. *`dbserver1.yourhost.com`*.
- Nazwa bazy danych
- Nazwa użytkownika bazy danych
- Hasło użytkownika bazy danych

## Przygotowanie do instalacji

### Pobieranie i przesyłanie plików pakietu Joomla!

Pobierz bieżące wydanie Joomla! za pomocą odnośnika na stronie
[Pobierz Joomla](https://downloads.joomla.org/)

Przenieś pobrany plik zip pakietu instalacyjnego Joomla na serwer.
W przypadku usługi hostingowej możesz użyć funkcji przesyłania w Menedżerze
plików cPanel albo klienta FTP do przesłania pobranego pliku zip Joomla
5.x na serwer. Dostępnych jest kilku klientów FTP.
Oto szczegółowe [porównanie oprogramowania klientów FTP](https://en.wikipedia.org/wiki/Comparison_of_FTP_client_software).
W razie wątpliwości użyj programu FileZilla.

Lepiej przenieść pobrany pakiet zip na serwer i rozpakować go tam niż
rozpakować go lokalnie, a następnie przenieść strukturę plików.
Zwykle pliki witryny przesyła się do folderu głównego usługi hostingowej.
Zazwyczaj nosi on nazwę `public_html`, ale występują również inne warianty,
takie jak `htdocs`, zależnie od sposobu skonfigurowania serwera przez
dostawcę hostingu. Na potrzeby Joomla można załadować pliki bezpośrednio do
*public_html* lub do utworzonego w nim podfolderu.

**Ostrzeżenie:** Jeśli rozpakujesz pliki na własnym komputerze, a następnie skopiujesz je na
serwer, pamiętaj, aby przenieść tylko foldery i pliki znajdujące się **wewnątrz**
pakietu Joomla. Jeśli rozpakujesz foldery i pliki do folderu,
na przykład o nazwie *`Joomla`*, a następnie prześlesz ten folder, witryna
będzie dostępna pod adresem *`yoursitename.com/Joomla`* zamiast
*`yoursitename.com`*. Możesz zmienić nazwę podkatalogu z Joomla na
bardziej odpowiednią dla witryny, na przykład jblog — może to być wygodne.
**Uwaga:** nazwy katalogów powinny być pisane małymi literami, bez
spacji, a do oddzielania słów należy używać znaków minus zamiast
podkreśleń.

Pliki pakietu zip można wypakować bezpośrednio na hoście za pomocą
różnych narzędzi wiersza poleceń (np. unzip), które muszą być zainstalowane
na serwerze. Jeśli usługa hostingowa korzysta z narzędzia administracyjnego
cPanel, w Menedżerze plików można nacisnąć przycisk Wyodrębnij. Oprócz tego
do tego celu można użyć bezpłatnego narzędzia innej firmy Akeeba Kickstart.
Rozpakowane pliki i katalogi zostaną umieszczone w bieżącym folderze.
Rozpakowanie na komputerze lokalnym zależy od systemu operacyjnego.
Spróbuj kliknąć prawym przyciskiem myszy i sprawdź, czy dostępne jest menu
rozpakowywania. W takim przypadku system operacyjny może umieścić pliki
w folderze o tej samej nazwie co plik zip. Po rozpakowaniu możesz usunąć
plik zip i zmienić nazwę folderu z rozpakowanymi plikami na krótką i odpowiednią
do użycia w adresie URL.

## Rozpoczęcie instalacji

Po spełnieniu powyższych wymagań, utworzeniu bazy danych i umieszczeniu
wymaganych plików Joomla możesz rozpocząć instalację Joomla. Uruchom
instalator internetowy Joomla, otwierając ulubioną przeglądarkę i przechodząc
do nazwy domeny witryny. W przypadku instalacji na serwerze hostingowym użyj
*`https://www.yoursitename.com`*. Jeśli instalujesz Joomla lokalnie,
użyj *`http://localhost/`* — powinien zostać wyświetlony ekran instalacji.

![Instalator Joomla, część 1: język instalacji i nazwa witryny](../../../en/images/getting-started/installing-joomla/01-site-name.png)

Joomla spróbuje automatycznie ustawić pole *Wybierz język* na podstawie
języka przeglądarki. W razie potrzeby możesz to zmienić.

Wprowadź następujące informacje.

- **Nazwa witryny** Nazwa Twojej witryny — można ją później zmienić
  na stronie Globalna konfiguracja witryny.

Po uzupełnieniu wszystkich danych na pierwszej stronie wybierz przycisk *Konfiguruj dane logowania*,
aby kontynuować.

## Dane logowania

Powinien teraz zostać wyświetlony ekran danych logowania.

![Instalator Joomla, część 2: dane logowania](../../../en/images/getting-started/installing-joomla/02-login-data.png)

Wprowadź następujące informacje.

- **Imię i nazwisko** Imię i nazwisko superużytkownika. W ten sposób Joomla
  będzie zwracać się do Ciebie po zalogowaniu.
- **Nazwa użytkownika konta superużytkownika** Nazwa użytkownika dla *superużytkownika*.
  Unikaj używania nazwy *admin* jako nazwy administratora!
- **Hasło administratora** Pamiętaj, że superużytkownik ma pełną kontrolę nad
  interfejsami witryny i administratora, dlatego użyj trudnego hasła.
  Użyj opcji **Mój profil** w interfejsie *administratora*, aby później je zmienić.
- **Adres e-mail superużytkownika** Adres e-mail superużytkownika. Wprowadź
  prawidłowy adres e-mail na wypadek zapomnienia hasła. Na ten adres e-mail
  otrzymasz łącze umożliwiające zmianę hasła superużytkownika.

Po uzupełnieniu wszystkich danych na drugiej stronie wybierz przycisk *Konfiguruj połączenie z bazą danych*,
aby kontynuować.

## Konfiguracja bazy danych

Wprowadź informacje dotyczące bazy danych zapisane podczas tworzenia bazy danych
na potrzeby tej instalacji.

![Instalator Joomla, część 3: konfiguracja bazy danych](../../../en/images/getting-started/installing-joomla/03-database.png)

Dla uproszczenia poniższe instrukcje dotyczą instalacji z bazą danych
MySQLi. Instrukcje na stronie instalacji są oczywiste, ale przedstawiamy je
ponownie:

- **Typ bazy danych** MySQLi to powszechnie używana baza danych
- **Nazwa hosta** Lokalizacja bazy danych. Często jest to *localhost*,
  nawet w przypadku usług hostingowych. Niektórzy dostawcy używają jednak
  określonego serwera bazy danych, takiego jak *dbserver1.yourhost.com*.
- **Nazwa użytkownika** Nazwa użytkownika używana do łączenia się z bazą danych
- **Hasło** Hasło użytkownika bazy danych (nie hasło
  administratora)
- **Nazwa bazy danych** Nazwa bazy danych
- **Prefiks tabeli** Jest generowany automatycznie jako funkcja
  bezpieczeństwa. Możesz zaakceptować losowo wygenerowaną wartość domyślną lub ją zmienić.
  Nie zapomnij tylko umieścić znaku podkreślenia (`_`) na końcu
  prefiksu.
- **Szyfrowanie połączenia** Określa sposób szyfrowania połączenia z
  bazą danych. Jeśli nie wiesz, którą opcję wybrać, najlepiej
  pozostać przy wartości domyślnej. Umożliwia to jednak przedsiębiorstwom,
  które używają uwierzytelniania jednokierunkowego lub dwukierunkowego
  dla połączenia z bazą danych, skonfigurowanie takiego połączenia.

Wszystkie te ustawienia i wiele innych można edytować na stronie Globalna konfiguracja
witryny, w sekcji *Opcje serwera*, po zakończeniu instalacji. Uwaga:
zmiana tych ustawień po instalacji spowoduje awarię instalacji, chyba że masz
pełną kopię bieżącej bazy danych używanej przez instalację Joomla. Typowe
zastosowania obejmują aktualizację nazwy użytkownika i hasła bazy danych lub
przeniesienie istniejącej instalacji na nowy serwer z innymi parametrami.

Po wybraniu przycisku *Zainstaluj Joomla* powinien zostać wyświetlony pasek
postępu instalacji Joomla.

![Instalator Joomla, część 4: pasek postępu instalacji](../../../en/images/getting-started/installing-joomla/04-installer-progress.png)

Po zakończeniu instalacji powinna zostać wyświetlona strona z informacją o sukcesie.

## Kończenie

### Sukces i kończenie instalacji

Gratulacje! Twoja witryna Joomla jest gotowa.

![Instalator Joomla, część 5: Twoja witryna Joomla jest gotowa](../../../en/images/getting-started/installing-joomla/05-site-ready.png)

Powyższy zrzut ekranu przedstawia instalację deweloperską. Instalacja produkcyjna
automatycznie usuwa folder Installation.

Jeśli chcesz od razu rozpocząć korzystanie z Joomla bez instalowania dodatkowych
języków, możesz wybrać opcję *Otwórz panel administratora*, aby przejść do *panelu administratora*,
lub opcję *Otwórz witrynę*, aby przejść do strony głównej witryny. Możesz
zobaczyć sekcję z zalecanymi ustawieniami PHP.

- **Zalecane ustawienia** Są to ustawienia zalecane w konfiguracji PHP,
  ale nie uniemożliwią instalacji Joomla!. Możesz odwołać się do powyższych
  instrukcji, aby dowiedzieć się, jak je zmienić, jeśli zajdzie taka potrzeba.

### Dodatkowe języki

W ramach procesu instalacji Joomla masz możliwość zainstalowania
dodatkowych języków przed ukończeniem instalacji.

Aby to zrobić, wybierz przycisk Zainstaluj dodatkowe języki

Spowoduje to przejście do dodatkowej strony instalacji, na której możesz
wybrać potrzebne języki.

#### Instalowanie dodatkowych języków

Wyświetlona zostanie lista pakietów językowych.

![Instalator Joomla, część 6, instalowanie dodatkowych języków](../../../en/images/getting-started/installing-joomla/06-additional-languages.png)

Wybierz maksymalnie 3 języki, które chcesz zainstalować. (Jednoczesne
wybranie więcej niż 3 może spowodować problemy z przekroczeniem limitu czasu;
później możesz zainstalować więcej języków).

Pamiętaj o następujących kwestiach:

- Pakiety językowe zawarte w niestandardowych dystrybucjach nie zostaną
  wyświetlone na tym etapie, ponieważ są już zainstalowane.
- Proponowana wersja pakietów będzie odpowiadać głównej wersji Joomla
  (5.0.x, 5.1.x itd.). Wersja szczegółowa pakietu może się nie
  zgadzać, np. instalujesz wersję 5.0.3, a wyświetlany jest pakiet
  językowy 5.0.2.
- Niedopasowane pakiety językowe w powyższym przykładzie mogą zawierać
  nieprzetłumaczone ciągi tekstowe.
- Niedopasowane pakiety językowe zostaną zaoferowane jako aktualizacja, gdy
  pakiety zostaną zaktualizowane przez zarejestrowane zespoły tłumaczy. Dostępna
  aktualizacja będzie wyświetlana w panelu kontrolnym, a także w sekcji
  **Rozszerzenia → Aktualizacje**. 
  To działanie jest podobne do opcji **Rozszerzenia → Instaluj języki**.

Wybierz *Dalej*, a podczas instalowania pakietu lub pakietów językowych
zostanie wyświetlony pasek postępu.

#### Wybór domyślnego języka

Po zakończeniu instalacji języków zostanie wyświetlony podobny ekran
*Gratulacje! Twoja witryna Joomla jest gotowa.*. Różnica będzie polegać
na wyświetleniu listy zainstalowanych języków, która umożliwi wybranie
domyślnego języka dla interfejsu witryny i administratora.

![Instalator Joomla, część 7, wybór domyślnego języka](../../../en/images/getting-started/installing-joomla/07-choose-default-language.png)

- Wybierz domyślny język, którego chcesz używać.
- Po wybraniu domyślnego języka wybierz przycisk *Ustaw domyślny język*,
  aby potwierdzić.
- Wyświetlony zostanie komunikat systemowy potwierdzający, że Joomla ustawiła
  domyślny język ADMINISTRATORA i WITRYNY. Komunikat można zamknąć.

#### Zakończenie

Możesz teraz przejść do *panelu administratora*. Zaloguj się,
wybierając *Otwórz panel administratora*, albo przejdź bezpośrednio do
strony głównej witryny, wybierając *Otwórz witrynę*.

*Przetłumaczone przez openai.com*