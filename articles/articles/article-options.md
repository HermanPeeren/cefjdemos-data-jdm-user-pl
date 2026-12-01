<!--
{
    "source": "https://docs.joomla.org/J6.x:_Article_Options",
    "title": "Artyku\u0142: Edycja \u2014 Opcje",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Słowo *Opcje* jest niejednoznaczne w Joomla!. Czasami jest używane
zamiennie ze słowem *Parametry*, a większość widoków list komponentów ma na
pasku narzędzi przycisk *Opcje*. Prowadzi on do strony Opcje, na której ustawia
się parametry dotyczące całego komponentu. Ponadto wiele formularzy edycji
elementów komponentów ma kartę oznaczoną etykietą *Opcje*, służącą do ustawiania
parametrów dotyczących pojedynczego elementu.

Ten artykuł dotyczy karty *Opcje* w formularzu *Artykuł: Edycja*. W tym miejscu
ustawia się parametry wpływające na ogólny wygląd edytowanego artykułu. Opcje
dotyczące artykułów jako całości zostały omówione w osobnym artykule.

## Zrzut ekranu

Karta *Opcje* formularza *Artykuł: Edycja* zawiera serię paneli, w których
najczęściej można wybrać *Użyj globalnych (Ukryj lub Pokaż)*, *Ukryj* lub
*Pokaż*. Poniższy częściowy zrzut ekranu przedstawia ogólny układ.

![Karta opcji edycji artykułu](../../../pl/images/articles/article-options/01-articles-edit-options-tab.png)

## Panel Układ

Artykuł lub jego część może być wyświetlany jako pojedyncza strona albo
w układzie bloga kategorii kontrolowanym przez pozycję menu. W pozycji menu
typu blog większość pól układu ma opcje *Użyj globalnych*, *Tak/Nie* lub
*Pokaż/Ukryj* oraz *Użyj ustawień artykułu*. Opcje w tym panelu nie mają wpływu
na układy bloga, chyba że w pozycji menu wybrano opcję *Użyj ustawień artykułu*.

W przeciwnym razie opcje te wpływają na wygląd pojedynczego artykułu,
który jest edytowany.

- **Układ** W domyślnej instalacji oferowane są dwie pierwsze opcje:
  - **---Z opcji globalnych--- / Użyj globalnych** Odnosi się to do ustawienia
    *Artykuły: Opcje*, dostępnego po kliknięciu przycisku *Opcje* na pasku
    narzędzi widoku listy *Artykułów*. Wartość *Wybierz układ* jest ustawiona
    na *Domyślny*.
  - **---Z komponentu--- / Domyślny** Odnosi się to do ustawienia w sekcji
    *Artykuły: Opcje*. W domyślnej instalacji jest ono w praktyce takie samo
    jak opcja *Użyj globalnych*. Jeśli jednak istnieje nadpisanie o nazwie
    default.php, zostanie ono użyte jako układ.
  - **---Z szablonu cassiopeia--- / nazwa nadpisania** Jeśli utworzono
    nadpisanie szablonu o nazwie innej niż *default*, pojawi się ono tutaj
    i można je wybrać jako alternatywny układ.
- **Tytuł** Zwykle wyświetla się tytuł artykułu, ale w niektórych sytuacjach
  może to być niewłaściwe. Wybierz *Ukryj*, aby pominąć tytuł artykułu
  w wyświetlaniu strony.
- **Połączone tytuły** Domyślnie tytuł artykułu jest łączem do artykułu
  w układach bloga lub listy. To ustawienie jest kontrolowane przez pozycję
  menu. Można ustawić *Użyj globalnych (Tak)*, *Użyj ustawień artykułu*,
  *Nie* lub *Tak*. Jeśli w pozycji menu wybrano *Użyj ustawień artykułu*,
  zostanie użyta wartość *Połączone tytuły* z artykułu. W przeciwnym razie
  to ustawienie nie ma wpływu. Jeśli tytuł nie jest połączony, można użyć
  łącza *Czytaj więcej*, aby uzyskać dostęp do artykułu z układu bloga
  lub listy.
- **Tagi** Pokaż lub ukryj tagi na stronie pojedynczego artykułu.
- **Tekst wprowadzający** Pokaż lub ukryj tekst wprowadzający na stronie
  pojedynczego artykułu. W niektórych sytuacjach można chcieć użyć zupełnie
  innego tekstu wprowadzającego w układach bloga i pominąć go w pełnym tekście
  artykułu.
- **Położenie informacji o artykule** Odnosi się do bloku informacji o artykule,
  zatytułowanego *Szczegóły* i zawierającego informacje o *Autorze*,
  *Kategorii*, *Opublikowano* oraz *Odsłonach*. Domyślnie jest on umieszczony
  nad tekstem artykułu. Ustaw wartość *Poniżej*, aby przenieść go pod tekst
  artykułu w widoku pojedynczego artykułu. Jeśli ustawiono *Podział*, element
  *Odsłony* zostanie przeniesiony pod tekst artykułu.
- **Tytuł informacji o artykule** Pokaż lub ukryj słowo *Szczegóły* nad listą
  informacji o artykule w widoku pojedynczego artykułu.

## Panel Kategoria

Pola w tym panelu działają zgodnie z oczekiwaniami. W widokach bloga ustawienia
pozycji menu mają pierwszeństwo, chyba że wybrano *Użyj ustawień artykułu*.

- **Kategoria** Pokaż lub ukryj nazwę kategorii.
- **Połącz kategorię** Połącz (Tak lub Nie) nazwę kategorii. Jeśli ustawiono
  *Tak*, nazwa kategorii prowadzi do jej bloga kategorii.
- **Kategoria nadrzędna** Jeśli ustawiono Tak, kategoria nadrzędna pojawi się
  jako osobny element nad Kategorią w informacjach artykułu *Szczegóły*
  w układzie pojedynczego artykułu.
- **Połącz kategorię nadrzędną** Jeśli ustawiono Tak, nazwa kategorii nadrzędnej
  prowadzi do strony jej bloga kategorii.

## Panel Powiązania

Ten panel jest dostępny tylko w witrynach wielojęzycznych.

- **Powiązania** Jeśli ustawiono Pokaż, w informacjach o artykule zostanie
  umieszczony dodatkowy element rozpoczynający się od *Dostępne również:*,
  a następnie flagi reprezentujące wersje tego artykułu dostępne w innych
  językach.
- **Używaj flag obrazów** Ten element pojawia się, jeśli dla *Powiązań*
  ustawiono *Pokaż*. Domyślna wartość *Tak* wyświetla przyciski jako flagi
  języków. Alternatywna wartość *Nie* wyświetla przyciski jako kody języków,
  na przykład *en-GB*.

## Panel autora

- **Autor** Pokaż lub ukryj nazwę autora tego artykułu w widoku pojedynczego
  artykułu. Wiersz w informacjach o artykule brzmi:
  *Napisane przez: Nazwa autora*
- **Link do strony kontaktowej autora** Tak lub nie, aby połączyć Nazwę autora ze
  stroną kontaktową autora, jeśli taka istnieje.

## Panel daty

Artykuły Joomla przechowują kilka dat. Jeśli są wyświetlane, każda z poniższych
dat pojawia się jako osobny wiersz w informacjach o artykule dla pojedynczego
artykułu. Pamiętaj, że układy bloga używają ustawień z pozycji menu, chyba że
jest ona ustawiona na *Użyj ustawień artykułu*. Format daty to 03 listopada 2024,
ale można go zmienić ...[ToDo]

- **Data utworzenia** Domyślnie ukryta.
- **Data modyfikacji** Domyślnie ukryta.
- **Data publikacji** Domyślnie wyświetlana.

## Panel opcji

- **Nawigacja** W przypadku artykułu będącego jednym z wielu artykułów w
  kategorii pod tekstem artykułu znajdują się przyciski *Poprzedni* i *Następny*,
  umożliwiające przejście do poprzedniej lub następnej strony. Jeśli ustawiono
  *Ukryj*, przyciski nawigacyjne nie są wyświetlane na stronach pojedynczego
  artykułu.
- **Wyświetlenia** Całkowita liczba wyświetleń artykułu jako pojedynczego
  artykułu, wyświetlana na liście informacji o artykule.
- **Linki dla nieuprawnionych** Wpływa to na układy bloga, dlatego odpowiednia
  pozycja menu bloga kategorii musi mieć wartość *Opcje: Linki dla
  nieuprawnionych* ustawioną na *Tak* lub *Użyj ustawień artykułu*. Następnie,
  jeśli dla tego artykułu opcja *Dostęp* jest ustawiona na *Zarejestrowani*,
  a ustawienie w artykule nie ma wartości *Nie*, *Tekst wprowadzający*
  artykułu będzie wyświetlany w układzie bloga, ale etykieta przycisku
  *Czytaj więcej* będzie brzmiała *Zarejestruj się, aby przeczytać więcej...*.
  Kliknięcie linku *Czytaj więcej* będzie wymagało zalogowania się, aby
  wyświetlić pełną treść artykułu.
- **Pozycja linków** Dotyczy rozmieszczenia linków na karcie Obrazy i linki:
  Link A, B i C. Domyślna pozycja to miejsce nad tekstem artykułu. Ta opcja
  umożliwia umieszczenie linków pod tekstem artykułu lub całkowite ukrycie
  linków.
- **Tekst „Czytaj więcej”** Standardowy tekst *Czytaj więcej:* wraz z tytułem
  artykułu jest pobierany z wartości klucza/ciągu językowego. W tym miejscu
  można wprowadzić niestandardowe zastąpienie dotyczące tylko tego artykułu,
  na przykład *Zobacz cały artykuł:* wraz z tytułem artykułu.
- **Tytuł strony w przeglądarce** Tytułem strony jest zwykle tytuł artykułu. Jeśli
  jest to niewygodne, można tutaj wprowadzić alternatywny tytuł strony do użycia
  na stronie pojedynczego artykułu. Pojawia się on na karcie przeglądarki oraz w
  obszarze `<head>...</head>` strony. Będzie używany przez wyszukiwarki.
*Przetłumaczone przez openai.com*