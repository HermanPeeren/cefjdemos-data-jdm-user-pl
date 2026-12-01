<!--
{
    "source": "https://docs.joomla.org/J4.x:Global_Configuration",
    "title": "Konfiguracja globalna",
    "description": " ",
    "author": ""
}
-->

## Przegląd

Podczas instalacji witryna Joomla tworzy plik o nazwie **configuration.php** 
w katalogu głównym witryny. Plik ten zawiera wartości zmiennych konfiguracyjnych 
odnoszących się do całej witryny. Przykładami są nazwa witryny i dane dostępowe 
do bazy danych wprowadzone podczas procesu instalacji. Istnieje również wiele 
innych zmiennych, którym nadawane są odpowiednie wartości początkowe.

Formularz konfiguracji globalnej umożliwia superużytkownikowi zmianę
zmiennych konfiguracyjnych zgodnie z potrzebami witryny. Oprócz
zmiennych przechowywanych w pliku configuration.php formularz przechowuje
informacje dotyczące rejestrowania, filtrowania i kontroli dostępu, z których
część jest zapisywana w bazie danych.

## Zrzut ekranu

Formularz konfiguracji globalnej ma sześć kart, z których niektóre zawierają długie listy
parametrów. Użyj przycisku *Przełącz pomoc w tekście* na pasku narzędzi, aby zobaczyć 
więcej lub mniej informacji o każdym parametrze.

![Karta witryny konfiguracji globalnej](../../../pl/images/configuration/global-configuration/01-site-tab.png)

Niektóre parametry pokazują lub ukrywają inne parametry po ich wybraniu. Na
przykład przycisk **Witryna wyłączona** pokazuje więcej pól po ustawieniu
na *Tak* niż po ustawieniu na *Nie*. Po rozwinięciu pomocy w tekście większość pól jest
wystarczająco dobrze udokumentowana i nie wymaga tutaj dalszych wyjaśnień,
z wyjątkiem kilku dodatkowych uwag dla użytkownika dotyczących każdej karty.

## Karta witryny

### Panel witryny

- **Nazwa witryny** To nazwa witryny wyświetlana w formularzu logowania administratora
  oraz w odnośniku Witryna na pasku tytułu. Zmień ją w razie potrzeby.
- **Witryna wyłączona** Dostępny jest osobny [samouczek](jdocmanual?article=user/configuration/site-offline) dotyczący tego elementu.
- **Domyślny limit listy** ustawia domyślną maksymalną liczbę elementów na
  stronie w widokach list. Domyślnie ten parametr jest ustawiony na 20, ale widoki
  list zazwyczaj zawierają rozwijaną listę umożliwiającą wybór innych wartości
  z zakresu od 5 do 100. Mniejsze wartości są szybsze w przetwarzaniu i wymagają
  mniejszego przewijania przez użytkownika.

### Panel metadanych

- **Opis metadanych witryny** To domyślny opis metadanych używany,
  jeśli taki opis nie został określony w polu Opis meta artykułu ani w polu
  Opis meta menu. Jeśli wszystkie trzy pola są puste, opis metadanych jest pomijany
  w danych wyjściowych strony. Wyszukiwarki często używają go do wyświetlania
  opisu strony. Jeśli go brakuje, wyszukiwarki mogą użyć tekstu z treści strony,
  który może być nieodpowiedni. Zaleca się opis celu witryny o długości około 20 słów.
