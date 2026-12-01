<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Pole SQL",
    "description": " ",
    "author": ""
}
-->

## Cel

Pole SQL udostępnia listę rozwijaną wpisów uzyskanych z zapytania do bazy danych. Aby korzystać z tego pola, musisz wiedzieć, jak konstruować zapytanie, i przetestować je w phpMyAdmin.

## Tworzenie pola

Specjalne opcje tego pola to:

- **Wiele** Umożliwia wybranie wielu wartości. Jeśli ustawiono *Tak*, lista wyświetla 4 elementy. W przeciwnym razie wyświetla 1 element. W obu przypadkach dostępna jest długa lista, którą można przewijać w celu dokonania wyboru — jeśli opcja jest aktywna.
- **Zapytanie** Zapytanie SQL, które dostarczy dane dla listy rozwijanej. Zapytanie musi zwracać dwie kolumny: jedną o nazwie „value”, która będzie zawierać wartości elementów listy, oraz drugą o nazwie „text”, zawierającą tekst na liście rozwijanej.

W tym przykładzie użyto tabeli zawierającej listę nazw krajów. Oto zapytanie:
```
SELECT `id` AS value, `title` AS text
FROM `#__countrybase_countries`
WHERE `state` = 1
ORDER BY `title` ASC
```

![Tworzenie pola SQL](../../../pl/images/fields/adding-custom-fields-sql-field/01-fields-sql-edit.png)

**Uwaga:** W tym przykładzie uwzględnienie typu pola w tytule służy wyłącznie do celów demonstracyjnych. We własnych tytułach pól pomiń go.

## Wprowadzanie danych

Proste — wybierz pozycję z listy.

![Wprowadzanie danych w polu SQL](../../../pl/images/fields/adding-custom-fields-sql-field/02-fields-sql-data-entry.png)

## Wyświetlanie danych

Poniższy zrzut ekranu witryny pokazuje pole wyświetlone w artykule. Opcja *Automatyczne wyświetlanie* odpowiada za położenie pola, a szablon odpowiada za wygląd pola.

![Wyświetlanie pola SQL w witrynie](../../../pl/images/fields/adding-custom-fields-sql-field/03-fields-sql-site.png)

Dane wyjściowe to pojedynczy element lub rozdzielana przecinkami lista elementów (nazw krajów) występująca za etykietą pola (Kraj pochodzenia).

*Przetłumaczone przez openai.com*