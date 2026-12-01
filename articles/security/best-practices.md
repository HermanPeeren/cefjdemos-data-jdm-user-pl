<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "Najlepsze praktyki",
    "description": " ",
    "author": ""
}
-->

## Artykuły dotyczące bezpieczeństwa

Istnieje znaczna liczba artykułów dotyczących bezpieczeństwa Joomla, publikowanych
od wielu lat. Niestety wiele z nich jest nieaktualnych i może wprowadzać
w błąd. Na przykład istnieje seria artykułów z listami kontrolnymi bezpieczeństwa, z których nie wszystkie dotyczą w rzeczywistości
bezpieczeństwa.

Ten artykuł opiera się na artykule z Joomla! Community Magazine autorstwa Ahmada Moussy
z wydania z kwietnia 2021 roku.

## Najlepsze praktyki zabezpieczania witryny Joomla

System zarządzania treścią Joomla (CMS) jest szeroko rozpowszechniony w internecie ze względu na łatwość obsługi i popularność, ponieważ jest drugim co do wielkości systemem CMS, pobranym ponad 110 milionów razy. Jednak mimo swojej popularności Joomla oraz wszystkie inne witryny, aplikacje, sklepy internetowe i inne systemy CMS zawierają zagrożenia bezpieczeństwa. Nie można ich uniknąć, ale na szczęście podjęcie odpowiednich środków ostrożności od samego początku może zapewnić ochronę witryny.

Zebraliśmy dla Ciebie ten kompleksowy i etapowy przewodnik dotyczący bezpieczeństwa Joomla. Ma on na celu przedstawienie łatwych do wykonania kroków zwiększających bezpieczeństwo witryny Joomla. Jeśli więc zabezpieczenie witryny Joomla przed wszystkimi nadchodzącymi atakami znajduje się na Twojej liście zadań, zapoznaj się z nim. Wszystkie wskazówki wymienione w tym artykule mają na celu zapewnienie stosowania najlepszych praktyk bezpieczeństwa i konserwacji, aby chronić najważniejsze zasoby online.

## 1. Wybieraj rozsądne nazwy użytkowników i hasła

Zachowaj rozsądek podczas wyboru nazw użytkowników i haseł administratora Joomla. Nie używaj „admin” jako nazwy użytkownika i wybierz złożone hasło. Jest to prawdopodobnie jeden z najlepszych sposobów na wzmocnienie bezpieczeństwa Joomla, a paradoksalnie także jeden z najłatwiejszych.

Używanie bezpiecznego hasła jest niezbędne dla zapewnienia odpowiedniego poziomu bezpieczeństwa Joomla. Upewnij się, że hasło logowania jest wystarczająco długie (8–14 znaków) i zawiera litery, cyfry oraz symbole. Ponieważ w hasłach rozróżniana jest wielkość liter, użycie zarówno wielkich, jak i małych liter dodatkowo je wzmacnia. Ponadto wyrób sobie nawyk zmiany haseł administratora co najmniej raz w miesiącu.

## 2. Stosuj zasadę najmniejszych uprawnień

Upewnij się, że rozumiesz trzy odrębne grupy uprawnień:

1. Menedżerowie: Mają najmniejszy zakres dostępu do zaplecza Joomla. Mogą tworzyć i edytować kategorie oraz artykuły. Mają dostęp do menedżera mediów i mogą przesyłać oraz usuwać multimedia. Nie mogą instalować ani usuwać rozszerzeń.
2. Administratorzy: Mają wszystkie uprawnienia menedżerów oraz kilka dodatkowych. Mają dostęp do zarządzania użytkownikami, zarządzania menu i zarządzania rozszerzeniami. Nie mogą uzyskać dostępu do menu konfiguracji globalnej Joomla.
3. Superużytkownicy: Mają pełny dostęp do zaplecza Joomla. Mają wszystkie uprawnienia menedżerów i administratorów oraz dostęp do konfiguracji globalnej. Tylko superużytkownicy mogą dodawać, edytować i usuwać superużytkowników.

Ważne jest, aby starannie przydzielać te role grupie użytkowników. Każdy, kto ma rolę superużytkownika, może wykonać dowolne działanie w systemie Joomla. Jeśli delegujesz członkowi zespołu zadania wymagające mniejszej liczby uprawnień, przypisz do jego konta minimalny poziom dostępu.

## 3. Korzystaj z uwierzytelniania wieloskładnikowego Joomla

