<!--
{
    "source": "https://docs.joomla.org/J4.x:Favicons",
    "title": "Favikony",
    "description": " ",
    "author": ""
}
-->

## Favikony Joomla!

Favikony to małe ikony wyświetlane na karcie przeglądarki obok
nazwy witryny. W pobliżu początku pliku index.php szablonu znajdują się trzy
instrukcje wczytujące favikony na stronę:
```php
    // Browsers support SVG favicons
    $this->addHeadLink(HTMLHelper::_('image', 'joomla-favicon.svg', '', [], true, 1), 'icon', 'rel', ['type' => 'image/svg+xml']);
    $this->addHeadLink(HTMLHelper::_('image', 'favicon.ico', '', [], true, 1), 'alternate icon', 'rel', ['type' => 'image/vnd.microsoft.icon']);
    $this->addHeadLink(HTMLHelper::_('image', 'joomla-favicon-pinned.svg', '', [], true, 1), 'mask-icon', 'rel', ['color' => '#000']);
```

W przypadku szablonu Cassiopeia Joomla będzie szukać favikon w
następujących lokalizacjach:

1.  **media/templates/site/cassiopeia/images** – nie ma ich tam, więc
    Joomla sprawdzi następną lokalizację.
2.  **media/system/images** – znajdują się tam, więc Joomla użyje ich
    z tej lokalizacji.

Jeśli chcesz używać własnych favikon zamiast favikon Joomla, prześlij je
do pierwszej lokalizacji:
**media/templates/site/cassiopeia/images**. Możesz to zrobić za pomocą
formularza Szablony: Dostosuj. Nie zostaną one zmienione przez żadną aktualizację
szablonu Cassiopeia.

Favikony są czasami używane w większych rozmiarach i w miejscach innych niż
karta przeglądarki. Na przykład poniżej znajduje się zrzut ekranu fragmentu strony
startowej Firefoksa pokazujący niektóre ulubione lokalizacje użytkownika:

![przykłady favikon ze strony startowej Firefoksa](../../../en/images/templates/favicons/01-favicons-firefox-start-collection.png)

Wszystkie nowoczesne przeglądarki obsługują ikony SVG, dlatego należy potraktować
utworzenie ikony SVG priorytetowo.

## Informacje o SVG

SVG to skrót od Scalable Vector Graphics (skalowalna grafika wektorowa). Plik SVG zawiera
tekst w formacie definiującym położenie i kształty linii, ich kolory,
kolory wypełnienia i tak dalej. Poniższy zrzut ekranu przedstawia plik
*joomla-favicon.svg* otwarty w edytorze tekstu. Numery wierszy są tworzone
przez edytor tekstu. Nie występują one w pliku. Długie wiersze przedstawiają krzywe
i zostały tutaj skrócone na potrzeby wyświetlania.

![zawartość tekstowa favikony Joomla](../../../en/images/templates/favicons/02-favicons-joomla-favicon-svg-text.png)

Do utworzenia pliku SVG potrzebujesz odpowiedniej aplikacji, takiej jak
Inkscape. Programy do grafiki rastrowej, takie jak Photoshop lub The GIMP,
nie będą odpowiednie. Jeśli wolisz zaprojektować ikonę w programie do grafiki
rastrowej albo masz istniejące rastrowe logo, które można dostosować do ikony,
możesz zaimportować wynikowy plik PNG do Inkscape i obrysować go tam,
aby utworzyć plik SVG. Obraz użyty do obrysowania należy usunąć po zakończeniu
obrysowywania!

Samo utworzenie favikony SVG wykracza poza zakres tego artykułu.
Utworzenie standardowego pliku *favicon.ico* na podstawie pliku
*joomla-favicon.svg* jest bardzo proste — wiele stron internetowych oferuje taką
usługę bezpłatnie.

## Jak utworzyć favikony

