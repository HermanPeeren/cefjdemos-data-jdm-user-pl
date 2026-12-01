<!--
{
    "source": "https://docs.joomla.org/J4.x:Media:_Options",
    "title": "Multimedia: Opcje",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Strona *Multimedia: Opcje* służy do kontrolowania przesyłania i przechowywania multimediów,
zarówno obrazów, jak i plików. **Uwaga:** z niektórymi typami plików wiążą się zagrożenia bezpieczeństwa
— mogą one stanowić sposób na włamanie.

Aby uzyskać dostęp do formularza *Multimedia: Opcje*, wybierz przycisk **Opcje** na
pasku narzędzi na stronie Multimedia. Pola są dobrze opisane i mają
wartości domyślne, które powinny być odpowiednie dla niemal wszystkich witryn. Zwykle
formularz opcji jest potrzebny tylko wtedy, gdy chcesz przechowywać pliki
oddzielnie od obrazów lub gdy używasz nietypowego formatu pliku, którego nie ma
na domyślnej liście.

## Zrzut ekranu

![Formularz opcji multimediów](../../../pl/images/media/media-options/01-media-options.png)

## Ścieżka do plików i folderów

Są to osobne elementy w formularzu konfiguracji, ale oba wskazują na
folder *images* w nowej instalacji Joomla. Jeśli chcesz przechowywać multimedia
niebędące obrazami oddzielnie (na przykład pliki PDF, arkusze kalkulacyjne i pliki tekstowe),
wykonaj następujące kroki:

1. Utwórz folder o nazwie *files* w katalogu głównym instalacji Joomla.
2. Włącz i skonfiguruj wtyczkę * FileSystem - Local*, zgodnie z opisem w
   artykule [Lokalizacje plików multimedialnych](jdocmanual?article=user/media/media-file-locations).
3. Wprowadź nazwę folderu, *files*, w polu *Ścieżka do folderu plików* formularza
   Opcje multimediów.

W formularzu Opcje wprowadź nazwę folderu w polu **Ścieżka do folderu
plików**. Upewnij się, że nie używasz nazwy istniejącego folderu systemowego
Joomla.

Po skonfigurowaniu będzie można wybierać między folderami obrazów i plików
w sekcji Lokalna widoku Multimediów.

![Strona multimediów](../../../pl/images/media/media-options/02-media-sample-data-cassiopeia.png)

## Dodatkowe typy obrazów lub dokumentów

Może się okazać, że nie można przesłać obrazu lub dokumentu. W takim przypadku sprawdź, czy
jego rozszerzenie znajduje się na liście *Dozwolone rozszerzenia*, czy znajduje się ono wśród
*Dozwolonych typów rozszerzeń* dla multimediów oraz czy należy do
*Dozwolonych typów MIME* (może być konieczne wyszukanie tej informacji). Wszystkie trzy elementy muszą być poprawne,
w przeciwnym razie przesyłanie zostanie odrzucone.
*Przetłumaczone przez openai.com*