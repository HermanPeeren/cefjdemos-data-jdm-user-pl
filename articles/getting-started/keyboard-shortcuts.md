<!--
{
    "source": "https://docs.joomla.org/Keyboard_Shortcuts",
    "title": "Skr\u00f3ty klawiaturowe",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Klawiatury można używać w interfejsie administratora do wywoływania niektórych
czynności zwykle wykonywanych za pomocą myszy lub panelu dotykowego. Na przykład
istnieją skróty klawiaturowe umożliwiające zapisanie bieżącej strony, przejście do
*Pulpitu głównego* lub otwarcie formularza *Opcje*. 

Dostępny jest przegląd wszystkich skrótów, otwierany przez sekwencyjne wybranie
klawiszy **J** i **X** (nie jednocześnie i bez używania klawisza Shift,
zwykle używanego do wpisywania wielkich liter). Jeśli nie zmienisz ustawień
wtyczki, musisz nacisnąć klawisze w ciągu 2 sekund.

Funkcja jest domyślnie włączona. Można ją wyłączyć lub skonfigurować
w sekcji **Administrator → System → Wtyczki → System - Skróty klawiaturowe**. 
Obecnie jedynym ustawieniem jest limit czasu: jak długo system będzie czekał
na następne naciśnięcie klawisza. Domyślnie czeka 2000 milisekund (2 sekundy).

## Domyślne skróty w Joomla

- J + A - Zapisuje bieżącą zawartość
- J + S - Zapisuje i zamyka
- J + Q - Anuluje bieżącą stronę
- J + N - Naciska przycisk *Nowy*
- J + F - Ustawia fokus na polu wyszukiwania
- J + O - Przechodzi do opcji
- J + H - Otwiera okno pomocy (może wywołać ostrzeżenie przeglądarki dotyczące wyskakujących okien)
- J + M - Przełącza pasek menu
- J + X - Wyświetla listę dostępnych skrótów
- J + D - Przechodzi bezpośrednio do pulpitu głównego

## Skróty innych firm - informacje dla deweloperów

Inni deweloperzy również mogą dodawać własne skróty. Wtyczka Joomla wywołuje
zdarzenie *onLoadShortcuts*, które może być również używane przez inne
wtyczki. Zdarzenie należy dodać do listy *getSubscribedEvents* wewnątrz
wtyczki. Przypisana funkcja może wyglądać następująco:

```php
    public function onLoadShortcuts(EventInterface $event): void {
       $shortcuts = $event->getArgument('shortcuts');
       $exampleShortcuts = array('example' => (object)['shortcut' => 'E', 'title' => 'Great Example', 'selector' => '#menu-collapse']);
       $event->setArgument('shortcuts',  array_merge($shortcuts, $exampleShortcuts));
    }
```

Zwróć szczególną uwagę na część array_merge: jeśli istniejące już
skróty nie zostaną połączone z nowymi, stare zostaną
nadpisane.

Deweloperzy mogą dostarczyć tablicę obiektów skrótów:

    { shortcut: string, selector: string, title: string }

- *Shortcut* musi być wejściem z klawiatury, rozdzielonym znakami plus, np.
  `Y` lub `ALT + Z + 7` (obecnie nie jest stosowane żadne filtrowanie). Należy pamiętać,
  że każda sekwencja skrótów będzie rozpoczynać się od **J**.
- *Selectors* to selektory CSS lub adresy URL określające element docelowy. Jeśli
  jest to element wejściowy, skrót ustawia fokus, tak jak ma to miejsce
  w przypadku pola wyszukiwania. W przeciwnym razie element zostanie kliknięty
  lub wywołany zostanie adres URL.
- *Title* będzie wyświetlany w przeglądzie. Może to być na przykład nazwa
  elementu docelowego.

## Powody używania J + X

Niektórzy mogą zastanawiać się nad decyzją o użyciu skrótów sekwencyjnych lub
**J** jako klawisza początkowego zamiast Ctrl lub czegoś innego. Główne powody
to dostępność i unikanie zakłóceń powodowanych przez inne oprogramowanie. Na
przykład *Ctrl + S* byłby wygodny do zapisywania artykułu, ale jest już
używany przez przeglądarki. To samo może dotyczyć czytników ekranowych lub
menedżerów haseł. Dlatego bezpieczniejszą opcją było użycie czegoś specyficznego
dla Joomla, takiego jak **J** na początku.

Kolejnym problemem jest to, że nie zawsze można nacisnąć więcej
niż jeden klawisz jednocześnie. System Windows ma do tego tryb Klawiszy trwałych,
ale działa on tylko w przypadku klawiszy modyfikujących, takich jak Shift, Ctrl
i Alt. Dlatego wtyczka od samego początku używa sekwencyjnego wprowadzania,
co sprawia, że może z niej korzystać więcej osób, nawet bez pomocy
trybów systemu operacyjnego.

*Przetłumaczone przez openai.com*

