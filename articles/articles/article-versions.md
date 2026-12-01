<!--
{
    "source": "https://docs.joomla.org/Help4.x:Components_Version_History",
    "title": "Artyku\u0142: Wersje",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

W formularzu edycji artykułu Joomla za każdym razem, gdy artykuł zostanie zapisany, 
automatycznie tworzona jest nowa wersja. Liczbę wersji przechowywanych dla każdego
artykułu można ustawić na stronie *Artykuły: Opcje*, na karcie *Układ edycji*. Wartość
domyślna to 10. Należy pamiętać, że nie jest to karta *Opcje* strony *Artykuły: Edytuj*.
Bieżąca wersja jest zwykle ostatnią zapisaną wersją.

Jedną lub więcej wersji można oznaczyć jako *Zachowaj na zawsze*. Takie wersje nie będą 
automatycznie usuwane, nawet jeśli maksymalna liczba wersji zostanie przekroczona.

Okno dialogowe *Wersje* służy do zarządzania wcześniejszymi wersjami
edytowanego elementu. Podobne historie wersji są dostępne dla artykułów, 
banerów i klientów, kontaktów, kanałów informacyjnych, notatek użytkownika oraz wszystkich kategorii.

Uwaga: Pola niestandardowe nie są przechowywane w różnych wersjach.

## Jak uzyskać dostęp

Podczas edycji elementu wybierz przycisk **Wersje** na pasku narzędzi.

## Zrzut ekranu

![Okno dialogowe wersji](../../../pl/images/articles/article-versions/01-articles-versions.png)

## Nagłówki kolumn

- **Pole wyboru** To pole wyboru służy do zaznaczania lub odznaczania wszystkich widocznych wersji
  na liście. Jeśli zaznaczone jest dowolne pole wyboru, przyciski paska narzędzi zostają aktywowane
  i można ich użyć do wykonania działania na zaznaczonych elementach.
- **Data** Godzina i data zapisania wersji. Kliknięcie tego
  łącza otwiera podgląd tej wersji w wyskakującym oknie. Należy
  pamiętać, że po jednej z dat będzie znajdować się symbol gwiazdki.
  Oznacza to, że jest to wersja, która jest obecnie zapisana i
  edytowana.
- **Notatka wersji** Podczas edycji elementu można wprowadzić
  notatkę wersji. Można jej użyć, aby pamiętać, jakie informacje
  zawiera dana wersja. Jeśli przed zapisaniem elementu wprowadzono notatkę wersji,
  będzie ona wyświetlana w tej kolumnie.
- **Zachowaj na zawsze** Ta kolumna pokazuje, czy wersja została oznaczona jako Zachowaj na zawsze. Zwykle każda wersja będzie przechowywana
  zgodnie z ustawieniami na stronie opcji komponentu. Domyślne
  ustawienia określają przechowywanie maksymalnie 10 wcześniejszych wersji elementu. W
  takim przypadku, gdy zapiszesz element, który ma już 10 zapisanych wersji,
  najstarsza wersja zostanie usunięta. Jeśli wersja zostanie oznaczona jako Zachowaj na zawsze,
  nie będzie liczona jako jedna z zapisanych wersji i nie zostanie
  usunięta po osiągnięciu maksymalnej liczby. Aby przełączyć opcję Zachowaj na zawsze
  na włączoną lub wyłączoną, zaznacz pole wyboru wersji, a następnie wybierz przycisk *Włącz/wyłącz zachowywanie*
  na pasku narzędzi.
- **Autor** Użytkownik, który zapisał tę wersję.
- **Liczba znaków** Łączna liczba znaków zapisanych w tej wersji. 
  Obejmuje ona nazwy kolumn bazy danych, a także znaki elementu.

## Pasek narzędzi

U góry strony zobaczysz pasek narzędzi pokazany na
powyższym zrzucie ekranu. Dostępne funkcje to:

- **Przywróć** Bieżąca wersja elementu jest oznaczona gwiazdką
  po prawej stronie daty. Jeśli chcesz przywrócić jedną z pozostałych zapisanych
  wersji, zaznacz pole wyboru żądanej wersji i wybierz przycisk
  *Przywróć*. Bieżąca wersja elementu zostanie zastąpiona wybraną wersją, a ekran edycji
  zostanie ponownie załadowany z przywróconą wersją w edytorze.
- **Podgląd** Aby wyświetlić podgląd wersji, wybierz element w kolumnie Data 
  albo zaznacz pole wyboru i kliknij przycisk Podgląd. W osobnym oknie
  przeglądarki zostanie wyświetlona wybrana wersja elementu, podobnie jak na 
  poniższym zrzucie ekranu. Po obejrzeniu wersji zamknij okno przeglądarki.
![Okno dialogowe podglądu wersji](../../../pl/images/articles/article-versions/02-articles-versions-preview.png)

- **Porównaj** Aby porównać dwie wersje i zobaczyć, co zostało zmienione, kliknij
  pola wyboru przy każdej z wersji, a następnie kliknij przycisk
  Porównaj. Zostanie otwarte nowe okno przeglądarki, jak pokazano na poniższym
  zrzucie ekranu. Pierwsza kolumna zawiera nazwę pola, druga — starszą wersję, 
  trzecia — nowszą wersję, a ostatnia kolumna wyróżnia różnice 
  między obiema wersjami.
![Okno dialogowe porównywania wersji](../../../pl/images/articles/article-versions/03-articles-versions-compare.png)

- **Włącz/wyłącz zachowywanie** Ten przycisk umożliwia włączenie lub wyłączenie funkcji
  Zachowaj na zawsze dla wersji. Zwykle najstarsza wersja elementu
  zostanie automatycznie usunięta po przekroczeniu maksymalnej liczby wersji (ustawionej
  w opcjach komponentu). Jeśli ustawisz właściwość Zachowaj na zawsze
  dla wersji, nigdy nie zostanie ona automatycznie usunięta.
- **Usuń** Ten przycisk umożliwia ręczne usunięcie jednej lub większej liczby
  wersji. Zaznacz pola wyboru wersji, które chcesz usunąć, a następnie
  wybierz przycisk Usuń. Pamiętaj, że nie powoduje to *usunięcia* edytowanego
  elementu. Usuwana jest tylko wybrana wersja elementu.

*Przetłumaczone przez openai.com*