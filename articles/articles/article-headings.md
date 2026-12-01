<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Headings",
    "title": "Artyku\u0142: Edytuj \u2014 Nag\u0142\u00f3wki",
    "description": " ",
    "author": ""
}
-->

## Semantyka nagłówków

Nagłówki definiują semantyczną strukturę strony. Mogą służyć do
tworzenia automatycznego spisu treści oraz jako pomoc nawigacyjna dla osób
z niepełnosprawnościami. Poziomy nagłówków obejmują zakres od h1 do h6. Pojedyncza strona
powinna zawierać tylko jeden nagłówek h1, którym zazwyczaj jest tytuł strony. Nagłówka h1
nie należy używać w artykule. W artykule nagłówki
powinny być zagnieżdżane w celu utworzenia struktury, w której każdy poziom nagłówka
wprowadza dobrze zdefiniowaną sekcję. Przykład, w którym tytułem strony h1 jest
Animals:

```
    ... text on animals in general ...
    <h2>Amphibians</h2>
    ... text on amphibians in general ...
    <h3>Frogs</h3>
    ... text on frogs ...
    <h3>Newts</h3>
    ... text on newts ...
    <h2>Reptiles</h2>
    ... text on reptiles in general ...
    <h3>Crocodiles</h3>
    ... text on crocodiles ...
    <h3>Turtles<h3>
    ... text on turtles ...
```

Nagłówki ułatwiają czytanie. Długie bloki tekstu na stronach internetowych są
zniechęcające! Zostawmy je powieściom.

Nagłówki powinny być krótkie — im krótsze, tym lepiej. Wystarczy jedno
słowo. Całe zdania nie nadają się na nagłówki! Nagłówki nie powinny kończyć
się kropką.

Nagłówki semantyczne nie powinny pomijać poziomów, na przykład przez umieszczenie nagłówka h4 w
bloku h2 tylko po to, aby uzyskać określony wygląd.

## Wstawianie nagłówka artykułu

Otwórz artykuł, który chcesz edytować. Zwróć uwagę, że domyślnym kontenerem tekstu jest 
akapit oznaczony literą `P` na pasku informacji poniżej obszaru tekstowego
u dołu okna edycji. Domyślny kontener można zmienić w 
Opcjach edytora, ale zostało to omówione w innym miejscu. Po wpisaniu znaku nowej linii, a następnie
tekstu, tekst ten zostaje zawarty w akapicie. Aby utworzyć nagłówek:

- Umieść kursor na początku istniejącego akapitu lub na
  końcu tekstu, jeśli tworzysz nową sekcję.
- Wpisz nagłówek, a następnie znak nowej linii.
- Zaznacz wiersz, który ma stać się nagłówkiem.
- Na przyciskach formatowania edytora, gdzie wybrana jest opcja *Paragraph*:
  - Wybierz **Headings → Heading X**, gdzie X oznacza odpowiednią wartość
    w hierarchii.
- Wybrany akapit stanie się nagłówkiem i zostanie wyświetlony pogrubionym tekstem.
- U dołu ekranu wskaźnik kontenera pokaże HX.
- Możesz dwukrotnie kliknąć dowolny zaznaczony tekst, aby szybko wprowadzić zmianę, na przykład
  z P na H2 (przełączanie) lub z H2 na H3 za pomocą wyskakującego paska, jak na poniższym zrzucie ekranu:

![formularz edycji artykułu z zaznaczonym h3](../../../pl/images/articles/article-headings/01-articles-edit-headings.png)

Uwaga: zgodnie z konwencją wszystkie tagi HTML używają małych liter. Jeśli wybierzesz
przycisk *Toggle Editor*, aby wyświetlić źródło, zobaczysz akapity i
nagłówki ustawione w tagach pisanych małymi literami.

## Wskazówki

- Kliknij dwukrotnie dowolny zaznaczony tekst, aby wyświetlić wyskakujące okno z listą opcji
  formatowania. Opcje *Heading* i *Block quote* są stosowane do całego 
  akapitu. Opcje *Bold*, *Italic* i *Underline* są stosowane do zaznaczonych
  znaków.

*Przetłumaczone przez openai.com*