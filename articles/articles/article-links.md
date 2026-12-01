<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Links",
    "title": "Artyku\u0142: Edytowanie \u2014 \u0142\u0105cza",
    "description": " ",
    "author": ""
}
-->

## Dostępne łącza

Wybierz łącze w dokumencie, a przeglądarka otworzy połączony dokument
w tym samym oknie, nowym oknie lub nowej karcie. Osoba korzystająca z
czytnika ekranu może poruszać się wyłącznie za pomocą łączy, dlatego tekst łącza
musi być zrozumiały.

Poniżej znajduje się przykład **dobrej praktyki**, ponieważ określa, dokąd
prowadzi łącze:

- Aby dowiedzieć się więcej, przeczytaj nasz [Manifest](#)

Poniżej znajduje się przykład **złej praktyki**, ponieważ nie daje żadnej wskazówki
co do charakteru miejsca docelowego, a na tej samej stronie może znajdować się kilka
podobnych łączy:

- Aby dowiedzieć się więcej, kliknij [tutaj](#)

Aby dowiedzieć się więcej o dostępnych łączach, zobacz ten artykuł:
[Tworzenie prawidłowych i dostępnych łączy](https://www.a11yproject.com/posts/creating-valid-and-accessible-links/).

## Łącza osadzone

Ten artykuł dotyczy łączy osadzonych w treści artykułu. Istnieje osobny artykuł
na temat używania karty [Obrazy i łącza](jdocmanual?article=user/articles/article-images-and-links)
do dodawania łączy powiązanych z artykułem.

Łącza osadzone w artykule mogą prowadzić do innych stron w witrynie (łącza wewnętrzne)
lub do innych witryn (łącza zewnętrzne). Procedura wstawiania obu
typów jest różna. Każdy z nich opisano poniżej.

## Wstawianie łącza wewnętrznego

Proces wstawiania łącza do artykułu w tej samej witrynie jest prosty:
- Wpisz zdanie zawierające tekst łącza. Na przykład:
  
  *Aby uzyskać więcej informacji, zobacz stronę poświęconą żabom.*
- Zaznacz tekst łącza: *Żaby*

Łącze może prowadzić do pojedynczego artykułu lub do pozycji menu prowadzącej do
blogu kategorii, listy kategorii albo artykułów wyróżnionych.

### Łącze do pojedynczego artykułu

- Wybierz *Artykuł* z listy rozwijanej *Treść CMS*.
- Wybierz wymagany tytuł artykułu w oknie dialogowym Artykuł. 
- Zapisz artykuł i sprawdź go za pomocą przycisku Podgląd na pasku narzędzi.

### Łącze do pozycji menu

- Wybierz *Menu* z listy rozwijanej *Treść CMS*.
- Wybierz wymaganą pozycję menu w oknie dialogowym Menu. 
- Zapisz artykuł i sprawdź go za pomocą przycisku Podgląd na pasku narzędzi.

## Wstawianie łącza zewnętrznego

W przypadku łącza zewnętrznego najlepiej skopiować łącze z paska adresu przeglądarki.
W tym celu pomocne jest otwarcie w osobnych oknach lub kartach formularza
*Artykuły: Edytowanie* witryny oraz zdalnej witryny, do której tworzysz łącze.
Procedura:

- Znajdź lub utwórz zdanie zawierające tekst, który ma zostać użyty jako tekst łącza.
  Na przykład:

  *Aby uzyskać więcej informacji, odwiedź artykuł w Wikipedii poświęcony żabom drzewnym.*
- Zaznacz słowo lub słowa, które mają zostać połączone, w tym przypadku *Żaby drzewne*.
- Następnie użyj jednej z poniższych metod: 
  - Wybierz **Wstaw → Łącze** z menu Tekst artykułu (z pierwszego paska narzędzi
    u góry karty Treść).
  - Kliknij dwukrotnie zaznaczony tekst, aby otworzyć małe menu podręczne zawierające
    ikonę łącza, którą należy wybrać.

Każda z tych metod otworzy okno dialogowe Wstawianie/edycja łącza, które należy wypełnić
w następujący sposób:

- W polu *URL* wklej łącze skopiowane z paska adresu okna docelowego.
- Pole *Tekst do wyświetlenia* powinno zawierać tekst zaznaczony
  przed otwarciem okna dialogowego. Jeśli nie, dowolny wpisany tutaj tekst zostanie
  wstawiony do artykułu, więc powinien mieć sens w danym kontekście. Przypomnienie:
  unikaj tekstów *Kliknij tutaj* lub *Czytaj więcej*.
- Pole *Tytuł* tworzy atrybut Tytuł łącza, ale jego użycie przez
  przeglądarki jest niespójne i budzi kontrowersje z punktu widzenia dostępności.
  W razie wątpliwości pozostaw je puste.
- Pole *Rel* zawiera kilka opcji. W razie wątpliwości pozostaw ustawienie
  *Brak*. Lista dostępnych opcji znajduje się w artykule *mdn web docs*
  dotyczącym [atrybutu HTML: rel](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel).
- Pole *Otwórz łącze w...* oferuje prosty wybór między
  *Bieżącym oknem* a *Nowym oknem*. Ustawienia przeglądarki decydują o tym,
  czy spowoduje to otwarcie osobnego okna, czy nowej karty.
- Zapisz artykuł i sprawdź go za pomocą przycisku Podgląd na pasku narzędzi.

## Sprawdzanie łącza

W widoku strony w witrynie sprawdź, czy łącze wygląda poprawnie i działa prawidłowo.
Spróbuj także użyć go z czytnikiem ekranu!

## Usuwanie łącza

Istnieje kilka sposobów usunięcia łącza. Metoda 1:
- Kliknij łącze.
- Wybierz ikonę wielokropka (...) aby otworzyć rozwinięte menu edytora.
- Wybierz ikonę *Usuń łącze*.
- Zapisz. Tekst pozostanie, ale łącze zostanie usunięte.

Metoda 2:
- Kliknij dwukrotnie łącze.
- Wybierz ikonę łącza w małym menu podręcznym.
- W oknie dialogowym Wstawianie/edycja łącza usuń zawartość pola URL.
- Zapisz. Tekst pozostanie, ale łącze zostanie usunięte.

Metoda 3:
- Usuń tekst zawierający łącze. Łącze i tekst zostaną usunięte.

Metoda 4:
- Zaznacz łącze. 
- Wybierz przycisk Edycja / Łącze w TinyMCE.
- W oknie dialogowym Wstawianie/edycja łącza usuń zawartość pola URL.
- Zapisz. Tekst pozostanie, ale łącze zostanie usunięte.

## Zmienianie linku

Korzystając z dowolnej z opisanych powyżej metod, aby otworzyć okno dialogowe Wstawianie/edycja linku, wklej nowy adres URL linku. Pamiętaj: zawsze najlepiej skopiować adres URL z paska adresu przeglądarki, w której jest otwarta karta lub okno wyświetlające stronę docelową, i wkleić go w polu URL formularza Wstawianie/edycja linku.

*Przetłumaczone przez openai.com*