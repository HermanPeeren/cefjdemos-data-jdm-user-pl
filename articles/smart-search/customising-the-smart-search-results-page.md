<!--
{
    "source": "https://docs.joomla.org/Customising_the_Smart_Search_results_page",
    "title": "Nadpisywanie uk\u0142adu inteligentnego wyszukiwania",
    "description": " ",
    "author": ""
}
-->

## Strony wyników

Komponent inteligentnego wyszukiwania ma pięć plików układu, które można
nadpisać, aby utworzyć układ odpowiadający własnym potrzebom. Aby rozpocząć
proces z poziomu menu administratora:

* Wybierz **System / Szablony witryny / Szczegóły i pliki Cassiopeia**.
* Wybierz kartę **Utwórz nadpisania**.
* W panelu Komponenty wybierz **com_finder**.
* Wybierz element **Wyszukiwanie**.
* W panelu Edytor wybierz **html / com_finder / search**, aby wyświetlić listę
  utworzonych plików nadpisania.

Pliki te nie zostaną zmienione podczas aktualizacji Joomla, ale może zostać
wyświetlone przypomnienie o konieczności ich sprawdzenia, jeśli oryginalne
źródła zostaną zaktualizowane.

## Widok wyszukiwania (układ domyślny)

Domyślny widok wyszukiwania jest podzielony na kilka części:

- układ domyślny
- układ formularza
- układ wyników
- układ sortowania.

### Układ domyślny (default.php)

Ten układ jest bardzo prosty. Definiuje jedynie strukturę, w której
wyświetlany jest formularz wyszukiwania i wyniki wyszukiwania. Ten układ jest
również odpowiedzialny za ładowanie domyślnego arkusza stylów CSS dla
inteligentnego wyszukiwania, znajdującego się w `media/com_finder/css/finder.css`,
więc możesz chcieć zmienić go tak, aby ładował własne reguły CSS dla
inteligentnego wyszukiwania.

### Układ formularza (default_form.php)

Ten układ definiuje kod wymagany do prawidłowego działania formularza
wyszukiwania. Układ korzysta z kodu JavaScript, dlatego należy zachować
ostrożność i nie zmieniać selektorów, chyba że wiesz, co robisz.

Metoda widoku `getFields` zawiera szereg ukrytych pól wymaganych do niezawodnego
wyszukiwania. Wyszukiwana fraza jest definiowana przez pole wejściowe o nazwie
„q”.

### Układ wyników (default_results.php)

Ten układ generuje listę wyników pasujących do wyszukiwanej frazy.
Obsługuje również paginację i ładuje układ dla każdego pojedynczego
wyniku wyszukiwania.

### Układ wyniku (default_result.php)

Jest to układ używany do wyświetlania pojedynczego wyniku.

### Układ sortowania (default_sorting.php)

Ten element jest dostępny tylko wtedy, gdy opcja *Pokaż pola sortowania* jest
ustawiona na *Tak* i na karcie Zaawansowane elementu menu wybrano co najmniej
jedno dodatkowe pole sortowania.

*Przetłumaczone przez openai.com*