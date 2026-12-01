<!--
{
    "source": "https://docs.joomla.org/J6.x:_Article_Publishing",
    "title": "Artyku\u0142: Edycja \u2014 publikowanie",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Jedną z kluczowych funkcji systemu zarządzania treścią (CMS) jest możliwość dostarczania
treści wybranym użytkownikom przez określony czas. Joomla! umożliwia to za pomocą poziomów
dostępu oraz dat rozpoczęcia i zakończenia publikacji.

Daty rozpoczęcia i zakończenia można ustawić zarówno dla artykułów *wyróżnionych*, jak i
artykułów *niewyróżnionych*. Na przykład nowy artykuł może być wyróżniony
przez określony czas, powiedzmy 30 dni, po czym stanie się zwykłym
niewyróżnionym artykułem. Zniknie z układów artykułów wyróżnionych, ale
nadal będzie wyświetlany w innych układach blogu lub pojedynczego artykułu.

Najczęściej artykuły są publikowane w dniu ich utworzenia i pozostają opublikowane
do momentu wycofania publikacji, zarchiwizowania lub usunięcia.

## Zrzut ekranu

![Zakładka publikowania w formularzu edycji artykułu](../../../pl/images/articles/article-publishing/01-articles-edit-publishing-tab.png)

Panel *Metadane* został omówiony w osobnym artykule. Ten artykuł opisuje
panel *Publikowanie*.

## Panel publikowania

Niektóre pola formularza służą wyłącznie do wyświetlania informacji i nie można ich zmieniać
bezpośrednio w formularzu. Są wyświetlane na szarym tle. Inne pola można
w razie potrzeby zmieniać.

### Rozpoczęcie publikowania

To pole zostaje ustawione na bieżącą datę i godzinę podczas pierwszego zapisania artykułu.
Jeśli chcesz, aby artykuł nie był dostępny do przyszłej daty i godziny, możesz
ustawić jego wartość za pomocą narzędzia kalendarza lub bezpośrednio edytując wartości pól.

### Zakończenie publikowania

Domyślnie to pole jest puste. Jeśli chcesz, aby artykuł zniknął
po określonej dacie i godzinie, użyj narzędzia kalendarza lub wpisz przyszłą datę i
godzinę bezpośrednio w polu. W tym momencie artykuł zniknie z witryny. Na liście artykułów
zostanie oznaczony jako *Opublikowany, ale wygasł*.

### Rozpoczęcie wyróżniania

Jeśli artykuł jest oznaczony jako *Artykuł wyróżniony*, można ustawić to pole tak, aby
pojawił się w układzie *Artykuły wyróżnione* w określonym dniu. Należy pamiętać, że
data nie zostanie zapisana, jeśli artykuł nie jest oznaczony jako *Artykuł wyróżniony*.

### Zakończenie wyróżniania

Jeśli artykuł jest oznaczony jako Artykuł wyróżniony, można ustawić to pole tak, aby
zniknął z układu *Artykuły wyróżnione* w określonym dniu. Artykuł pozostanie opublikowany
i może nadal pojawiać się w innych układach. Na liście artykułów
zostanie oznaczony jako *Wyróżniony, ale wygasł*.

### Data utworzenia

Ta data jest ustawiana podczas pierwszego zapisania artykułu. Możesz chcieć ją zmienić,
jeśli utworzyłeś serię artykułów w losowej kolejności i chcesz posortować
je według kolejności utworzenia.

### Utworzony przez

Identyfikator użytkownika twórcy jest zapisywany w momencie utworzenia, a imię i nazwisko
tego użytkownika pojawia się w tym polu. Twórcę można zmienić, wybierając ikonę osoby,
aby otworzyć wyskakujące okno dialogowe *Wybierz użytkownika*, w którym można znaleźć i
wybrać innego użytkownika.

### Utworzony przez — alias

Jeśli nie chcesz, aby nazwa użytkownika twórcy pojawiała się w bloku informacji o artykule,
możesz wprowadzić tutaj alias. Wprowadź alias, zapisz artykuł i
sprawdź go za pomocą przycisku Podgląd na pasku narzędzi.

## Planowanie publikacji artykułu

Domyślnie artykuły są ustawiane jako **Opublikowane** zaraz po zapisaniu.
Pierwsze zapisanie artykułu tworzy daty **Data utworzenia** i
**Rozpoczęcie publikowania**.

Planowanie artykułu polega na ręcznym ustawieniu daty i godziny
**Rozpoczęcia publikowania**, aby opóźnić publikację. Można również ustawić daty i godziny
**Zakończenia publikowania**.

**Uwaga:** Aby planowanie działało, **Status** artykułu musi być ustawiony na
**Opublikowany**.

Przed datą rozpoczęcia publikacji artykuły są uznawane za **Oczekujące**, a
po dacie zakończenia publikacji — za **Wygasłe**. Mimo że sam
artykuł jest ustawiony jako opublikowany, Joomla używa ustawień rozpoczęcia i zakończenia,
aby zastąpić domyślny stan publikacji.

Wartości daty i godziny można wpisać w polach daty lub wybrać za pomocą
narzędzia kalendarza, otwieranego przez wybranie ikony kalendarza na końcu każdego pola daty.

![Daty publikacji](../../../pl/images/articles/article-publishing/02-article-schedule-publishing.png)

Kalendarz umożliwia przechodzenie między dniami, miesiącami i latami za pomocą klawiatury:
strzałek w prawo, w lewo, w górę i w dół. Przycisk **Dzisiaj** ustawia bieżącą datę.
Przycisk **Wyczyść** usuwa datę i godzinę.

* Wybierz wymaganą datę.
* Ustaw godzinę za pomocą pól wyboru.
* Wybierz przycisk kalendarza **Zamknij**, aby ustawić wybraną datę i godzinę.
* Wybierz na pasku narzędzi opcję **Zapisz** lub **Zapisz i zamknij**, aby zapisać zmiany.

## Ikony widoku listy

Na liście artykułów ikona *Wyróżnione* to zwykle szare kółko lub
żółta gwiazdka. Podobnie ikona *Status* to zwykle zielony znacznik wyboru lub
szary krzyżyk. Każda z nich ma podpowiedź, a typowym działaniem jest przełączanie stanu.

- Opublikowane i aktualne: <span class="icon-publish" aria-hidden="true"></span>
- Nieopublikowane: <span class="icon-unpublish" aria-hidden="true"></span>
- Wyróżnione: <span class="icon-featured" aria-hidden="true"></span>
- Niewyróżnione: <span class="icon-unfeatured" aria-hidden="true"></span>

Ikony artykułów z zaplanowanymi datami rozpoczęcia i zakończenia są inne.

- Opublikowane, ale oczekujące: <span class="icon-pending" aria-hidden="true"></span>
- Opublikowane, ale wygasły: <span class="icon-expired" aria-hidden="true"></span>
- Wyróżnione, ale oczekujące: <span class="icon-pending" aria-hidden="true"></span>
- Wyróżnione, ale wygasły: <span class="icon-expired" aria-hidden="true"></span>

W każdym przypadku podpowiedź wyświetla dodatkowe informacje o zaplanowanych datach.

## Wskazówki

- Publikowanie artykułów można zaplanować również z poziomu strony frontowej.
- Planowanie można także wykonać za pośrednictwem pozycji menu artykułu.
- Planowanie jest również dostępne dla kontaktów i modułów.

*Przetłumaczone przez openai.com*