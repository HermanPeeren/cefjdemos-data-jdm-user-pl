<!--
{
    "source": "https://docs.joomla.org/J5.x:Add_a_class_selector_to_the_create_link_dialog",
    "title": "Artyku\u0142: Edytuj \u2014 style link\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Opis

Niestandardowe klasy linków dodane do opcji edytora TinyMCE umożliwiają szybkie przekształcenie linku w artykule w przycisk lub dodanie innych efektów wizualnych bez konieczności bezpośredniej modyfikacji kodu HTML.

### Kroki korzystania z selektora klas

1. Na pulpicie głównym przejdź do listy wtyczek i znajdź wtyczkę TinyMCE.
2. Otwórz wtyczkę TinyMCE, a następnie, mając wybraną kartę wtyczki, przewiń na sam dół.
3. Dodaj klasy do *listy klas linków*. Możesz na przykład dodać klasy Bootstrap, aby utworzyć stylowe przyciski. Aby zobaczyć przyciski dodawania, usuwania i zmiany kolejności znajdujące się na końcu listy, może być konieczne przewinięcie listy od lewej do prawej lub zmiana powiększenia ekranu.
4. Zapisz i zamknij.

![Ustawianie klas linków w TinyMCE](../../../pl/images/articles/article-link-styles/01-article-edit-link-style-tinymce.png)

Przykłady szablonów, które natywnie korzystają z Bootstrapa, znajdziesz w oficjalnej [dokumentacji Bootstrapa](https://getbootstrap.com/docs/5.3/components/buttons/)

Oto kilka klas, których możesz użyć dla wariantów przycisków Bootstrap:

- `btn btn-primary` dla głównego przycisku
- `btn btn-secondary` dla drugorzędnego przycisku
- `btn btn-success` dla przycisku sukcesu
- `btn btn-danger` dla przycisku zagrożenia
- `btn btn-warning` dla przycisku ostrzegawczego
- `btn btn-info` dla przycisku informacyjnego
- `btn btn-light` dla jasnego przycisku
- `btn btn-dark` dla ciemnego przycisku
- `btn btn-link` dla przycisku będącego linkiem

#### Alternatywy — przyciski z obramowaniem

Możesz również użyć wariantów przycisków z obramowaniem:

- `btn btn-outline-primary` dla głównego przycisku z obramowaniem
- `btn btn-outline-secondary` dla drugorzędnego przycisku z obramowaniem
- … (itp.)

#### Aby określić rozmiar przycisku, dodaj następujące klasy

- `btn-lg` dla dużego przycisku
- `btn-sm` dla małego przycisku

**Przykład:** `btn btn-dark btn-lg` (duży ciemny przycisk)

## Tworzenie linku w artykule

1. Otwórz artykuł i zaznacz tekst, słowo lub frazę, dla których chcesz utworzyć link.
2. Wybierz ikonę linku, która pojawi się po zaznaczeniu tekstu.
3. Wprowadź adres URL linku.
4. Na dole okna dialogowego tworzenia linku wybierz jedną ze skonfigurowanych klas.
5. Zapisz link.
6. Zapisz artykuł.
7. Wyświetl podgląd artykułu.

![Stosowanie stylu linku w artykule](../../../pl/images/articles/article-link-styles/02-article-edit-link-style-apply.png)

A oto przykład, w którym dla przycisku linku ustawiono klasę `btn btn-sm btn-outline-info`, a połączony tekst to *Bootstrap*:

![Podgląd niestandardowego przycisku linku](../../../pl/images/articles/article-link-styles/03-article-edit-link-style-preview.png)

## Zaawansowane użycie: stosowanie niestandardowych klas

Ta funkcja nie ogranicza się do klas Bootstrapa. Możesz również stosować własne niestandardowe klasy CSS do konkretnych celów. Możesz na przykład dodać ikonę przed linkiem wraz z efektem po najechaniu kursorem. Ułatwia to stylizowanie linków bez konieczności modyfikowania kodu źródłowego artykułu.
*Przetłumaczone przez openai.com*