- **Prawa do treści** ustawia wpis metadanych *rights*. W stosownych przypadkach
  opisz tutaj, jakie prawa mają inni do korzystania z tej treści. Ten wpis metadanych
  jest pomijany na stronach internetowych, jeśli to pole pozostaje puste.
  Przykład: Licencja Creative Commons Uznanie autorstwa 4.0 Międzynarodowa
  (zobacz [Kreator licencji Creative Commons](https://creativecommons.org/choose/)).

### Panel SEO

SEO to skrót od *Search Engine Optimisation* (optymalizacja pod kątem wyszukiwarek).
Ustawienia w tej grupie zmieniają format adresów URL stron w witrynie, co może
mieć znaczący wpływ na pozycję poszczególnych stron oraz całej witryny w wynikach
wyszukiwania. Adresy URL SEO są bardziej czytelne dla ludzi.

**Wskazówka** Po wprowadzeniu zmian w ustawieniach tej grupy odśwież
dowolne strony witryny otwarte już w przeglądarce internetowej (zwykle
Ctrl+R lub Cmd+R). Brak odświeżenia może spowodować, że format odnośników
wewnętrznych witryny przestanie odpowiadać temu, czego oczekuje Joomla,
i sprawi wrażenie niedziałających odnośników.

**Wskazówka** Jeśli to możliwe, unikaj zmieniania ustawień SEO po
uruchomieniu witryny. Może to skutkować niedziałającymi odnośnikami z innych
witryn, a także tymczasowym spadkiem pozycji w wynikach wyszukiwarek.

- **Aliasy Unicode** Zmiana tego parametru nie powoduje wstecznej zmiany
  aliasów, lecz zmienia działanie automatycznego generowania aliasów podczas
  przyszłej edycji i tworzenia treści. *Transliteracja*
  (Nie) jest ustawieniem domyślnym.

### Panel plików cookie

- **Domena plików cookie** Zastępuje domyślną domenę plików cookie witryny
  domeną dodaną tutaj. Najbardziej prawdopodobna sytuacja, w której może być to
  potrzebne, występuje wtedy, gdy witryna Joomla jest „połączona” z innymi witrynami
  (np. forum lub sklepem internetowym) w subdomenach witryny Joomla. Domyślna
  domena plików cookie może mieć postać `www.example.com`, ale użycie tutaj
  `.example.com` (zwróć uwagę na kropkę na początku) spowoduje dostarczanie plików
  cookie ważnych dla dowolnej subdomeny example.com.
- **Ścieżka plików cookie** Zastępuje domyślną ścieżkę witryny, dla której plik cookie
  jest ważny, ścieżką dodaną tutaj. Może to być potrzebne, jeśli masz kilka
  instalacji Joomla w sąsiednich folderach.

## Karta systemu

![Karta systemu konfiguracji globalnej](../../../pl/images/configuration/global-configuration/02-system-tab.png)

### Panel debugowania

Elementy tego panelu są dobrze wyjaśnione w pomocy kontekstowej. Jeśli jednak
napotkasz problem, który uniemożliwia normalny dostęp do interfejsu
administratora, może być konieczne ustawienie systemu debugowania przez
edycję pliku configuration.php w edytorze tekstu. W większości systemów
hostingowych opartych na systemie Linux uprawnienia do pliku są ustawione na
444, co uniemożliwia zapis z edytora tekstu. Przed edycją zmień uprawnienia na
644. Następnie ustaw
\$debug = `true`; oraz \$error_reporting = `'maximum'`; i zapisz plik. Powinien
wtedy zostać wyświetlony ślad stosu wskazujący dokładnie, gdzie występuje
problem. Możesz użyć tych informacji, aby uzyskać pomoc na forach. Większość
problemów wynika z niekompatybilnych rozszerzeń innych firm lub problemów ze
środowiskiem hostingowym.

## Karta Serwer

![Karta serwera konfiguracji globalnej](../../../pl/images/configuration/global-configuration/03-server-tab.png)

### Panel poczty

Witryna Joomla powinna mieć możliwość wysyłania wiadomości e-mail. Między
innymi będzie wysyłać automatyczne wiadomości do właściciela witryny, gdy
dostępne będą aktualizacje. Jednak niektóre usługi hostingowe ograniczają
metody, za pomocą których można wysyłać pocztę wychodzącą. 

#### Wyślij wiadomość testową

Przed Joomla 5.3 przycisk **Wyślij wiadomość testową** wysyłał wiadomość na adres skonfigurowany w polu **Adres e-mail nadawcy**. Od wersji 5.3 wiadomość testowa jest wysyłana bezpośrednio na adres e-mail zalogowanego administratora.

- Najpierw wypróbuj opcję PHP Mail i wybierz przycisk *Wyślij wiadomość testową*. Jeśli wiadomość dotrze, wszystko jest gotowe. W przeciwnym razie:
- Wypróbuj opcję Sendmail. Jeśli nie zadziała:
- Wypróbuj opcję SMTP. Należy ją skonfigurować dla określonego serwera pocztowego. Może to być serwer udostępniany przez usługę hostingową. Może to być konto Gmail.
- **Host SMTP** Nazwa hosta serwera SMTP (np. *smtp.example.com*).
  - **Port SMTP** Port używany podczas łączenia z serwerem SMTP. Zwykle będzie to *25*, gdy zabezpieczenia SMTP są ustawione na *Brak*, lub *465* albo *587*, gdy zabezpieczenia SMTP są ustawione na `SSL/TLS` lub `STARTTLS`. Zapytaj dostawcę usługi SMTP, którego portu należy użyć.
  - **Zabezpieczenia SMTP** Rodzaj zabezpieczeń wymaganych przez serwer SMTP: *Brak*, *SSL/TLS* lub *STARTTLS*. Wartość domyślna to *Brak*.
  - **Uwierzytelnianie SMTP** Określa, czy zewnętrzny serwer SMTP wymaga uwierzytelnienia przed zaakceptowaniem wysyłanych wiadomości e-mail. Wartość domyślna to *Nie*.
  - **Nazwa użytkownika SMTP** Nazwa użytkownika używana podczas łączenia z serwerem SMTP w trybie SSL lub TLS. Można pozostawić puste, jeśli uwierzytelnianie SMTP nie jest wymagane.
  - **Hasło SMTP** Hasło używane podczas łączenia z serwerem SMTP w trybie SSL lub TLS. Można pozostawić puste, jeśli uwierzytelnianie SMTP nie jest wymagane.

### Korzystanie z Gmaila jako serwera pocztowego

Jeśli masz działające konto Gmail, możesz używać Gmaila jako serwera
pocztowego, konfigurując go w konfiguracji globalnej. Na karcie serwera ustaw
następujące wartości:

- Program obsługi poczty: SMTP
- Host SMTP: smtp.gmail.com
- Port SMTP 465
- Zabezpieczenia SMTP: SSL/TLS
- Uwierzytelnianie SMTP: Tak
- Ustaw dwie kolejne pozycje, podając swoje dane. Musisz użyć hasła
  przeznaczonego dla aplikacji (ASP), opisanego poniżej.
- Nazwa użytkownika SMTP: nazwa użytkownika Gmail
- Hasło SMTP: wygenerowane hasło przeznaczone dla aplikacji (ASP),
  opisane poniżej.

Działają również następujące kombinacje:

- Port SMTP 587
- Zabezpieczenia SMTP: STARTTLS
- Port SMTP 25
- Zabezpieczenia SMTP: STARTTLS

#### Uwagi

- Moduł SSL nie musi być włączony w Apache.
- Rozszerzenie OpenSSL musi być włączone w PHP. Szczegółowe informacje można
  znaleźć na [stronie instalacji php.net](https://www.php.net/manual/en/openssl.installation.php).
- Jeśli używasz WAMP w systemie Windows, moduł openssl nie jest domyślnie włączony
  i trzeba go włączyć. W tym celu:
  - Otwórz plik php.ini i usuń komentarz z wiersza `extension=php_openssl.dll`, 
    usuwając średnik ; z początku wiersza.
  - Zapisz plik php.ini i uruchom ponownie usługę Apache.
- Jeśli korzystasz z weryfikacji dwuetapowej w Gmailu, musisz dodać nowe
  hasło, wybierając kolejno Ustawienia – Konta – Zmień ustawienia konta – Inne
  ustawienia konta Google – Bezpieczeństwo – Weryfikacja dwuetapowa – Zarządzaj
  hasłami przeznaczonymi dla aplikacji.
- Gdy nowe hasło przeznaczone dla aplikacji (ASP) jest wyświetlane w
  grupach po cztery znaki oddzielonych spacjami, upewnij się, że **NIE
  wpisujesz spacji** do hasła SMTP w ustawieniach serwera pocztowego w Joomla.
- Hasła przeznaczone dla aplikacji (ASP): zobacz stronę pomocy Google dotyczącą
  [logowania za pomocą haseł aplikacji](https://support.google.com/accounts/answer/185833).
- Weryfikacja dwuetapowa: zobacz stronę pomocy Google dotyczącą [włączania weryfikacji dwuetapowej](https://support.google.com/accounts/answer/185839).

## Karta Rejestrowanie

![Karta witryny konfiguracji globalnej](../../../pl/images/configuration/global-configuration/04-logging-tab.png)

W normalnych warunkach rejestrowanie w witrynie Joomla powinno być wyłączone. Jeśli występują problemy, możesz włączyć rejestrowanie, ustawiając pole **Rejestruj prawie wszystko** na `Tak`. Opcja **Rejestruj przestarzałe API** jest przeznaczona wyłącznie dla deweloperów. Pole **Ścieżka do folderu dzienników** wskazuje miejsce, w którym należy szukać dzienników, jeśli skonfigurowano rejestrowanie w celu ułatwienia debugowania. Znalezione tam dzienniki błędów zawierają tylko błędy przechwycone przez Joomla. Mogą występować także inne błędy, które pojawią się wyłącznie w dziennikach błędów serwera.

## Karta Filtry tekstu

![Karta witryny konfiguracji globalnej](../../../pl/images/configuration/global-configuration/05-filters-tab.png)

Ustawienia filtrów tekstu będą stosowane do wszystkich pól edytorów tekstu przesyłanych przez użytkowników z wybranych grup. Te opcje filtrowania zapewniają większą kontrolę nad kodem HTML przesyłanym przez dostawców treści. Możesz ustawić filtrowanie tak restrykcyjnie lub tak liberalnie, jak wymaga tego Twoja witryna. Filtrowanie jest opcjonalne, a ustawienia domyślne zapewniają dobrą ochronę przed znacznikami powszechnie kojarzonymi z atakami na witryny internetowe.

## Karta Uprawnienia

![Karta witryny konfiguracji globalnej](../../../pl/images/configuration/global-configuration/06-permissions-tab.png)

Uprawnienia określają, co użytkownicy w każdej grupie użytkowników mogą wyświetlać i robić. Wpisy na karcie Uprawnienia określają domyślne uprawnienia dla witryny.

Pod tą kartą znajdują się szczegółowe opisy użycia ustawień oraz ogólnych zasad działania i konfiguracji uprawnień w [samouczku dotyczącym listy kontroli dostępu](jdocmanual?article=user/users/access-control).

*Przetłumaczone przez openai.com*