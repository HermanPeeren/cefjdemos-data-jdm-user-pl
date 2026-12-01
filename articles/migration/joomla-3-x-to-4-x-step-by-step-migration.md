<!--
{
    "source": "https://docs.joomla.org/Joomla_3.x_to_4.x_Step_by_Step_Migration",
    "title": "Joomla 3 do 4 krok po kroku",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

**Ostrzeżenie:** Ten przewodnik zakłada, że rozpoczynasz od Joomla 3.10.x. Jeśli
używasz wcześniejszej wersji, przed przejściem do Joomla 4 najpierw zaktualizuj
ją do Joomla 3.10. Nie ma pośpiechu. Upewnij się, że wszystkie rozszerzenia są
gotowe na Joomla 4.x. Joomla 3.10.x jest wspierana do 16 sierpnia 2023 r.

Poniżej przedstawiono instrukcje krok po kroku dotyczące migracji witryny w wersji 3.10.x
do Joomla! 4.x. Istnieją setki różnych scenariuszy, ale te instrukcje
przedstawiają podstawową procedurę, której należy przestrzegać. Bardzo złożone migracje
będą najprawdopodobniej wynikiem zainstalowanych rozszerzeń innych firm. Zalecamy
skontaktowanie się z twórcami rozszerzeń innych firm zainstalowanych w witrynie Joomla
w celu uzyskania sugerowanej przez nich ścieżki migracji ich
rozszerzeń.

## Krok po kroku

### Konfigurowanie środowiska programistycznego

1.  Przed kontynuowaniem upewnij się, że używasz najnowszej wersji Joomla 3.10.x.
2.  Wykonaj kopię zapasową działającej witryny w wersji 3.10.x. Możesz użyć sugerowanego narzędzia
    (zobacz *Sugerowane narzędzia* na dole strony) lub zrobić to
    ręcznie.
    -  [Podstawy tworzenia kopii zapasowych witryny Joomla!](https://docs.joomla.org/Special:MyLanguage/Backup_Basics_for_a_Joomla!_Web_Site)
    -  [Jakie są najlepsze praktyki tworzenia kopii zapasowych witryny?](https://docs.joomla.org/Special:MyLanguage/What_are_the_best_practices_for_site_backups%3F)
3.  Przed kontynuowaniem upewnij się, że środowisko spełnia
    [wymagania techniczne Joomla 4](https://downloads.joomla.org/technical-requirements).
4.  Utwórz nową bazę danych i nowego użytkownika, aby przywrócić w nich witrynę w wersji 3.10.x.
5.  Utwórz witrynę testową lub obszar roboczy i przywróć
    kopię zapasową witryny w wersji 3.10.x w jednym z następujących miejsc:
    - Subdomena.
    - Podkatalog.
    - Urządzenie lokalne. Joomla zawiera szczegółowy samouczek dotyczący instalacji
      XAMPP. Jednak [WAMP](https://www.wampserver.com/en/),
      [MAMP](https://www.mamp.info/en/windows/) i
      [LAMP](https://sourceforge.net/projects/lampas/) są
      odpowiednimi alternatywami.
    - Nowe konto hostingowe z tymczasową domeną w katalogu głównym. (Jeśli
      chcesz zmienić hosting w trakcie migracji).
      - Przywracanie witryny na urządzeniu lokalnym.
        Zobacz [Instalowanie Joomla lokalnie](https://docs.joomla.org/Special:MyLanguage/Installing_Joomla_locally)
        oraz [Konfigurowanie stacji roboczej do tworzenia witryn w Joomla](https://docs.joomla.org/Special:MyLanguage/Setting_up_your_workstation_for_Joomla_development).
      - Przywracanie witryny za pomocą narzędzia wymienionego na dole strony.
        (Przeczytaj dokumentację dla programistów.)
6.  W lokalizacji testowej zaktualizuj swoją instalację Joomla! 3.10.x do
    najnowszego wydania konserwacyjnego.
7.  Upewnij się, że masz zaktualizowany schemat bazy danych do najnowszej
    wersji 3.10.x, przechodząc do zakładki **Menedżer rozszerzeń → Baza danych**. Jeśli schemat nie jest aktualny, jak na
    poniższym obrazie, kliknij przycisk **Napraw**:
![baza danych rozszerzeń joomla 3](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/01-admin-extension-database-fix.png)

8.  Opróżnij kosz: Czy masz jakieś artykuły w koszu? Jeśli tak, usuń
    je (oraz wszelkie powiązane z nimi materiały, które mogą być skojarzone z artykułami,
    jeśli nie są używane w innych miejscach witryny). Artykuły (a także kategorie i
    pozycje menu) pozostawione w koszu mogą powodować problemy z ukończeniem migracji
    bez błędów.
9.  Przetestuj.
10. Ponownie wykonaj kopię zapasową.

### Oceń każde rozszerzenie

Podczas planowania określono, które rozszerzenia innych firm pozostają, a które
zostaną usunięte, oraz w jaki sposób zostaną zmigrowane. W tej części instrukcji
krok po kroku będą intensywnie używane dwie różne sekcje witryny: *Kontrola
przed aktualizacją* w sekcji **Komponenty → Aktualizacja Joomla!** oraz
**Rozszerzenia → Zarządzaj → Zarządzaj**. Należy przejrzeć każde rozszerzenie
zainstalowane w witrynie. Trzeba określić, czy należy je zaktualizować do
najnowszej wersji, czy odinstalować. Więcej informacji znajduje się w sekcji
[Kontrola przed aktualizacją](https://docs.joomla.org/Special:MyLanguage/:Pre-Update_Check).

1.  W celu użycia **Kontroli przed aktualizacją** należy ustawić komponent
    Aktualizacja Joomla! na Joomla 4. Aby to zrobić, wykonaj następujące
    czynności:
2.  Przejdź do **Komponenty → Aktualizacja Joomla**. Powinien pojawić się
    komunikat, że nie znaleziono aktualizacji. Jeśli tak nie jest, zaktualizuj
    Joomla do najnowszej wersji (musi to być wersja 3.10.x) i przeprowadź test.
    Następnie wykonaj kolejną kopię zapasową. Kliknij przycisk Opcje w prawym
    górnym rogu.
3.  Z listy rozwijanej Kanał aktualizacji wybierz *Joomla Next*.
![wybór kanału w opcjach aktualizacji](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/02-update-options-channel.png)

4.  Kliknij **Zapisz i zamknij**
5.  Zobaczysz wówczas zainstalowaną wersję Joomla, najnowszą wersję Joomla!
    oraz adres URL pakietu aktualizacyjnego. Joomla ponownie wyświetli
    wymagania dotyczące Joomla 4. Jeśli zostanie wykryty niezgodny system lub
    niezgodne rozszerzenia, informacja na ten temat pojawi się tutaj. Poświęć
    chwilę na przejrzenie tej strony.
![kontrola przed aktualizacją do wersji 4](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/03-update-to-4-pre-update-check.png)

    <div class="alert alert-warning"><strong>Uwaga:</strong> NIE aktualizuj teraz do Joomla! 4.
    Ten proces służy wyłącznie do przygotowania rozszerzeń innych firm i zapewnienia
    zgodności witryny z Joomla! 4.</div>
6.  Sprawdź Kontrolę przed aktualizacją oraz Kontrolę rozszerzeń przed
    aktualizacją na karcie Kontrola przed aktualizacją komponentu Aktualizacja
    Joomla. Jeśli na liście znajduje się rozszerzenie, którego nie uwzględniono
    w planowaniu, dodaj je do listy rozszerzeń wymagających sprawdzenia.
7.  Jeśli w przeszłości migrowano z Joomla! 2.5 do wersji 3.x, mogą pozostać
    rozszerzenia wymagające uporządkowania. Poniżej wymieniono starsze
    rozszerzenia z wersji 2.5 lub 3.x, które należy odinstalować przed
    aktualizacją do Joomla 4:
    - plg_content_geshi
    - Szablon zaplecza Bluestork
    - Beez_20
    - Beez5
    - Atomic
    1.  Jeśli chodzi o szablony, odinstaluj wszystkie podstawowe szablony
        części frontowej lub zaplecza z wyjątkiem Protostar i Beez3 (szablony
        części frontowej) oraz Isis lub Hathor (szablony administratora).
        **UWAGA: Protostar NIE jest zgodny z Joomla 4**. Po migracji zniknie.
        Należy mieć wybrany jeden szablon jako *domyślny*; można użyć Protostar
        lub Beez3. Protostar zniknie podczas migracji do Joomla 4.x.
    2.  Jeśli znajdziesz inne pliki, które należy odinstalować, dodaj je do tej
        strony. To wiki, więc każdy może ją uzupełniać. Z góry dziękujemy za
        pomoc.
8.  Zauważysz oznaczenia informujące o zgodności lub jej braku. Oznaczenia te
    na ogół prawidłowo przedstawiają stan, jeśli wskazują Nie lub Tak. Jeśli
    widnieje oznaczenie *Brak oznaczenia zgodności*, oznacza to, że twórca
    rozszerzenia nie użył w nim takiego oznaczenia, więc nie wiadomo, czy jest
    ono zgodne z Joomla 4. Skontaktuj się z twórcą, aby to zweryfikować.
9.  **Aktualizowanie rozszerzeń:** zaktualizuj wszystkie rozszerzenia, które
    pozostaną w witrynie. W Joomla! 3.10.x można przejść do sekcji
    **Menedżer rozszerzeń → karta Aktualizacje** i kliknąć **Znajdź
    aktualizacje**. Spowoduje to dodanie etykiety narzędzia w kolumnie Wersja,
    na karcie Zarządzaj, zawierającej informacje o zgodności z zaplecza.
    Funkcja ta obsługuje wyłącznie rozszerzenia aktualizowane za pośrednictwem
    karty Aktualizacje w Menedżerze rozszerzeń. Jeśli zainstalowano rozszerzenia,
    które nie korzystają z mechanizmu aktualizacji rozszerzeń Joomla, należy
    ocenić je ręcznie, zgodnie z opisem poniżej. To samo dotyczy rozszerzeń,
    dla których wyświetlana jest etykieta narzędzia. Nadal trzeba sprawdzić
    typ pakietu oraz ścieżkę migracji u twórcy rozszerzenia, aby zweryfikować
    sposób jego aktualizacji/migracji.
10. Zbadaj i odinstaluj rozszerzenia: przejdź do
    **Menedżer rozszerzeń → Zarządzaj**
11. Kliknij przycisk *Narzędzia wyszukiwania*, aby wyświetlić opcje filtrowania
12. Z listy rozwijanej *Wybierz typ* wybierz Pakiet.
![strona zarządzania rozszerzeniami](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/04-extensions-manage.png)

    <div class="alert alert-info">Najpierw zaleca się wybranie opcji Pakiet,
    ponieważ jeśli w pakiecie znajduje się coś, co należy odinstalować, powiązane
    Moduły, Dodatki lub inne elementy pakietu zostaną automatycznie odinstalowane
    jednocześnie.</div>
13. Odinstaluj wszystkie Pakiety, które nie są już potrzebne lub nie zostaną
    zmigrowane do Joomla 4.
14. Powtórz ten proces, przechodząc przez kartę Zarządzaj dla wszystkich typów
    z listy rozwijanej: Komponent, Plik, Język, Biblioteka, Moduł, Dodatek
    i Szablony. Jeśli autor wskazuje Joomla! Project, pozostaw te
    rozszerzenia bez zmian. W przypadku wszystkich pozostałych upewnij się,
    że odinstalujesz te, które nie są używane lub nie są kompatybilne z Joomla! 4.x.
    <div class="alert alert-danger"><strong>UWAGA!</strong> Nie będzie
    można odinstalować żadnego szablonu ustawionego jako domyślny. Należy
    wybrać szablon obsługiwany przez rdzeń, taki jak Beez3 lub
    Protostar, a następnie odinstalować szablon, jeśli jest to konieczne.
    <em>Jeszcze jedno przypomnienie:</em> <strong>Protostar nie jest kompatybilny z
    Joomla 4</strong>. Po migracji zniknie. Ustawienie go jako domyślnego
    umożliwi jedynie przejście do Joomla 4.x.</div>
15. Zanotuj wszystkie wersje Pakietów i Komponentów obecnie
    używanych, które zamierzasz zachować w swojej witrynie. Możesz je skopiować i wkleić
    do dokumentu w celach informacyjnych.
16. W przypadku rozszerzeń, które chcesz zachować, ale których nie aktualizujesz
    jednym kliknięciem za pomocą Menedżera rozszerzeń (**Rozszerzenia → Zarządzaj → Aktualizuj**), zaktualizuj
    wszystkie rozszerzenia do najnowszych wersji.
17. Przed aktualizacją i w jej trakcie sprawdź, czy rozszerzenia mają zarówno wersje 3.10.x, jak i
    4.x w tym samym pakiecie. Jeśli tak, będzie można je bez problemu
    *zaktualizować jednym kliknięciem*. Jeśli nie, a wersje 3.10 i 4.x mają
    różne pakiety, musisz przeanalizować je indywidualnie. Zwykle
    mieszczą się one w jednym z poniższych scenariuszy:
    - Rozszerzenie ma oddzielne pakiety, ale po aktualizacji do 4.x
      automatycznie wykrywa tę zmianę i nadal działa. Upewnij się, że
      deweloper to potwierdza.
    - Rozszerzenie ma oddzielne pakiety, które należy odinstalować w
      3.10.x, a następnie zainstalować wersję dla Joomla 4.x po
      zakończeniu migracji witryny. Przykładem może być dodatek treści. Jego
      odinstalowanie w 3.10.x, a następnie ponowna instalacja w 4.x jest
      bardzo prosta.
    - Więcej szczegółowych informacji na temat szablonów znajdziesz w sekcji
      [Uwagi dotyczące szablonów](https://docs.joomla.org/Special:MyLanguage/Template_Considerations_During_Migration)
      oraz [Konwertowanie szablonu z poprzedniej wersji Joomla!](https://docs.joomla.org/J3.x:Converting_A_Previous_Joomla!_Version_Template)

#### Uwagi dotyczące wyszukiwania (com_search)

Wyszukiwanie (com_search) zostanie odłączone w Joomla 4.x. Wyszukiwanie (com_search)
zostanie przeniesione do Joomla 4. Po migracji trzeba będzie zaktualizować je do
wersji dla Joomla 4.x za pomocą com_installer. Nadal będzie utrzymywane, ale
bardziej na zasadzie rozszerzenia zewnętrznego — aktualizacje będą otrzymywane za
pośrednictwem com_installer. Zaleca się korzystanie w przyszłości z inteligentnego
wyszukiwania (com_finder). Wyszukiwanie jest nadal dostępne w
[Katalogu rozszerzeń Joomla](https://extensions.joomla.org/category/official-extensions/).

#### Uwagi dotyczące łączy internetowych

Komponent Weblinks został odłączony już w Joomla 3.4. Jeśli był używany w witrynie
w wersji 2.5, proces migracji wykrywał ten fakt i przenosił komponent Weblinks oraz
jego dane. W przypadku migracji z 3.10.x do 4.x będzie tak samo. Jest nadal dostępny
i utrzymywany w JED w sekcji
[Oficjalne rozszerzenia](https://extensions.joomla.org/category/official-extensions).

#### Uwagi dotyczące routingu starszego typu

Routing starszego typu nie będzie dostępny w Joomla 4.x. Dostępny będzie tylko routing
nowoczesny. Podczas migracji, jeśli używasz routingu starszego typu, system
automatycznie zmieni go na routing nowoczesny. Po migracji do Joomla
4.x, a *przed opublikowaniem witryny*, należy uruchomić w witrynie narzędzie do
sprawdzania niedziałających łączy.

### Przechodzenie do Joomla! 4.x

Po zaktualizowaniu lub odinstalowaniu rozszerzeń innych firm
tak, aby w instalacji pozostały tylko te zgodne z Joomla! 4,
wykonaj następujące kroki:

1.  Przejdź do **System → Konfiguracja globalna → karta Serwer** i
    zmień raportowanie błędów z Domyślne systemu na Maksymalne. Pamiętaj,
    aby kliknąć Zapisz i zamknij.
![karta Serwer w konfiguracji globalnej systemu](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/05-system-global-configuration-server-tab.png)

2.  Wykonaj kolejną kopię zapasową.
3.  Przejdź do **Komponenty → Aktualizacja Joomla**. (Powinien pojawić się komunikat o braku
    aktualizacji. Jeśli tak nie jest, zaktualizuj Joomla do najnowszej wersji i przetestuj.
    Następnie wykonaj kolejną kopię zapasową). Kliknij przycisk Opcje w prawym
    górnym rogu.
4.  Z rozwijanej listy Kanał aktualizacji wybierz *Joomla Next*.
![wybór kanału aktualizacji w komponencie Aktualizacja Joomla](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/06-update-select-channel.png)

5.  **Zapisz i zamknij**.
6.  Zobaczysz wówczas zainstalowaną wersję Joomla, najnowszą wersję Joomla!
    oraz adres URL pakietu aktualizacji. Joomla ponownie wyświetli wymagania
    dotyczące Joomla 4. Jeśli wykryje niezgodny system lub niezgodne
    rozszerzenia, poinformuje Cię o tym tutaj. Poświęć chwilę na przejrzenie tej strony.
![sprawdzanie aktualizacji Joomla 4](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/07-update-check.png)

7.  Jeśli aktualizacja nie jest wyświetlana, przejdź do **Menedżer rozszerzeń → Aktualizuj** i
    kliknij Wyczyść pamięć podręczną na pasku narzędzi. Aktualizacja do Joomla! 4 powinna być teraz widoczna.
8.  Trzymaj kciuki i upewnij się, że masz dostępną kopię zapasową
    na wszelki wypadek.
9.  Kliknij przycisk Zainstaluj aktualizację.
10. Zaparz herbatę, czekając, aż pasek postępu wypełni się całkowicie na zielono. Czas
    trwania zależy od witryny, połączenia internetowego i szybkości serwera. Proces trwa
    około dwóch minut. Po zakończeniu aktualizacji prawdopodobnie nastąpi wylogowanie z panelu
    administracyjnego. Zaloguj się ponownie. Dwa razy.
11. Jeśli wszystko pójdzie dobrze, zobaczysz zupełnie nowy wygląd panelu
    administracyjnego zaplecza.
![panel główny Joomla 4 lub 5](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/08-j4-home-dashboard.png)

12. Przejdź do **System → Konserwacja → Baza danych** i kliknij *Napraw*, jeśli
    pojawią się błędy.
13. W sekcji **System → Instalacja → Wykrywanie** sprawdź, czy są jakieś
    rozszerzenia do zainstalowania. (Nie powinno być żadnych!)
14. Przejdź do strony frontowej witryny i sprawdź, czy jest wyświetlana, nawet jeśli
    używa niewłaściwego szablonu. Jeśli tak, kontynuuj. Jeśli nie, zobacz sekcję
    typowych błędów podczas migracji.
15. Wykonaj kopię zapasową.
16. Zainstaluj nowy szablon lub inne rozszerzenia, jeśli masz je
    do zainstalowania. Często wykonuj kopie zapasowe.
17. Skonfiguruj je. Często wykonuj kopie zapasowe.
18. Uruchom narzędzie do sprawdzania niedziałających odnośników i napraw wszystkie niedziałające odnośniki.
19. Przetestuj wszystko. Często wykonuj kopie zapasowe.
20. Jeśli wszystko działa zgodnie z oczekiwaniami, przywróć ustawienie Raportowanie błędów
    na Domyślne systemu (**System → Konfiguracja globalna → karta Serwer**).
    Pamiętaj, aby kliknąć **Zapisz i zamknij**.

### Uruchamianie witryny Joomla! 4.x

1.  Gdy będziesz gotowy do uruchomienia witryny, po raz ostatni wykonaj kopię
    zapasową witryny 3.10. Jeśli chcesz, przywróć ją w podkatalogu lub subdomenie.
2.  Wykonaj kopię zapasową witryny Joomla! 4.x i przenieś ją lub przywróć w katalogu głównym
    (albo zmień serwery nazw, jeśli witryna była tworzona w katalogu głównym nowego konta hostingowego
    z tymczasową domeną).
3.  Ponownie przetestuj witrynę.
4.  JEŚLI w przeszłości wprowadzono zmiany związane z bezpieczeństwem w pliku .htaccess,
    może być konieczna zmiana jednego wiersza (lub kilku wierszy) w celu aktualizacji do
    kolejnej wersji Joomla 4. Przejdź do strony
    [Zmiany w pliku Htaccess po Joomla 4](https://docs.joomla.org/Htaccess_changes_after_joomla4.0.4)
    aby określić, czy konieczna jest zmiana pliku.
5.  Usuń witrynę Joomla! 3.10 z serwera w ciągu kilku dni,
    chyba że zmodyfikowano plik *robots.txt*, aby zablokować roboty wyszukiwarek.
6.  Usuń wszystkie witryny deweloperskie, nad którymi pracowałeś, lub utrzymuj je
    w aktualnym stanie, jeśli działają w bieżącej wersji, aby zapobiec próbom
    włamania na serwer.

Jeśli podczas migracji do wersji 4.x na witrynie 3.10 zmieniły się dane,
przed uruchomieniem witryny należy przenieść te dane do witryny 4.x. Możesz zrobić to ręcznie
(pamiętaj o zachowaniu tych samych identyfikatorów użytkowników — postępuj w kolejności)
lub użyć [rozszerzenia innej firmy](https://extensions.joomla.org/category/migration-a-conversion/data-import-a-export%20transfer%20tool/third-party%20extension/).

## Zalecane narzędzia

- [Akeeba Backup](http://extensions.joomla.org/extensions/access-a-security/site-security/backup/1606)
  jest bardzo popularnym narzędziem do tworzenia i przywracania kopii zapasowych.
- Więcej [narzędzi do tworzenia kopii zapasowych](https://extensions.joomla.org/tags/backup/).

*Przetłumaczone przez openai.com*