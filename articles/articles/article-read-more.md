<!--
{
    "source": "https://docs.joomla.org/J4.x:Read_More_Links",
    "title": "Artyku\u0142: Edycja \u2014 Czytaj wi\u0119cej",
    "description": " ",
    "author": ""
}
-->

## Układy blogów i wyróżnionych artykułów

Te układy zazwyczaj wyświetlają tytuł artykułu i fragment tekstu jako
zajawkę pełnego artykułu. Użytkownik może wyświetlić cały artykuł,
wybierając odnośnik w tytule lub przycisk Czytaj więcej. Każdy z tych
elementów można wyłączyć lub włączyć w formularzu Artykuły: Opcje.

## Artykuły: Opcje

Aby ustawić odpowiednie opcje artykułów:

- Wybierz **Treść → Artykuły** z menu administratora.
- Wybierz przycisk **Opcje** na pasku narzędzi.
- Ustaw **Połączone tytuły** na **Tak**, aby używać tytułów jako odnośników. Lub ustaw
  **Nie**, aby korzystać tylko z przycisku Czytaj więcej.
- Ustaw **Odnośnik „Czytaj więcej”** na **Pokaż**, aby używać przycisku Czytaj więcej. Lub ustaw
  **Ukryj**, aby korzystać tylko z odnośnika w tytule.
- Ustaw **Czytaj więcej z tytułem** na **Pokaż**. Lub ustaw **Ukryj**, aby wyświetlać Czytaj więcej bez tytułu.
- Ustaw **Limit Czytaj więcej (znaki)** na odpowiednią liczbę (domyślnie
  jest to 100). Jest to liczba znaków wyświetlanych w przycisku Czytaj więcej
  po słowach `Czytaj więcej:`.
- Zapisz i sprawdź wynik w widoku witryny.

Możesz poeksperymentować z tymi ustawieniami, aby znaleźć odpowiednią
kombinację.

## Artykuły: Edycja

W przypadku pojedynczych artykułów możesz zmienić tekst Czytaj więcej. Na przykład
możesz go skrócić do `Czytaj dalej:` lub `Więcej:`:

- Wybierz **Treść → Artykuły** z menu administratora.
- Wybierz artykuł, który chcesz edytować.
- Wybierz kartę **Opcje**.
- Przewiń w dół do pola **Tekst Czytaj więcej** i wprowadź nowy tekst.
- Zapisz i sprawdź wynik w widoku witryny.

## Nadpisanie języka

Jeśli chcesz zmienić domyślny tekst przycisku Czytaj więcej,
postępuj w następujący sposób:

- Wybierz **System → Panel zarządzania → Nadpisania języka**.
- Wybierz **English (United Kingdom) - Site** z listy
  `Select Language and Client`.
- Wybierz przycisk **Nowy**.
- W formularzu Języki: Edycja nadpisania wprowadź **Read more** w polu
  Tekst wyszukiwania oraz Value w polu Search For.
- Wybierz **Search**.
- O nie! Okazuje się, że **Read more** jest używane w wielu różnych
  miejscach, z niewielkimi różnicami.
- Wybierz element o nazwie JGLOBAL_READ_MORE_TITLE, z wartością Read more: %s.
  Zostanie on skopiowany do sekcji Tworzenie nowego nadpisania formularza.
- Zmień tekst, ale **pamiętaj, aby zachować część %s**,
  ponieważ jest ona symbolem zastępczym tytułu.
- Zapisz i sprawdź widok witryny. Wszystkie przyciski Czytaj więcej powinny
  zawierać nadpisany tekst **z wyjątkiem** artykułów, w których tekst
  ustawiono bezpośrednio w artykule.

Niektóre inne miejsca, w których używane jest Czytaj więcej, znajdują się
w modułach i kanałach informacyjnych. Możesz zmienić niektóre z nich lub wszystkie!

*Przetłumaczone przez openai.com*