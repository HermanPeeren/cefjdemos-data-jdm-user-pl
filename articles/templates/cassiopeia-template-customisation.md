<!--
{
    "source": "https://docs.joomla.org/J4.x:Cassiopeia_Template_Customisation",
    "title": "Dostosowywanie Cassiopei",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Cassiopeia to szablon witryny dostarczany wraz z Joomla 4. Jest to
doskonały, uniwersalny, **dostępny** i **responsywny** szablon. Może być
dostosowywany za pomocą opcji szablonu oraz pliku *user.css* przez
użytkowników posiadających podstawową wiedzę na temat HTML i CSS.

Poniższa ilustracja przedstawia wygląd witryny Joomla 4 z utworzonym
jednym artykułem i kilkoma pozycjami menu.

![Widok pojedynczego artykułu w Cassiopei](../../../en/images/templates/cassiopeia-template-customisation/01-cassiopeia-customisation-article-view.png)

## Szablony: Edytuj styl

Możesz eksperymentować z wyglądem witryny, otwierając formularz Edytuj styl.
Przejdź do **System → Szablony → Style szablonów witryny** i
wybierz tytuł szablonu w kolumnie Styl: Cassiopeia — Domyślny. Karta
Zaawansowane zawiera ustawienia, które możesz dostosować:

![Karta Zaawansowane formularza edycji stylu Cassiopei](../../../en/images/templates/cassiopeia-template-customisation/02-cassiopeia-customisation-edit-style.png)

Aby wypróbować opcje, otwórz jedną kartę lub okno przeglądarki z
interfejsem administratora, a drugą kartę lub okno z interfejsem witryny,
i przełączaj się między nimi po każdym zapisaniu zmiany.

### Marka

- **Tak** — ustawienie domyślne. Pasek logo Cassiopei zawierający logo lub
  nazwę marki jest wyświetlany na ciemnym tle, domyślnie niebieskim.
- **Nie** Pasek logo nie jest wyświetlany. Opcje wyboru logo,
  tytułu i sloganu znikają.

Domyślnym obrazem marki jest słowo Cassiopeia jako obraz w pliku SVG.
To właśnie jest wyświetlane na pierwszej ilustracji powyżej.

Możesz ustawić opcję Marka na Nie, jeśli chcesz umieścić informacje o
marce w niestandardowym module HTML.

### Logo

- **Brak** Użyte zostanie domyślne logo Cassiopei, chyba że zdefiniowano
  tytuł.
- **Obraz logo** Wybrane logo pojawi się zamiast logo Cassiopei, nawet
  jeśli zdefiniowano tytuł.

### Tytuł (alternatywa dla logo)

- **Nazwa mojej marki** Jeśli jest obecna i nie wybrano obrazu logo,
  słowa z pola Tytuł pojawią się podkreślone w niebieskim górnym pasku.

### Slogan

- **Zawsze do Twojej dyspozycji** Jeśli jest obecny, tekst z pola sloganu
  pojawi się małą czcionką pod obrazem logo lub nazwą marki.

![Marka Cassiopei ze sloganem](../../../en/images/templates/cassiopeia-template-customisation/03-cassiopeia-customisation-brand-with-tagline.png)

### Schemat czcionek

- **Brak** — ustawienie domyślne. Używana jest rodzina czcionek określona
  w arkuszu stylów szablonu, co zwykle oznacza, że witryna będzie używać
  czcionek dostępnych na Twoim komputerze, z którymi jesteś zaznajomiony.
- **Inne** Używana będzie rodzina czcionek znajdująca się w hierarchii
  folderów szablonu lub pobrana z Internetu. Po ponownym załadowaniu
  witryny po zmianie tej opcji możesz zobaczyć zmieniony wygląd tekstu na
  stronie.

### Motyw kolorystyczny

- **Standardowy** Ciemnoniebieski kolor tła paska marki i innych
  elementów, takich jak przycisk logowania.
- **Alternatywny** Bordowy kolor tła zamiast ciemnoniebieskiego.

![Alternatywny schemat kolorów Cassiopei](../../../en/images/templates/cassiopeia-template-customisation/04-cassiopeia-customisation-alt-color-scheme.png)

### Układ

- **Statyczny** — ustawienie domyślne. Maksymalna szerokość wynosi
  1320 px. Na szerszych ekranach zwiększa się tylko margines.
- **Płynny** Nie ma maksymalnej szerokości.

Widok na urządzeniu mobilnym z wąskim ekranem:

![Mobilny widok Cassiopei](../../../en/images/templates/cassiopeia-template-customisation/05-cassiopeia-customisation-mobile-view.png)

### Przyklejony nagłówek

- **Nie** — ustawienie domyślne. Elementy nagłówka i treść przewijają się
  w górę i znikają z obszaru widoku.
- **Tak** Z wyjątkiem wąskich ekranów elementy nagłówka pozostają
  przypięte do górnej krawędzi obszaru widoku, podczas gdy elementy treści
  przewijają się w górę. Jest to widoczne tylko wtedy, gdy treść strony
  jest wyższa niż obszar widoku.

### Odnośnik powrotu do góry

- **Nie** — ustawienie domyślne. Nie ma odnośnika powrotu do góry.
- **Tak** Gdy treść jest wyższa niż obszar widoku, w prawym dolnym rogu
  strony znajduje się przycisk oznaczony szewronem skierowanym w górę.
  Wybierz go, aby przewinąć z powrotem na górę strony.

![Powrót do góry w Cassiopei](../../../en/images/templates/cassiopeia-template-customisation/06-cassiopeia-customisation-back-to-top.png)

## Pozycje szablonu Cassiopei

Podczas tworzenia witryny z Cassiopeią bardzo przydatna staje się
znajomość lokalizacji pozycji, których można używać dla modułów. Niektóre
z nich mają opisowe nazwy, takie jak *menu* i *bottom-a*, ale dopóki ich
nie użyjesz, ich położenie nie jest oczywiste. Ta ilustracja powinna
pomóc:

![Pozycje szablonu Cassiopei](../../../en/images/templates/cassiopeia-template-customisation/07-cassiopeia-template-positions.png)

Wypróbuj następujące czynności:

### Przenoszenie modułu menu do pozycji *menu*

Nowo zainstalowana witryna Joomla 4 ma menu w pozycji *sidebar-right*,
pokazanej na pierwszej ilustracji powyżej. Na potrzeby tego samouczka
dodano kilka pozycji menu, z których jedna jest pozycją nadrzędną z
dwiema pozycjami podrzędnymi. Aby przenieść to menu do pozycji menu,
przejdź do **Treść **→** Moduły witryny** w menu administratora. Na
liście znajdują się trzy moduły, w tym Main Menu. Wybierz go, aby otworzyć
formularz edycji Moduły: Menu.

Na karcie Moduł zmień po prawej stronie wartość pola Pozycja na Menu
\[menu\]. Zapisz i zobacz wynik w widoku witryny. Menu wygląda dobrze,
ale pozycji podrzędnych nie ma.

W formularzu edycji menu wybierz kartę Zaawansowane i przewiń w dół do
pola Układ. Jest to lista rozwijana z czterema opcjami. Domyślnie
wybrana jest opcja --From Module-- / Domyślne. Wypróbuj pozostałe opcje
i zobacz wynik. (Pamiętaj, aby *Zapisać* formularz edycji i odświeżyć
widok witryny). Żadna z opcji --From Module-- nie wyświetla podrzędnych
pozycji menu, natomiast obie opcje --From Cassiopeia Template-- je
wyświetlają.

![Pozycje menu Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/08-cassiopeia-customisation-menu-position.png)

Jaka jest więc różnica, którą wprowadza opcja **Collapsible**?

- Rozwijane menu zwijane: Na urządzeniach mobilnych z wąskim ekranem menu
  jest zwinięte do postaci ikony hamburgera, dopóki nie zostanie
  wybrane. Po wybraniu rozwija się, pokazując pionową listę.
- Menu rozwijane: Menu jest zawsze wyświetlane jako pionowa lista.

### Przenoszenie modułu menu do pozycji *topbar*

Na karcie Moduł formularza edycji ustaw pozycję Top Bar \[topbar\] i
zobacz wynik. Pojawia się problem — menu jest umieszczone bardziej na
lewo niż wtedy, gdy znajdowało się w pozycji menu. Dzieje się tak,
ponieważ pozycja menu i lokalizacja logo mają klasę CSS *grid-child*,
natomiast topbar jej nie ma. Można to naprawić za pomocą wpisu w pliku
*user.css*, co opisano poniżej.

## Dostosowywanie Cassiopeia

Co zrobić, jeśli nie odpowiada Ci kolor ciemnoniebieskiego tła nagłówka?
Załóżmy, że wolisz motyw ciemnozielony. Aby to naprawić, potrzebujesz
podstawowej znajomości CSS. Przejdź do **System **→** Szablony
witryny **→** Szczegóły i pliki Cassiopeia**, aby otworzyć formularz
Szablon: Dostosowywanie (Cassiopeia).

Ilustracja poniżej pokazuje dwie grupy folderów. Pierwsza grupa składa
się z folderów i plików szablonu, których nie należy zmieniać, ale można
je rozszerzać. W szczególności można dodać pliki HTML nadpisania szablonu
do folderu *html*. Druga grupa zawiera pliki multimedialne szablonu,
których nie należy zmieniać. Można jednak dodać plik *user.css* do
folderu *css* i/lub plik *user.js* do folderu *js*. Należy to zrobić,
jeśli chce się wprowadzić kilka prostych zmian w wyglądzie witryny.

![Edycja plików Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/09-cassiopeia-customisation-edit-files.png)

Należy pamiętać, że w nowej instalacji Joomla w folderze css nie ma
pliku ***user.css***. Trzeba utworzyć go samodzielnie, aby móc
nadpisywać wcześniej zdefiniowane style. Jeśli plik ***user.css*** już
istnieje, wybierz go, aby otworzyć formularz edycji. Jeśli go nie ma,
utwórz go teraz:

1. Wybierz przycisk Nowy plik.
2. W oknie dialogowym Nowy plik wybierz folder css, w przeciwnym razie
   nowy plik pojawi się w niewłaściwym miejscu.
3. W polu Nazwa pliku wpisz user (małymi literami i bez .css), a w polu
   Typ pliku wybierz .css.
4. Wybierz przycisk Utwórz, aby utworzyć plik.

### Nagłówki

Na początek zmień kolor nagłówków na ciemnozielony. Nagłówki to znaczniki
z zakresu *h1, h2, h3, h4, h5* i *h6*. W pliku *user.css* wprowadź
definicję stylu:
```css
    h1, h2, h3, h4, h5, h6 {
      color: darkgreen;
    }
```

Zapisz i odśwież witrynę, aby zobaczyć wynik. Tytuł strony lub artykułu
powinien być ciemnozielony. Jeśli tak nie jest, sprawdź wpisany tekst.
Formalnym językiem dokumentacji Joomla jest brytyjska odmiana języka
angielskiego, dlatego używa się słowa colour zamiast color, jak w
amerykańskiej odmianie angielskiego. Jednak w CSS musi to być color.
Czy interpunkcja jest poprawna?

Mniej oczywiste jest to, że niektóre znaczniki inne niż nagłówki mogą
być stylizowane tak, aby wyglądały jak nagłówki. Dodaj więc:
```css
    .h1, .h2, .h3, .h4, .h5, .h6 {
      color: darkgreen;
    }
```

Zwróć uwagę, że początkowa kropka (.) jest selektorem klasy, na przykład
Dummy H1 — dlatego w pliku CSS znajduje się kropka, ale nie ma jej w
nazwie klasy.

### Tło nagłówka

Na karcie przeglądarki zawierającej witrynę otwórz Narzędzia
deweloperskie przeglądarki — w tym przykładzie Firefox — i wybierz
znacznik header.

![Narzędzia deweloperskie Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/10-cassiopeia-customisation-developer-tools.png)

Zostaną wyświetlone używane style. Styl container-header to miejsce,
w którym ustawiane są background-color i background-image. Należy je
nadpisać w pliku *user.css*. Wypróbuj:
```css
    .container-header {
      background-color: darkgreen;
      background-image: none;
    }
```

### Styl *topbar*

Pamiętasz uwagę, że menu w topbar znajduje się zbyt daleko na lewo?
Dzieje się tak, ponieważ nie ma ustawionej maksymalnej szerokości ani
odpowiednich marginesów. Umieść to w pliku *user.css*, aby naprawić
problem:
```css
    .container-topbar {
      max-width: 1320px;
      margin-left: auto;
      margin-right: auto;
    }
```

Oto działający zielony motyw:

![Zielony motyw Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/11-cassiopeia-customisation-green-theme.png)

### Dostępność

Należy pamiętać, że między kolorami tła i pierwszego planu musi
występować wystarczający kontrast, aby spełnić standardy dostępności
sieci. Kontrast można sprawdzić w narzędziu WebAIM Contrast Checker.
Ciemnozielony to \#006400.

## Nadpisania

Formularz Szablony: Dostosuj (Cassiopeia), karta Utwórz nadpisania, pokazuje
listę rozszerzeń, dla których można utworzyć nadpisanie. Zwróć uwagę na
różne symbole: wybierz symbol folderu, aby wyświetlić listę zawartych w
nim folderów i plików; wybierz symbol wielu plików, aby natychmiast
utworzyć nadpisanie dla tego rozszerzenia; utworzony element zniknie z
listy — wybierz kartę Edytor i znajdź utworzone nadpisanie w folderze
*html*. Może zostać utworzony więcej niż jeden plik — utworzone pliki są
kopiowane z oryginalnego rozszerzenia i są gotowe do edycji. W tym celu
musisz znać trochę HTML-a i PHP!

To jest karta Utwórz nadpisania:

![Tworzenie nadpisań Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/12-cassiopeia-customisation-create-overrides.png)

Jeśli tylko eksperymentujesz i tak naprawdę nie chcesz tworzyć nadpisania,
możesz *Zamknąć* formularz edycji, wybrać przycisk Zarządzaj folderami na
pasku narzędzi, a następnie wybrać przycisk Usuń u dołu okna modalnego
Zarządzaj folderami.

Nadpisania dotyczą tak naprawdę dostosowywania rozszerzeń, a nie szablonu
Cassiopeia — to jednak osobna historia.

## Szablony potomne

Jeśli chcesz wprowadzić bardziej znaczące zmiany w wyglądzie witryny,
możesz utworzyć szablon potomny. Kopiuje on tylko niewielki wybór folderów
i plików, które można zmienić lub do których można coś dodać, a poza tym
nadal korzysta z folderów i plików szablonu nadrzędnego. Dzięki szablonom
potomnym niektóre strony mogą mieć jeden kolor motywu, a inne strony drugi
kolor motywu. Szablony potomne zostały opisane w innym miejscu. Oto
ilustracja struktury plików w szablonie potomnym Cassiopeia:

![Pliki szablonu potomnego Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/13-cassiopeia-customisation-child-template-files.png)

*Przetłumaczone przez openai.com*