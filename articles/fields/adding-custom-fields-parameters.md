<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Parametry p\u00f3l",
    "description": " ",
    "author": ""
}
-->

## Formularz wprowadzania danych pola

Na liście wyboru Typ w formularzu wprowadzania danych pola dostępnych jest 16 lub więcej typów pól. Większość pól formularza jest taka sama dla wszystkich typów pól, ale inne zmieniają się w zależności od wybranego typu. W tym artykule opisano wspólne parametry wszystkich pól. Formularz wprowadzania danych jest również taki sam dla pól **Artykuł**, **Kontakt** i **Użytkownik** oraz ich pól kategorii.

Lista pól będzie początkowo pusta. Aby rozpocząć, na przykład od pól artykułów:
* Wybierz **Nowe** z paska narzędzi na liście Artykuły: Pola.

Formularz składa się z pola Tytuł i czterech kart.

![Karta ogólna parametrów pola](../../../pl/images/fields/adding-custom-fields-parameters/01-fields-parameters-general-tab.png)

## Tytuł

Tytuł jest wyświetlany na stronie listy *Artykuły: Pola*, gdzie można go wybrać, aby otworzyć pole do edycji. Tytuł nie jest wyświetlany podczas tworzenia artykułu ani w witrynie. Jednak etykieta może zostać utworzona na podstawie tytułu i jest wyświetlana w formularzu wprowadzania danych artykułu oraz może być wyświetlana w widoku artykułu.

### Karta Ogólne

#### W lewym panelu:

- **Typ** Wybierz jeden z 16 typów pól z listy rozwijanej. Po zapisaniu pola ten typ jest stały. Nie można go później zmienić.
- **Nazwa** Nazwa będzie używana do identyfikowania pola. Pozostaw to pole puste, a Joomla wypełni je wartością domyślną na podstawie tytułu.
- **Etykieta** Użyj opisowej etykiety dla pola. Ten tekst nie podlega tłumaczeniu. Jeśli nie wprowadzisz tekstu etykiety, jako tekst etykiety zostanie użyty tekst tytułu.
- **Opis** Tekst wyświetlany jako podpowiedź opisująca przeznaczenie pola podczas wprowadzania danych. Ten tekst nie podlega tłumaczeniu i nie będzie wyświetlany w witrynie.
- **Wymagane** Ustaw na *Tak*, jeśli jest to pole obowiązkowe, które musi zostać wypełnione przed przesłaniem artykułu.
- **Używaj tylko w podformularzu** Wymagane wyjaśnienie [Do zrobienia]
- **Wartość domyślna** W razie potrzeby ustaw wartość domyślną. Ten tekst nie podlega tłumaczeniu.
- **Filtr** Wybierz jedną z dostępnych opcji z listy rozwijanej. Pole zostanie sprawdzone pod kątem zgodności z wybranym typem danych.
- **Maksymalna długość** Ustaw tę wartość, aby ograniczyć długość wprowadzanych danych tekstowych.

### W prawym panelu:

- **Status** Ustaw stan publikacji, wybierając spośród *Opublikowane*, *Nieopublikowane*, *Zarchiwizowane* lub *Przeniesione do kosza*.
  - Opublikowane: Pole jest widoczne podczas edycji artykułu lub kontaktu. Jest również widoczne w witrynie.
  - Nieopublikowane: Pole nie będzie widoczne dla użytkowników podczas edycji artykułu lub kontaktu.
  - Zarchiwizowane: Pole nie będzie już wyświetlane podczas edycji artykułu lub kontaktu. Można je otworzyć w menedżerze pól po ustawieniu filtra na zarchiwizowane.
  - Przeniesione do kosza: Pole zostało usunięte, ale nadal znajduje się w bazie danych. Można je trwale usunąć z bazy danych za pomocą funkcji Opróżnij kosz w Menedżerze pól.
- **Grupa pól** Wybierz Brak lub grupę wybraną z predefiniowanej listy. Grupy są wyświetlane jako osobne karty w formularzu wprowadzania danych artykułu.
- **Kategoria** Możesz przypisać pole do jednej lub większej liczby kategorii pól. Pamiętaj, że domyślna opcja *Wszystkie* nie obejmuje artykułów *bez kategorii*.
- **Dostęp** Poziom dostępu do wyświetlania tego pola.
- **Język** Wybierz język tego pola niestandardowego. Jeśli nie korzystasz z funkcji wielojęzyczności Joomla, pozostaw domyślną opcję *Wszystkie*.
- **Uwaga** Opcjonalne pole umożliwiające dodanie własnych notatek dotyczących pola.

### Karta Opcje

![Karta ogólna parametrów pola](../../../pl/images/fields/adding-custom-fields-parameters/02-fields-parameters-options-tab.png)

#### Opcje formularza

- **Symbol zastępczy** Tekst symbolu zastępczego, który będzie wyświetlany
wewnątrz pola niestandardowego jako wskazówka dotycząca danych wejściowych. Symbol zastępczy jest aktywny w zapleczu podczas
tworzenia artykułu. Nie jest wyświetlany w interfejsie witryny.
- **Klasa pola** Atrybuty klasy pola podczas jego renderowania.
Jeśli potrzebne są różne klasy, należy je wymienić, oddzielając spacjami.
- **Klasa etykiety (formularz)** Atrybuty klasy pola w formularzu edycji. Jeśli
potrzebne są różne klasy, należy je wymienić, oddzielając spacjami.
- **Edytowalne w** W której części witryny pole powinno być wyświetlane: Witryna,
Administrator czy Obie.
- **Atrybut Showon** Warunkowe wyświetlanie lub ukrywanie pola w zależności od
wartości innych pól. Składnia, której należy tutaj użyć, na przykład:
  - `list-of-items:value1[OR]list-of-items:value2`, gdzie
  - list-of-items: Nazwa wcześniej utworzonego pola, od którego zależy to pole.
  - value1: Wartość wymagana w polu listy elementów, aby to pole było wyświetlane.
  - [OR] Aby utworzyć wybór spośród wielu pól. W tym przykładzie to pole będzie
