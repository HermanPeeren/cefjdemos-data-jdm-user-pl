<!--
{
    "source": "https://docs.joomla.org/J6.x:_Article_Metadata",
    "title": "Artyku\u0142: Edycja \u2014 metadane",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Metadane to informacje o stronie internetowej zawarte w pierwszej części strony
pomiędzy znacznikami `<head>...</head>`. Większość tych informacji nie jest
widoczna dla odwiedzających witrynę, ale jest używana przez wyszukiwarki do
zapewnienia odpowiednich wyników wyszukiwania. Dlatego warto używać
informacyjnych metadanych.

Niektóre elementy metadanych są dostarczane przez używany szablon i nie
trzeba ustawiać ich samodzielnie. Typowe przykłady:

```html
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="generator" content="Joomla! - Open Source Content Management">
```

Istnieją inne formy metadanych, takie jak dane Open Graph używane przez
Facebooka oraz schematy stosowane do opisywania określonych typów stron, takich
jak Osoba, Miejsce lub Produkt. Nie są one omawiane w tym miejscu.

Często pomijanymi elementami metadanych są **Tytuł** strony, który znajduje się
pomiędzy znacznikami `<title>...</title>` w elemencie `<head>` strony, oraz
**Opis** strony, który znajduje się w znacznikach `<meta>`, ale może być
nieobecny. Zostały one omówione poniżej.

## Tytuł strony

Tytuł artykułu jest wymagany dla każdej nowej strony. Oto kilka wskazówek i porad
dotyczących tworzenia dobrych tytułów pochodzących z Mozilla Developer Network:

>* Unikaj tytułów jedno- lub dwuwyrazowych. Używaj opisowej frazy albo pary termin–definicja w przypadku stron słownikowych lub referencyjnych.
>* Wyszukiwarki zazwyczaj wyświetlają około 55–60 pierwszych znaków tytułu strony. Tekst znajdujący się dalej może zostać pominięty, dlatego staraj się, aby tytuły nie były dłuższe. Jeśli musisz użyć dłuższego tytułu, zadbaj o to, aby ważne elementy znajdowały się wcześniej i aby nic istotnego nie było w części tytułu, która prawdopodobnie zostanie pominięta.
>* Nie używaj „zbitek słów kluczowych”. Jeśli tytuł jest tylko listą słów, algorytmy często obniżają pozycję strony w wynikach wyszukiwania.
>* Staraj się, aby tytuły były możliwie unikatowe w obrębie własnej witryny. Powtarzające się lub niemal identyczne tytuły mogą przyczyniać się do niedokładnych wyników wyszukiwania.

Dodatkowe zalecenia firmy Google:

>- Określ unikatowy tytuł dla każdej strony
>- Niech tytuł opisuje zawartość strony i będzie zwięzły
>- Unikaj upychania słów kluczowych (wielokrotnego używania podobnych słów, takich jak „Foobar,
  foo bar, foobars, foo bars”)
>- Unikaj ogólnych tytułów — każda strona powinna mieć unikatowy tytuł,
  najlepiej aktualizowany dynamicznie w zależności od wyświetlanej zawartości
>- Uwzględniaj markę w tytułach, ale rób to zwięźle i w odniesieniu do prezentowanej treści

Istnieją różne Narzędzia dla webmasterów, których można używać do
identyfikowania problemów z wpisami w konkretnej wyszukiwarce — zawsze warto
zwracać na nie uwagę i je korygować. Przykład:

[Artykuł pomocy Google dotyczący używania tytułów stron internetowych](http://support.google.com/webmasters/bin/answer.py?hl=en&amp;answer=35624)

### Priorytety tytułu strony

W Joomla metadane Tytułu strony używane w sekcji head i wyświetlane na
karcie przeglądarki pochodzą z jednego z następujących źródeł, w podanej
kolejności:

1. Element menu > Wyświetlanie strony > Tytuł strony w przeglądarce (jeśli ustawiono w formularzu)
2. Artykuł > Opcje > Tytuł strony w przeglądarce (jeśli ustawiono w formularzu)
3. Tytuł artykułu (w przypadku pojedynczego artykułu bez elementu menu)
4. Tytuł elementu menu (w przypadku strony złożonej, takiej jak *Polecane artykuły*
lub *Blog kategorii*)

Dlatego należy poświęcić uwagę tworzeniu dobrych, opisowych tytułów i tytułów
stron zarówno dla artykułów, jak i elementów menu.

## Opis strony

*Opis meta* artykułu to pole na karcie *Publikowanie* formularza wprowadzania
danych artykułu:

![Karta publikowania formularza edycji artykułu](../../../pl/images/articles/article-metadata/01-articles-edit-publishing-tab.png)

Jeśli nie ma opisu metadanych artykułu, zostanie użyty opis metadanych
pojedynczego elementu menu artykułu, jeśli został ustawiony. Jeśli nie ma opisu
metadanych elementu menu, zostanie użyty globalny opis meta witryny, jeśli
został ustawiony. W przeciwnym razie pole opisu metadanych zostanie pominięte.

Google zaleca następujące działania, aby uzyskać jak najwięcej korzyści
z indeksowania przez wyszukiwarkę:

>- Upewnij się, że każda strona ma unikatowe i trafne opisy meta
>- Upewnij się, że stosujesz metadane dla stron z listami (np. układów bloga i listy)
  oprócz pojedynczych artykułów — jest to często pomijane w witrynach
  Joomla!
>- Uwzględniaj informacje rzeczowe, jeśli są istotne (np. artykuły blogowe mogą
  zawierać autora, a produkty — cenę lub producenta)
>- Rozważ używanie automatycznie generowanych metadanych, ale upewnij się, że są
  trafne, czytelne i dokładne.
>- Twórz opisy, które rzeczywiście opisują zawartość!

Kolejne źródło:

[Artykuł pomocy Google dotyczący używania metadanych](http://support.google.com/webmasters/bin/answer.py?hl=en&amp;answer=35624)

## Słowa kluczowe

Dawno temu wyszukiwarki używały słów kluczowych do klasyfikowania treści. Dlatego
autorzy wypełniali metadane słów kluczowych ogromną liczbą słów, mając nadzieję
na poprawę pozycji w wynikach wyszukiwania. W odpowiedzi Google przestało używać
słów kluczowych do ustalania pozycji. Wyszukaj w internecie porady, a znajdziesz
źródła twierdzące, że nie warto sobie tym zawracać głowy, oraz inne, według
których nadal mają one znaczenie.

Słowa kluczowe nie są używane przez rdzeń Joomla. W razie wątpliwości nie
zawracaj sobie nimi głowy.

## Roboty

Domyślna wartość *Użyj globalnych* nie umieszcza znacznika meta w sekcji head strony HTML.
Pozostałe wartości to robią. W katalogu głównym witryny Joomla znajduje się plik `robots.txt`. 
Jeśli chcesz kontrolować roboty, powinieneś przeczytać ten plik. Zawiera on wyjaśnienie
sposobu jego używania.

## Autor

Możesz wprowadzić formalną nazwę autora, która będzie wyświetlana jako metadane. 

## Prawa

Możesz wprowadzić informację o prawach autorskich, która będzie wyświetlana jako metadane.

## Przykładowe metadane

Tak wyglądają metadane w widoku źródła artykułu:
Oto przykład zawartości elementu `<head>` po uzupełnieniu wszystkich 
pól metadanych:

```html
    <meta charset="utf-8">
    <meta name="rights" content="Charles Darwin © 1859">
    <meta name="author" content="Charles Darwin">
    <meta name="robots" content="noindex, nofollow">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="Publicity for The Origin of Species.">
    <meta name="generator" content="Joomla! - Open Source Content Management">
    <title>Publicity</title>
```

Zauważ, że pole wyjściowe słów kluczowych jest nieobecne. 

*Przetłumaczone przez openai.com*