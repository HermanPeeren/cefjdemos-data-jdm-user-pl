<!--
{
    "source": "https://docs.joomla.org/J4.x:Setup_a_Multilingual_Site",
    "title": "Konfiguracja witryny wieloj\u0119zycznej",
    "description": " ",
    "author": ""
}
-->

## Dane przykładowe

Joomla zawiera dwa zestawy danych przykładowych: Blog i Wielojęzyczne. Istnieje
trzeci zestaw — Testowanie — przeznaczony wyłącznie dla użytkowników pracujących
z wersją rozwojową Joomla. Jeśli masz istniejącą witrynę z artykułami, menu
i modułami, będzie ona zasadniczo podobna do witryny z zainstalowanymi
danymi przykładowymi Blog.

Na pulpicie strony głównej dane przykładowe Wielojęzyczne informują: **Przed
uruchomieniem upewnij się, że masz zainstalowane co najmniej 2 języki wraz z
ich językami treści oraz że nie zainstalowano żadnych danych przykładowych**.
Prawdopodobnie skłoni Cię to do utworzenia witryny wielojęzycznej poprzez
ręczne wykonanie wymaganych kroków, jeden po drugim. Jest to podatna na błędy
procedura, w której łatwo o pomyłkę, szczególnie w przypadku używania kilku
języków. Błędy można naprawić, ale cały proces jest nieco żmudny i może być
dezorientujący.

Możesz zignorować tę wskazówkę i użyć Wielojęzycznych danych przykładowych do
konfiguracji witryny wielojęzycznej, jeśli rozumiesz, jak później wprowadzić
pewne poprawki do oryginalnych menu i modułów.

## Początkowa witryna

Nowo zainstalowana witryna Joomla ma **Menu główne** na prawym pasku bocznym.
Zawiera ono pojedynczą pozycję menu o nazwie **Strona główna**, typu
Polecane artykuły. Na prawym pasku bocznym znajduje się również **Formularz
logowania**.

Początkowo nie ma żadnych polecanych artykułów, więc główna część strony
jest pusta.

## Dane przykładowe Blog

Jeśli utworzyłeś własną zawartość witryny, **nie** instaluj danych
przykładowych Blog. Przeczytaj jednak tę sekcję, aby zobaczyć, jak się
one prezentują. W przeciwnym razie:

- Wybierz **Zainstaluj** w sekcji Wielojęzyczne dane przykładowe na
  pulpicie strony głównej. Etapy instalacji pojawią się na krótko, a następnie
  znikną.
- Powinieneś zauważyć, że zainstalowano kilka nowych menu (odśwież stronę
  administratora i rozwiń menu Menu):
  - Menu główne Blog.
  - Menu dolne zawierające pozycje menu Zaloguj/Wyloguj.
  - Menu specjalne widoczne po zalogowaniu.
- Wybierz ikonę **Otwórz stronę frontową** z górnego paska stanu lub odśwież
  witrynę, jeśli jest już otwarta w osobnej karcie.

Powinien pojawić się układ wypełniony informacjami o polecanych artykułach:

- U góry znajduje się nowe menu **Menu główne Blog** z różnymi układami blogów
  i artykułami.
- Na prawym pasku bocznym znajdują się moduły Formularza logowania, Menu
  głównego i kanału RSS Mojego bloga.
- Po zalogowaniu na prawym pasku bocznym znajduje się Menu specjalne z
  działaniami dostępnymi wyłącznie dla administratora.
- Pozycja **Strona główna** w Menu głównym prowadzi do układu Polecane artykuły.
- Pozycja menu **Blog** u góry prowadzi do układu Blog kategorii, nieco
  różniącego się od układu Polecane artykuły.

Poświęć kilka minut na zapoznanie się z pozycjami menu i typami
informacji, do których prowadzą.

## Instalowanie i publikowanie języków treści

