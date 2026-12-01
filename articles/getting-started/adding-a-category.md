<!--
{
    "source": "https://docs.joomla.org/J4.x:Getting_Started:_Adding_a_Category",
    "title": "Dodawanie kategorii",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Właściciele witryn internetowych, którzy mają więcej niż kilka artykułów, powinni
zastanowić się, jak najlepiej prezentować treści, aby ułatwić nawigację. Na
przykład jeśli masz zoo, muzeum, kolekcję minerałów lub po prostu duży ogród,
możesz mieć do opisania około 1000 okazów. Jeden artykuł dla każdego
okazu, wraz ze zdjęciami, wymaga pewnej struktury organizacyjnej. Gdyby
artykuły były plikami, prawdopodobnie umieściłbyś je w hierarchii plików. W
systemie CMS artykuły nie są plikami, ale kategorie zapewniają podobną,
drzewiastą strukturę. Przykład:

| Kategoria  | Podkategorie                           |
|------------|----------------------------------------|
| Ssaki      | Małpy człekokształtne, Małpy, Kopytne, Psy, Koty |
| Gady       | Węże, Jaszczurki, Krokodyle, Żółwie    |
| Płazy      | Żaby, Ropuchy                          |
| Ptaki      | Drapieżne, Kaczki, Mewy, Łuszczaki, Sikory |
| Stawonogi  | Pająki, Motyle, Pszczoły, Szarańcza    |
| Ryby       | Rekiny, Łososie, Dorsze, Śledzie, Makrele |

Podkategorie również mogą mieć kolejne podkategorie. Maksymalna możliwa do
opanowania głębokość wydaje się wynosić około siedmiu poziomów. W przypadku
powyższej tabeli muzeum mogłoby dodać więcej
kategorii nadrzędnych:

```text
nature -> life -> animals -> mammals...
nature -> life -> plants -> trees...
nature -> minerals...
history -> egypt...
science -> astronomy...
science -> chemistry...
```

Wyobraź sobie, ile okazów posiada muzeum narodowe lub muzeum w małym mieście!

## Typy pozycji menu

Istnieje kilka typów pozycji menu zaprojektowanych do pracy z kategoriami:

- **Blog kategorii** Jest to układ strony zawierający jeden lub dwa wyróżnione
  zajawki artykułów, często o szerokości całej strony, następnie kilka kolejnych
  zajawek artykułów w dwóch lub trzech kolumnach, a na końcu mechanizm
  paginacji umożliwiający przejście do kolejnych artykułów w tej samej
  kategorii. Zajawka to treść znajdująca się przed podziałem strony, często
  pierwszy jeden lub dwa akapity. Strona *Startowa* witryny jest
  często blogiem kategorii obejmującym *Wszystkie kategorie*. Układ
  *Wyróżnione artykuły* jest podobny do bloga kategorii i często również
  jest używany jako strona startowa.
- **Lista kategorii** Jest to układ listy wyświetlający listę
  artykułów w kategorii. Może być wyświetlany z filtrem wyszukiwania
  umożliwiającym wyszukiwanie artykułów według tytułu, autora, liczby
  odsłon, tagów lub miesiąca publikacji.
- **Lista wszystkich kategorii w drzewie kategorii artykułów** Ten układ wyświetla
  drzewo kategorii zaczynające się od wybranego rodzica. Każda gałąź jest
  zwijana i rozwijana, a układ ten jest najbardziej przydatny w przypadku
  dużych, złożonych struktur drzew kategorii.

Pozycje menu zostaną omówione w późniejszym artykule.

## Tworzenie kategorii

Poniższy przykład wykorzystuje kategorię Ssaki, zainspirowaną powyższą listą,
aby pokazać, jak utworzyć nową kategorię:

![Formularz edycji kategorii](../../../pl/images/getting-started/adding-a-category/01-article-category-edit.png)

- Wybierz pozycję **Treść** z menu administratora, aby ją rozwinąć.
- Wybierz ikonę **+** obok pozycji menu *Kategorie*, aby otworzyć
  formularz edycji kategorii.
- Formularz **Artykuły: Nowa kategoria** ma tylko jedno pole obowiązkowe:
  *Tytuł*, w tym przypadku *Ssaki*.
- Pole **Opis** jest opcjonalne, ale najlepiej je wypełnić, ponieważ jest
  używane na niektórych listach. Przykład:<br>
  *Ssaki to zwierzęta stałocieplne, które rodzą żywe młode.*
- Pole **Nadrzędna** określa, czy jest to kategoria główna
  (-Brak nadrzędnej-) czy podkategoria wybrana z listy kategorii.
- Wybierz **Zapisz i zamknij**, aby powrócić do strony listy **Artykuły: Kategorie**.

Ta kategoria jest teraz dostępna do użycia z artykułami.

*Przetłumaczone przez openai.com*

