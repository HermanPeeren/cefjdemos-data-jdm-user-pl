<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "Joomla 5 do 6 krok po kroku",
    "description": " ",
    "author": ""
}
-->

<div class="alert alert-warning">
<p class="h3">Ostrzeżenie</p>

Ten przewodnik zakłada, że korzystasz z Joomla 5.4.x. Jeśli używasz wcześniejszej wersji, przed uaktualnieniem do Joomla 6.x upewnij się, że przeprowadzisz migrację lub uaktualnisz system do Joomla 5.4.x.
</div>

## Wprowadzenie

Dobra wiadomość dla użytkowników Joomla 5.4.x przechodzących do wersji 6.x: jest to uaktualnienie, a nie migracja. Dlaczego? Z dwóch głównych powodów:

- Rozszerzenia Joomla 5 (J5), z których usunięto wszystkie przestarzałe elementy kodu, które korzystają z aktualnego kodu Joomla i nie wymagają włączenia dodatku Behaviour - Backward Compatibility, będą działać w Joomla 6 (J6)
- Większość pozostałych będzie działać po włączeniu nowego dodatku Behaviour - Backward Compatibility 6

Niniejsza dokumentacja przedstawia prostszy proces, łącząc planowanie i instrukcję krok po kroku w jednym dokumencie. Nadal jednak potrzebne będą pewne umiejętności. Zapoznaj się z sekcją [[Migration Step by Step Self Assessment|Samoocena]], aby ustalić, czy powinieneś samodzielnie przeprowadzić uaktualnienie.

<div class="alert alert-info">
<p class="h3">Dokumentacja dla deweloperów rozszerzeń zewnętrznych dotycząca przejścia z wersji 5.4 do 6.0.</p>

