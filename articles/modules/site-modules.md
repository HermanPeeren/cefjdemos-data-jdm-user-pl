<!--
{
    "source": "https://docs.joomla.org/J4.x:Site_Modules",
    "title": "Modu\u0142y witryny",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Moduły to lekkie i elastyczne rozszerzenia używane do wyświetlania fragmentów
informacji w **polach** rozmieszczonych wokół komponentu na stronie. Dobrze
znanym przykładem jest moduł logowania. Moduły są przypisywane do pozycji
menu, dzięki czemu można zdecydować, czy moduł ma być wyświetlany, zależnie
od tego, którą stronę aktualnie przegląda użytkownik.

Niektóre moduły są połączone z komponentami. Na przykład moduł **Najnowsze
wiadomości** łączy się z komponentem treści, aby wyświetlać odnośniki do
najnowszych artykułów. Moduły nie muszą być połączone z komponentami. Nie
muszą być nawet połączone z czymkolwiek — mogą zawierać jedynie statyczny
kod HTML lub tekst.

Może istnieć wiele wystąpień tego samego modułu. Można na przykład użyć
jednego wystąpienia modułu Losowy obraz na niektórych stronach, a innego
wystąpienia na pozostałych stronach, przy czym każde z nich może używać
innego folderu obrazów, z którego będą wybierane obrazy.

## Pozycje modułów

Moduły są przypisywane do pozycji na stronie zdefiniowanej przez używany
szablon. Poniższa ilustracja przedstawia schematyczny układ szablonu
Cassiopeia:

![Diagram pozycji szablonu Cassiopeia](../../../en/images/modules/site-modules/01-cassiopeia-template-positions.png)

Poniższa lista przedstawia dostępne pozycje modułów według nazw:

```xml
    <positions>
        <position>topbar</position>
        <position>below-top</position>
        <position>menu</position>
        <position>search</position>
        <position>banner</position>
        <position>top-a</position>
        <position>top-b</position>
        <position>main-top</position>
        <position>main-bottom</position>
        <position>breadcrumbs</position>
        <position>sidebar-left</position>
        <position>sidebar-right</position>
        <position>bottom-a</position>
        <position>bottom-b</position>
        <position>footer</position>
        <position>debug</position>
    </positions>
```

## Dodawanie modułu podstawowego

Moduły podstawowe to moduły dostarczane wraz z nową instalacją Joomla. Istnieją
tysiące dodatkowych modułów dostępnych od dostawców zewnętrznych. Załóżmy,
że chcesz wyświetlać losowy obraz, aby uatrakcyjnić witrynę dla odwiedzających.
W menu administratora wybierz **Treść → Moduły witryny**, aby wyświetlić listę
używanych już modułów witryny:

![Lista modułów witryny](../../../pl/images/modules/site-modules/02-cassiopeia-modules-list.png)

Wybierz przycisk Nowy, aby wyświetlić listę modułów witryny dostępnych do
zainstalowania:

![Dostępne moduły witryny](../../../pl/images/modules/site-modules/03-cassiopeia-modules-available.png)

Przewiń w dół i wybierz moduł Losowy obraz. Spowoduje to otwarcie formularza
edycji **Moduły: Losowy obraz**, gotowego do wypełnienia.

![Moduł losowego obrazu](../../../pl/images/modules/site-modules/04-cassiopeia-module-random-image.png)

- **Tytuł** To pole jest wymagane.
- **Typ obrazu** Domyślnie jest to jpg.
- **Folder obrazów** Wprowadź ścieżkę do folderu, który rzeczywiście zawiera obrazy wybranego typu.
- **Odnośnik** Adres URL, do którego nastąpi przekierowanie po wybraniu obrazu.
- **Szerokość** Wymusza wyświetlanie wszystkich obrazów z tą szerokością w pikselach.
- **Wysokość** Pozostaw puste, aby zachować proporcje obrazu.
- **Pozycja** Wybierz pozycję modułu, w której moduł ma się pojawiać na stronie. Na ilustracji wybrano sidebar-right.
- **Zapisz i zamknij** Możesz też użyć przycisku Pomoc na pasku narzędzi, aby dowiedzieć się, do czego służą pozostałe pola.

## Kolejność modułów

Po zapisaniu może być konieczna zmiana kolejności modułów na wybranej pozycji.
Wykonaj następujące czynności:

- na liście modułów wybierz ikonę Sortowanie kolumn w nagłówku tabeli modułów — jest to połączony trójkąt skierowany w górę i w dół. Spowoduje to posortowanie tabeli i wyświetlenie symboli umożliwiających przeciąganie elementów, czyli pionowego wielokropka. Wybierz ponownie, aby odwrócić kolejność sortowania! Symbol sortowania kolumny zmieni się: trójkąt skierowany w górę oznacza normalną kolejność sortowania, a trójkąt skierowany w dół — odwrotną kolejność sortowania.
- Chwyć wielokropek modułu Losowy obraz i przeciągnij go w górę lub w dół. Zwolnij przycisk myszy, gdy moduł znajdzie się w wybranym miejscu.

## Wyświetlanie witryny

![Widok modułu losowego obrazu w witrynie](../../../pl/images/modules/site-modules/05-cassiopeia-module-random-image-site.png)

Sprawdź wygląd witryny. W tym przypadku dobrym pomysłem może być
wyśrodkowanie obrazu. Można to zrobić w następujący sposób:

- Wróć do formularza edycji i wybierz kartę Zaawansowane.
- W polu Klasa modułu wprowadź tekst text-center i zapisz.
- Wyświetl wynik, ponownie wczytując stronę witryny.

Gotowe?

## Lista modułów podstawowych

- **Artykuły — zarchiwizowane** Ten moduł wyświetla listę miesięcy
  kalendarzowych zawierających zarchiwizowane artykuły. Po zmianie statusu
  artykułu na Zarchiwizowany lista ta zostanie wygenerowana automatycznie.
- **Artykuły — kategorie** Ten moduł wyświetla listę kategorii
  należących do jednej kategorii nadrzędnej.
- **Artykuły — kategoria** Ten moduł wyświetla listę artykułów z
  jednej lub większej liczby kategorii.
- **Artykuły — najnowsze** Ten moduł wyświetla listę ostatnio
  opublikowanych i aktualnych artykułów.
- **Artykuły — najczęściej czytane** Ten moduł wyświetla listę opublikowanych
  artykułów, które mają największą liczbę wyświetleń.
- **Artykuły — aktualności** Moduł aktualności wyświetla określoną
  liczbę artykułów z wybranej kategorii.
- **Artykuły — powiązane** Ten moduł wyświetla inne artykuły
  powiązane z aktualnie wyświetlanym. Powiązania te są ustalane na podstawie
  słów kluczowych. Wszystkie słowa kluczowe bieżącego artykułu są wyszukiwane
  wśród wszystkich...
- **Banery** Moduł banerów wyświetla aktywne banery z
  komponentu.
- **Okruszki** Ten moduł wyświetla okruszki.
- **Własny** Ten moduł umożliwia utworzenie własnego modułu za pomocą
  edytora WYSIWYG.
- **Wyświetlanie kanału** Ten moduł umożliwia wyświetlanie
  kanału syndykacji.
- **Stopka** Ten moduł wyświetla informacje o prawach autorskich Joomla!
- **Przełącznik języka** Ten moduł wyświetla w witrynie
  przełącznik dostępnych języków treści.
- **Najnowsi użytkownicy** Ten moduł wyświetla ostatnio zarejestrowanych
  użytkowników.
- **Logowanie** Ten moduł wyświetla formularz logowania z nazwą użytkownika
  i hasłem. Wyświetla również odnośnik umożliwiający odzyskanie zapomnianego
  hasła. Jeśli rejestracja użytkowników jest włączona (w Użytkownicy → Zarządzaj → Opcje),...
- **Menu** Ten moduł wyświetla menu w części frontowej.
- **Losowy obraz** Ten moduł wyświetla losowy obraz z wybranego
  folderu.
- **Inteligentne wyszukiwanie** Jest to moduł wyszukiwania dla systemu
  inteligentnego wyszukiwania.
- **Statystyki** Moduł statystyk wyświetla informacje o instalacji
  serwera wraz ze statystykami użytkowników witryny i liczbą artykułów w
  bazie danych.
- **Kanały syndykacji** Inteligentny moduł syndykacji, który tworzy
  kanał syndykacji dla strony, na której wyświetlany jest moduł.
- **Tagi — popularne** Ten moduł wyświetla używane w witrynie tagi w
  postaci listy lub chmury. Tagi można uporządkować według tytułu albo liczby
  oznaczonych elementów oraz ograniczyć do określonego przedziału czasowego.
- **Tagi — podobne** Moduł podobnych tagów wyświetla odnośniki do innych
  elementów z podobnymi tagami. Można określić stopień podobieństwa.
- **Kto jest online** Moduł „Kto jest online” wyświetla liczbę
  anonimowych użytkowników (gości) i zarejestrowanych użytkowników (użytkowników
  zalogowanych), którzy aktualnie korzystają z witryny.
- **Obramowanie** Ten moduł wyświetla okno iframe ze wskazaną lokalizacją.

*Przetłumaczone przez openai.com*