Najpierw zainstaluj wszystkie języki, których zamierzasz używać. Jeśli później
będziesz potrzebować zainstalować dodatkowy język, będziesz musiał ręcznie
wykonać kolejno etapy konfiguracji tego języka. Zostanie to omówione w innym
miejscu. Na potrzeby tego samouczka języki francuski, niemiecki i walijski
zostały dodane do domyślnego języka angielskiego witryny podczas instalacji
Joomla. Aby dodać języki po instalacji:

- Wybierz **System **→** Zainstaluj języki** z menu administratora.
- Wybierz przycisk **Zainstaluj** dla każdego języka, którego zamierzasz używać.

Zainstalowane języki muszą być **opublikowane**, aby stały się dostępne. Z menu
administratora:

* Wybierz **System / Panel zarządzania / Języki treści**
* W kolumnie Status **opublikuj** każdy z języków, których chcesz używać.

## Wielojęzyczne dane przykładowe

Instalacja Wielojęzycznych danych przykładowych powoduje zmiany, z którymi
będziesz musiał się później zmierzyć:

- Menu na prawym pasku bocznym zostaną wycofane z publikacji. Oznacza to, że
  moduł Menu głównego zostanie wycofany z publikacji i nie będzie odnośnika do
  układu Polecane artykuły. Jeśli w Menu głównym znajdowały się inne odnośniki,
  one również będą niedostępne.
- Menu specjalne zostanie wycofane z publikacji. Udostępniało ono odnośnik do
  utworzenia nowego wpisu.

Wielojęzyczne dane przykładowe zapewniają następujące dodatkowe funkcje:

- Kategorię artykułów dla każdego języka.
- Artykuł skonfigurowany dla każdego języka, choć zawiera on fikcyjny tekst
  Lorem ipsum.
- Oddzielne menu dla każdego języka. Zobaczysz je na liście
  **Administrator **→** Menu**.
- Moduł menu **Menu główne xx-YY** na prawym pasku bocznym witryny, gdzie
  xx-YY jest kodem języka, takim jak en-GB.
- Pozycja menu **Główna** prowadzi teraz do układu Blog kategorii z
  artykułami w wybranym języku. Zawiera tylko jeden artykuł.
- Na prawym pasku bocznym znajduje się moduł **Przełącznik języka**. Nie ma on
  tytułu, aby uniknąć konieczności tworzenia osobnego modułu dla każdego języka
  z przetłumaczonymi tytułami. Wybór odbywa się za pomocą flagi języka.
  Wypróbuj go.

Warto zauważyć, że słowa dostarczane przez Joomla zostaną przetłumaczone,
na przykład w Okruszkach i Formularzu logowania. Słowa wpisywane przez
użytkowników trzeba przetłumaczyć ręcznie, na przykład Formularz logowania
i Menu główne. Więcej na ten temat później.

## Rozwiązywanie początkowych problemów

### Kolejność języków

Możesz zauważyć, że przełącznik języków wyświetla języki w odwrotnej
kolejności alfabetycznej. Aby zmienić kolejność:

- Wybierz **System → Języki treści** z menu administratora.
- Użyj ikon pionowego wielokropka, aby przeciągnąć języki do żądanej
  kolejności.
- Przeładuj witrynę i sprawdź, czy przełącznik języków wyświetla teraz
  języki w preferowanej kolejności.

### Kolejność modułów na prawym pasku bocznym

Kolejność modułów na prawym pasku bocznym jest kwestią osobistych
preferencji. Aby zmienić kolejność:

- Wybierz **Treść → Moduły witryny** z menu administratora.
- Filtruj według **Pozycja → sidebar-right**.
- Wybierz ikonę kolumny kolejności, aby wyświetlić uchwyty
  przeciągania kolejności (ikony pionowego wielokropka). Ikona nagłówka
  kolumny powinna być szewronem skierowanym do góry.
- Przeciągnij elementy do następującej kolejności:
  - Przełącznik języków
  - Menu główne (wszystkie warianty — kolejność nie ma znaczenia).
  - Menu specjalne
  - Formularz logowania
  - Zarchiwizowane artykuły
  - Syndykacja

