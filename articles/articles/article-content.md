<!--
{
    "source": "https://docs.joomla.org/J4.x:Adding_a_New_Article",
    "title": "Artyku\u0142: Edycja \u2014 Tre\u015b\u0107",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Dodawanie artykułu zostało omówione w artykule *Pierwsze kroki*. Jest to
pierwszy z serii artykułów zawierających więcej szczegółów na temat formularza
*Artykuł: Edycja*. Omówiono w nim kartę *Treść* oraz niektóre aspekty edytora
TinyMCE, domyślnego edytora dostarczanego z Joomla.

Poniższy zrzut ekranu przedstawia formularz edycji z artykułem, który został już
zapisany.

![Formularz edycji treści](../../../pl/images/articles/article-content/01-articles-edit-content.png)

## Wprowadzanie danych

Formularz edycji artykułu zawiera panele z kartami. W przypadku nowego artykułu
domyślnie wybrana jest karta **Treść**. W przeciwnym razie wybierana jest
ostatnio otwarta karta.

### Pole tytułu

Pole **Tytuł** jest *wymagane* i jest używane wszędzie tam, gdzie wyświetlany
jest tytuł artykułu. Jest to jedyne pole, które musi zawierać tekst, aby można
było zapisać formularz edycji.

Tytuły powinny być krótkie, ale opisowe, ponieważ są wyświetlane na listach i
w elementach menu, gdzie ilość miejsca jest ograniczona.

Tytuły nie muszą być unikatowe, chociaż najlepiej, gdy takie są. Na przykład
wybranie opcji *Zapisz jako kopię* z listy rozwijanej *Zapisz i zamknij*
spowoduje zapisanie bieżącego artykułu i utworzenie nowego z numerem dodanym do
tytułu i aliasu. Możesz usunąć numer z tytułu, ale nie z aliasu, a następnie
*zapisać* kopię. W rezultacie powstaną dwa artykuły o tym samym tytule
wyświetlanym użytkownikom.

### Pole aliasu

Pole *Alias* zwykle pozostawia się puste. Podczas zapisywania artykułu alias jest
generowany na podstawie tytułu przez zamianę wszystkich liter na małe oraz
zastąpienie znaków niealfanumerycznych myślnikami.

Jeśli zmienisz tytuł artykułu, możesz usunąć alias, a zostanie wygenerowany nowy.
Jeśli alias był używany do odwoływania się do artykułu w odnośnikach
wewnętrznych i zewnętrznych, spowoduje to ich zerwanie. Dlatego najlepiej nie
zmieniać aliasu starego artykułu.

### Karta Treść — tekst artykułu

Powyższy zrzut ekranu przedstawia tekst artykułu w edytorze WYSIWYG, który
przypomina edytor tekstu. Należy jednak pamiętać, że tekst artykułu jest
przechowywany jako HTML, a pole wprowadzania danych jest w rzeczywistości polem
tekstowym zawierającym ten kod HTML. Możesz przekonać się o tym, wybierając
przycisk *Przełącz edytor* znajdujący się pod obszarem edycji. Edytor jest w
rzeczywistości aplikacją JavaScript, która ponownie wyświetla kod HTML, aby
ułatwić jego odczytywanie i modyfikowanie.

#### Niedozwolone znaczniki i atrybuty HTML

Zarówno Joomla, jak i edytor TinyMCE mają ustawienia, które uniemożliwiają
używanie określonych znaczników i atrybutów HTML. Na przykład domyślna lista
zabronionych elementów Joomla obejmuje *iframe*, więc jeśli spróbujesz
uwzględnić ten znacznik w artykule, zostanie on po cichu usunięty podczas
zapisywania. Filtry tekstu ustawia się w *Konfiguracji globalnej*. Wtyczka
TinyMCE ma opcję *Używaj filtra tekstu Joomla*. Jeśli jest ustawiona na
*Wyłączone*, na liście *Elementy zabronione* znajdują się elementy
*script,applet,iframe*.

#### Paski narzędzi edytora

Nad obszarem tekstowym znajdują się wiersze pasków narzędzi. Domyślnie
wyświetlane są dwa. Pozostałe można przełączać, wybierając symbol wielokropka
(...) na końcu drugiego paska narzędzi. Paski narzędzi można skonfigurować tak,
aby różne grupy użytkowników widziały różne paski i ich zawartość.

Narzędzi jest zbyt wiele, aby opisać tutaj każde z nich. Powstałby z tego
stóg siana, w którym trzeba by szukać igły. Po prostu eksperymentuj!

Istnieją jednak funkcje, które wymagają dodatkowych wyjaśnień.

#### Treść CMS

Ten przycisk wyświetla listę rozwijaną umożliwiającą dołączanie do artykułu
elementów pobieranych z innych miejsc systemu CMS.

- **Artykuł** Ten odnośnik wyświetla wyskakującą listę artykułów. Wybierz artykuł,
  aby dołączyć odnośnik do niego w bieżącym artykule.
- **Kontakt** Dołącz odnośnik do kontaktu w bieżącym artykule.
- **Pole** Dołącz pole do artykułu. Jest ono wyświetlane jako `{field 1}`.
- **Media** Dołącz obraz lub plik z wyskakującego okna komponentu Media.
- **Menu** Dołącz odnośnik do elementu menu z wyskakującego okna z listą menu.
- **Podział strony** Pojawi się monit o podanie *Tytułu strony* i *Aliasu spisu
  treści*. Ta funkcja służy do dzielenia długich dokumentów na kilka stron.
- **Czytaj więcej** W miejscu kursora zostanie wstawiony separator *Czytaj
  więcej...*. Przed wybraniem wybierz podział między akapitami.

#### Odnośniki zewnętrzne

Element **Wstaw** na pierwszym pasku narzędzi zawiera opcje wstawiania
*Odnośnika...*, *Obrazu...* lub *Multimediów...*. Dotyczą one elementów
zewnętrznych, dlatego przygotuj adres URL używanego elementu.

### Zakładka Treść — ustawienia

Zakładka **Treść** jest w większości zajęta przez edytor TinyMCE.

Oprócz treści znajdują się tu pola umożliwiające zarządzanie publikowaniem,
sposobem i miejscem wyświetlania artykułu oraz tym, kto będzie mógł go zobaczyć
po opublikowaniu. W większości przypadków te ustawienia można pozostawić
z wartościami domyślnymi.

1.  **Status** *Opublikowany*, *Nieopublikowany*, *Zarchiwizowany* lub
    *Wyrzucony* — domyślnie jest to *Opublikowany*.
2.  **Kategoria** To pole jest *Wymagane*, ale domyślnie zostanie ustawiona
    wartość *Nieprzypisana*. Możesz wybrać kategorię z listy lub wpisać
    kilka znaków z nazwy kategorii, aby skrócić listę kategorii do wyboru.
3.  **Wyróżniony** Przełącz między *Nie* i *Tak*, aby wyświetlać artykuł
    na stronie głównej, jeśli korzysta ona z układu *Wyróżnione artykuły*.
4.  **Dostęp** Poziom dostępu można zmienić, aby ograniczyć dostęp do artykułu
    grupom użytkowników przypisanym do określonych *Poziomów dostępu*:
    *Publiczny*, *Gość*, *Zarejestrowani*, *Specjalny* lub *Superużytkownicy*.
5.  **Tagi** Zacznij wpisywać tekst, aby znaleźć i wybrać predefiniowane tagi,
    albo dodaj nowy, wpisując go i **naciskając Enter**.
6.  **Notatka** Dowolny komentarz dotyczący tego artykułu, który będzie widoczny
    pod tytułem na stronie listy artykułów.
7.  **Notatka wersji** Dodaj komentarze wskazujące, co zmieniło się w tej wersji.
    Jest ona wyświetlana w oknie modalnym *Wersje*, a po zapisaniu pole
    zostanie wyczyszczone.

### Inne zakładki

**Możesz nie widzieć wszystkich poniższych zakładek**, ponieważ administrator
witryny może ukryć niektóre z nich, aby pomóc zachować spójny układ artykułów
w całej witrynie. Możesz także zobaczyć dodatkowe zakładki dotyczące
*Pól niestandardowych*, jeśli zostały skonfigurowane.

1.  **Obrazy i odnośniki** umożliwia ustawienie obrazu wprowadzającego
    i wyróżnionego oraz/lub odnośników wyświetlanych we wcześniej zdefiniowanych
    miejscach. Można tego użyć, jeśli artykuł będzie wyświetlany w blogu kategorii.
2.  **Opcje** umożliwia określenie układu artykułu i powiązanych informacji,
    takich jak tytuł, kategoria, tagi, szczegóły publikacji itp. Zwykle
    ustawienia te są definiowane globalnie, ale za pomocą tych opcji można
    określić je dla konkretnego artykułu.
3.  **Schemat** to metoda dodawania metadanych do artykułu. Jest używana przez
    roboty, ale niewidoczna dla ludzi.
3.  **Publikowanie** umożliwia ustawienie dat i godzin publikacji w celu
    zaplanowania publikacji artykułu. Domyślnie po zapisaniu artykuł zostanie
    opublikowany od razu. Możesz także ustawić metadane artykułu.
4.  **Konfiguruj ekran edycji** umożliwia wyświetlanie lub ukrywanie parametrów
    artykułu.
5.  **Uprawnienia** pokazuje uprawnienia dla każdej grupy użytkowników, które
    określają, co można lub czego nie można zrobić.

Każdej z tych zakładek poświęcono osobne artykuły.

## Zapisywanie artykułu

Po dodaniu wymaganych informacji i treści możesz zapisać artykuł.
Można to zrobić na kilka sposobów, zależnie od tego, co chcesz zrobić
później w Joomla.

Aby zapisać artykuł, możesz wybrać opcję *Zapisz* lub *Zapisz i zamknij*. Ta druga
opcja zawiera rozwijane pozycje *Zapisz i utwórz nowy*, *Zapisz w menu*
i *Zapisz jako kopię*.

- **Zapisz** Zapisz artykuł i pozostaw go otwartego do dalszej edycji.
  W przypadku dłuższych artykułów zaleca się regularne zapisywanie pracy.
- **Zapisz i zamknij** Zapisz artykuł i przejdź do listy artykułów. Przycisk
  Zapisz i zamknij zawiera dodatkowe opcje rozwijane:
    - **Zapisz i utwórz nowy** Zapisz artykuł, a następnie otwórz stronę
      **Artykuły: Nowy**. Ta opcja oszczędza czas podczas dodawania wielu artykułów.
    - **Zapisz w menu** Zapisz artykuł i otwórz stronę **Menu: Nowa pozycja**.
    - **Zapisz jako kopię** Zapisz artykuł, a następnie otwórz stronę
      **Artykuły: Edycja** z numerem w nawiasach dodanym do tytułu oraz
      z tym samym numerem poprzedzonym myślnikiem — na przykład -2 — w polu aliasu.
      Możesz zmienić tytuł oraz zmienić lub usunąć alias nowego artykułu,
      który został już utworzony.

Komunikat systemowy poinformuje, że artykuł został pomyślnie zapisany.

### Błędy podczas próby zapisania:

- Jeśli nie uzupełniono wymaganych pól, pojawi się czerwony komunikat o błędzie
  wskazujący brakujące informacje, które należy dodać.
- Komunikat o błędzie pojawi się, jeśli artykuł ma alias, który już istnieje.
  Możesz rozwiązać ten problem, modyfikując pole aliasu.

## Wskazówki

- Jeśli nie jesteś Superużytkownikiem ani Administratorem, poświęć czas na zrozumienie, jak skonfigurowana jest witryna. To, że artykuł został zapisany, nie oznacza, że jest widoczny w witrynie. Jeśli używane są strony typu Blog kategorii, przypisanie właściwej kategorii spowoduje wyświetlenie artykułu. W przeciwnym razie artykuł należy przypisać do pozycji menu. Możesz to zrobić w artykule lub za pośrednictwem menu administratora **Menu**.
- Staraj się, aby tytuły artykułów były krótkie i konkretne.
- Choć jest to możliwe, jeśli kilka osób dodaje artykuły do witryny, unikaj tworzenia nowych kategorii i tagów w artykułach. Błędy ortograficzne i różnice w pisowni mogą łatwo uniemożliwić wyświetlanie artykułów w zamierzonych miejscach. Tworzenie kategorii i tagów na odpowiednich stronach list zapewnia spójność w całej witrynie.
- Jeśli zachodzi taka potrzeba, korzystaj z notatek do artykułów. Mogą być bardzo pomocne, zwłaszcza gdy artykuły dodaje kilka osób.
- Niezależnie od tego, gdzie znajdujesz się w Joomla, możesz dodać artykuł bez przechodzenia do pulpitu głównego — użyj menu administratora Joomla.

*Przetłumaczone przez openai.com*