Zdecydowanie zaleca się włączenie uwierzytelniania wieloskładnikowego Joomla, które dodaje dodatkową warstwę bezpieczeństwa do witryny Joomla. Tradycyjnie, gdy chcesz zalogować się do witryny, musisz podać nazwę użytkownika i hasło, aby zidentyfikować się w systemie. Największym problemem tego podejścia jest możliwość kradzieży lub odgadnięcia nazwy użytkownika i hasła. Dlatego wtyczki uwierzytelniania wieloskładnikowego Joomla mogą chronić witrynę przed hakerami, dodając drugą warstwę zabezpieczeń. Po wprowadzeniu nazwy użytkownika możesz wybrać jedną z pięciu różnych metod.

## 4. Ogranicz dostęp do zaplecza administracyjnego Joomla

Rozsądne jest ograniczenie dostępu do zaplecza administracyjnego Joomla za pomocą filtrowania adresów IP, ponieważ jest to wrażliwy zasób. Można to również zrobić w przypadku innych wrażliwych folderów Joomla, wykonując poniższe kroki:

Krok 1: Najpierw utwórz plik .htaccess, jeśli nie jest jeszcze obecny w katalogu, który chcesz chronić.

Krok 2: Dodaj poniższy kod do pliku .htaccess:
    ```
    Order Deny, Allow
    Deny from all
    Allow from xx.xx.xx.xx
    ```

Krok 3: W miejsce xx.xx.xx.xx wpisz dedykowany adres IP, z którego chcesz zezwolić na dostęp.

Więcej informacji o ograniczaniu dostępu do katalogu według adresu IP za pomocą
htaccess można znaleźć w tym artykule
dokumentacji Joomla!. Możesz również użyć rozszerzeń bezpieczeństwa, które mogą ograniczyć dostęp do zaplecza administracyjnego Joomla za pomocą funkcji filtrowania adresów IP i oferują wiele innych funkcji wzmacniających bezpieczeństwo witryny Joomla.

## 5. Korzystaj z bezpiecznych połączeń FTP

Upewnij się, że połączenia używane do uzyskiwania dostępu do plików witryny Joomla są zabezpieczone. Jeśli Twój hosting to umożliwia, korzystaj z szyfrowania SFTP lub SSH. Jeśli używasz klienta FTP, domyślnym portem dla SFTP jest zazwyczaj 22.

Niektóre klienty FTP przechowują hasła na komputerze w postaci zwykłego tekstu lub w formie zakodowanej. Nawet niektóre zakodowane hasła można przywrócić do postaci oryginalnej. Zdecydowanie zalecamy, aby nie zapisywać haseł FTP w kliencie, aby uniknąć włamania.

## 6. Wykonuj regularne kopie zapasowe

Oszczędź czas, przygotowując się na najgorszy scenariusz na wypadek zaatakowania witryny. Dlatego zaleca się utworzenie kompletnej, działającej kopii zapasowej witryny Joomla. Działająca kopia zapasowa może przywrócić witrynę w ciągu kilku minut po cyberataku.

Dwa główne elementy kopii zapasowej to:

- Rdzeń Joomla i inne ważne pliki
- Baza danych

Ponadto metody tworzenia kopii zapasowych mogą być elastyczne. Kopię zapasową można utworzyć na dwa sposoby – ręcznie i automatycznie, jak opisano poniżej:

### Proces ręczny

Ręczna kopia zapasowa witryny Joomla wymaga uwzględnienia dwóch elementów: plików i bazy danych. Aby wykonać kopię zapasową plików i folderów Joomla, użyj narzędzia FTP lub menedżera plików, jeśli korzystasz z hostingu zewnętrznego.

Klienty FTP mogą pobierać wszystkie pliki pojedynczo na komputer lokalny. Proces ten może jednak trwać długo. Po pobraniu plików skompresuj folder do pojedynczego pliku zip, a następnie zabezpiecz go hasłem.

Bazę danych można zarchiwizować, eksportując jej kopię na komputer. Zaloguj się do bazy danych, którą chcesz wyeksportować, korzystając z phpMyAdmin. Kliknij nazwę bazy danych po lewej stronie. Po kliknięciu bazy danych Joomla powinien wyświetlić się ekran zawierający kartę „Eksport”. Wybierz kartę Eksport, a następnie kliknij przycisk „Wykonaj”. Zapisz ją w bezpiecznej lokalizacji.

### Proces automatyczny

