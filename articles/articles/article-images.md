<!--
{
    "source": "https://docs.joomla.org/Adding_an_image_to_an_article",
    "title": "Artyku\u0142: Edycja \u2014 Obrazy",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Należy pamiętać, że obrazy w dokumentach internetowych są przechowywane
oddzielnie od tekstu HTML. Gdy żądana jest strona internetowa, przeglądarka najpierw
pobiera tekst oraz oddzielne pliki pomocnicze, takie jak arkusze stylów i
skrypty JavaScript. Obrazy są pobierane później. Często przeglądarka i serwer
internetowy uzgadniają, którą wersję obrazu pobrać, aby dopasować ją do rozmiaru
i rozdzielczości ekranu przeglądarki. Dostępne jest nawet rozszerzenie Joomla,
które tworzy kilka wersji obrazu nadrzędnego w różnych rozmiarach i
formatach, aby zwiększyć szybkość dostarczania i renderowania.

Obrazy są osadzane na stronach internetowych przez umieszczanie odpowiednio
sformatowanych odnośników. Istnieją dwa różne mechanizmy umieszczania obrazów w artykułach:

- Karta *Treść* formularza edycji umożliwia wstawienie jednego lub większej liczby odnośników do obrazów
  bezpośrednio w tekście artykułu. Jest to temat tego artykułu.
- Karta *Obrazy i odnośniki* formularza edycji umożliwia dodanie obrazu jako
  *Obrazu wprowadzającego* lub *Obrazu pełnego artykułu*, albo obu tych obrazów. Zostało to omówione
  w osobnym artykule [Obrazy i odnośniki](jdocmanual?article=user/articles/article-images-and-links).

Warto rozróżnić obrazy lokalne i zdalne:

- **Obrazy lokalne** znajdują się w tej samej witrynie co instalacja Joomla,
  zazwyczaj w folderze *images*. Odnośniki do obrazów nie muszą zawierać
  protokołu i nazwy domeny, ponieważ są one pobierane z ustawień witryny.
- **Obrazy zdalne** znajdują się w innym miejscu w internecie. W odnośniku muszą
  zawierać protokół i nazwę domeny. Korzystanie ze zdalnych obrazów przez
  tzw. *hot-linking* może być dozwolone dzisiaj, ale już nie jutro. Korzystanie ze zdalnych
  obrazów bez pozwolenia jest uznawane za złą etykietę, a nawet kradzież.

## Dodawanie obrazu lokalnego

Najlepszym sposobem wstawiania obrazów lokalnych jest użycie przycisku **CMS Treść → Media**
  na pasku narzędzi edycji TinyMCE. Otwiera on okno dialogowe Media, które umożliwia
  wybranie dowolnego obrazu z folderu obrazów witryny.

**Ważne:** Najpierw umieść kursor w miejscu, w którym ma pojawić się obraz. Może
  to być początek lub koniec akapitu albo pusty akapit.

![Okno dialogowe mediów](../../../pl/images/articles/article-images/01-articles-edit-images-media.png)

W oknie dialogowym przejdź do obrazu, którego chcesz użyć, i wybierz go. Po
wybraniu pojawi się formularz z prośbą o podanie dodatkowych danych.

- **Opis obrazu (tekst alternatywny)** Jest to ważne ze względów dostępności
  i zgodności ze standardami internetowymi.
- **Klasa obrazu** Jeśli obraz jest używany bez podpisu, można tutaj zastosować niestandardowe
  klasy. Na przykład *float-end ms-2 mb-1* wyrówna obraz do prawej i opływanie go tekstem z marginesami
  po lewej stronie i poniżej, aby zapobiec dotykaniu obrazu przez tekst.
- **Klasa elementu Figure** Jeśli ustawiono podpis, do elementu Figure można
  zastosować klasę wyrównania, jeśli jest potrzebna. Należy pamiętać, że w szablonie Cassiopeia marginesy są stosowane 
  do elementu figure przez arkusz stylów szablonu, dlatego wystarczą klasy *float-start* lub *float-end*.
- **Podpis elementu Figure** Włącza podpis wyświetlający zawartość tego
  pola jako podpis pod obrazem.

**Ważne:** Jeśli pole *Podpis elementu Figure* jest puste, obraz zostanie wstawiony
w tagu `<img...>`, a pole *Klasa elementu Figure* nie będzie używane. Jeśli
pole *Podpis elementu Figure* zawiera tekst, tag `<img...>` zostanie opakowany w
tagi `<figure>...</figure>`. Najbardziej przydatne klasy to *float-start*
i *float-end*, które umieszczają obraz po lewej lub prawej stronie strony, a
tekst opływa go.

Wybierz przycisk *Wstaw media*, aby wstawić obraz. Ekran Wstaw obraz
zostanie zamknięty, a obraz będzie wyświetlany w edytorze. Możesz również
wybrać przycisk *Anuluj*, aby opuścić ekran Wstaw obraz.

**Wskazówka:** wybierz przycisk Przełącz edytor, aby zobaczyć zastosowane style obrazu i
elementu Figure. Aby przenieść element figure lub img, może być konieczne wycięcie go i wklejenie.

### Używanie przeciągania i upuszczania obrazów lokalnych

Możesz przeciągnąć obraz z pulpitu lub przeglądarki plików bezpośrednio do
tekstu artykułu, a obraz zostanie przesłany do folderu mediów i umieszczony
w artykule. Jedynym problemem jest to, że wszystkie przesłane w ten sposób obrazy zostaną umieszczone
w tym samym folderze mediów. 

Położenie *Katalogu obrazów* używanego do przesyłania oraz to, czy ta funkcja
jest włączona (domyślnie jest włączona), ustawia się w Opcjach konfiguracji TinyMCE.

## Dodawanie odnośnika do obrazu zdalnego

Jeśli obraz, którego chcesz użyć, nie znajduje się w folderze images instalacji
Joomla, potrzebna jest nieco inna procedura.

- Wybierz **Wstaw → Obraz** na pasku narzędzi TinyMCE, aby otworzyć okno dialogowe.
- W polu **Źródło** wstaw adres URL obrazu.
- Wypełnij pozostałe pola zgodnie z potrzebami.
- Karta **Zaawansowane** udostępnia opcje formatowania stosowane jako style wbudowane. Wypróbuj wartości 1rem, 2, groove.

![Okno dialogowe wstawiania obrazu](../../../pl/images/articles/article-images/02-articles-edit-images-external-image.png)

### Używanie przeciągania i upuszczania do wstawiania zdalnych linków do obrazów

Możesz przeciągnąć i upuścić link do obrazu ze zdalnej witryny internetowej bezpośrednio
do tekstu artykułu. Pamiętaj jednak, że może to również skopiować kod HTML
kontenera obrazu wraz z deklaracjami klas, które nie są prawidłowe w Twojej witrynie.

## Przesyłanie obrazów za pomocą okna dialogowego Media

Możesz przesyłać nowe obrazy do folderu obrazów ze strony 
*CMS Content -> Media*.

- Otwórz okno dialogowe Media i przejdź do folderu, w którym chcesz
  przechowywać nowe obrazy dla bieżącego artykułu.
- Wybierz przycisk Upload w lewym górnym rogu ekranu Media, aby otworzyć
  przeglądarkę plików.
- Wybierz pliki obrazów, które chcesz przesłać. Wybierz opcję Open w przeglądarce
  plików, aby potwierdzić wybór. Uwaga: wygląd i układ przeglądarki plików zależy
  od używanej przeglądarki i systemu operacyjnego.
- Wybrane pliki pojawią się w kolejności alfabetycznej na ekranie Media/Image.
- Po zakończeniu przesyłania u góry ekranu pojawi się zielone powiadomienie
  z potwierdzeniem.

Możesz teraz wybrać i wstawić przesłany obraz tak jak wcześniej.

*Przetłumaczone przez openai.com*