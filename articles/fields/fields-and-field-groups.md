<!--
{
    "source": "https://docs.joomla.org/J4.x:Fields_and_Field_Groups",
    "title": "Pola i grupy p\u00f3l",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Pola służą do wyświetlania dodatkowych atrybutów artykułów, kontaktów
lub użytkowników. Dane są wprowadzane w formularzu edycji w panelu
administracyjnym i wyświetlane w witrynie. Przykład:

Załóżmy, że piszesz artykuły o elementach przyrody, czasami o kwiatach,
a czasami o zwierzętach. Jednym z pól, które możesz chcieć zapisywać i wyświetlać
dla obu grup, jest nazwa łacińska, co wymaga pola tekstowego. Innym może być
siedlisko: las, staw, łąka itd., co wymaga listy rozwijanej.
W przypadku kwiatów możesz chcieć zapisywać porę kwitnienia za pomocą 4 pól wyboru,
po jednym dla każdej pory roku, albo 12 pól wyboru, po jednym dla każdego miesiąca.

Puste pola w formularzu wprowadzania danych nie są wyświetlane w witrynie, więc
możesz przechowywać wszystkie pola na jednej długiej liście. Zwykle jednak lepiej
jest używać kategorii dla artykułów, na przykład Kwiaty i Zwierzęta. Pola można
przypisać do więcej niż jednej kategorii. Pola Nazwa łacińska i Siedlisko
zostałyby więc przypisane do obu kategorii, ale Pora kwitnienia tylko do
kategorii Kwiaty.

Jeśli pole nie jest przypisane do grupy, pojawi się w formularzu edycji na karcie
Pola. Jeśli pole jest przypisane do grupy, pojawi się na karcie o tej nazwie.
Dla grupy Kwiaty odpowiednie byłoby więc utworzenie grupy pól o nazwie Dane kwiatów
(lub po prostu Kwiaty, chociaż używanie tej samej nazwy dla różnych elementów
może prowadzić do nieporozumień). Dla pozostałych wspólnych pól
możesz użyć grupy Przyroda.

## Praktyczny przykład — notatki o przyrodzie

W przypadku artykułów o przyrodzie kategoria artykułu i podkategorie dla poszczególnych
gałęzi świata organizmów żywych mogłyby wyglądać jak w poniższym przykładzie:

![Kategorie artykułów dotyczących przyrody](../../../pl/images/fields/fields-and-field-groups/01-categories-list.png)

Oto kilka oczywistych cech przyrody, na które warto zwrócić uwagę:

- Kategoria Przyroda jest przeznaczona dla artykułów dotyczących przyrody ogólnie,
  a nie konkretnych rodzajów roślin lub zwierząt.
- Podkategorie są przeznaczone dla artykułów bardziej szczegółowych i mogą wymagać
  własnych podkategorii.
- Wszystkie formy życia mają nazwy zwyczajowe i nazwy łacińskie.
- Kwiaty i drzewa mają porę kwitnienia, wysokość i szerokość, ale ptaki
  i ssaki nie.
- Ptaki mają rozpiętość skrzydeł i długość, podczas gdy ssaki mają wysokość i długość.
- Kolor może być stały lub zmienny.

Chodzi o to, że może być konieczne skonfigurowanie pól lub grup pól dla
wspólnych cech, takich jak Nazwa łacińska, oraz osobnych grup pól dla każdej kategorii
przyrody.

## Grupy pól

Tworzenie grup pól dla artykułów jest bardzo proste:

- Wybierz **Treść → Grupy pól** z menu administratora.
- Wybierz przycisk **Nowy** na pasku narzędzi.
- Wprowadź odpowiedni **Tytuł**.
- Wprowadź **Opis**. Pojawi się on pod polem w formularzu edycji artykułu,
  gdy wybrana jest opcja *Przełącz pomoc wbudowaną*.
- Wybierz **Zapisz i zamknij** na pasku narzędzi.

![Lista grup pól treści](../../../pl/images/fields/fields-and-field-groups/02-field-groups-list.png)

### Kolejność

W formularzu wprowadzania danych artykułu grupy pól pojawią się w kolejności
widocznej na tej liście. Przeciągaj i upuszczaj elementy, aby zmienić kolejność.

## Pola

Aby utworzyć nowe pole artykułu, wybierz **Treść → Pola** z menu
administratora i wypełnij formularz. Poniżej przedstawiono kilka przykładów.

### Tekst — nazwa łacińska

Zwróć uwagę, że na poniższym zrzucie ekranu to pole zostało przypisane do grupy
pól Przyroda oraz do kategorii Przyroda. Dzięki temu będzie zawsze wyświetlane
w artykułach należących do kategorii Przyroda i do dowolnej podkategorii.

![Pole tekstowe — nazwa łacińska w grupie Przyroda](../../../pl/images/fields/fields-and-field-groups/03-latin-name.png)

### Pola wyboru — pora kwitnienia

Pola wyboru pojawiają się w formularzu edycji artykułu, aby umożliwić zaznaczenie
pory kwitnienia. W widoku artykułu zostaną wyświetlone tylko te pozycje, które
zostały zaznaczone. Na przykład po zaznaczeniu opcji Wiosna i Lato dane wyjściowe
będą wyświetlać: Pora kwitnienia: Wiosna, Lato.

Zwróć uwagę, że na tym zrzucie ekranu pole zostało przypisane do grupy Kwiaty
oraz do kategorii Kwiaty. Powinno to zapewnić, że pole będzie obecne tylko
w artykułach dotyczących kwiatów.

![Pole wyboru — pora kwitnienia](../../../pl/images/fields/fields-and-field-groups/04-propagation.png)

### Kolor — Color

Dla uniknięcia nieporozumień: nazwa typu pola to Color (pisownia amerykańska),
natomiast etykieta w dokumentacji to Colour (pisownia brytyjska).

![Pole koloru](../../../pl/images/fields/fields-and-field-groups/05-colour.png)

Pole Kolor jest przypisane do grupy pól Przyroda i kategorii Przyroda,
ponieważ nie jest unikatowe dla kwiatów.

### Liczba całkowita — odporność

Odporność rośliny można przedstawić jako liczbę całkowitą od 1 do 7. Nie ma
pola dla liczby rzeczywistej, więc długość i szerokość mogą być liczbami
całkowitymi, a skala (cm, m lub stopy) może być uwzględniona w etykiecie.
Na karcie *Opcje* znajdują się ustawienia *Prefiks* i *Sufiks*. Jeśli nie ma
oczywistej górnej granicy, pozostaw pole *Ostatnie:* puste.

![Pole odporności](../../../pl/images/fields/fields-and-field-groups/06-hardiness.png)

Odporność RHS to właściwość zwykle stosowana do kwiatów!

Istnieje problem z polem liczby całkowitej. Zawsze ma ono wartość, więc zawsze
pojawia się w wynikach. Można obejść ten problem za pomocą nadpisania szablonu
dla *Wtyczki / Integer*. Można na przykład użyć wartości powyżej lub poniżej
oczekiwanych limitów, aby pominąć pole w wynikach.

## Formularz edycji artykułu

Po otwarciu formularza Artykuły: Nowy domyślną kategorią jest
Nieskategoryzowane, a karty formularza nie zawierają pozycji Pola i Kwiaty.
Wybierz kategorię Kwiaty, a formularz zostanie ponownie załadowany z tymi
kartami.

### Karta Przyroda

![Karta przyrody artykułu o dzwonku](../../../pl/images/fields/fields-and-field-groups/07-field-article-bluebell-nature-tab.png)

- **Nazwa łacińska** Jest to pole tekstowe, więc wystarczy wpisać nazwę łacińską dowolnej formy życia, której dotyczy artykuł. Kategoria Przyroda obejmuje jednak życie w ogólności, a także konkretne zwierzęta lub rośliny. Nie jest to więc pole *wymagane*.
- **Kolor** Pole wyboru koloru pozwala wprowadzić za pomocą klawiatury wartość koloru w formacie szesnastkowym lub wybrać kolor za pomocą narzędzia wyboru koloru. Liczba szesnastkowa ma postać xrrggbb, gdzie rr oznacza wartości czerwone, gg — zielone, a bb — niebieskie. W wynikach witryna wyświetla wartość szesnastkową, co nie jest zbyt pomocne!

### Karta Kwiaty

![Karta przyrody artykułu o dzwonku](../../../pl/images/fields/fields-and-field-groups/08-field-article-bluebell-flowers-tab.png)

- **Okres kwitnienia** Pole wyboru — dzwonki są dobrze znanymi kwiatami wiosennymi, więc zaznaczenie jednego pola wyboru jest właściwe.
- **Odporność** Pole liczby całkowitej. Występuje tu problem — nie ma dostępnej metody pozostawienia tego pola pustego. Dlatego jest ono zawsze obecne w wynikach, nawet w bardziej ogólnych artykułach o kwiatach, w których nie jest odpowiednie. Istnieje obejście tego problemu obejmujące nadpisanie szablonu.

## Wynik w witrynie

Spójrz na wynik widoczny w witrynie. W tym przykładzie utworzono pojedynczą pozycję menu artykułu:

![Widok artykułu o dzwonku w witrynie](../../../pl/images/fields/fields-and-field-groups/09-field-article-bluebell-site.png)

### Kolor szesnastkowy

Domyślnie wyświetlaną wartością danych jest kolor w formacie szesnastkowym, co nie jest zbyt użyteczne. Prostym rozwiązaniem jest utworzenie nadpisania szablonu dla wtyczki fields / color, co pokazano na powyższym zrzucie ekranu.

Po prostu zastąp ten wiersz:
```
echo htmlentities($value);
```

następującymi wierszami:
```
if (is_array($value)) {
  $list = [];
  foreach ($value as $v) {
    $x = htmlentities($v);
    $list[] = '<span class="ps-5 pe-5" style="background-color: ' . $x . ';">&nbsp</span> ' . $x;
    echo implode(', ', $list);
  }
} else {
    $x = htmlentities($value);
    echo '<span class="ps-5 pe-5" style="background-color: ' . $x . ';">&nbsp</span> ' . $x;
}
```

Wartość szesnastkowa zostanie poprzedzona próbką koloru z kolorem tła odpowiadającym tej wartości.

*Tłumaczenie wykonane przez openai.com*