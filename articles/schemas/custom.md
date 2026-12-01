<!--
{
    "source": "https://docs.joomla.org/Localhost",
    "title": "Schema.org - Niestandardowy",
    "description": " ",
    "author": ""
}
-->

## Cel

Wtyczka niestandardowego schematu służy do wprowadzania niestandardowych informacji w formacie surowego JSON-LD. Nie jest to typ Schema.org.

Otwórz formularz edycji artykułu i wybierz kartę Schemat, aby wybrać typ schematu i ustawić dane dla tego typu. Jeśli typu schematu nie ma na liście, jego wtyczka może być wyłączona. Wartości, które należy wprowadzić w poszczególnych polach, są w większości oczywiste.

To przykład ręcznie utworzonego rozbudowanego fragmentu:

```json
{
  "@context": "https://schema.org",
  "@type": "WebPage",
  "name": "Your Article Title",
  "description": "A brief description of the article.",
  "timeRequired": "PT5M"
}
```

Właściwość *timeRequired* przedstawia szacowany czas czytania w formacie czasu trwania ISO 8601. W tym przypadku PT5M oznacza *5 minut*.

## Przykładowy zrzut ekranu

Poniżej znajduje się przykład pola niestandardowego schematu w formularzu edycji artykułu.

![Formularz edycji niestandardowego schematu](../../../pl/images/schemas/custom/01-edit-schema-custom.png)

*Przetłumaczone przez openai.com*

