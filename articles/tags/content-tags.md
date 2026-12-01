<!--
{
    "source": "https://docs.joomla.org/J4.x:How_To_Use_Content_Tags_in_Joomla",
    "title": "Tagi",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Tagi zapewniają łatwy w użyciu i wydajny sposób organizowania oraz wyświetlania treści. 
**Komponent Tagi** umożliwia używanie poszczególnych tagów w różnych typach 
treści, w tym w artykułach, kategoriach, kontaktach i kanałach informacyjnych. Umożliwia także tworzenie tagów nadrzędnych i podrzędnych.

W przeciwieństwie do **kategorii** Joomla, gdzie do elementu można przypisać tylko jedną kategorię, do pojedynczego elementu można przypisać wiele tagów, ale przypisywanie tagów do elementów nie jest wymagane.

Po otagowaniu elementu określonym tagiem kliknięcie przycisku tagu przy treści wyświetlającej tagi przeniesie do strony zawierającej listę wszystkich elementów, które zostały oznaczone tym konkretnym tagiem. Z tego powodu tagi są często używane jako sposób prezentowania *filtrowanych* list treści.

Tagi można dodawać w kilku miejscach, co zapewnia elastyczność podczas ich tworzenia.

## Uwagi

Przed rozpoczęciem należy rozważyć przeznaczenie tagów w witrynie, zwłaszcza jeśli inni użytkownicy będą dodawać treści. Jeśli tagi nie będą prawidłowo dodawane i zarządzane, mogą przynieść skutek odwrotny do zamierzonego. Typowe problemy obejmują dodawanie przez autorów treści nowych, niepotrzebnych tagów oraz błędnie napisanych nazw tagów. Niektórzy administratorzy witryny mogą zdecydować się na zmianę uprawnień dostępu, tak aby tylko określeni użytkownicy mogli dodawać nowe tagi.

Poniższy zrzut ekranu przedstawia tagi używane w witrynie zawierającej artykuły o obiektach światowego dziedzictwa UNESCO. W tym przypadku każdy tag ma charakterystyczny kolor. 

![strona listy tagów](../../../pl/images/tags/content-tags/01-tags-example.png)

Po utworzeniu tagów będą one wyświetlane jako odnośniki w otagowanych elementach. Style i pozycje tagów są definiowane przez szablon witryny. Często mają one formę przycisków lub etykiet.

Wyświetlanie tagów można wyłączyć dla poszczególnych artykułów lub wszystkich artykułów! Może się to wydawać nielogiczne, ale jest to przydatna funkcja, gdy tagi są używane na przykład do filtrowania treści na potrzeby określonych zastosowań.

## Lista tagów

- Wybierz **Komponenty → Tagi** z menu administratora.

Ten zrzut ekranu przedstawia tagi w strukturze używanej w wielojęzycznej witrynie.
Każdy język ma listę tagów z tagiem językowym jako elementem nadrzędnym. 
Tag nadrzędny jest używany w modułach *Popularne tagi* i *Podobne tagi*.

![strona listy tagów](../../../pl/images/tags/content-tags/02-tags-list.png)

Niezależnie od sposobu utworzenia tagów można je znaleźć na tej liście.

- Wybierz przycisk **Nowy** na pasku narzędzi, aby utworzyć nowy tag.
- Wybierz **Tytuł** tagu, aby edytować istniejący tag.

### Karta Szczegóły tagu

![formularz edycji tagu, karta opcji pokazująca klasy CSS Bootstrapa](../../../pl/images/tags/content-tags/03-edit-tag-details-tab.png)

- **Tytuł** To jedyne *wymagane* pole. 
- **Alias** Jest tworzony na podstawie tytułu podczas zapisywania.
- **Opis** Zawsze najlepiej dodać opis. Jest on wyświetlany w formularzach administratora i może być pomocny, gdy używanych jest wiele tagów.
- **Nadrzędny** Pozostaw ustawienie *Brak*, jeśli jest to tag, który nie ma elementu nadrzędnego. Możesz też wybrać tag nadrzędny z listy, aby utworzyć tag podrzędny.
- **Status** To pole jest domyślnie ustawione na *Opublikowano*. Można ustawić status *Nieopublikowano*, *Zarchiwizowano* lub *Przeniesiono do kosza*.
- **Dostęp** Poziom dostępu jest domyślnie ustawiony na Publiczny.
- **Notatka** i **Notatka wersji:** W razie potrzeby możesz dodać notatki.
- **Zapisz i zamknij** Jeśli tworzysz wiele tagów, możesz wybrać **Zapisz i utwórz nowy**, aby utworzyć nowy tag.

### Karta Opcje

- **Układ** Do wyboru może być kilka układów. Możesz też utworzyć własny układ za pomocą nadpisania szablonu.
- **Klasa CSS odnośnika tagu** Domyślnie tagi są wyświetlane jako niebieski przycisk. Możesz tutaj wprowadzić deklaracje klas, aby dostosować wygląd tagów i nadać różnym tagom różne kolory. Przykład: `bg-danger-subtle border border-danger` to klasy Bootstrapa, które tworzą różowy przycisk z czerwoną ramką.
- **Obraz zajawki i pełny obraz** Ustaw obrazy dla tagu — obraz zajawki dla listy tagów i/lub pełny obraz dla strony tagu.

![formularz edycji tagu, karta opcji pokazująca klasy CSS Bootstrapa](../../../pl/images/tags/content-tags/04-edit-tag-options-tab.png)

### Karta Publikowanie

- Ustaw metadane strony tagu na potrzeby optymalizacji pod kątem wyszukiwarek (SEO).

## Alternatywne metody tworzenia

### Z poziomu artykułu

Możliwe jest dodawanie nowych tagów podczas tworzenia lub edytowania artykułu. Na karcie Treść artykułu w polu **Tagi** wprowadź nazwę nowego tagu i naciśnij **Enter**, aby zapisać tag i przypisać go do artykułu.

### Z poziomu kategorii

Tagi można dodawać podczas tworzenia lub edytowania kategorii. Na karcie **Kategoria** wprowadź nazwę tagu w polu **Tagi** i naciśnij **Enter**, aby utworzyć nowy tag i przypisać go do kategorii.

### Z poziomu kontaktu

Tagi można dodawać podczas tworzenia lub edytowania kontaktu. Na karcie **Nowy/Edytuj kontakt** wprowadź nazwę tagu w polu **Tagi** i naciśnij **Enter**, aby utworzyć nowy tag i przypisać go do kontaktu. Nowe tagi można także dodawać podczas tworzenia kategorii kontaktów.

### Z poziomu kanału informacyjnego

Tagi można dodawać podczas tworzenia lub edytowania nowego kanału informacyjnego. Na karcie 
**Nowy/Edytuj kanał informacyjny** wprowadź nazwę tagu w polu **Tagi** i naciśnij
**Enter**, aby utworzyć i przypisać nowy tag. Nowe tagi można również dodawać podczas 
tworzenia kategorii kanałów informacyjnych.

## Zarządzanie tagami

Wszystkie nowe tagi dodane w dowolnym miejscu Joomla pojawią się na liście tagów.
Użyj listy tagów, aby znaleźć, otworzyć i dostosować ustawienia tagów.

Listą można zarządzać na kilka sposobów:

- Wyszukaj tag, wpisując całość lub część jego tytułu albo aliasu w polu wyszukiwania.
- Zmień kolejność listy, przeciągając i upuszczając elementy, aby zoptymalizować kolejność wyświetlania.
- Opublikuj lub wycofaj publikację tagów za pomocą przycisku w kolumnie Status.
- Wybierz jeden lub więcej tagów i użyj przycisku **Działania**, aby opublikować, wycofać publikację, zarchiwizować, odblokować lub usunąć zaznaczone tagi.
- Wybierz jeden lub więcej tagów i użyj przycisku **Działania → Zbiorczo**, aby ustawić język lub poziom dostępu.

## Wyświetlanie tagów

Po utworzeniu tagów w witrynie można ich używać w treści oraz w modułach, takich jak **Popularne tagi** i **Podobne tagi**. Poniższe przykłady pokazują, jak mogą one wyglądać w witrynie korzystającej z domyślnego szablonu **Cassiopeia**.

![tagi wyświetlane w artykule oraz w modułach popularnych i podobnych tagów](../../../pl/images/tags/content-tags/05-tag-modules-site-view.png)

Po wybraniu jednego z tagów zostanie wyświetlona strona zawierająca listę
wszystkich elementów przypisanych do tego tagu:

![przykład użycia tagów w witrynie — czarny labrador](../../../pl/images/tags/content-tags/06-items-with-cultural-site-tag.png)

Lista elementów to przefiltrowana lista treści witryny zawierających wybrany tag.
Aby ułatwić znajdowanie elementów w miarę powiększania się listy, dostępne jest pole filtrowania. 
Można również ustawić liczbę wyników wyświetlanych w jednym widoku.

## Konfiguracja tagów

Poszczególne tagi dziedziczą ustawienia z opcji komponentu Tagów. Wybierz przycisk 
**Opcje** na pasku narzędzi strony listy tagów, aby wyświetlić dostępne domyślne 
opcje tagów.

Opcje konfiguracji komponentu Tagów można zastąpić na poziomie elementu treści i/lub elementu menu.

## Wskazówki

- Pamiętaj, że tagi są używane w wielu typach treści.
- Do elementu można dodać więcej niż jeden tag.
- W razie wątpliwości użyj przycisku Pomoc na pasku narzędzi.

*Przetłumaczone przez openai.com*