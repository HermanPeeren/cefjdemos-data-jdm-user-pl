<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Pole edytora",
    "description": " ",
    "author": ""
}
-->

## Cel

Pole edytora umożliwia wprowadzanie danych w trybie WYSIWYG dla niektórych
treści związanych z artykułem, oprócz treści głównej.

## Tworzenie pola

Specjalne opcje tego pola to:

- **Przyciski** Pokazuj lub ukrywaj rozwijaną listę zawartości CMS. W przypadku
  tekstu dodatkowego artykułu pokazywanie niektórych lub wszystkich przycisków
  z listy może być nieodpowiednie. Domyślne ustawienie wtyczki to Ukryj.
- **Ukryj przyciski** Jeśli dla opcji *Przyciski* ustawiono *Tak* lub domyślne
  ustawienie wtyczki to *Pokaż*, ukryj wybrane przyciski na rozwijanej liście
  zawartości CMS.
- **Szerokość i wysokość** Wartości obejmują miejsce zajmowane przez pasek
  narzędzi edytora, dlatego najlepiej pozostawić je początkowo puste.
- **Szerokość** Wartość szerokości określa szerokość edytora WYSIWYG w % lub
  pikselach. Wartość domyślna to 100%.
- **Wysokość** Wartość wysokości określa wysokość edytora WYSIWYG (w pikselach).
  Wartość domyślna to 250px. Wartość można podać jako ułamek wysokości obszaru
  widoku, na przykład 50vh.
- **Filtr** Zezwalaj systemowi na zapisywanie określonych znaczników HTML lub
  nieprzetworzonych danych.

![Tworzenie pola edytora](../../../pl/images/fields/adding-custom-fields-editor-field/01-fields-editor-edit.png)

**Uwaga:** W tym przykładzie uwzględnienie typu pola w tytule służy wyłącznie
celom demonstracyjnym. We własnych tytułach pól należy go pominąć.

## Wprowadzanie danych

W formularzu edycji artykułu dodatkowe pole edytora jest podobne do głównego
pola edytora treści.

![Wprowadzanie danych w polu edytora](../../../pl/images/fields/adding-custom-fields-editor-field/02-fields-editor-data-entry.png)

## Wyświetlanie danych

Poniższy zrzut ekranu witryny pokazuje pole wyświetlone w artykule. Opcja
*Automatyczne wyświetlanie* odpowiada za pozycję pola, a szablon odpowiada za
jego wygląd.

W widoku artykułu wprowadzony tekst pojawia się pod nagłówkiem, ale stanowi
część listy punktowanej dla tego elementu pola.

Poszukaj elementu **Uwagi dotyczące uprawy**.

![Wyświetlanie pola edytora w witrynie](../../../pl/images/fields/adding-custom-fields-editor-field/03-fields-editor-site.png)

*Przetłumaczone przez openai.com*