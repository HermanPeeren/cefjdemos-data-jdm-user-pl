<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=news&filename=news-display.md",
    "title": "Wy\u015bwietlanie wiadomo\u015bci",
    "description": " ",
    "author": ""
}
-->

## Moduł wyświetlania kanału

Dostępny jest podstawowy moduł *Wyświetlanie kanału*, który służy do wyświetlania wiadomości z innych
witryn. Poniższy zrzut ekranu przedstawia formularz wprowadzania danych z adresem URL
kanału wiadomości Joomla Announcements. Zwróć uwagę, że liczba słów jest ustawiona na 100.
W przeciwnym razie długość ogłoszenia może być zbyt duża dla modułu umieszczonego na pasku bocznym.

![Wprowadzanie danych modułu wyświetlania kanału](../../../pl/images/news-feeds/news-display/01-news-joomla-news-form.png)

Rezultat może wyglądać nieestetycznie, ale można go poprawić za pomocą niestandardowych stylów w pliku user.css:

![Wprowadzanie danych modułu wyświetlania kanału](../../../pl/images/news-feeds/news-display/02-news-joomla-news-display.png)

## Strony wyświetlania kanałów

Alternatywnie do wyświetlania wiadomości w module można utworzyć pozycję menu,
która wyświetli kanał wiadomości na stronie internetowej. W menu administratora:

* Wybierz **Komponenty / Kanały informacyjne / Kanały**. Najpierw możesz utworzyć kategorię
  dla wiadomości.
* Wybierz przycisk **Utwórz** na *pasku narzędzi*.
* Wypełnij formularz **Kanały informacyjne: Edytuj**:
    - **Łącze** to łącze RSS skopiowane ze zdalnego źródła.
    - **Opis** jest opcjonalny.
    - Karta **Opcje** zawiera elementy służące do kontrolowania *wyświetlania* kanału.
* **Zapisz i zamknij**

![Wprowadzanie danych komponentu kanałów informacyjnych](../../../pl/images/news-feeds/news-display/03-news-feed-data-entry.png)

Utwórz pozycję menu, zaczynając od menu administratora:

* Wybierz **Menu / Menu główne** lub dowolne inne menu dla tej pozycji.
* Wybierz **Utwórz** na *pasku narzędzi pozycji menu*.
* W polu **Typ pozycji menu** użyj przycisku **Wybierz**, aby znaleźć i wybrać
  *Kanały informacyjne / Pojedynczy kanał informacyjny*.
* Wypełnij pozostałą część formularza zgodnie z potrzebami.
* **Zapisz i zamknij**

![Wprowadzanie danych pozycji menu kanałów informacyjnych](../../../pl/images/news-feeds/news-display/04-news-feed-menu-form.png)

Przetestuj ją: przejdź do menu witryny i wybierz pozycję menu Kanał.

![Wyświetlanie kanału informacyjnego](../../../en/images/news-feeds/news-display/05-news-feed-display.png)

Każdy element kanału znajduje się w elemencie `<li>` wewnątrz znacznika `<ul>`, dlatego domyślnie jest
oznaczony punktorem. Nie jest to tak oczywiste, jeśli elementy są długie. Możesz zastosować
własne style w pliku *user.css*. Poniższy kod umieści każdy element w osobnym polu:

```
ul.com-newsfeeds-newsfeed__items {
  list-style-type: none;
  padding-left: 0;
}

ul.com-newsfeeds-newsfeed__items > li {
  padding: 1rem;
  margin-bottom: 1rem;
  border: 2px solid navy;
}
```

Co wygląda następująco:

![Niestandardowe wyświetlanie kanału informacyjnego](../../../pl/images/news-feeds/news-display/06-news-feed-custom-display.png)

## Lista kanałów informacyjnych w kategorii

Strona *Kanały informacyjne RSS Joomla!* zawiera osiem oddzielnych kanałów informacyjnych. Możesz
utworzyć kanał dla niektórych lub wszystkich z nich i przypisać je do kategorii, na przykład *Wiadomości
Joomla*. Następnie możesz utworzyć pozycję menu z ustawieniem *Typ pozycji menu* na *Lista kanałów
informacyjnych w kategorii* oraz kategorią ustawioną na *Wiadomości Joomla*.

![Formularz pozycji menu kanału informacyjnego według kategorii](../../../pl/images/news-feeds/news-display/07-news-feed-menu-category-form.png)

Wypróbuj, aby zobaczyć rezultat!
*Przetłumaczone przez openai.com*