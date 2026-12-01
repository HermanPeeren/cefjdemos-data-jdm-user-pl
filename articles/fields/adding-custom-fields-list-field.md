<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Pole listy",
    "description": " ",
    "author": ""
}
-->

## Cel

Typ pola formularza listy udostępnia rozwijaną listę lub pole listy z
niestandardowymi wpisami. Jeśli pole ma zapisaną wartość, zostaje ona wybrana
przy pierwszym załadowaniu strony. Jeśli nie, zostaje wybrana wartość domyślna
(o ile istnieje).

## Tworzenie pola

Specjalne opcje tego pola to:

- **Wiele** Zezwól na wybór wielu wartości. Jeśli ustawiono *Nie*, na liście
wyświetlany jest jeden element. Jeśli ustawiono *Tak*, wyświetlane są trzy
elementy. Lista przewija się, umożliwiając wybranie dowolnego jednego elementu
lub większej ich liczby.
- **Wartości listy** Dodaj elementy zgodnie z potrzebami i użyj ikony
przeciągania, aby zmienić ich kolejność. Rozpocznij listę od elementu, dla
którego Text ustawiono na *- Select -*, a Value pozostawiono puste. Zapewnia to
pustą wartość domyślną, dzięki czemu ta lista nie jest wyświetlana w artykule.
- **Klasa pola** Ustaw na *w-auto*, aby lista miała szerokość wystarczającą
tylko dla jej etykiet.

![Tworzenie pola listy](../../../pl/images/fields/adding-custom-fields-list-field/01-fields-list-edit.png)

**Uwaga:** W tym przykładzie uwzględnienie typu pola w tytule służy wyłącznie
celom demonstracyjnym. We własnych tytułach pól pomiń go.

## Wprowadzanie danych

Proste: wybierz jeden element z listy lub większą ich liczbę, jeśli opcja *Wiele*
jest ustawiona na *Tak*.

![Wprowadzanie danych pola listy](../../../pl/images/fields/adding-custom-fields-list-field/02-fields-list-data-entry.png)

## Wyświetlanie danych

Poniższy zrzut ekranu witryny pokazuje pole wyświetlone w artykule. Opcja
*Automatyczne wyświetlanie* odpowiada za położenie pola, a szablon odpowiada za
jego wygląd.

Dane wyjściowe to pojedynczy element lub lista elementów rozdzielonych
przecinkami.

![Wyświetlanie pola listy w witrynie](../../../pl/images/fields/adding-custom-fields-list-field/03-fields-list-site.png)

*Przetłumaczone przez openai.com*