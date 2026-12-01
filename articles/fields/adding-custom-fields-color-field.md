<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Pole koloru",
    "description": " ",
    "author": ""
}
-->

## Cel

Pole koloru udostępnia selektor umożliwiający wizualny wybór koloru. Pole
wyświetla wynikową wartość szesnastkową.

## Tworzenie pola

Specjalne opcje tego pola:

- **Klasa pola** Ustaw na *w-auto*, aby pole miało szerokość wystarczającą tylko
  dla próbki koloru i wartości.

![Tworzenie pola koloru](../../../pl/images/fields/adding-custom-fields-color-field/01-fields-color-edit.png)

**Uwaga:** W tym przykładzie uwzględnienie typu pola w tytule służy wyłącznie
celom demonstracyjnym. Własne tytuły pól pozostaw bez tego elementu.

## Wprowadzanie danych

Możesz wpisać szesnastkową wartość koloru, jeśli wiesz, że liczby szesnastkowe
obejmują zakres od 0 do 9, a następnie od a do f, oraz że pary liczb oznaczają
kolory czerwony, zielony i niebieski. Zatem #00ff00 oznacza brak czerwieni,
maksymalną ilość zieleni i brak niebieskiego. Możesz też użyć kursora, aby
wizualnie wybrać kolor.

![Wprowadzanie danych w polu koloru](../../../pl/images/fields/adding-custom-fields-color-field/02-fields-color-data-entry.png)

## Wyświetlanie danych

Poniższy zrzut ekranu witryny przedstawia pole wyświetlone w artykule. Opcja
*Automatyczne wyświetlanie* odpowiada za położenie pola, a szablon odpowiada za
jego wygląd.

Domyślnie wyświetlana jest szesnastkowa wartość koloru, co nie jest zbyt
użyteczne. Prostym rozwiązaniem jest utworzenie nadpisania szablonu dla
wtyczki pól / color. Wystarczy zastąpić ten wiersz:
```
echo htmlentities($value);
```

tymi wierszami:
```
$value = htmlentities($value);
echo '<span style="background-color: ' . $value . ';"> ' . $value . '</span>';
```

Przed wartością szesnastkową zostanie wyświetlona próbka koloru z kolorem tła
odpowiadającym tej wartości.

Poszukaj elementu **Kolor kwiatu**.

![Wyświetlanie pola koloru w witrynie](../../../pl/images/fields/adding-custom-fields-color-field/03-fields-color-site.png)

*Przetłumaczone przez openai.com*