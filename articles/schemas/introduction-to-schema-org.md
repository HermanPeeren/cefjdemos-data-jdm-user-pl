<!--
{
    "source": "https://docs.joomla.org/J5.x:Schema_org",
    "title": "Wprowadzenie do schemat\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Rozszerzone wyniki

Rozszerzone wyniki (znane również jako *wyniki rozszerzone*) to standardowe wyniki wyszukiwania Google wyświetlane z dodatkowymi danymi. Te dodatkowe dane są zazwyczaj kompilowane na podstawie danych strukturalnych znalezionych w kodzie HTML strony. Typowe rodzaje rozszerzonych wyników obejmują opinie, przepisy i wydarzenia. Rozszerzone wyniki mogą pomóc witrynom wyróżnić się w wynikach wyszukiwania, przyciągnąć więcej kliknięć i zapewnić użytkownikom lepsze zrozumienie treści przed przejściem na stronę.

Joomla implementuje rozszerzone wyniki za pomocą JSON-LD. Jest to notacja JavaScript osadzona w tagu `<script>` w elemencie `<head>` strony HTML. Znaczniki nie są przeplatane z tekstem widocznym dla użytkownika. Zawartość rozszerzonych wyników jest wprowadzana w polach formularzy implementowanych za pomocą wtyczek.

## Schema.org

>Schema.org to wspólne przedsięwzięcie społeczności, którego misją jest tworzenie, utrzymywanie i promowanie schematów danych strukturalnych w Internecie, na stronach internetowych, w wiadomościach e-mail i w innych miejscach.

Dane strukturalne to ustandaryzowany format organizowania i przedstawiania informacji w Internecie. Umożliwiają opisywanie zawartości i znaczenia danych w uporządkowany sposób, ułatwiając wyszukiwarkom i innym aplikacjom zrozumienie oraz przetwarzanie tych informacji. Bardziej szczegółowe informacje znajdują się na [stronie Schema.org](https://schema.org/).

## Implementacja w Joomla

W Joomla rozszerzone wyniki są generowane przy użyciu znaczników danych strukturalnych opartych na schematach Schema.org. Każdy typ schematu jest implementowany jako osobna wtyczka. Umożliwia to uzyskanie bardziej modułowej i rozszerzalnej architektury. Każda wtyczka odpowiada za generowanie znaczników schematu dla określonego typu treści, co zapewnia większą elastyczność i więcej możliwości dostosowywania. Ułatwia to zewnętrznym deweloperom udział w rozwoju możliwości Joomla związanych z danymi strukturalnymi.

Aby rozpocząć, przejdź do **System -> Wtyczki** i włącz wtyczkę *System - Schema.org*. Jeśli ta wtyczka nie jest włączona, w formularzu edycji artykułu nie będzie karty Schema, nawet jeśli wszystkie poszczególne wtyczki są włączone.

![Lista wtyczek schematów](../../../pl/images/schemas/introduction-to-schema-org/01-schema-plugins-list.png)

### Edycja wtyczki System - Schema.org

- **Typ bazowy** Wybierz, czy witryna reprezentuje organizację, czy pojedynczą osobę.
- **Nazwa** Wprowadź nazwę organizacji lub osoby reprezentowanej przez witrynę.
- **Obraz** Dodaj obraz firmy lub osobisty obraz.
- **Konta w mediach społecznościowych** Dodaj konta firmy lub osobiste konta w mediach społecznościowych. Wybierz zielony przycisk ze znakiem plus, aby dodać wiersze do formularza.
- Wybierz **Zapisz i zamknij**.

![edycja wtyczki systemu schema org](../../../pl/images/schemas/introduction-to-schema-org/02-edit-system-schema-org-plugin.png)

### Edycja artykułu

Przejdź do dowolnego artykułu i wypełnij pola formularza Schema. Jeśli dla pola *Typ schematu* ustawiono wartość *Brak*, która jest wartością domyślną, nie ma żadnych pól do wypełnienia. Wybierz dowolny schemat, aby wyświetlić listę pól odpowiednich dla tego schematu. Poniższy zrzut ekranu przedstawia artykuł z wybranym schematem Article:

![formularz schematu edycji artykułu](../../../pl/images/schemas/introduction-to-schema-org/03-schema-form-in-an-article.png)

### Wynik

Na stronie internetowej nie będzie widać niczego związanego ze schematem. Jeśli jednak wyświetlisz kod źródłowy strony, zobaczysz wpis skryptu, jak w poniższym przykładzie:

```json
	<script type="application/ld+json">{
    "@context": "https://schema.org",
    "@graph": [
        {
            "@type": "Organization",
            "@id": "http://localhost/jcms-testing/#/schema/Organization/base",
            "name": "Joomla Documentation Team",
            "url": "http://localhost/jcms-testing/"
        },
        {
            "@type": "WebSite",
            "@id": "http://localhost/jcms-testing/#/schema/WebSite/base",
            "url": "http://localhost/jcms-testing/",
            "name": "JCMS Testing",
            "publisher": {
                "@id": "http://localhost/jcms-testing/#/schema/Organization/base"
            }
        },
        {
            "@type": "WebPage",
            "@id": "http://localhost/jcms-testing/#/schema/WebPage/base",
            "url": "http://localhost/jcms-testing/index.php/en/article-en-gb",
            "name": "Article (en-gb)",
            "isPartOf": {
                "@id": "http://localhost/jcms-testing/#/schema/WebSite/base"
            },
            "about": {
                "@id": "http://localhost/jcms-testing/#/schema/Organization/base"
            },
            "inLanguage": "en-GB",
            "breadcrumb": {
                "@id": "http://localhost/jcms-testing/#/schema/BreadcrumbList/139"
            }
        },
        {
            "@type": "Article",
            "headline": "Article Schema Test",
            "description": "Latin text used to simulate layouts.",
            "author": {
                "@type": "person",
                "name": "Superman"
            },
            "@id": "http://localhost/jcms-testing/#/schema/com_content/article/1",
            "isPartOf": {
                "@id": "http://localhost/jcms-testing/#/schema/WebPage/base"
            }
        }
    ]
}</script>
```

Dane strukturalne możesz przetestować za pomocą strony Google [Testowanie danych strukturalnych](https://developers.google.com/search/docs/appearance/structured-data).

## Dostępne wtyczki

| Wtyczka | Opis |
|--------|-------------|
| Wtyczka artykułów | Punkt wyjścia do korzystania z Schema.org |
| Wtyczka wpisów na blogu | Do treści wpisów na blogu |
| Wtyczka książek | Do treści książek |
| Wtyczka niestandardowa | Do bezpośredniego wprowadzania kodu JSON-LD |
| Wtyczka wydarzeń | Do treści wydarzeń |
| Wtyczka ofert pracy | Do treści ofert pracy |
| Wtyczka organizacji | Do treści firm i organizacji |
| Wtyczka osób | Do treści dotyczących osób |
| Wtyczka przepisów | Do treści przepisów |

*Przetłumaczone przez openai.com*