Jeśli chcesz utworzyć własne favikony, najlepszym sposobem jest
utworzenie favikony SVG, a następnie użycie narzędzia internetowego do wygenerowania
na jej podstawie wszystkich pozostałych formatów. W tym przykładzie potrzebna jest ikona
pasująca do szablonu potomnego o nazwie Cassiopeia Green. Ikona powinna być kwadratowa
i niezbyt skomplikowana, ponieważ minimalny rozmiar wyświetlania wynosi 16 × 16 pikseli.
Niektóre urządzenia wymagają wyższych rozdzielczości, takich jak 32 × 32 lub 180 × 180,
a Google zaleca wielokrotności 48 × 48 pikseli. Jeśli zaczniesz od SVG, nie musisz
martwić się o żadną z tych kwestii — po prostu utwórz prawie kwadratowy obraz
z odpowiednim projektem. W tym przykładzie favikoną będą litery
*J4* w kolorze ciemnozielonym.

### Inkscape

Inkscape to bezpłatna, otwartoźródłowa, wieloplatformowa aplikacja do grafiki wektorowej
służąca do pracy z plikami SVG. Działa w systemach Linux, Mac i
Windows. Przejdź do witryny Inkscape (inkscape.org), aby pobrać
wersję dla swojej platformy. Poniższe ilustracje przedstawiają ekran Inkscape
w trakcie wykonywania poniższych instrukcji.

![inkscape z przygotowywaną favikoną](../../../en/images/templates/favicons/03-favicons-inkscape-favicon.png)

### Tworzenie pliku SVG

1.  Uruchom Inkscape i ustaw wygodny rozmiar okna: wybierz Widok /
    Powiększenie / Powiększ stronę
2.  Wybierz narzędzie Tekst, oznaczone literą A na lewym pasku narzędzi
3.  Wybierz Arial, Normalny, 48 i px
4.  Przeciągnij, aby zdefiniować pole w dowolnym miejscu strony
5.  Wpisz tekst: J4
6.  Wybierz Widok / Powiększenie / Powiększ zaznaczenie
7.  Wybierz Ścieżka / Obiekt w ścieżkę — nie nastąpi żadna widoczna
    zmiana, ale słowa nie są już tekstem
8.  Wybierz Plik / Właściwości dokumentu
9.  Wybierz Zmień rozmiar do zawartości
10. Pomniejsz widok, aby uzyskać lepszy podgląd — upewnij się jednak, że
    wszystkie litery są nadal zaznaczone
11. Ustaw wartość w polu wysokości na taką samą jak w polu szerokości.
    Wpisz ją!
12. Zamknij okno dialogowe Właściwości dokumentu
13. Ponownie wybierz Widok / Powiększ stronę — znaki muszą znajdować się
    na środku
14. Wybierz Edycja / Zaznacz wszystko
15. Obiekty / Wyrównaj i rozmieść
16. Przesuń zaznaczenie jako grupę / Względem strony / Wyśrodkuj na osi
    poziomej — powinien nastąpić ruch J4 do pionowego punktu środkowego
17. Wybierz Wypełnienie i kontur po prawej stronie — prawy panel ma
    listę rozwijaną oznaczoną szewronem skierowanym w dół
18. W panelu Wypełnienie i kontur wybierz Wypełnienie oraz pierwszy
    wypełniony kwadrat
19. W panelu RGB wpisz `006400ff` w polu RGBA w pobliżu prawego dolnego
    rogu — jest to kod stylu CSS *darkgreen*
20. Plik / Zapisz
21. W oknie dialogowym Zapisywanie wpisz odpowiednią nazwę pliku, na
    przykład `green-favicon-j4.svg`
22. Wybierz odpowiednią lokalizację, na przykład
    *~/Documents/joomla-dev/svgs*
23. Z listy rozwijanej u dołu formularza wybierz Optimised SVG (*.svg*).
24. Wybierz *Zapisz*
25. Wybierz *OK* dla wszystkich ustawień domyślnych w formularzu
    Optimised SVG Output
26. Zamknij edytowany plik SVG — pojawi się możliwość zapisania obrazu
    w formacie Inkscape, ale nie jest to konieczne.

### Edycja pliku SVG za pomocą edytora tekstu

Uruchom ulubiony edytor tekstu, aby wprowadzić zmiany, które nie były
możliwe w Inkscape.

1.  Otwórz nowo utworzony plik SVG — zauważ, że pierwszy wiersz zawiera
    deklarację XML
2.  Możesz usunąć drugi wiersz — komentarz zawierający tekst Created with
    Inkscape
3.  Jeśli występuje, możesz usunąć wiersz zawierający informację, że nie
    ma tekstu
