<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=fields&filename=subform.md",
    "title": "Pole podformularza",
    "description": " ",
    "author": ""
}
-->

## Cel

Pole podformularza umożliwia grupowanie wybranych pól w powtarzalną
listę.

## Tworzenie pola

Najpierw utwórz pola potrzebne w podformularzu. W opisanym tutaj przykładzie
znajdują się pole Kalendarz (Data nabycia), pole Tekst (Cena) oraz pole Kolor
(Kolor kwiatu), które zostaną użyte na liście kilku okazów.

**Błąd:** W kodzie pola Kalendarz występuje błąd, który podczas ponownego
zapisywania artykułu prowadzi do błędu krytycznego. Aby uniknąć tego problemu,
ustaw wartość pola Kalendarz *Pokaż czas* na *Tak*.

Specjalne opcje tego pola:

- **Tytuł** i **Etykieta** W tym przykładzie ustawiono je na *Okazy*.
- **Pola** Dodawaj kolejno pola wymagane w podformularzu. Każdy wiersz
zawiera listę rozwijaną dostępnych pól oraz przełącznik Tak/Nie
„Renderuj wartości”. Kolejność elementów można zmienić za pomocą ikony
przeciągania.

![Tworzenie podformularza](../../../pl/images/fields/subforms/01-fields-subform-edit.png)

**Uwaga:** W tym przykładzie uwzględnienie typu pola w tytule służy wyłącznie
celom demonstracyjnym. We własnych tytułach pól pomiń typ pola.

## Wprowadzanie danych

W formularzu wprowadzania danych należy dodać wiersze dla każdego okazu. Każdy
wiersz zawiera pole Kalendarz, pole Tekst i pole Kolor.

![Wprowadzanie danych podformularza](../../../pl/images/fields/subforms/02-fields-subform-data-entry.png)

## Wyświetlanie danych

W artykule podformularz zatytułowany Okazy ma jeden wiersz dla każdego okazu.
Na tym zrzucie ekranu znajdź element **Okazy**:

![Wyświetlanie podformularza w witrynie](../../../pl/images/fields/subforms/03-fields-subform-site.png)

*Przetłumaczone przez openai.com*