W przypadku automatycznego tworzenia kopii zapasowych pomocne może być rozszerzenie Joomla, takie jak Akeeba Backup. Zainstaluj rozszerzenie Akeeba Backup w witrynie Joomla po pobraniu go z oficjalnej strony dewelopera. Po zakończeniu instalacji przejdź do pulpitu rozszerzenia, a następnie wykonaj kopię zapasową witryny. Po zakończeniu tworzenia kopii zapasowej nastąpi przekierowanie na stronę. Kliknij tutaj opcję „Zarządzaj kopiami zapasowymi”. Spowoduje to otwarcie strony zawierającej wszystkie kopie zapasowe. Z tego miejsca możesz pobrać kopię zapasową i zapisać ją lokalnie.

## 7. Aktualizuj witrynę Joomla

Aktualizowanie witryny Joomla może zapewnić jej bezpieczeństwo i stabilność. Ponadto nie wszystkie aktualizacje obejmują pełną aktualizację wersji witryny; niektóre mogą być niewielkie i zawierać jedynie poprawki błędów, podczas gdy inne są aktualizacjami wersji.

Joomla ma dedykowany zespół ds. bezpieczeństwa, znany z szybkiego publikowania poprawek. Brak aktualizowania witryny Joomla może narazić ją na włamanie.

Aby sprawdzić dostępność aktualizacji witryny, wykonaj następujące czynności:

Krok 1: Zaloguj się do witryny Joomla jako administrator

Krok 2: Następnie przejdź do Komponenty>Aktualizacja Joomla

Krok 3: Joomla sprawdzi teraz, czy jest dostępna nowa aktualizacja. Jeśli zostanie wyświetlona nowa aktualizacja, po prostu kliknij opcję „Zainstaluj aktualizację”.

Przed aktualizacją do nowszej wersji Joomla należy sprawdzić następujące kwestie:

- Aktualizacja szablonów: Sprawdź, czy szablony Joomla są zgodne z nowszą wersją Joomla. Jeśli nie, poproś autora szablonu o ich aktualizację lub użyj alternatywnego szablonu.
- Aktualizacja rozszerzeń: Sprawdź i upewnij się, że wszystkie rozszerzenia Joomla są zgodne z nowszą wersją Joomla. Usuń wszystkie, które nie są zgodne. Aby zaktualizować rozszerzenia, przejdź do Rozszerzenia>Zarządzaj i kliknij opcję aktualizacji.
- Wyczyść pamięć podręczną: Po aktualizacji do nowszej wersji Joomla wyczyść pamięć podręczną witryny Joomla. Można to zrobić za pomocą wbudowanej funkcji Joomla.

## 8. Korzystaj ze sprawdzonych rozszerzeń i szablonów innych firm:

Zaleca się używanie minimalnej liczby rozszerzeń w witrynie, aby uzyskać optymalny poziom bezpieczeństwa Joomla. Korzystanie z niezaufanych rozszerzeń lub szablonów innych firm może stwarzać luki w zabezpieczeniach i wpływać na wydajność witryny Joomla. Nie wszystkie rozszerzenia innych firm są wolne od problemów; jeśli możesz uniknąć rozszerzenia innej firmy, zrób to! Wybieraj i używaj profesjonalnych rozszerzeń oraz szablonów renomowanych firm i aktualizuj je, aby chronić witrynę.

## 9. Zaktualizuj wersję PHP swojej witryny Joomla

Chroń witrynę przed różnymi atakami hakerskimi i zwiększ bezpieczeństwo witryny Joomla, aktualizując jej wersję PHP do najnowszego stabilnego wydania. Upewnij się, że wybierasz wersję PHP zgodną z szablonami i rozszerzeniami Joomla, aby zapobiec awarii witryny. Istnieje wiele sposobów aktualizacji wersji PHP. Najważniejsze z nich opisano w artykule z wrześniowego wydania Joomla Community Magazine z 2020 roku: Jak zaktualizować wersję PHP?.

## 10. Wzmocnienie zabezpieczeń HTTP za pomocą nagłówków

Zdecydowanie zaleca się wdrożenie lub zaktualizowanie nagłówków zabezpieczeń HTTP, ponieważ zapewniają one dodatkową warstwę ochrony witryny Joomla, pomagając ograniczyć ataki i luki w zabezpieczeniach. Zwykle wymagają jedynie niewielkiej zmiany konfiguracji serwera internetowego. Nagłówki te informują przeglądarkę, jak ma się zachowywać podczas obsługi zawartości witryny. Poniżej przedstawiono sześć typowych nagłówków zabezpieczeń HTTP, które należy sprawdzić:

- Content-Security Policy
- X-XSS-Protection
- Strict-Transport-Security
- X-Frame-Options
- Public-Key-Pins
- X-Content-Type

## 11. Używanie rozszerzenia zabezpieczającego Joomla

