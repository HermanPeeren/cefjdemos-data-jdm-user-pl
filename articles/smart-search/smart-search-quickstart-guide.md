<!--
{
    "source": "https://docs.joomla.org/Smart_Search_quickstart_guide",
    "title": "Szybki start inteligentnego wyszukiwania",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Wyszukiwanie jest funkcją Joomla! od jej początków. Umożliwiało użytkownikom przeszukiwanie bazy danych pod kątem słów lub fraz i zwracało wyniki w kolejności ich znalezienia. Ten sposób wyszukiwania został usunięty i zastąpiony inteligentnym wyszukiwaniem, które wstępnie indeksuje istotne słowa oraz wykorzystuje algorytmy oceniania i filtrowania, aby zwracać najlepsze wyniki. Inteligentne wyszukiwanie jest domyślnie włączone w Joomla 4+.

### Uwaga

Jeśli masz elementy treści, które nie są dostępne do publicznego wyświetlania, funkcja automatycznego uzupełniania nadal będzie wyświetlać terminy zawarte w tych elementach treści. Samych elementów treści nie można wyświetlić i nie będą one wymienione w wynikach wyszukiwania, ale jeśli ujawnienie obecności słowa lub frazy w ograniczonym elemencie treści stanowi problem, należy wyłączyć automatyczne uzupełnianie. Aby wyłączyć automatyczne uzupełnianie, wykonaj następujące czynności:

1.  Zaloguj się do interfejsu administratora.
2.  Wybierz **Komponenty → Inteligentne wyszukiwanie → Indeks**.
3.  Wybierz przycisk **Opcje** na pasku narzędzi.
4.  Na karcie *Inteligentne wyszukiwanie* zmień ustawienie *Sugestie wyszukiwania* z **Pokaż** na **Ukryj**.
5.  Wybierz **Zapisz i zamknij**.

## Przygotowanie dodatków inteligentnego wyszukiwania

Aby treść była wyświetlana w wynikach wyszukiwania, musi najpierw zostać zindeksowana przez jeden z dodatków inteligentnego wyszukiwania. Joomla! zawiera dodatki inteligentnego wyszukiwania dla artykułów, kategorii, kontaktów, kanałów informacyjnych i tagów. Komponenty firm trzecich również mogą zawierać własne dodatki inteligentnego wyszukiwania. 

Przed uruchomieniem indeksatora zaleca się przejrzenie dostępnych dodatków i wyłączenie tych, które nie będą potrzebne w witrynie. Aby przejrzeć dostępne dodatki inteligentnego wyszukiwania, wykonaj następujące czynności:

1.  Zaloguj się do interfejsu administratora.
2.  Wybierz **Dodatki** z panelu Witryna na *Pulpicie głównym*. Lub...
    - Wybierz **System → Dodatki** z panelu Zarządzanie.
3.  Przefiltruj dodatki, wybierając pozycję **finder** z listy **- Wybierz typ -**.
4.  Przejrzyj listę dodatków i wyłącz te, które nie będą potrzebne w witrynie, wybierając zieloną ikonę znacznika wyboru/kółka w kolumnie Status danego dodatku. Powinna ona zmienić się w szary krzyżyk/kółko, wskazując, że dodatek jest wyłączony.

## Uruchamianie indeksatora

Po przejrzeniu dodatków wyszukiwania nadszedł czas na uruchomienie indeksatora inteligentnego wyszukiwania. Przeskanuje on treść witryny i utworzy indeks, który umożliwi odwiedzającym witrynę szybkie i inteligentne wyszukiwanie. Indeksator można uruchomić na dwa sposoby:

* Z menu **Administrator → Inteligentne wyszukiwanie → Indeks**. Jest to odpowiednie rozwiązanie dla mniejszych witryn.
* Z wiersza poleceń. Jest to odpowiednie rozwiązanie dla większych witryn i nie powinno powodować błędów przekroczenia limitu czasu. Jednak bardzo duże witryny mogą rzeczywiście wymagać zewnętrznej usługi wyszukiwania.

**Uwaga:** Inteligentne wyszukiwanie nie zwróci żadnych wyników, dopóki nie uruchomisz indeksatora. Treść artykułów jest ponownie indeksowana za każdym razem, gdy artykuł zostanie dodany lub zmieniony. Inne typy treści mogą wymagać uruchomienia indeksatora za pośrednictwem interfejsu administratora lub interfejsu wiersza poleceń (CLI).

### Indeksowanie z interfejsu administratora

1.  Zaloguj się do interfejsu administratora.
2.  Wybierz **Komponenty → Inteligentne wyszukiwanie → Indeks** z menu administratora.
3.  Wybierz przycisk **Indeks** na pasku narzędzi, aby uruchomić indeksator. Spowoduje to załadowanie okna modalnego z informacjami o stanie indeksatora i paskiem postępu.

W zależności od rozmiaru witryny indeksowanie może potrwać od kilku minut do kilku godzin. Indeksator korzysta z żądań AJAX, aby realizować cały proces w małych fragmentach i unikać przekroczenia limitu czasu oraz problemów z pamięcią. Indeksowanie jest zakończone, gdy pasek postępu zniknie, a okno modalne zostanie zamknięte.

### Indeksowanie z CLI

Ta metoda wymaga dostępu do systemu plików witryny za pośrednictwem okna terminala (powłoki poleceń).

1. Otwórz okno terminala.
2. Przejdź do folderu cli w katalogu głównym witryny za pomocą polecenia cd.
3. Użyj następującego polecenia:<br>
    php joomla.php finder:index
4. Po zakończeniu pracy indeksatora przejdź w panelu administratora do strony Inteligentne wyszukiwanie: Zindeksowana treść.

## Zindeksowana treść

Strona Zindeksowana treść zawiera listę całej zindeksowanej treści. Jeśli nie chcesz, aby określone elementy były wyświetlane w wynikach wyszukiwania, możesz wycofać ich publikację z bazy danych inteligentnego wyszukiwania, zaznaczając pole wyboru obok tytułu elementu, a następnie wybierając przycisk Działania → Wycofaj publikację. Publikację poszczególnych elementów można wycofać, wybierając zieloną ikonę znacznika wyboru w kolumnie Status.

**WAŻNA UWAGA**: Jeśli witryna zawiera dużą ilość treści lub szczególnie duże elementy treści, albo ma ograniczoną ilość miejsca na dysku, przeczytaj informacje o [inteligentnym wyszukiwaniu w dużych witrynach](jdocmanual?article=user/smart-search/smart-search-on-large-sites).

## Udostępnianie inteligentnego wyszukiwania użytkownikom witryny

Teraz, gdy indeks inteligentnego wyszukiwania jest przygotowany i gotowy, musisz udostępnić inteligentne wyszukiwanie użytkownikom witryny. Inteligentne wyszukiwanie oferuje dwa sposoby, aby to zrobić:

### Interfejs modułu

Smart Search zawiera moduł, który można włączyć, aby wyświetlać prosty formularz wyszukiwania na dowolnej stronie, praktycznie w dowolnej pozycji szablonu. Aby włączyć moduł Smart Search, wykonaj następujące czynności:

1.  Zaloguj się do interfejsu administratora.
2.  Wybierz pozycję menu **Treść → Moduły witryny**.
3.  Wybierz przycisk **Nowy** na pasku narzędzi listy modułów.
4.  Wybierz moduł **Smart Search** z listy typów modułów.
5.  Skonfiguruj moduł, wykonując co najmniej następujące czynności:
    - Wprowadź tytuł
    - Wybierz pozycję szablonu
    - W razie potrzeby dostosuj strony, na których ma być wyświetlany.
    - Dodatkowe opcje konfiguracji modułu opisano na ekranie pomocy modułu Smart Search.
6.  Wybierz przycisk **Zapisz** na pasku narzędzi, aby opublikować moduł.

### Interfejs pozycji menu

Smart Search można również połączyć za pomocą pozycji menu Joomla, aby użytkownicy mogli bezpośrednio przejść do głównego formularza wyszukiwania. Aby utworzyć pozycję menu prowadzącą do Smart Search, wykonaj następujące czynności:

1.  Zaloguj się do interfejsu administratora.
2.  Wybierz pozycję menu **Menu → Menu główne**. Lub ...
    - Wybierz odpowiednie menu, jeśli nie jest to Menu główne.
3. Wybierz przycisk **Nowy** na pasku narzędzi *Menu: Pozycje*.
4. Wybierz przycisk **Wybierz** obok pola *Typ pozycji menu*.
5. Wybierz **Wyszukiwanie** z pozycji *Smart Search* na liście typów pozycji menu.
6. Skonfiguruj pozycję menu, wprowadzając co najmniej tytuł menu i w razie potrzeby dostosowując pozycję nadrzędną.
7. Wybierz przycisk **Zapisz** na pasku narzędzi, aby opublikować pozycję menu.

## Filtry wyszukiwania

Filtrów wyszukiwania można używać do wstępnego filtrowania wyszukiwań koncentrujących się na określonej treści. Filtry te można wybrać podczas konfigurowania modułu Smart Search lub wystąpienia pozycji menu; nie mogą ich wybierać użytkownicy witryny. Aby utworzyć nowy filtr:

1. Zaloguj się do interfejsu administratora.
2. Wybierz pozycję menu **Smart Search → Filtry**.
3. Wybierz przycisk **Nowy** i nadaj nowemu filtrowi nazwę.
4. Wybierz kryteria filtrowania dla poszczególnych taksonomii.
5. Wybierz **Zapisz i zamknij**.
6. Utwórz nowe wystąpienie Smart Search w menu lub module i wybierz filtr.

**Uwaga:** Filtry te nie wydają się w żaden sposób zmieniać wyborów dostępnych w części witryny widocznej dla użytkownika. Ich przydatność jest zatem wątpliwa.

## Wyszukiwane hasła

Z czasem użytkownicy witryny będą wyszukiwać różnorodne terminy i wyrażenia. Strona Wyszukiwane hasła zawiera listę wszystkich wprowadzonych haseł oraz liczbę wyszukiwań każdego z nich. Dzięki temu możesz dowiedzieć się, czego użytkownicy szukają najczęściej. Aby uzyskać dostęp do tej strony:

1. Zaloguj się do interfejsu administratora.
2. Wybierz pozycję menu **Smart Search → Wyszukiwane hasła**.

Możesz wyczyścić wszystkie wyniki dotyczące wyszukiwanych haseł, wybierając przycisk **Resetuj** u góry strony.

## Ustawienia dodatków

Każdy dodatek Smart Search prawdopodobnie będzie miał ustawienia właściwe dla komponentu, który obsługuje. Jeśli chcesz ograniczyć taksonomie, które mogą wybierać użytkownicy witryny, musisz skonfigurować wszystkie dodatki w spójny sposób, aby to osiągnąć. Domyślne taksonomie dla domyślnej treści Joomla! są następujące. Ponadto możesz wybrać, czy wyszukiwać zarchiwizowaną treść.

- Język
- Kraj
- Region
- Typ (Artykuły, Kategorie, Tagi)
- Autor
- Kategoria

Na przykład jeśli wszystkie artykuły w witrynie są napisane przez tę samą osobę, możesz chcieć pominąć autora we wszystkich dodatkach Smart Search. Podobnie, jeśli cała witryna jest napisana w jednym języku, pominięcie języka będzie uzasadnione. Pomijając taksonomie, ograniczasz wybór, którego użytkownicy witryny muszą dokonać podczas wyszukiwania.

## Testowanie, testowanie, testowanie

Aby przetestować Smart Search, przejdź do utworzonej pozycji menu i wprowadź zapytanie w formularzu wyszukiwania albo wprowadź zapytanie w jednym z wystąpień modułu Smart Search. Jeśli dla wprowadzonego słowa lub wyrażenia udało się znaleźć wyniki, zostanie wyświetlona ich lista. Jeśli nie udało się znaleźć żadnych wyników, zostanie wyświetlony komunikat informujący o ich braku. Jeśli nie udało się znaleźć żadnych wyników, a system ma sugestię wyszukiwania na podstawie wprowadzonego hasła (jeśli w konfiguracji Smart Search włączono sugestie wyszukiwania), sugerowane wyrażenie wyszukiwania zostanie wyświetlone nad komunikatem informującym o braku wyników.

*Przetłumaczone przez openai.com*