### Wyróżnione artykuły

Oryginalne menu główne jest nieopublikowane, ale zawarty w nim element
menu Strona główna można odtworzyć w innym miejscu. Najwygodniejszym
miejscem jest górne menu.

- Wybierz **Menu **→** Main Menu Blog** z menu administratora.
- Wybierz przycisk **Nowy** z paska narzędzi.
- Wprowadź **Tytuł** w formularzu **Menu: Nowy element**, na przykład
  **Wyróżnione**.
- Użyj przycisku **Wybierz** w polu **Typ elementu menu**.
- Wybierz **Artykuły **→** Wyróżnione artykuły** z listy **Typ
  elementu menu**.
- Wybierz **Zapisz** z paska narzędzi.
- W polu **Kolejność** wybierz **- Pierwszy -**.
- Na karcie **Układ bloga** ustaw **Artykuły wprowadzające** na 3.
- Wybierz **Zapisz i zamknij** z paska narzędzi.

### Przypisywanie modułów witryny

Oryginalny układ wyróżnionych artykułów na stronie głównej był
tworzony przez przypisanie wybranych modułów tak, aby pojawiały się
tylko na tej jednej stronie. Nową stronę Wyróżnione należy dodać dla
każdego z tych modułów.

- Wybierz **treść **→** Moduły witryny** z menu administratora.
- Znajdź i wybierz element **Obraz**.
- Na karcie **Przypisanie menu** znajdź i zaznacz element **Wyróżnione**
  w sekcji **Main Menu Blog**.
- Wybierz **Zapisz i zamknij** z paska narzędzi.
- Znajdź i wybierz element **Najnowsze wpisy**.
- Na karcie **Przypisanie menu** znajdź i zaznacz element **Wyróżnione**
  w sekcji **Main Menu Blog**.
- Wybierz **Zapisz i zamknij** z paska narzędzi.

## Przeładuj witrynę

Po przeładowaniu witryny pierwszym elementem górnego menu będzie
odnośnik Wyróżnione prowadzący do układu Wyróżnione artykuły. Sąsiedni
element Blog to bardziej zwarty układ Blog kategorii. Wypróbuj
przełącznik języków. Tekst dostarczany przez Joomla w ścieżce
nawigacyjnej i formularzu logowania zmienia się odpowiednio. Wyróżnione
artykuły zawierają teraz również jeden artykuł z przykładowych danych
wielojęzycznych, w wybranym języku. Może on znajdować się na ostatniej
stronie.

### Witryna hybrydowa czy czysto wielojęzyczna

Na tym etapie masz witrynę hybrydową: część treści jest dostępna we
wszystkich językach, a część treści jest dostępna w określonym języku.
Jeśli chcesz mieć czysto wielojęzyczną witrynę, musisz wycofać z
publikacji moduł Main Menu Blog na górze oraz być może inne moduły. W
niektórych przypadkach możesz chcieć utworzyć moduły zależne od języka,
na przykład formularz logowania może mieć wersje z tytułami Formulaire de connexion, Login Formular i
Ffurflen Mewngofnodi.

Co zrobisz dalej, zależy od Ciebie!

## Oryginalne menu główne

Oryginalny moduł menu głównego, który jest obecnie nieopublikowany, mógł
zawierać dodatkowe elementy menu. Możesz go opublikować. Problem polega
na tym, że element Strona główna prowadzi do tej samej lokalizacji co
każda ze stron głównych menu zależnych od języka, ale wyłącznie w języku
angielskim. Możesz to obejść w następujący sposób:

- Wybierz **Menu **→** Main Menu** z menu administratora.
- Wybierz element menu **Strona główna**.
- Wybierz kartę **Typ łącza**.
- Ustaw **Wyświetlaj w menu** na **Nie**.
- Wybierz **Zapisz i zamknij** z paska narzędzi.
- Wybierz **Treść **→** Moduły witryny** z menu administratora.
- Znajdź **Menu główne** i opublikuj je, zmieniając szary krzyżyk na
  zielony znacznik wyboru.

