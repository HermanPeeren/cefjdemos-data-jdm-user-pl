<!--
{
    "source": "https://docs.joomla.org/Enabling_the_Login_Form_module",
    "title": "Formularz logowania",
    "description": " ",
    "author": ""
}
-->

## Metody logowania w witrynie

Istnieją dwa sposoby umożliwienia zarejestrowanym użytkownikom logowania się do
strony frontendowej witryny. W grupie pozycji menu Użytkownicy znajduje się
pozycja menu **Formularz logowania**. Jej uprawnienia *Dostęp* muszą być
ustawione na *Gość*. Potrzebna jest również druga pozycja menu *Wylogowanie* z
uprawnieniami *Dostęp* ustawionymi na *Zarejestrowany*.

Alternatywą jest moduł **Formularz logowania**. Jest on domyślnie instalowany w
pozycji *sidebar-right* w nowej instalacji Joomla. Moduł ten można przenieść do
innej pozycji, wyłączyć publikację, przenieść do kosza i usunąć. Te ostatnie
działania dotyczą instancji modułu, a nie kodu modułu. Można więc utworzyć nowy
moduł *Formularz logowania* lub utworzyć jego kopię, na przykład do użycia w
różnych szablonach. Po zalogowaniu moduł Formularz logowania zmienia swój wygląd
i wyświetla przycisk *Wylogowanie*.

## Moduł Formularz logowania

Aby opublikować nieopublikowany Formularz logowania:

*  Wybierz **Treść → Moduły witryny** z menu administratora.
*  Znajdź moduł **Formularz logowania**.
*  Jeśli ikona **Status** jest zielonym znacznikiem wyboru w kółku, moduł jest
   już włączony. Jeśli ikona Status jest szarym krzyżykiem, moduł jest obecnie
   wyłączony. Wybierz ikonę, aby włączyć moduł.
* Jeśli modułu *Formularz logowania* nie ma na liście, ustaw opcje filtrowania,
  pole *- Wybierz status -* na *Wszystkie* lub *W koszu*, aby sprawdzić, czy
  został przeniesiony do kosza. Jeśli tak, można go opublikować, wybierając ikonę
  kosza.
* Jeśli brakuje modułu Formularz logowania, utwórz nowy.

Aby utworzyć nowy Formularz logowania lub drugi Formularz logowania:

*  Wybierz **Treść → Moduły witryny** z menu administratora.
* Wybierz przycisk **Nowy** na pasku narzędzi.
* Z listy modułów wybierz pozycję **Logowanie**.
* Wypełnij formularz wprowadzania danych *Moduły: Logowanie*.
  - Wprowadź unikalny tytuł.
  - Wybierz pozycję szablonu lub utwórz nazwaną pozycję do użycia w artykule.
  - Wypełnij pozostałe pola w razie potrzeby.
* **Zapisz i zamknij**
* Sprawdź, czy moduł jest prawidłowo wyświetlany w frontendzie witryny.

## Przypisywanie modułu Formularz logowania do wybranych stron internetowych

Możesz sprawić, aby moduł Formularz logowania pojawiał się na jednej lub wielu
stronach, przypisując go do wybranych pozycji menu. Odbywa się to za pomocą pól
w grupie Przypisanie do menu na ekranie edycji modułu:

- Wybierz kartę **Przypisanie do menu**.
- Lista **Przypisanie modułu** ma cztery opcje:
  - **Na wszystkich stronach**: Moduł Formularz logowania będzie wyświetlany na wszystkich stronach.
  - **Na żadnej stronie**: Moduł Formularz logowania nie będzie wyświetlany na żadnej stronie.
  - **Tylko na wybranych stronach**: Zostanie wyświetlona lista wszystkich menu
    i pozycji menu w witrynie. Moduł Formularz logowania będzie wyświetlany na
    stronach wybranych z tej listy.
  - **Na wszystkich stronach z wyjątkiem wybranych**: Formularz logowania będzie
    wyświetlany na wszystkich stronach, które nie zostały wybrane.
- **Wybór menu**: Wyświetla listę wszystkich menu i pozycji menu, z której można
  wybrać jedną lub więcej pozycji. To pole jest używane tylko wtedy, gdy pole
  **Menu** jest ustawione na **Wybierz pozycję (pozycje) menu z listy**.

![przypisywanie modułu do menu](../../../pl/images/modules/enabling-the-login-form-module/01-modules-login-menu-assignment.png)

## Dostosowywanie modułu Formularz logowania

Jeśli chcesz zmienić wygląd modułu Logowanie, możesz dodać style — style
Bootstrap lub własne style zdefiniowane w pliku user.css szablonu. Dodaj style
na karcie **Zaawansowane** formularza edycji Moduły: Logowanie.

Jeśli chcesz zmienić informacje wyświetlane w formularzu logowania, możesz
utworzyć nadpisanie szablonu. Więcej informacji znajdziesz w sekcji
[Nadpisywanie szablonów](jdocmanual?article=user/templates/template-overrides).

*Przetłumaczone przez openai.com*