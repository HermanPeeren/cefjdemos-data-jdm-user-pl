<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Tables",
    "title": "Artyku\u0142: Edycja \u2014 Tabele",
    "description": " ",
    "author": ""
}
-->

## Informacje o tabelach

W HTML tabele składają się z wierszy i kolumn komórek. Na przykład
prosta tabela może składać się z 4 wierszy i 4 kolumn, co daje 16 komórek.
Komórki można jednak łączyć poziomo lub pionowo, aby tworzyć dość złożone
struktury tabel. Tabele mają również mniej oczywiste elementy, takie jak
nagłówek, treść, stopka i podpisy. Tabele mogą być zagnieżdżane!

Domyślnie komórki tabeli rozszerzają się, aby pomieścić swoją zawartość. Jedyne
style wynikają ze znaczników tabeli: domyślnie komórki nagłówka (`<th>`) mają
pogrubiony, wyśrodkowany tekst, podczas gdy komórki danych (`<td>`) mają zwykły,
wyrównany do lewej tekst.

Tabele powinny być używane wyłącznie dla danych ściśle tabelarycznych, takich jak
rozkład jazdy lub kalendarz, w przypadku których ważne jest zachowanie struktury
wierszy i kolumn. Tabel nie należy używać do układu strony, na przykład do
umieszczania obrazów lub tekstu obok siebie.

Więcej informacji można znaleźć w następujących artykułach:

- [Podstawy tabel](https://developer.mozilla.org/en-US/docs/Learn/HTML/Tables/Basics)
- [Zaawansowane funkcje i dostępność](https://developer.mozilla.org/en-US/docs/Learn/HTML/Tables/Advanced)
- [Stylizowanie tabel](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Styling_tables)

Tabele stanowią dylemat! Jeśli wstawisz tabelę za pomocą narzędzi tabel TinyMCE,
będzie ona wyglądać dobrze w ekranie edycji i w witrynie, ale układ zostanie
osiągnięty za pomocą wbudowanych stylów CSS, które mogą być obszerne i trudne do
edytowania. Jeśli tabela zostanie wstawiona jako czysty HTML, wynik nie będzie
wyglądał dobrze w edytorze tekstu TinyMCE, ale będzie można wykorzystać klasy
Bootstrapa i uzyskać znacznie lepszy wygląd w witrynie. Obie metody opisano
poniżej.

## Wstawianie tabeli za pomocą narzędzi TinyMCE

Aby rozpocząć pracę z tabelą:

- Otwórz artykuł, który chcesz edytować.
- Umieść kursor w pustym wierszu, w którym ma pojawić się tabela.
- Wybierz przycisk *Tabela* w pierwszym wierszu narzędzi TinyMCE.
- W menu rozwijanym wybierz opcję Tabela, a następnie przesuń kursor, aby określić
  liczbę wierszy i kolumn. Można w tym celu używać również strzałek klawiatury.
- Wybierz ostatnią komórkę w macierzy 4 × 4.
- Wypełnij komórki tabeli.

Opcje edycji:

- Możesz wstawić wiersz powyżej lub poniżej wybranej komórki.
- Możesz wstawić kolumnę przed wybraną komórką lub za nią.
- Możesz usunąć wiersz lub kolumnę.
- Możesz przeciągać obramowania kolumn, aby zmieniać ich szerokość lub wysokość.
- Możesz scalać komórki — przeciągnij nad komórkami, aby je zaznaczyć, a następnie
  użyj opcji Table -> Cell - > Merge cells.
- Możesz wybrać właściwości tabeli, w tym szerokość, styl i kolor obramowania oraz
  kolor tła.

Jeśli użyjesz przycisku Przełącz edytor, zobaczysz, że układ jest osiągany za
pomocą deklaracji stylów wbudowanych w każdym wierszu i każdej komórce. Oto krótki przykład"

```html
<table style="border-collapse: collapse; width: 100%; height: 96px;" border="1"><colgroup><col style="width: 24.9735%;"><col style="width: 24.9735%;"><col style="width: 24.9735%;"><col style="width: 24.9735%;"></colgroup>
<tbody>
<tr style="height: 24px;">
<td style="height: 24px;">Day</td>
<td style="height: 24px;">Morning</td>
<td style="height: 24px;">Afternoon</td>
<td style="height: 24px;">Evening</td>
</tr>
<tr style="height: 24px;">
<td style="height: 24px;">Tuesday</td>
<td style="height: 24px;">Welcome</td>
<td style="height: 24px;">Presentations</td>
<td style="height: 24px;">BBQ</td>
</tr>
...
</tbody>
</table>
```

## Wstawianie tabeli jako HTML

Jeśli wolisz, możesz zrezygnować ze stylów wbudowanych i użyć klas Bootstrapa.
Musisz zmodyfikować tabelę utworzoną za pomocą narzędzi tabel TinyMCE lub wpisać ją
samodzielnie. Wyglądałaby ona tak:

```html
<div class="table-responsive">
<table class="table table-striped table-bordered table-group-divider">
<thead>
<tr>
<th>Day</th>
<th>Morning</th>
<th>Afternoon</th>
<th>Evening</th>
</tr>
</thead>
<tbody class="table-group-divider">
<tr>
<th>Tuesday</th>
<td>Welcome</td>
<td>Presentations</td>
<td>BBQ</td>
</tr>
...
</tbody>
</table>
</div>
```

W tym przypadku klasy Bootstrapa mają następujące działanie:

- `table` — stosuje kilka stylów, aby nadać tabeli estetyczny, standardowy układ.
- `table-striped` — naprzemienne wiersze są ciemne i jasne.
- `table-bordered` — dodaje obramowania do komórek.
- `table-group-divider` — dodaje pogrubioną linię nad elementem.
- `table-responsive` — pozwala przewijać szeroką tabelę od lewej do prawej.

Poniższy zrzut ekranu witryny przedstawia tabelę programu konferencji
z domyślnymi stylami wbudowanymi TinyMCE oraz podobną tabelę ze stylami
Bootstrapa:

![Przykładowe tabele](../../../pl/images/articles/article-tables/01-articles-site-tables.png)

Więcej opcji znajdziesz w dokumentacji Bootstrapa dotyczącej [tabel](https://getbootstrap.com/docs/5.3/content/tables/).

## Na zakończenie

Możesz umieścić kod HTML tabeli w module niestandardowym i dołączyć ten moduł
do artykułu. W artykule pojawi się on jako `{loadmoduleid xx}`, gdzie xx to
identyfikator modułu.

*Przetłumaczone przez openai.com*

