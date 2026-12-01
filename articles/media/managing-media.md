<!--
{
    "source": "https://docs.joomla.org/J4.x:Managing_Media",
    "title": "Zarz\u0105dzanie mediami",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

W Joomla media to obrazy i pliki, które pojawiają się jako ilustracje lub
łącza w artykułach, modułach, szablonach i tak dalej. Ważną cechą mediów
jest to, że są dostarczane bezpośrednio przez serwer internetowy, bez
przetwarzania przez kod Joomla. Jest to szybkie i wydajne. Należy również
pamiętać, że media są zwykle przechowywane w folderze **images** witryny
Joomla. Nie należy mylić go z folderem **media**, który zawiera pliki
JavaScript i arkusze stylów.

Obrazami i plikami zarządza się za pomocą komponentu Media Joomla. Pozwala
on organizować zawartość multimedialną w strukturze folderów, przesyłać
pojedyncze elementy, wykonywać podstawowe funkcje edycji obrazów oraz
umieszczać obrazy i łącza bezpośrednio w artykułach.

## Jak uzyskać dostęp

Z poziomu interfejsu administratora Joomla istnieje kilka sposobów otwarcia
komponentu Media:

- Wybierz **Treść → Media** z menu administratora.
- Wybierz **Panel witryny → Media** z pulpitu strony głównej.
- Wybierz **Treść CMS → Media** z ekranu edycji artykułu.

W dwóch pierwszych przypadkach komponent Media pojawia się na zwykłym
ekranie komponentu. W ostatnim przypadku pojawia się w oknie modalnym.

## Zrzut ekranu

Poniższy obraz przedstawia stronę Media zaraz po instalacji Joomla,
z wybranym folderem cassiopeia/sampledata. Dodano folder *files* do
przechowywania plików innych niż obrazy oraz dodatkowy folder o nazwie
*garbage*, aby zilustrować usuwanie folderu:

![Strona Media pokazująca przykładowe dane cassiopeia](../../../pl/images/media/managing-media/01-media-sample-data-cassiopeia.png)

## Zarządzanie folderami

Nazwy podfolderów w strukturze folderu images stają się częścią adresu URL
obrazu, dlatego ze względu na tworzenie łączy i optymalizację pod kątem
wyszukiwarek ważne jest, aby nazwy były zgodne z następującą konwencją:

- wyłącznie małe litery
- bez spacji i znaków interpunkcyjnych
- w razie potrzeby używaj znaku minus do tworzenia czytelnych słów, na
  przykład deciduous-trees zamiast deciduous_trees.

Przed utworzeniem dużej ilości zawartości witryny warto zastanowić się,
jak można kategoryzować zawartość, i być może utworzyć strukturę folderów
images podobną do struktury kategorii. W przeciwnym razie możesz skończyć
z bardzo dużą liczbą obrazów i plików w głównym folderze struktury images,
co utrudni zarządzanie nimi. Jeśli później zdecydujesz się przenieść obrazy
do lepszej struktury, trzeba będzie znaleźć łącza do tych obrazów
w artykułach i je zmienić. Może to być czasochłonne i zniechęcające zadanie!

### Nawigacja po folderach

Użyj struktury folderów w kolumnie **Lokalne**, aby wybrać folder. W
przedstawionym powyżej przypadku najpierw wybrano folder cassiopeia. To
ujawniło folder *sampledata*, który następnie wybrano, aby wyświetlić jego
zawartość.

Bieżąca lokalizacja jest również wskazywana na ścieżce nawigacyjnej nad
obrazami. W tym przypadku jest to **images → cassiopeia → sampledata**.

Po wybraniu innego folderu poprzedni folder na tym samym poziomie zostanie
zamknięty.

### Tworzenie folderu

- Wybierz folder nadrzędny, w którym ma zostać utworzony nowy folder.
- Wybierz przycisk **Utwórz nowy folder**.
- W wyskakującym oknie *Utwórz nowy folder* wprowadź nazwę folderu
  w polu **Nazwa folderu**.
- Kliknij przycisk **Utwórz**.
- Nowy folder pojawi się w wybranym folderze nadrzędnym wraz z
  zielonym komunikatem systemowym o powodzeniu.

### Usuwanie folderu

**Ostrzeżenie: usunięcie folderu spowoduje również usunięcie całej jego zawartości!**

- Wybierz folder nadrzędny folderu, który ma zostać usunięty, korzystając
  ze struktury katalogów wyświetlonej w sekcji **Lokalne**. Spowoduje to
  wyświetlenie wszystkich folderów i plików znajdujących się w folderze
  nadrzędnym.
- Umieść kursor nad folderem, który ma zostać usunięty, w obszarze mediów.
  Zmieni on kolor na szary, a w pobliżu lewego górnego rogu pojawi się
  przycisk.
- Wybierz ten przycisk. Pojawi się znacznik wyboru wskazujący, że folder
  został wybrany.
- Wybierz przycisk **Usuń** z paska narzędzi.
- W wyskakującym oknie dialogowym **Potwierdź usunięcie** wybierz przycisk
  **Usuń**. Folder zostanie usunięty wraz ze wszystkimi plikami,
  podfolderami i znajdującymi się w nich plikami.

Folder wybrany do usunięcia przedstawiono poniżej:

![Strona Media pokazująca folder garbage](../../../pl/images/media/managing-media/02-media-sample-data-garbage-select.png)

## Pasek narzędzi obszaru mediów

Jest to pasek nad listą obrazów, plików i folderów, zawierający
przyciski służące do wykonywania różnych zadań.

### Pole wyboru

Pole wyboru umożliwiające wybranie wszystkich elementów w folderze
wyświetlonym w obszarze mediów. Możesz użyć go, aby usunąć wszystkie
bieżące elementy bez usuwania folderu.

### Ścieżka nawigacyjna

Użyj nazw folderów nad obszarem mediów, aby cofać się w hierarchii folderów.

Kliknij dwukrotnie nazwę folderu w obszarze mediów, aby go otworzyć.

### Wyszukiwanie

Jeśli masz długą listę obrazów i plików, możesz wyszukiwać elementy
zawierające dowolną grupę znaków. Wyszukiwanie jest progresywne: w miarę
dodawania znaków do wyszukiwanej frazy lista jest ograniczana tylko do
elementów zawierających ten ciąg znaków.

### Powiększanie

Użyj przycisków powiększania, aby zwiększyć lub zmniejszyć rozmiar miniatur.
W zależności od rozmiaru ekranu obok siebie mogą być wyświetlane 2, 4, 6 lub 8
miniatur.

### Widok listy lub miniatur

W widoku miniatur wybierz symbol listy, aby przełączyć się do widoku listy. W
widoku listy wybierz symbol miniatur, aby przełączyć się do widoku miniatur. W
widoku listy zobaczysz między innymi informacje o rozmiarze i wymiarach obrazu.

### Ikona informacji

Wybierz ikonę informacji, aby otworzyć panel boczny wyświetlający informacje
o wybranym elemencie.

*Przetłumaczone przez openai.com*