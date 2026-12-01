<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=modules&filename=module-styles.md",
    "title": "Style modu\u0142\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Koncepcje stylów

Formularz wprowadzania danych modułu ma kartę **Zaawansowane**. Jej pola różnią się w zależności od typu modułu. Możesz przekonać się o tym, wybierając moduł Menu i porównując go z modułem Logowanie lub modułem Okruszki. Zobaczysz następujące trzy pola formularza związane ze stylizowaniem:

* **Klasa modułu** to pole tekstowe, które pozwala dodać własną klasę CSS
do znacznika kontenera modułu, zwykle `<div>`.
* **Klasa nagłówka** to pole tekstowe, które pozwala dodać własną klasę CSS
do znacznika nagłówka, domyślnie znacznika `<h3>`.
* **Styl modułu** to lista, która pozwala wybrać jeden z kilku
standardowych stylów. Lista zawiera wartości none, html5, outline, table, card i
noCard. Wartością domyślną jest card ze stylów szablonu Cassiopeia.

Możesz wypróbować opcje *Stylu modułu*, edytując moduł i zmieniając
wartość, aby zobaczyć, jak wpływa ona na wyświetlanie witryny.

* **html5** daje `<div class="moduletable ">`
* **none** całkowicie usuwa zewnętrzny `<div>`, a także znacznik modułu `<h3>`.
* **outline** daje `<div class="mod_preview_info">`, a informacje o pozycji i stylu zastępują znacznik modułu `<h3>`.
* **table** daje układ tabeli rozpoczynający się od `<table class="moduletable ">`, przy czym dawny znacznik h3 staje się znacznikiem `<th>`.
* **card** daje `<div class="sidebar-right card ">`, czyli wartość domyślną.
* **noCard** daje `<div class="sidebar-right no-card ">`

## Klasa modułu

Na tym etapie musisz wiedzieć trochę o kaskadowych arkuszach stylów, czyli CSS.
Jeśli w polu Klasa modułu wpiszesz pojedyncze słowo, na przykład **green**, ponieważ klasy CSS są zgodnie z konwencją pisane małymi literami, a Styl modułu ustawisz na
**inherited**, dane wyjściowe będą zawierać `<div class="sidebar-right card green">`.

Wygląd witryny nie zmieni się, ponieważ klasa green nie jest
zdefiniowana. Aby ją zdefiniować, dodaj wpis w pliku user.css szablonu.

Z menu administratora:
* Wybierz **System / Szablony witryny / Szablony i pliki Cassiopeia**.
* Wybierz **Nowy plik** z *paska narzędzi*.
* Wybierz **css** w lewej kolumnie, jako miejsce docelowe nowego pliku.
* Wpisz **user** w polu Nazwa pliku.
* Wybierz **css** z listy Typ pliku.
* Wybierz przycisk **Utwórz**.

Możesz teraz otworzyć folder css, aby znaleźć i otworzyć plik user.css do edycji.
Wprowadź te deklaracje stylów i zwróć uwagę na amerykańską pisownię słowa *color*:
```
.sidebar-right.card.green {
    background-color: #ddffdd;
}
.sidebar-right.card.green .card-body {
    background-color: #eeffee;
}
```

Styl mógł używać tylko `.green`, ale mogłoby to wpłynąć na inne znaczniki
z tym stylem na innych stronach.

## Klasa nagłówka

Wróć do formularza edycji modułu i dodaj **blue** w polu Klasa nagłówka. Moduł
nie zmieni widocznie wyglądu witryny, ale nagłówek będzie teraz wyświetlany jako
`<h3 class="card-header blue">`. Wróć do edycji pliku user.css, aby dodać wpis
dla stylu nagłówka:
```
.card-header.blue {
    color: navy;
}
```

Nagłówek modułu jest teraz ciemnoniebieski. Istnieje kilka sposobów określania
koloru w CSS. Najczęściej używane są wartości szesnastkowe i standardowe nazwy kolorów.
Przeczytaj o tym więcej w innym miejscu!

## Wyzwanie CSS

* Zmień kolor obramowania modułu na granatowy!
* Zmień również dolne obramowanie nagłówka.
* Zastosuj ten styl do kilku modułów zamiast robić to pojedynczo

![Przykład modułu Zarchiwizowane artykuły](../../../pl/images/modules/module-styles/01-modules-site-message.png)

*Przetłumaczone przez openai.com*