<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Pagination",
    "title": "Artyku\u0142: Edycja \u2014 paginacja",
    "description": " ",
    "author": ""
}
-->

## Długie artykuły

Jedynym ograniczeniem długości artykułu w Joomla jest rozmiar pola
bazy danych używanego do przechowywania tekstu artykułu. Jest on bardzo
duży! Długie artykuły mogą zawierać wiele obrazów i wymagać czasu na
przetworzenie, co może być niedogodne dla czytelnika i witryny. Istnieje
więc prosty mechanizm dzielenia długich artykułów na osobne strony
ze spisem treści.

## Wstawianie podziału strony

Aby dodać podziały stron, najpierw otwórz artykuł w edytorze tekstu,
domyślnie TinyMCE, a następnie wykonaj następujące czynności:

- Umieść kursor w miejscu, w którym ma nastąpić podział strony.
- Z listy rozwijanej **Treść CMS** wybierz pozycję *Podział strony*.
- W oknie dialogowym Podział strony wprowadź:
  - *Tytuł strony* — zostanie on dołączony do istniejącego tytułu strony.
    Przykład: Strona 2
  - *Alias spisu treści* — zostanie użyty jako tekst w spisie treści.
    Przykład: Rozdział 2
- Wybierz przycisk **Wstaw podział strony**.

![Formularz dialogowy podziału strony](../../../pl/images/articles/article-pagination/01-articles-edit-pagination.png)

- Powtórz te czynności dla każdego podziału strony, który chcesz utworzyć.
- Zapisz artykuł i zobacz jego podgląd lub widok witryny.

![Widok paginacji artykułu w witrynie](../../../pl/images/articles/article-pagination/02-articles-site-pagination.png)

## Edycja lub przenoszenie podziału strony

Możesz zaznaczyć podział strony i go usunąć. Nie możesz go jednak wycinać
ani wklejać i nie możesz otworzyć istniejącego podziału strony w formularzu
Podział strony. Aby więc przenieść lub zmienić podział strony, użyj edytora
kodu źródłowego w następujący sposób:

- Wybierz pozycję **Narzędzia -> Kod źródłowy+** w edytorze tekstu.
- Edytor kodu źródłowego wyświetli źródłowy kod HTML z wyróżnianiem składni.
- Przewiń do podziału strony, który chcesz edytować lub przenieść.
- Aby przenieść podział strony:
  - Zaznacz i wytnij wiersz zawierający podział strony.
  - Umieść kursor w nowym miejscu i wklej wycięty wiersz.
- Aby edytować:
  - Zmień tekst tytułu i/lub tekst alternatywny zgodnie z potrzebą.
- Wybierz **Zapisz**.
- Zapisz artykuł i zobacz jego podgląd lub widok witryny.

Edytor kodu źródłowego znajduje się w oknie dialogowym:

![Edytor kodu źródłowego](../../../pl/images/articles/article-pagination/03-articles-edit-pagination-source-code.png)

*Przetłumaczone przez openai.com*