4.  Otwórz oryginalny plik joomla-favicon.svg — znajduje się on w
    *joomla_root/media/system/images*
5.  Skopiuj blok stylów i wklej go do swojego pliku SVG w wierszu
    następującym po deklaracji SVG
6.  Zamknij oryginalny plik *joomla-favicon-svg*, aby uniknąć jego
    przypadkowych zmian
7.  W bloku stylów własnego pliku SVG zmień `path {fill: \#000;}`
    na `path {fill: \#006400;}`, czyli wartość w tym wierszu
8.  Usuń `fill="#006400"` z tego wiersza
9.  Zapisz plik
10. Otwórz obraz w przeglądarce. W przypadku Firefoksa wybierz Plik /
    Otwórz plik...

Obraz powinien być widoczny w przeglądarce. Przykład przedstawia J4 o
rozmiarze 47 pikseli kwadratowych. Następnym etapem jest utworzenie
pozostałych potrzebnych typów ikon przy użyciu nowo utworzonego pliku SVG
jako wzorca.

### Przetwarzanie online

Przejdź do witryny Real Favicon Generator.
Dostępne są także inne witryny, ale ta wydaje się szczególnie kompleksowa.

1.  Wybierz przycisk *Select your Favicon image*
2.  Witryna wyświetli obraz wzorcowy. Pojawi się również komunikat *Your
    picture is not square (688x512). We can fix this by adding transparent
    margins*
3.  Wybierz przycisk *Continue with this picture* znajdujący się pod
    obrazem wzorcowym.
4.  Dla kilku typów ikon dostępne są podformularze z jasnoniebieskim tłem
    — wypełnij każdy z nich, sprawdzając, czy podgląd Ci odpowiada.
5.  Najlepiej pozostawić domyślne ustawienia Favicon Generator Options,
    chyba że wiesz, że potrzebujesz innych. Wyjątek:
6.  W polu Path wybierz opcję I cannot ... i wpisz:
    *media/templates/site/cassiopeia-green/images*
7.  Wybierz przycisk *Generate your Favicons and HTML Code*
8.  Po krótkim opóźnieniu pojawi się nowy formularz; wybierz przycisk
    Download your package: *Favicon* package
9.  Zapisz pobrany plik ...
10. Zaznacz i skopiuj blok odsyłaczy, aby zapisać go w wybranym miejscu.
11. Zamknij witrynę przetwarzania online

Pobrany plik to archiwum *zip* zawierające 10 elementów: *favicon.ico*,
*safari-pinned-tab.svg*, sześć plików PNG, *browserconfig.xml* oraz
*site.webmanifest*.

### Wdrożenie

Aby używać standardowego zestawu faviconów Joomla, należy zmienić nazwy
ikon i przenieść je do katalogu
*joomla_root/media/templates/site/yourtemplate/images*:

- Nazwę głównego obrazu SVG, *green-favicon-j4.svg*, należy zmienić na
  *joomla-favicon.svg*
- Nazwę pobranego pliku *safari-pinned-tab.svg* należy zmienić na
  *joomla-favicon-pinned.svg*
- Pobrany plik *favicon.ico* wystarczy przenieść

### Blok odsyłaczy

Skopiowany wcześniej blok odsyłaczy zawiera:

```html
<link rel="apple-touch-icon" sizes="180x180" href="media/templates/site/cassiopeia-green/images/apple-touch-icon.png">
<link rel="icon" type="image/png" sizes="32x32" href="media/templates/site/cassiopeia-green/images/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="media/templates/site/cassiopeia-green/images/favicon-16x16.png">
<link rel="manifest" href="media/templates/site/cassiopeia-green/images/site.webmanifest">
<link rel="mask-icon" href="media/templates/site/cassiopeia-green/images/safari-pinned-tab.svg" color="#5bbad5">
<link rel="shortcut icon" href="media/templates/site/cassiopeia-green/images/favicon.ico">
<meta name="msapplication-TileColor" content="#ffc40d">
<meta name="msapplication-config" content="media/templates/site/cassiopeia-green/images/browserconfig.xml">
<meta name="theme-color" content="#ffffff">
```

Prawdopodobnie nie musisz z niego korzystać!

*Przetłumaczone przez openai.com*