wyświetlane, gdy pole list-of-items będzie miało wartość value1 LUB value2.
  - [AND] Aby połączyć wiele pól. To pole będzie wyświetlane tylko wtedy, gdy
pola list-of-items będą miały wartości value1 ORAZ value2.
  - Można również użyć wartości „nie równa się”, jak w `list-of-items!:value1`. Składnia
spowoduje wyświetlenie tego pola tylko wtedy, gdy list-of-items nie będzie równe value1
  - Aby wyświetlić to pole, gdy pole list-of-items zostało zaznaczone i nie
ma pustej wartości, należy użyć składni `list-of-items!:` (bez określonej wartości).
  - Uwaga: Pola podformularzy obsługują nazwę list-of-items w inny sposób.
Jeśli utworzysz pole podformularza i dodasz to pole warunkowe do tworzonego
pola, musisz użyć `field[ID]` zamiast list-of-items,
gdzie ID to identyfikator pola list-of-items. Dlatego atrybut showon
tworzonego pola warunkowego musi mieć postać:
`field36:value1[OR]field36:value2`, gdzie 36 to identyfikator pola „Lista elementów”.
Wymaga to wyjaśnienia!

#### Opcje wyświetlania

- **Klasa wyświetlania** Klasa kontenera pola w wynikach.
- **Klasa wartości** Klasa wartości pola w wynikach.
- **Etykieta** Pokaż lub ukryj etykietę.
- **Klasa etykiety (wynik)** Klasa etykiety w wynikach, jeśli etykieta jest wyświetlana.
- **Automatyczne wyświetlanie** Joomla oferuje pewne zdarzenia treści, które są wywoływane
podczas procesu tworzenia treści. W tym miejscu można określić, jak pola niestandardowe
powinny być zintegrowane z treścią. Można wybrać *Po tytule*,
*Przed wyświetleniem treści*, *Po wyświetleniu treści* lub *Nie wyświetlaj automatycznie*.
- **Prefiks** Stały tekst wyświetlany przed polem, na przykład £.
- **Sufiks** Stały tekst wyświetlany po polu, na przykład EUR.
- **Układ** Wybierz układ spośród dostępnych szablonów i nadpisań.
- **Wyświetlaj tylko do odczytu** Wybierz spośród *Dziedzicz*, *Tak* lub *Nie*. Jeśli pole jest
tylko do odczytu (na przykład użytkownik nie ma odpowiedniego poziomu dostępu), czy pole
powinno być wyświetlane, czy ukryte.

#### Inteligentne wyszukiwanie

- **Indeks wyszukiwania** Wybierz opcję z listy. Ostrzeżenie: Po wybraniu opcji *Można wyszukiwać*
treść pola jest indeksowana z uprawnieniami wyświetlania elementu treści. Może to prowadzić do
nieoczekiwanego ujawnienia informacji.

### Karta publikowania

![Parametry pola — karta ogólna](../../../pl/images/fields/adding-custom-fields-parameters/03-fields-parameters-publishing-tab.png)

### Karta uprawnień

Uprawnienia dla każdej grupy użytkowników są oczywiste w przypadku działań *Usuń*, *Edytuj* i *Edytuj stan*. Uprawnienia określają, kto może wykonywać jakie działania na całym polu, takie jak usunięcie go, zmiana jego zawartości lub wycofanie publikacji.

![Parametry pola — karta ogólna](../../../pl/images/fields/adding-custom-fields-parameters/04-fields-parameters-permissions-tab.png)

Opcja *Edytuj wartość pola niestandardowego* może być myląca. Określa ona, kto może zmieniać zawartość pola. Domyślnie dla wszystkich grup z wyjątkiem grupy Super Users jest ustawiona na **Niedozwolone (dziedziczone)**. Dwa przykłady:

- **Niestandardowe dane rejestracji użytkownika** Załóżmy, że tworzysz pole użytkownika *Płeć*, które ma zostać dodane do formularza rejestracji użytkownika. Może to być lista lub przycisk radiowy umożliwiający użytkownikowi wybranie opcji Mężczyzna lub Kobieta. W takim przypadku uprawnienie dla grupy Publiczna musi być ustawione na *Dozwolone*. W przeciwnym razie użytkownik-gość nie będzie mógł wybrać płci. Ponieważ wszystkie pozostałe grupy dziedziczą uprawnienia z grupy Publiczna, zarejestrowany użytkownik będzie mógł zmienić wybór płci w profilu po zalogowaniu.
- **Komentarz do artykułu** Załóżmy, że chcesz umożliwić Autorowi dodanie komentarza do artykułu. Może to być pole tekstowe o ograniczonej długości. W takim przypadku uprawnienie dla grupy Autor musi być ustawione na *Dozwolone*. Grupy Redaktor i Wydawca odziedziczą to ustawienie po zapisaniu formularza. Grupy Kierownik i Administrator mają uprawnienia do edycji artykułów, ale nie mają uprawnień do edycji wartości pól niestandardowych, chyba że wartość dla grupy Kierownik również zostanie ustawiona na *Dozwolone*.

*Przetłumaczone przez openai.com*