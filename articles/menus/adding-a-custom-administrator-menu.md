<!--
{
    "source": "https://docs.joomla.org/J4.x:Adding_a_Custom_Administrator_Menu",
    "title": "Niestandardowe menu administratora",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Załóżmy, że masz użytkownika, któremu chcesz zezwolić na wykonywanie tylko jednego zadania
w swojej witrynie. Weźmy przykład organizacji, która ma oddziały na całym
świecie, a jedynym zadaniem, jakie każdy oddział może wykonywać, jest
umieszczanie lokalizacji na mapie wyświetlanej w witrynie. Komponentem
odpowiedzialnym za to zadanie jest Ffmap, ale nie będzie on tutaj omawiany,
poza elementami menu administratora, które są z nim związane.

Aby zrealizować to zadanie, musisz utworzyć niestandardową grupę użytkowników,
przypisać do niej użytkownika oraz utworzyć niestandardowe menu do użytku
przez tego użytkownika.

## Utwórz grupę użytkowników

- W menu administratora wybierz **Użytkownicy → Użytkownicy → Grupy**.
- Wybierz przycisk **Nowy** na pasku narzędzi.
  - Wprowadź **tytuł *grupy,*** w tym przypadku *Branch*.
  - Wybierz **Public** jako grupę nadrzędną. Jest to ważne — nie chcesz
    dziedziczyć uprawnień z innej grupy.
- Na pasku narzędzi wybierz **Zapisz i zamknij**.

## Ustaw uprawnienia globalne dla grupy

- Na pulpicie głównym wybierz **Konfiguracja globalna**.
- Wybierz kartę **Uprawnienia**.
- Wybierz element **Branch**.
- Ustaw **Logowanie administratora** na **Dozwolone**.
- Na pasku narzędzi wybierz **Zapisz i zamknij**.

Na tym etapie każdy użytkownik przypisany do grupy użytkowników Branch będzie
mógł zalogować się do interfejsu administratora i zobaczyć pulpit główny.
Mogą być widoczne moduły pulpitu, ponieważ ich poziom dostępu został ustawiony
na Public, na przykład: Zalogowani użytkownicy, Popularne artykuły i Ostatnio
dodane artykuły. Najlepiej ustawić dostęp do tych modułów na Special. Użytkownik
nie będzie miał żadnych elementów menu do wyświetlenia.

## Ustaw uprawnienia komponentu dla grupy

Wybierz jedną z opcji:

- Wybierz komponent **Ffmap** w menu administratora.
- Wybierz przycisk **Opcje** komponentu FFmap na pasku narzędzi, aby otworzyć
  ekran jego konfiguracji.

Lub:

- Na pulpicie głównym wybierz **Konfiguracja globalna**.
- Wybierz Ffmap z listy komponentów.

Następnie:

- Wybierz kartę **Uprawnienia**, a następnie element **Branch**.
- Ustaw opcje Dostęp do interfejsu administracyjnego, Tworzenie, Usuwanie, Edycja, Edycja stanu,
  Edycja własnych elementów oraz Edycja wartości pola niestandardowego na **Dozwolone**.
- Na pasku narzędzi wybierz **Zapisz i zamknij**.

## Utwórz nowe menu administratora

- W menu administratora wybierz **Menu → Zarządzaj**.
- Z listy rozwijanej Witryna/Administrator wybierz **Administrator**.
- Wybierz przycisk **Nowy** na pasku narzędzi.
- Wprowadź tytuł menu, na przykład **Branch Menu**, oraz unikalny identyfikator,
  na przykład **branch-menu**.
- Na pasku narzędzi wybierz **Zapisz i zamknij**.

## Utwórz moduł dla menu

Na liście menu wybierz przycisk **Połączone moduły** w rekordzie Branch
Menu.

- Wprowadź tytuł modułu, na przykład **Branch Menu**.
- Wybierz opcję Menu do wyświetlenia: **Branch Menu**.
- Ustaw opcję Sprawdzaj menu na **Nie**, w przeciwnym razie pojawią się
  ostrzeżenia o brakujących funkcjach administratora.
- Wybierz pozycję: **menu**.

## Utwórz kontener menu komponentów

- Na liście menu wybierz ikonę Elementy menu dla Branch Menu. Spowoduje to
  otwarcie listy elementów, która na tym etapie będzie pusta.
- Wybierz przycisk **Nowy** na pasku narzędzi.
- Wprowadź tytuł elementu menu: **Branch Components**.
- Wybierz typ elementu menu **Wybierz przycisk**.
  - W oknie modalnym przewiń w dół do elementu **Łącza systemowe** i
    rozwiń panel.
  - Wybierz typ elementu **Kontener menu komponentów**.
- W formularzu konfiguracji menu wybierz **Pokaż żaden**, aby ukryć wszystkie
  elementy menu komponentów (czerwone).
- Przewiń w dół do elementów Ffmap i kliknij przyciski Ukryj, aby zmienić je
  na Pokaż (zielone).
- Na pasku narzędzi wybierz **Zapisz i zamknij**.

## Zrzut ekranu

![wybór komponentu niestandardowego menu administratora](../../../en/images/menus/adding-a-custom-administrator-menu/01-menus-custom-administrator-menu.png)

## Wynik

Utwórz dla siebie użytkownika w grupie Branch, aby przeprowadzić test.
Zaloguj się do interfejsu administratora jako ten użytkownik, aby zobaczyć wynik:

![wynik niestandardowego menu administratora](../../../en/images/menus/adding-a-custom-administrator-menu/02-menus-custom-administrator-menu-result.png)

## Uwagi

Jeśli później dodasz kolejny komponent, zostanie on dodany do kontenera
menu komponentów i domyślnie będzie widoczny. Musisz wrócić do elementu
menu administratora i ustawić nową zawartość jako Ukryj.

Jeśli komponent zostanie skonfigurowany tak, aby zawierał elementy menu w każdym
z widoków listy administratora poprzez dołączenie domyślnych plików XML,
możesz dodać elementy menu bezpośrednio do niestandardowego menu i uniknąć
korzystania z kontenera menu komponentów.

Menu Branch Components pozostanie częścią menu administratora —
nieuniknione powielenie!

*Przetłumaczone przez openai.com*

