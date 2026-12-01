<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Lists",
    "title": "Artyku\u0142: Edycja - Listy",
    "description": " ",
    "author": ""
}
-->

## Typy list

HTML ma trzy typy list:

- Listy nieuporządkowane są często formatowane za pomocą wcięcia i punktora,
  tak jak ta lista.
- Listy uporządkowane są podobne, ale oznaczone numerami.
- Listy definicji składają się z tytułów i definicji.

Punktory i numery są dodawane przez przeglądarkę na podstawie wybranego
zestawu stylów. Użytkownik nie powinien wpisywać żadnego tekstu punktora ani
numeru, ponieważ zostanie on potraktowany jako część listy. Edytor TinyMCE ma
ikony umożliwiające zastosowanie typowych stylów punktorów i numeracji. Listy
definicji są bardziej skomplikowane i trzeba je tworzyć ręcznie.

Listy mogą zawierać inne listy na dowolnym poziomie, jednak listy z głębokim
wcięciem stają się trudne do odczytania, dlatego najlepiej ograniczyć się do
jednego lub dwóch poziomów.

## Zrzuty ekranu

Poniższy zrzut ekranu przedstawia listę nieuporządkowaną z dwoma poziomami wcięcia.
Pokazuje również pełny zestaw narzędzi, otwierany przez wybranie przycisku wielokropka (...)
na końcu pierwszego wiersza ikon narzędzi.

### Listy punktowane

Dostępne są trzy style: 

- Wypełnione koło jest ustawieniem domyślnym.
- Puste koło.
- Wypełniony kwadrat.

Znajdujący się po prawej stronie ikony listy punktowanej chevron w dół otwiera mały panel
umożliwiający wybór preferowanego stylu dla wybranego elementu listy:

![Narzędzia do modyfikowania list punktowanych](../../../pl/images/articles/article-lists/01-articles-edit-list-bullets.png)

Ikona listy działa jak przełącznik. Jeśli kursor znajduje się w akapicie i zostanie
wybrany punktor, akapit stanie się elementem listy. Jeśli punktor zostanie wybrany
ponownie, element listy z powrotem stanie się akapitem.

Jeśli wybrane zostaną dwa lub więcej akapitów i zostanie wybrana ikona listy, każdy z
akapitów stanie się elementem listy. Aby utworzyć listę z wcięciem, wybierz narzędzie
*Zwiększ wcięcie* znajdujące się po prawej stronie narzędzi listy. Domyślnie element
listy z wcięciem przyjmie następny styl listy. 

Aby wyjaśnić, jak utworzyć listy z wcięciem przedstawione na zrzucie ekranu:

- Wpisz każdy z terminów jako akapit zawierający jedno słowo.
- Zaznacz wszystkie akapity, które mają zostać przekształcone w listę punktowaną.
- Wybierz ikonę *Lista punktowana*.
- Zaznacz pierwszą grupę terminów, które mają zostać objęte wcięciem.
- Wybierz ikonę *Zwiększ wcięcie*.
- Zaznacz drugą grupę terminów, które mają zostać objęte wcięciem.
- Wybierz ikonę *Zwiększ wcięcie*.

### Listy numerowane

Dostępnych jest sześć stylów

- Liczby: 1, 2, 3 ...
- Litery: a, b, c ...
- Znaki greckie: &alpha;, &beta;, &gamma; ...
- Małe cyfry rzymskie: i, ii, iii ...
- Wielkie litery: A, B, C ...
- Wielkie cyfry rzymskie: I, II, III ...

![Narzędzia do modyfikowania list numerowanych](../../../pl/images/articles/article-lists/02-articles-edit-list-numbers.png)

Listy numerowane działają nieco inaczej. Gdy element listy zostanie objęty wcięciem,
przyjmuje pierwszą wartość liczbową, a numery pozostałych elementów listy przesuwają się
w górę, dzięki czemu lista zawsze zachowuje poprawną kolejność numeryczną.

### Listy mieszane

System numeracji można zmieniać na każdym poziomie. Można na przykład ustawić
pierwszy poziom tak, aby używał wartości liczbowych, a drugi poziom — punktorów,
znaków greckich lub czegokolwiek innego.

Prawdopodobnie najlepiej poeksperymentować z listami, aby zobaczyć, jak można je modyfikować.

## Listy definicji

Listy definicji składają się z *tytułu definicji* i co najmniej jednego
*opisu definicji*, po których następuje kolejny *tytuł definicji* i jego
*opis*. Dobrze nadają się do tworzenia *glosariusza* lub dowolnego zestawu
par klucz/wartość. Aby utworzyć listę definicji:

- Wybierz przycisk *Przełącz edytor*, aby zobaczyć kod HTML artykułu.
- Wpisz kod listy definicji. Oto przykład:
```html
<dl>
<dt>Amphibian</dt>
<dd>Cold-blooded vertebrate that lays eggs in water and has an aquatic laval stage.</dd>
<dt>Reptile</dt>
<dd>Cold-blooded vertebrate that lays eggs on land.</dd>
</dl>
```

Zapisz wynik i wyświetl go w podglądzie.

*Przetłumaczone przez openai.com*