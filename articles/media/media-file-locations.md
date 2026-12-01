<!--
{
    "source": "https://docs.joomla.org/J6.x:Media_File_Locations",
    "title": "Lokalizacje plik\u00f3w multimedialnych",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Domyślnie Joomla przechowuje zarówno obrazy użytkowników, jak i pliki dokumentów w folderze */images*
instalacji Joomla. Żadne odnośniki do takich plików multimedialnych nie są bezpośrednio 
przetwarzane przez Joomla. Serwer internetowy wysyła je po zażądaniu przez przeglądarkę.

Jeśli masz dużo dokumentów, możesz przechowywać je w oddzielnym folderze,
najlepiej w folderze */files*, również w katalogu głównym witryny Joomla.

Aby skonfigurować lokalizację plików oddzielną od obrazów, najpierw utwórz
nowy folder w katalogu głównym instalacji, na przykład **files**.
Pamiętaj, że będzie on częścią odnośnika URL, dlatego powinien być zapisany małymi literami
i nie może zawierać spacji ani znaków interpunkcyjnych.

### Wtyczka FileSystem - Local

Znajdź wtyczkę *FileSystem - Local* na liście wtyczek i otwórz ją. Dodaj
nowo utworzony folder *files* do listy miejsc, w których możesz przechowywać pliki multimedialne.
Wystarczy kliknąć przycisk + i wybrać **files** z listy dostępnych
folderów.

![Wtyczka systemu plików](../../../pl/images/media/media-file-locations/01-plugin-group-file-system-local.png)

Opcja **Utwórz miniatury** ustawiona na **Tak** powoduje tworzenie małych obrazów
o maksymalnej wysokości lub szerokości 200 pikseli w folderze media/cache/com_media/thumbs
z taką samą strukturą folderów jak folder multimediów. Powinno to znacznie zwiększyć szybkość wyświetlania folderu zawierającego wiele obrazów. Nie jest to potrzebne w przypadku plików,
ponieważ są one reprezentowane przez ikony.

Upewnij się, że wtyczka jest włączona. **Zapisz i zamknij**.

*Przetłumaczone przez openai.com*