Widoczne elementy oryginalnego menu głównego powinny teraz działać
normalnie. Jeśli menu główne nie zawiera widocznych elementów, nie będzie
wyświetlane.

## Dodawanie dodatkowego języka

Po początkowej konfiguracji wielojęzycznej witryny, jeśli chcesz dodać
kolejny język, musisz ręcznie przejść przez poszczególne kroki, jeden po
drugim:

### Krok 1: Zainstaluj język

- Wybierz **System **→** Zainstaluj **→** Języki** z menu administratora.
- Znajdź wymagany język na liście **Rozszerzenia: Języki**.
- Wybierz przycisk **Zainstaluj**.
- Pojawi się komunikat: **Instalacja pakietu językowego powiodła się.**

W tym przykładowym przebiegu dodatkowym językiem jest hiszpański.

### Krok 2: Opublikuj i uporządkuj

- Wybierz **System **→** Zarządzaj **→** Języki treści** z menu
  administratora.
- Włącz nowo zainstalowany język: wybierz przycisk stanu, aby zmienić
  szary krzyżyk na zielony znacznik wyboru.
- Użyj ikon pionowego wielokropka, aby przeciągnąć języki do żądanej
  kolejności.

### Krok 3: Utwórz menu

- Wybierz **Menu **→** Zarządzaj** z menu Administratora.
- Wybierz przycisk **Nowy** na pasku narzędzi.
- Wprowadź odpowiedni tytuł menu i unikatową nazwę, na przykład: Main Menu
  (es-ES) oraz mainmenu-es-es.
- Wprowadź opis, na przykład: Główne menu witryny w języku
  hiszpańskim (es-ES).

### Krok 4: Dodaj moduł menu

- Wybierz **Menu **→** Zarządzaj** z menu Administratora.
- Wybierz przycisk **Dodaj moduł dla tego menu** dla nowo utworzonego
  menu.
- Wprowadź odpowiedni tytuł, na przykład: Main Menu es-ES
- Wybierz pozycję: Sidebar-right
- Wybierz język: Spanish (es-ES)
- Wybierz **Zapisz**.
- Uporządkuj moduł: z listy Kolejność wybierz element, po którym
  powinien pojawić się ten nowy element.
- Wybierz **Zapisz i zamknij**.

### Krok 5: Dodaj kategorię

- Wybierz **Treść **→** Kategorie** z menu Administratora.
- Wybierz przycisk **Nowy** na pasku narzędzi.
- Wprowadź odpowiedni tytuł, na przykład: Categoría (es-es)
- Wybierz właściwy język: Spanish (es-ES)
- Wybierz kartę **Powiązania**.
- Dla każdego języka wybierz kategorię. W każdym przypadku dostępny jest tylko jeden wybór.
- Wybierz **Zapisz i zamknij**.

### Krok 6: Dodaj pozycję menu

- Wybierz **Menu **→** Main Menu (es-ES)**, nowo utworzone menu.
- Wybierz przycisk **Nowy** na pasku narzędzi.
- Wprowadź odpowiedni tytuł, na przykład: Página de inicio
- Użyj przycisku Wybierz na końcu pola **Typ pozycji menu**, aby
  wybrać typ pozycji.
- Z listy podręcznej wybierz **Artykuły **→** Blog kategorii**.
- W polu Wybierz kategorię użyj przycisku Wybierz.
- Z podręcznej listy kategorii wybierz kategorię Categoría (es-es).
- Ustaw pole **Strona domyślna** na **Tak**.
- Z listy rozwijanej **Język** wybierz **Spanish (es-ES)**.
- **Zapisz i zamknij**

### Krok 7: Dodaj artykuł

Najłatwiejszym sposobem dodania artykułu w nowym języku jest skopiowanie
istniejącego artykułu.

