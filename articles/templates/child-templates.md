<!--
{
    "source": "https://docs.joomla.org/J4.x:Child_Templates",
    "title": "Szablony potomne",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Szablony potomne używają wszystkich plików swoich szablonów nadrzędnych z wyjątkiem plików o tych samych nazwach, które umieścisz w szablonie potomnym. Pliki szablonu potomnego nie są zmieniane podczas aktualizacji Joomla. Możesz więc umieścić własny plik index.php w szablonie potomnym i sprawić, aby dostarczał coś zupełnie innego niż szablon domyślny, na przykład dodatkowe pozycje modułów lub alternatywne nadpisania rozszerzeń.

Przykładowy scenariusz: załóżmy, że chcesz, aby niektóre strony były wyświetlane z niebieskim motywem i domyślnymi kolorami Cassiopeia, a inne strony z zielonym motywem. Łatwym sposobem na osiągnięcie tego celu jest użycie szablonu potomnego z własnym arkuszem stylów user.css,

## Przykład

Rozpocznij od **System → Panel szablonów → Szablony witryny**

- Wybierz *Szczegóły i pliki Cassiopeia*.
- Wybierz przycisk *Utwórz szablon potomny*.
- Wypełnij okno dialogowe Szablon potomny i wybierz przycisk Utwórz szablon potomny:

![child template modal create form](../../../en/images/templates/child-templates/01-child-templates-create-green.png)

Wybór Cassiopeia - Default w polu Dodatkowe style szablonu wydaje się niepotrzebny (czy to błąd?).

- Wybierz *Zamknij* z paska narzędzi, aby zamknąć formularz szablonu nadrzędnego.
- Wybierz nowy szablon, *Szczegóły i pliki Cassiopeia_green*, z listy Szablony.

Na tym etapie istnieje struktura folderów, ale tylko jeden plik:
templateDetails.xml. Ten plik można zmienić, jeśli chcesz zmienić aspekty konfiguracji szablonu, na przykład dodać lub usunąć pozycje szablonu.

### Utwórz plik user.css

- Wybierz przycisk *Nowy plik* na pasku narzędzi.
- W formularzu *Utwórz lub prześlij nowy plik* upewnij się, że wybrany jest folder `css`
- Wpisz nazwę pliku `user`. NIE dodawaj przyrostka!
- Wybierz typ pliku `.css`.
- Wybierz przycisk *Utwórz*.

![child template create user css form](../../../en/images/templates/child-templates/02-child-templates-create-green-user-css.png)

Plik user.css jest pusty i gotowy do wprowadzenia własnych stylów.
Wprowadź poniższy kod, aby rozpocząć tworzenie zielonego motywu:
```css
    .container-header {
      background-color: darkgreen;
      background-image: none;
    }
    h1, h2, h3, h4, h5, h6 {
      color: darkgreen;
    }
    .h1, .h2, .h3, .h4, .h5, .h6 {
      color: darkgreen;
    }
    a, a:hover, a:focus {
      color: darkgreen;
    }
    .btn-info {
        background-color: darkgreen;
        border-color: #30638d;
        color: #fff;
    }
    .btn-primary, .btn-primary:focus, .btn-primary:hover {
        background-color: darkgreen;
        border-color: var(--cassiopeia-color-hover);
    }

    .btn-check:focus + .btn-info, .btn-info:focus, .btn-info:hover {
        background-color: darkgreen;
        border-color: #264f71;
        color: #fff;
    }
```

Później może być konieczne ponowne otwarcie tego pliku user.css w celu dodania kolejnych stylów.

- Wybierz *Zapisz i zamknij lub osobno *Zapisz*, a następnie *Zamknij plik*.
- Wybierz *Zamknij*, aby zamknąć formularz Dostosuj.

### Pozycja menu

Na tym etapie potrzebna jest pozycja menu, aby móc użyć szablonu potomnego. Nowa instalacja Joomla 4 ma menu główne w pozycji prawego panelu bocznego z jednym elementem. Wydaje się to dobrym miejscem na nową pozycję menu.

- Wybierz **Menu → Menu główne** z menu administratora.
- Wybierz przycisk *Nowy* na pasku narzędzi.
- Wprowadź odpowiedni tytuł, w tym przypadku odpowiedni wydaje się *Wyróżnione artykuły — zielone*.
- Wybierz przycisk **Typ pozycji menu → Wybierz**.
- Wybierz typ pozycji menu z okna dialogowego Typ pozycji menu — w tym przykładzie Wyróżnione artykuły.
- Wybierz *cassiopeia_manual - Default* w polu formularza *Styl szablonu*.

![child template menu item edit form](../../../en/images/templates/child-templates/03-child-templates-create-green-menu-item.png)

- Na potrzeby poniższego zrzutu ekranu układ bloga ustawiono na: Artykuły wprowadzające: 0, Artykuły wstępne: 3 i Kierunek wielu kolumn: W poprzek.

### Widok witryny

- na stronie głównej witryny wybierz nowo utworzoną pozycję menu.

![site showing custom green theme template](../../../en/images/templates/child-templates/04-child-templates-green-site-result.png)

### Edytuj styl

- Wybierz **System → Panel szablonów → Style szablonów witryny** z menu administratora.
- Wybierz *Cassiopeia_green - Default* z listy stylów.
- Zmień nazwę stylu na *Cassiopeia Green*. Pozwoli to uporządkować nazwę wyświetlaną na listach.
- Wybierz *Zapisz i zamknij*.

*Przetłumaczone przez openai.com*