Konieczne jest ograniczenie liczby prób logowania do panelu administracyjnego Joomla, aby zapobiec atakom siłowym na witrynę Joomla. Można to zrealizować za pomocą różnych rozszerzeń zabezpieczających Joomla, które chronią panel administracyjny witryny przed próbami włamania. Takie rozszerzenia można znaleźć w kategorii zabezpieczeń na liście rozszerzeń Joomla.

## 12. Wybór bezpiecznego dostawcy hostingu

Upewnij się, że wybrany dostawca hostingu wdraża mechanizmy ochrony Joomla. Jeśli wybierasz hosting współdzielony, upewnij się, że zastosowano segmentację sieci z uwzględnieniem zabezpieczeń Joomla. Zakup taniego hostingu współdzielonego może nie być idealnym rozwiązaniem na początek, ponieważ witryna będzie działać wolniej, będzie narażona na spam ze względu na „złe sąsiedztwo” witryn o niskiej reputacji, a także może zostać zaatakowana, jeśli inne witryny zostaną zhakowane. Wybierając plan hostingowy, sprawdź również różne parametry, takie jak możliwość dostosowania, pomoc techniczna, opinie i inne.

## 13. Korzystanie z SSL w celu zwiększenia bezpieczeństwa Joomla

Zdecydowanie zaleca się zainstalowanie na witrynie certyfikatu SSL (Secure Socket Layer), ponieważ szyfruje on komunikację między witryną Joomla a przeglądarkami odwiedzających. Uzyskaj certyfikat SSL od zweryfikowanego urzędu certyfikacji i upewnij się, że cały ruch HTTP jest przekierowywany do HTTPS. Aby to zrobić, dodaj poniższy kod do pliku .htaccess:

```
# Redirect HTTP to HTTPS
RewriteEngine On RewriteCond %{HTTPS} off
RewriteCond %{HTTP:X-Forwarded-Proto} !https
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

## 14. Regularny audyt bezpieczeństwa Joomla

Niezwykle ważne jest wykrywanie luk w zabezpieczeniach, zanim zrobi to haker, aby zapewnić bezpieczeństwo witryny Joomla. Można to osiągnąć, wybierając profesjonalne narzędzie do audytu bezpieczeństwa, które pozwoli zaoszczędzić wiele czasu podczas zarządzania witrynami. Skrupulatne audyty bezpieczeństwa to doskonały sposób na zwiększenie bezpieczeństwa Joomla. Wiele usług automatyzuje takie zadania, jak tworzenie kopii zapasowych witryny, skanowanie w poszukiwaniu oznak włamania oraz zbiorcze aktualizowanie zaufanych rozszerzeń. Mogą one również skanować witrynę pod kątem stosowania najlepszych praktyk bezpieczeństwa oraz przeprowadzać dokładne skanowanie w poszukiwaniu potencjalnych zagrożeń. Usługi te wykorzystują zoptymalizowane połączenie ręcznych i automatycznych mechanizmów w celu wykrywania luk w zabezpieczeniach witryny Joomla.

## 15. Sprawdzanie komunikatów po instalacji

Zdecydowanie zaleca się przeczytanie wszystkich komunikatów po instalacji, ponieważ zespół Joomla przekazuje w nich ważne informacje, które wymagają uwagi po aktualizacji lub po pierwszej instalacji Joomla. Komunikaty te zawierają głównie konfiguracje zabezpieczeń Joomla lub zmiany w plikach, które należy wprowadzić ręcznie, a których aktualizacja nie może wykonać.

## 16. Poznanie podatnych rozszerzeń

Zawsze sprawdzaj witrynę Vulnerable Extensions List oraz jej profile w mediach społecznościowych, aby poznać najnowsze zagrożenia bezpieczeństwa i dostępne poprawki. Zaleca się odinstalowanie każdego rozszerzenia znajdującego się na liście Vulnerable Extensions List, dla którego nie wiadomo o istnieniu żadnej poprawki. Pamiętaj o aktualizowaniu podatnego rozszerzenia, gdy tylko dostępna będzie jego poprawka. Jeśli witryna korzysta z podatnej wersji rozszerzenia, dla którego nie ma aktualizacji zawierającej poprawkę, zaleca się jego zastąpienie.

## Podsumowanie

Ponieważ ryzyko zawsze będzie istnieć, bezpieczeństwo Joomla pozostanie ciągłym procesem wymagającym częstej oceny potencjalnych wektorów ataku. Właściciele i administratorzy witryn powinni stale poprawiać ich zabezpieczenia, aby zmniejszyć ryzyko przejęcia.

*Przetłumaczone przez openai.com*