- Wybierz **Treść **→** Artykuły** z menu Administratora.
- Wybierz artykuł do skopiowania, w tym przykładzie **Article (en-GB)**.
- W formularzu **Artykuły: Edytuj** zmień tytuł na **Article
  (es-ES)**.
- Zmień **Kategorię** na **Categoria (es-es) (es-ES)**.
- Zmień **Język** na Spanish (es-ES)**.**
- Z listy rozwijanej **Zapisz i zamknij** na pasku narzędzi wybierz
  **Zapisz jako kopię**. **Uwaga!**
- Wybierz kartę **Powiązania**.
- Dla każdego języka wybierz artykuł, który ma zostać powiązany — jego odpowiednik
  w każdym języku.
- Wybierz **Zapisz i zamknij** na pasku narzędzi.

## Dodawanie wielojęzycznego artykułu

Załóżmy, że chcesz utworzyć artykuł w każdym z wybranych
języków.

- Wybierz **Treść **→** Artykuły **→** +** z menu Administratora
  lub przycisk **Nowy** na pasku narzędzi na liście artykułów.
- Wprowadź tytuł artykułu, na przykład **William Shakespeare**.
- Ustaw pole **Kategoria** na **Category (en-gb) (en-GB)**.
- Ustaw pole **Język** na **English (en-GB)**.
- Wprowadź **Tekst artykułu**, na przykład z Wikipedii:

„William Shakespeare (ochrzczony 26 kwietnia 1564 – 23 kwietnia 1616) był
angielskim dramatopisarzem, poetą i aktorem. Jest powszechnie uznawany za
najwybitniejszego pisarza w języku angielskim i największego dramaturga na
świecie. Często nazywa się go narodowym poetą Anglii oraz „Bardem z
Avon” (lub po prostu „Bardem”). Zachowane dzieła Shakespeare’a, w tym
utwory napisane we współpracy z innymi autorami, obejmują około 39 sztuk,
154 sonety, trzy długie poematy narracyjne oraz kilka innych utworów
wierszowanych, o niepewnym autorstwie. Jego sztuki przetłumaczono na
wszystkie najważniejsze współczesne języki i są wystawiane częściej niż
dzieła jakiegokolwiek innego dramatopisarza. Nadal jest prawdopodobnie
najbardziej wpływowym pisarzem w języku angielskim, a jego dzieła wciąż
są studiowane i interpretowane na nowo.”

- Wybierz **Zapisz** na pasku narzędzi.
- Wybierz kartę **Powiązania**.
- Dla każdego języka:
  - Wybierz przycisk **Utwórz**.
  - W formularzu podręcznym **Nowy artykuł** wprowadź przetłumaczony tytuł,
    **William Shakespeare**.
  - Ustaw kategorię na kategorię dla wybranego języka.
  - Wprowadź przetłumaczony tekst w polu **Tekst artykułu** (możesz
    spróbować użyć strony <a href="https://translate.google.com/"
    rel="nofollow noreferrer noopener">https://translate.google.com/</a>).
  - Wybierz **Zapisz i zamknij**.
- Po utworzeniu nowego artykułu dla każdego języka wybierz **Zapisz
  i zamknij**.

## Menu główne

Jeśli w Menu głównym znajduje się łącze do artykułu dla wszystkich języków, a
następnie użyjesz tego artykułu jako podstawy dla powiązanych artykułów w innych
językach, konieczna będzie zmiana łącza w Menu głównym. W przeciwnym razie
przełączenie języków z wybranym artykułem spowoduje wyświetlenie błędu Nie
znaleziono strony w wybranym języku.

- W menu administratora wybierz **Menu **→** Menu główne**.
- Wybierz element menu, który chcesz zmienić, na przykład **William
  Shakespeare**.
- Zmień pole **Język** na **English (en-GB)**.
- Wybierz na pasku narzędzi opcję **Zapisz i zamknij**.

Jeśli w Menu głównym znajduje się tylko ten jeden element, moduł
zniknie podczas przełączania na inne języki.

*Przetłumaczone przez openai.com*