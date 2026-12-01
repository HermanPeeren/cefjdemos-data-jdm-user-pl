<!--
{
    "source": "https://docs.joomla.org/J4.x:Adding_a_New_Menu",
    "title": "Dodawanie nowego menu",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Aby treści były dostępne w witrynie Joomla!, elementy muszą być
przypisane do menu. Standardowa instalacja Joomla! tworzy dla Ciebie
**Menu główne**. W wielu przypadkach będziesz używać tylko jednego menu, ale możesz
mieć ich więcej. Umożliwia to tworzenie menu dla różnych typów treści,
ukrytych treści, treści właściwych dla określonych ról użytkowników i nie tylko.

Tworzenie użytecznego menu obejmuje trzy kroki:

1. Utwórz menu. Jest to kontener dla pozycji menu.
2. Utwórz moduł menu. Umożliwia to umieszczenie menu na stronie.
3. Utwórz pozycje menu. Są to wybierane przez użytkownika elementy prowadzące do określonych
stron.

Ten zrzut ekranu pokazuje menu dostępne w wielojęzycznej witrynie. W
początkowej instalacji Joomla istnieje jedno *Menu główne*.

![Lista menu](../../../pl/images/menus/adding-a-new-menu/01-menus-manage.png)

Lista umożliwia wybranie dowolnego zielonego lub czerwonego przycisku, aby przejść bezpośrednio
do listy pozycji menu w danym menu i jego stanie.

Ten samouczek opisuje kroki związane z tworzeniem menu w witrynie Joomla!.

## Tworzenie nowego menu

Aby utworzyć nowe menu, wykonaj jedną z poniższych czynności:

- W menu administratora wybierz ikonę *Pulpit menu*, aby przejść
do pulpitu menu, a następnie wybierz **Zarządzaj**. Lub...
- W menu administratora rozwiń sekcję *Menu*, a następnie wybierz
**Zarządzaj**.
- Wybierz przycisk **+ Nowe** na pasku narzędzi.
- W formularzu wprowadzania danych menu wypełnij następujące pola:
  - **Tytuł**: Odpowiedni tytuł menu. Służy on do identyfikowania
menu w menedżerze menu.
  - **Unikalna nazwa**: Powinna to być unikalna nazwa identyfikacyjna używana przez
Joomla! do identyfikowania tego menu. Spacje są niedozwolone, ale możesz użyć
znaku '-' — na przykład resources-menu.
  - **Opis**: Chociaż nie jest wymagany, często jest przydatny w witrynie z
    wieloma menu. Pojawia się pod *Tytułem* na liście menu, jak pokazano
    powyżej.
![Nowe menu](../../../pl/images/menus/adding-a-new-menu/02-menus-new.png)

- **Zapisz i zamknij**

Na liście menu nowo utworzone menu ma przycisk oznaczony **Dodaj
moduł dla tego menu**, co stanowi kolejny etap tworzenia menu. Możesz
zacząć dodawać pozycje menu i wrócić później, aby utworzyć moduł menu.

## Tworzenie modułu dla menu

Na liście menu kolumna *Połączone moduły* umożliwia wybranie dowolnego istniejącego
modułu menu w celu jego edycji. Możesz go przejrzeć, a następnie wybrać *Zamknij*
bez wprowadzania zmian. W przypadku nowego menu wybierz przycisk **Dodaj moduł dla tego menu**,
aby otworzyć modalne okno zawierające formularz wprowadzania danych modułu menu.

![Formularz wprowadzania danych modułu menu](../../../pl/images/menus/adding-a-new-menu/03-menus-module.png)

Pola do wypełnienia:

* Pole **Tytuł** jest wymagane, dlatego utwórz opisowy tytuł.
* Przycisk **Pokaż tytuł** po prawej stronie służy do *pokazywania* lub *ukrywania* tytułu modułu,
co jest typową funkcją wszystkich modułów.
* Pole **Wybierz menu** powinno wyświetlać nazwę właśnie utworzonego menu.
* Pole **Pozycja** służy do wybrania pozycji w szablonie, w której
ma pojawić się menu.
* Wybierz **Zapisz i zamknij**, gdy zostaną dodane najważniejsze informacje.

W formularzu *Edycja ustawień modułu* dostępnych jest wiele opcji do wyboru. Są one
wspomniane na ekranie pomocy dostępnym w formularzu *Moduł: Edytuj*. Jest to ten sam
formularz, ale wyświetlany na zwykłej stronie, a nie w modalnym oknie. Dostęp do niego
uzyskasz z menu administratora, wybierając ścieżkę Treść / Moduły witryny, aby przejść do listy modułów witryny.

Uwaga: uzyskanie wyglądu menu zgodnego z oczekiwaniami zależy od stylizacji szablonu.

## Dodawanie pozycji do menu

Aby utworzyć łącza w menu, należy dodać **Pozycje menu**. W Joomla istnieje wiele
*typów pozycji menu*, a komponenty innych firm mogą dodawać kolejne typy. W tym
samouczku zostanie dodane łącze do pojedynczego artykułu.

Artykuł można utworzyć wcześniej albo podczas procesu tworzenia menu. W obu
przypadkach artykuł musi istnieć, zanim będzie można utworzyć dla niego pozycję
menu. W tym przykładzie artykuł również będzie nosił nazwę *Resources*. Ma on
zawierać listę łączy do plików PDF.

Na liście **Menu**, w kolumnie **Pozycje menu**, wybierz ikonę nowo utworzonego
menu — w tym przykładzie *Resources*. Początkowo nie ma żadnych pozycji menu,
więc lista wyświetla jedynie komunikat *Brak pasujących wyników*.

- Wybierz przycisk **Utwórz** z paska narzędzi, aby utworzyć nową pozycję menu.
- W polu **Tytuł** wprowadź tytuł, który ma być wyświetlany w menu.
- W polu **Typ pozycji menu** wybierz przycisk **Wybierz**, aby otworzyć
  okno modalne zawierające listę komponentów. Każdy z nich ma listę rozwijaną
  ujawniającą listę dostępnych typów pozycji menu.
  - Wybierz **Artykuły**, a następnie **Pojedynczy artykuł**.
- W polu **Wybierz artykuł**: **jedna z opcji:**
  - Użyj przycisku **Wybierz**, aby wybrać istniejący artykuł. Zostanie
    otwarta lista artykułów do wyboru. **Lub:**
  - Użyj przycisku **Utwórz**, aby utworzyć nowy artykuł. Wystarczy wprowadzić
    tytuł artykułu. Najlepiej pozostawić dodanie szczegółowej treści na później.
- Sprawdź, czy pole **Menu** jest ustawione na nowe menu.
- Pole **Status** powinno być ustawione na **Opublikowano**.
- Wybierz **Zapisz i zamknij**.

![Formularz wprowadzania danych pozycji menu](../../../pl/images/menus/adding-a-new-menu/04-menus-single-article.png)

W razie potrzeby dodaj więcej pozycji menu do nowego menu.

Po dodaniu pozycji menu sprawdź, czy menu jest wyświetlane w witrynie
w prawidłowym miejscu.

![Wyświetlanie menu](../../../pl/images/menus/adding-a-new-menu/05-menus-display.png)

*Przetłumaczone przez openai.com*