- [Usunięte elementy i niezgodności wsteczne](https://manual.joomla.org/60/removed-backward-incompatibility)
- [Nowe elementy przestarzałe](https://manual.joomla.org/60/new-deprecations)
- [Informacje o dokumentacji migracji](https://manual.joomla.org/migrations)
- [Nowe funkcje](https://manual.joomla.org/60/new-features/)
</div>

## Planowanie przejścia z wersji 5.4.x do 6.x

### Wymagania hostingu i specyfikacja techniczna

1. Sprawdź, czy środowisko hostingowe spełnia wymagania. Nie będzie można uaktualnić Joomla do wersji 6, jeśli środowisko serwera nie spełnia minimalnych [wymagań technicznych](https://manual.joomla.org/docs/get-started/technical-requirements/). Opcja uaktualnienia nie pojawi się w komponencie Joomla Update.
    - PHP 8.3
    - MySQL 8.0.13
    - MariaDB 10.6.x
    - PostgreSQL 14.0

Informacje o systemie w witrynie Joomla 5 można sprawdzić, klikając System -> Informacje o systemie. Jeśli serwer nie spełnia wymagań, skontaktuj się z dostawcą hostingu.

![Panel systemu z zaznaczonym odnośnikiem do informacji o systemie](../../../en/images/migration/joomla-5-to-6-steps/01-steps-5-to-6-system-dashboard.png)

Poniżej przedstawiono przykład środowiska spełniającego wymagania techniczne. Widoczne są: MySQL 8.0.43, PHP 8.3, Joomla 5.4.x oraz wyłączony dodatek zgodności wstecznej.

![Informacje o systemie pokazujące wersję Joomla, wersję PHP, typ i wersję bazy danych oraz wyłączony dodatek zgodności wstecznej](../../../en/images/migration/joomla-5-to-6-steps/02-steps-5-to-6-system-information.png)

2. Sprawdź zgodność wszystkich rozszerzeń z Joomla 6. W przypadku tego uaktualnienia istnieje kilka możliwych scenariuszy dotyczących rozszerzeń zewnętrznych.

    1. Rozszerzenie może być zgodne z J5 i J6 BEZ użycia dodatku zgodności wstecznej.
    2. Rozszerzenie może być zgodne z J5 i J6 Z użyciem dodatku zgodności wstecznej.
    3. Rozszerzenie może pozornie działać w J6, ale po próbie jego użycia okaże się niesprawne.
    4. Rozszerzenie może spowodować awarię całej witryny.

Nie martw się! Nie jest tak źle, jak mogłoby się wydawać! Najpierw porozmawiajmy o dodatkach zgodności wstecznej.

<div class="alert alert-warning">
<p class="h3">Ostrzeżenie</p>

Aby uaktualnić Joomla z wersji 5.4.x do 6.x, dodatek zgodności wstecznej dla Joomla 5 MUSI być WYŁĄCZONY.
</div>

### Wtyczki zgodności wstecznej

Wtyczka [Behaviour - Backward Compatibility 6](https://manual.joomla.org/60/compat-plugin/) dołączona do Joomla 5.4.x ma na celu zwiększenie zgodności wstecznej między Joomla 5 a Joomla 6. Wtyczka pomaga rozszerzeniom firm trzecich korzystać z klas, które nie są już dołączone do Joomla 6. Jest zaimplementowana jako wtyczka typu „Behaviour”, aby zagwarantować, że zostanie załadowana przed załadowaniem jakiejkolwiek innej wtyczki.

![Strona wtyczek pokazująca wtyczki zgodności wstecznej](../../../en/images/migration/joomla-5-to-6-steps/03-steps-5-to-6-bc-plugins.png)

Powyższy obraz przedstawia dwie wtyczki zgodności wstecznej:

1. Behaviour - Backward Compatibility oraz
2. Behaviour - Backward Compatibility 6

Wtyczka Behaviour - Backward Compatibility (bez numeru w nazwie wtyczki) jest dostarczana z Joomla 4.4.x w celu utworzenia warstwy zgodności wstecznej dla rozszerzeń Joomla 5. **Wtyczkę tę należy wyłączyć przed aktualizacją do J6**.

Wtyczka Behaviour - Backward Compatibility 6 jest dostarczana z Joomla 5.4.x w celu utworzenia warstwy zgodności wstecznej dla rozszerzeń Joomla 6.

Podczas aktualizacji do J6 obie nie mogą być jednocześnie włączone. 

Przed aktualizacją z Joomla 5 do Joomla 6 należy wyłączyć wtyczkę Behaviour - Backward Compatibility (bez numeru w nazwie wtyczki). Przed aktualizacją do J6 należy upewnić się, że wszystkie rozszerzenia firm trzecich mogą działać w witrynie bez włączonej wtyczki Behaviour - Backward Compatibility.

Po stwierdzeniu, że każde z rozszerzeń firm trzecich jest zgodne i w pełni funkcjonalne w J5 bez włączonej wtyczki Behaviour - Backward Compatibility, można ją wyłączyć. Mimo to zalecamy ostrożność. Przed wyłączeniem wtyczki zgodności wstecznej sugerujemy wykonanie jednej z następujących dwóch czynności:

1. Zrób to w witrynie deweloperskiej/testowej. Dzięki temu, jeśli przypadkowo pominiesz jedno z rozszerzeń, które uniemożliwi dostęp do zaplecza, nie spowoduje to wyłączenia witryny produkcyjnej.
2. Upewnij się, że masz dostęp do bazy danych. Dzięki temu w razie potrzeby szybko ponownie włączysz wtyczkę za pośrednictwem bazy danych. Więcej informacji znajduje się poniżej.

Podczas wykonywania aktualizacji do J5.4.x wtyczka Behaviour - Backward Compatibility 6 zostanie włączona automatycznie. W nowych instalacjach J6 wtyczka zgodności wstecznej będzie domyślnie wyłączona.

Wtyczka Behaviour - Backward Compatibility 6, która obsługuje rozszerzenia działające w J5, będzie dostępna przez cały okres J6. W J7 rozszerzenia J5 nie będą uzyskiwać zgodności wstecznej za pomocą tej wtyczki. Daje to twórcom rozszerzeń dodatkowe dwa lata na dostosowanie swoich rozszerzeń do J6 bez wtyczki zgodności wstecznej. Zamierzeniem jest, aby w każdym wydaniu cyklu życia wtyczka zgodności wstecznej obsługiwała poprzedni cykl życia aż do momentu rozpoczęcia kolejnego.

Czy w J6 można kiedykolwiek wyłączyć wtyczkę Behaviour - Backward Compatibility 6? Świetne pytanie. Po stwierdzeniu, że każde z rozszerzeń firm trzecich jest zgodne i w pełni funkcjonalne bez włączonej wtyczki zgodności wstecznej, można wyłączyć wtyczkę Behaviour - Backward Compatibility 6. Mimo to zalecamy ostrożność. Przed wyłączeniem wtyczki Behaviour - Backward Compatibility 6 sugerujemy wykonanie jednej z następujących dwóch czynności:

1. Zrób to w witrynie deweloperskiej/testowej. Dzięki temu, jeśli przypadkowo pominiesz jedno z rozszerzeń, które uniemożliwi dostęp do zaplecza, nie spowoduje to wyłączenia witryny produkcyjnej.
2. Upewnij się, że masz dostęp do bazy danych. Dzięki temu w razie potrzeby szybko ponownie włączysz wtyczkę. Więcej informacji znajduje się poniżej.

### Sprawdzanie przed aktualizacją lub Zarządzanie rozszerzeniami

Teoretycznie sprawdzanie przed aktualizacją powinno informować, czy rozszerzenia innych firm są zgodne z J6. Sprawdzanie przed aktualizacją jest jednak pomocne tylko wtedy, gdy wszyscy twórcy rozszerzeń zadbali o to, aby ich rozszerzenia prawidłowo odzwierciedlały informacje o zgodności. W idealnym świecie sekcja **Rozszerzenia** sprawdzania przed aktualizacją informowałaby, czy dane rozszerzenie:

* Można zaktualizować bez włączonego dodatku zapewniającego zgodność wsteczną
* Można zaktualizować przy włączonym dodatku zapewniającym zgodność wsteczną
* Wymaga aktualizacji przed aktualizacją z J5 do J6
* Jest całkowicie niezgodne

Testy wykazały rozbieżności między rozszerzeniami zgodnymi i niezgodnymi. Nie jest to problem komponentu sprawdzania przed aktualizacją. Twórcy rozszerzeń przekazują za pośrednictwem swoich rozszerzeń informacje, które powinny poprawnie zasilać sprawdzanie przed aktualizacją. Jeśli ich rozszerzenia nie są zaprogramowane tak, aby przekazywać sprawdzaniu przed aktualizacją prawidłowe informacje, komponent sprawdzania przed aktualizacją ani Projekt Joomla! mają niewiele (lub nic) do zrobienia w tej kwestii. Dobrym źródłem informacji może być strona internetowa twórcy rozszerzenia innej firmy, na której można sprawdzić, jak należy postępować z konkretnym rozszerzeniem podczas aktualizacji z J5 do J6.

Poniższy obraz przedstawia przykład komponentu sprawdzania przed aktualizacją w Joomla 5.4.x, w sekcji Rozszerzenia.

W górnej sekcji zostaną wyświetlone rozszerzenia wymagające aktualizacji. Przejdź do System -> Aktualizacje -> Rozszerzenia i zaktualizuj swoje rozszerzenia.
W środkowej sekcji wyświetlane są rozszerzenia, dla których informacje o aktualizacji nie są dostępne od twórcy rozszerzenia. Bez przetestowania tych rozszerzeń lub skontaktowania się z ich twórcą nie będzie wiadomo, czy są zgodne.

W dolnej sekcji wyświetlane są rozszerzenia, które nie wymagają aktualizacji. Oznacza to, że rozszerzenia informują Joomla, iż są zgodne z Joomla 6. Nie określono, czy wymagają dodatku zapewniającego zgodność wsteczną.

Należy pamiętać, że te rozszerzenia nie są rekomendowane przez Projekt Joomla. Zostały przedstawione wyłącznie jako przykład. Wybrano je losowo z JED na potrzeby testu.

![Sekcja Rozszerzenia sprawdzania przed aktualizacją](../../../en/images/migration/joomla-5-to-6-steps/04-steps-5-to-6-pre-update-check.png)

Zaleca się używanie sekcji **Rozszerzenia** komponentu sprawdzania przed aktualizacją wyłącznie jako bardzo ogólnego przeglądu, a nie jako w 100% wiarygodnego źródła informacji. Innymi słowy, w zależności od używanych rozszerzeń komponentowi sprawdzania przed aktualizacją może nie można być ufać.

*Jakie jest więc wiarygodne źródło informacji?* System -> Zarządzanie rozszerzeniami

![Panel systemu z zaznaczonym elementem Zarządzanie rozszerzeniami](../../../en/images/migration/joomla-5-to-6-steps/05-steps-5-to-6-system-dashboard-manage.png)

Na ekranie Rozszerzenia: Zarządzanie będzie można zobaczyć wszystkie rozszerzenia innych firm używane w witrynie. Na poniższym zrzucie ekranu widać ekran główny. W kolumnie Autor w kilku wierszach widoczna jest nazwa popularnego twórcy rozszerzeń. W kilku wierszach można również zobaczyć autora Projektu Joomla.

![Główna strona Zarządzania rozszerzeniami](../../../en/images/migration/joomla-5-to-6-steps/06-steps-5-to-6-extensions-manage.png)

Sprawdź rozszerzenia innych firm. Następnie określ, czy są zgodne z J6 (z włączonym dodatkiem zapewniającym zgodność wsteczną lub bez niego). Jeśli nie są zgodne, aktualizacja zakończy się niepowodzeniem.

### Trzy sposoby sprawdzenia zgodności rozszerzeń innych firm z J6

1. Sprawdź stronę internetową dewelopera.
2. Utwórz kopię zapasową/kopię swojej witryny J5, przywróć ją w subdomenie, włącz tryb debugowania i postępuj zgodnie z instrukcjami krok po kroku (poniżej), aby zaktualizować ją do J6. Sprawdź, czy coś przestanie działać. Jeśli tak się stanie, wyłącz każde rozszerzenie, które zgłasza błąd, zapisując jego nazwę. Musisz skontaktować się w tej sprawie z deweloperem, ponieważ rozszerzenie nie jest zgodne z J6.
3. Zainstaluj czysty pakiet J6 w subdomenie, włącz wtyczkę zachowania „Wsteczna kompatybilność”, zainstaluj wszystkie używane rozszerzenia i sprawdź, czy działają.

UWAGA: Katalog rozszerzeń Joomla! JED będzie wyświetlać plakietki zgodności z Joomla 6 dla rozszerzeń zgodnych z J6 — zarówno tych, które wymagają wtyczki wstecznej kompatybilności, jak i tych, które jej nie wymagają.

Możesz połączyć powyższe metody. Zacznij od czystej instalacji i przetestuj swoje rozszerzenia. Gdy będziesz wiedzieć, które z nich działają, a które nie, możesz skontaktować się z deweloperami, aby sprawdzić, na jakim etapie są ich prace nad zgodnością z J6. NASTĘPNIE, gdy wszystkie rozszerzenia będą działać w czystej witrynie, będziesz wiedzieć, że możesz **przetestować** pełną aktualizację z J5.4.x do 6.x.

Możesz chcieć sprawdzić, czy rozszerzenie działa bez włączonej wtyczki wstecznej kompatybilności. Jeśli tak, będziesz potrzebować dostępu do bazy danych. Zaplanuj to z wyprzedzeniem. Upewnij się, że masz dostęp do bazy danych.

Po zainstalowaniu świeżej instalacji J6 wtyczka wstecznej kompatybilności będzie wyłączona. Instaluj każde rozszerzenie pojedynczo. Jeśli spowoduje ono awarię witryny, włącz wtyczkę wstecznej kompatybilności za pośrednictwem bazy danych.

Wtyczkę wstecznej kompatybilności można znaleźć w bazie danych, w tabeli #__extensions. Nazywa się plg_behaviour_compat6. Ustaw pole Enabled na 0, aby wyłączyć wtyczkę. Ustaw je na 1, aby ją włączyć. Ponowne włączenie wtyczki wstecznej kompatybilności może przywrócić dostęp do panelu administracyjnego Joomla (o ile rozszerzenie działa z wtyczką wstecznej kompatybilności).

LUB

Możesz wyłączyć poszczególne rozszerzenia w bazie danych, aby kontynuować testowanie pozostałych rozszerzeń i sprawdzić, czy będą działać bez włączonej wtyczki kompatybilności. Wpisy te znajdują się w tabeli #__extensions. Zmień wartość pola Enabled na 0, aby wyłączyć rozszerzenie.

W niektórych przypadkach, gdy zainstalujesz w J6 rozszerzenie, które nie jest zgodne z J6 ani z włączoną wtyczką wstecznej kompatybilności, musisz znaleźć w bazie danych wpisy dotyczące tego rozszerzenia (może być ich kilka lub wiele) i wyłączać je, aż odzyskasz dostęp do panelu administracyjnego. Wpisy te znajdują się w tabeli #__extensions. Zmień wartość pola Enabled na 0, aby wyłączyć rozszerzenie. Gdy ponownie uzyskasz dostęp do panelu administracyjnego Joomla, możesz prawidłowo odinstalować rozszerzenie, wybierając System -> Zarządzanie -> Rozszerzenia. Następnie skontaktuj się z deweloperem.

### Cassiopeia i Weblinks

#### Cassiopeia

Cassiopeia pozostanie szablonem frontendowym dla Joomla 6. Twoje dostosowania powinny działać poprawnie, jednak nadal zalecamy przetestowanie ich w witrynie deweloperskiej, aby mieć pewność.

#### com_weblinks

Rozszerzenie Weblinks działa w J6 bez włączonej wtyczki wstecznej kompatybilności w wersji 5.4.0+:

- [Weblinks Evolved w JCM](https://magazine.joomla.org/all-issues/september-2025/joomla-weblinks-evolved-insights-from-gsoc-2025). 
- [Weblinks w JED](https://extensions.joomla.org/extension/weblinks/).

### Próba aktualizacji

W ramach planowania zaleca się przetestowanie aktualizacji w subdomenie lub lokalnie, aby upewnić się, że działa bez zarzutu. Pamiętaj, aby zapisywać wszystkie czynności, które musisz wykonać, aby aktualizacja przebiegła **bez zarzutu**.

Po przetestowaniu aktualizacji w subdomenie lub na hoście lokalnym i upewnieniu się, że działa **bez zarzutu**, możesz utworzyć kopię zapasową witryny produkcyjnej i przeprowadzić na niej aktualizację. Instrukcje krok po kroku znajdują się poniżej.

## Aktualizacja krok po kroku

Aktualizowana witryna musi spełniać wszystkie wymagania techniczne i korzystać z Joomla 5.4.x, aby można było przeprowadzić aktualizację. Jeśli witryna nie korzysta jeszcze z Joomla 5.4.x, zaktualizuj ją do wersji 5.4.x przed aktualizacją do J6.

1. Przed aktualizacją wykonaj wszystkie instrukcje z sekcji Planowanie (powyżej).
2. **Utwórz kopię zapasową witryny.**
3. Zaktualizuj wszystkie rozszerzenia, które wymagają aktualizacji.
4. Wyłącz lub odinstaluj rozszerzenia, które nie są zgodne z J6.
5. Włącz debugowanie (Konfiguracja globalna -> karta System -> ustawienie Debugowanie systemu na Tak).
6. **Utwórz ponownie kopię zapasową witryny.**
7. **Przetestuj kopię zapasową, aby upewnić się, że można ją przywrócić.** (Tak, zrób to. Poczujesz się lepiej).
8. Przejdź do System -> Aktualizacje -> Joomla
![Panel systemu z zaznaczoną opcją aktualizacji Joomla](../../../en/images/migration/joomla-5-to-6-steps/07-steps-5-to-6-system-dashboard-joomla.png)

9. Kliknij przycisk Opcje na górnym pasku narzędzi po prawej stronie.
![Strona aktualizacji Joomla z zaznaczonym przyciskiem Opcje](../../../en/images/migration/joomla-5-to-6-steps/08-steps-5-to-6-joomla-update.png)

10. Zmień kanał aktualizacji na Joomla Next.
![Opcje aktualizacji Joomla z zaznaczonym kanałem aktualizacji](../../../en/images/migration/joomla-5-to-6-steps/09-steps-5-to-6-joomla-update-options.png)

11. Kliknij przycisk Zapisz i zamknij na górnym pasku narzędzi.
12. Jeśli serwer spełnia wymagania techniczne, zobaczysz następujący ekran z odnośnikami na pasku bocznym po lewej stronie do sekcji Wymagane ustawienia, Zalecane ustawienia i Rozszerzenia.
![Kontrola przed aktualizacją z zaznaczonym paskiem bocznym](../../../en/images/migration/joomla-5-to-6-steps/10-steps-5-to-6-pre-update-check-for-6.png)

13. Istnieje duże prawdopodobieństwo, że Wymagane ustawienia i Zalecane ustawienia będą prawidłowe, ponieważ ten ekran nie zostanie wyświetlony, jeśli środowisko nie spełnia wymagań technicznych. Rozszerzenia mogą nie być zgodne. Zapoznaj się z sekcją Planowanie (powyżej) dotyczącą kontroli przed aktualizacją oraz wyjaśnieniem, dlaczego może nie być wyświetlany zielony znacznik wyboru, mimo że wszystkie rozszerzenia są zgodne. Testy zostały już wykonane (prawda?), więc wiesz już, czy są zgodne, czy nie.
14. Wtyczka Backward Compatibility 6 jest włączona w Joomla 5.4.x. Aby zaktualizować do J6, należy wyłączyć wtyczkę Zachowanie — zgodność wsteczna.
15. **Jeśli nie wykonano instrukcji z sekcji Planowanie (powyżej) dotyczących przebiegu próbnego, zatrzymaj się teraz, wróć do sekcji Planowanie i wykonaj te instrukcje. Planowanie jest najważniejszą częścią tej aktualizacji.**
16. Gdy upewnisz się, że wszystkie rozszerzenia są zgodne z J6, a aktualizacja została przetestowana i zakończyła się pomyślnie, możesz zaznaczyć przycisk potwierdzający zapoznanie się z ostrzeżeniami dotyczącymi potencjalnie niezgodnych rozszerzeń i kontynuować aktualizację, kliknąć OK w wyskakującym oknie, a następnie kliknąć przycisk Aktualizuj.
![Powiadomienie o potwierdzeniu zapoznania się z ostrzeżeniami](../../../en/images/migration/joomla-5-to-6-steps/11-steps-5-to-6-pre-update-warnings.png)

17. Następnie witryna ponownie poprosi o potwierdzenie utworzenia kopii zapasowej (która została utworzona i przetestowana pod kątem możliwości przywrócenia).
![Strona przesyłania i aktualizacji do Joomla 6](../../../en/images/migration/joomla-5-to-6-steps/12-steps-5-to-6-upload-and-update.png)

18. Witryna przeprowadzi aktualizację do J6.
![Strona postępu aktualizacji](../../../en/images/migration/joomla-5-to-6-steps/13-steps-5-to-6-joomla-update-progress.png)

19. Pomyślne zakończenie aktualizacji spowoduje wyświetlenie ekranu podobnego do tego:
![Strona statusu aktualizacji pokazująca pomyślne zakończenie](../../../en/images/migration/joomla-5-to-6-steps/14-steps-5-to-6-joomla-update-success.png)

20. W prawym górnym rogu ekranu zobaczysz, że witryna korzysta z Joomla 6.
21. Przetestuj część frontendową witryny.
22. Przetestuj zaplecze witryny.
23. Wyłącz debugowanie w System -> Konfiguracja globalna -> karcie Serwer.
24. W razie potrzeby skonfiguruj nową funkcję inteligentnego wyszukiwania.
25. Napij się czegoś dobrego i zachwyć się tym, jaki jesteś wspaniały.

## Co zrobić, jeśli coś pójdzie nie tak?

Jeśli wszystko zostało wcześniej przetestowane, nie powinno tak się stać. Możliwe jednak, że coś w środowisku uległo zmianie lub kod któregoś z rozszerzeń został zmieniony między przeprowadzeniem testów a aktualizacją.

Ponieważ debugowanie zostało włączone przed rozpoczęciem, powinno być możliwe zidentyfikowanie rozszerzenia powodującego problem i wyłączenie go (jeśli nie można już uzyskać dostępu do zaplecza w celu jego wyłączenia, może być konieczne wykonanie tej czynności z poziomu bazy danych). Dzięki temu witryna będzie działać, podczas gdy ustalisz przyczynę problemu i ją naprawisz.

W najgorszym przypadku przywróć kopię zapasową, aby zyskać czas na analizę problemu w środowisku testowym.

Funkcja Napraw bazę danych może rozwiązać niektóre problemy. Przejdź do panelu systemu i kliknij Baza danych.

![Panel systemu z zaznaczonym odnośnikiem do bazy danych](../../../en/images/migration/joomla-5-to-6-steps/15-steps-5-to-6-system-dashboard-database.png)

Na stronie Konserwacja: Baza danych zostaną wyświetlone wszelkie problemy ze strukturą bazy danych, które mogą występować w witrynie. Zaznacz odpowiednie pole wyboru, a następnie kliknij przycisk Aktualizuj strukturę na górnym pasku narzędzi.

![Strona konserwacji bazy danych pokazująca jeden problem](../../../en/images/migration/joomla-5-to-6-steps/16-steps-5-to-6-maintenance-database.png)

## Inne miejsca, w których można uzyskać pomoc

- [Forum Joomla: Tablica migracji i aktualizacji 6.x](https://forum.joomla.org/viewforum.php?f=866&sid=47959551fb677ee3690f8b61eece277b)
- [Społeczność Joomla w Mattermost](https://joomlacommunity.cloud.mattermost.com/main/channels/town-square)

*Przetłumaczone przez openai.com*