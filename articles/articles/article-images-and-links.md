<!--
{
    "source": "https://docs.joomla.org/Article_Images_and_Links",
    "title": "Artyku\u0142: Edycja \u2014 obrazy i \u0142\u0105cza",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

W innych artykułach opisano, jak osadzać obrazy i łącza w treści
artykułu. Ten artykuł opisuje użycie karty *Obrazy i łącza*
do dodawania dwóch typów obrazów i maksymalnie trzech łączy, które będą
używane w standardowych układach. W skrócie:

- *Obraz wprowadzający* jest używany w układach Blog kategorii lub Lista jako dodatkowa wizualna
  zapowiedź rodzaju oczekiwanej treści.
- *Obraz pełnego artykułu* jest umieszczany na początku pełnego artykułu jako wizualne
  wprowadzenie do treści.
- Łącza: Łącze A, Łącze B i Łącze C są umieszczane nad tekstem artykułu.

## Zrzut ekranu

W przypadku tego artykułu, zaczynając od obrazu zielonej żaby drzewnej o szerokości
1024 pikseli, utworzono dwa mniejsze obrazy o szerokości 128 i 256 pikseli.
Uwaga: najlepiej przygotowywać obrazy w ulubionym narzędziu do przetwarzania obrazów,
takim jak *Gimp*. Małe i średnie obrazy zostały użyte do utworzenia
poniższych zrzutów ekranu.

![Formularz edycji artykułu, karta obrazów i łączy](../../../pl/images/articles/article-images-and-links/01-articles-edit-images-and-links-tab.png)

## Pola formularza

### Obraz wprowadzający

- **Obraz wprowadzający** Wybierz odpowiedni obraz do użycia w układach Blogu, gdzie będzie
  zwykle wyświetlany nad tytułem artykułu. To pole jest opcjonalne. Jeśli pozostanie puste,
  w układzie Blogu nie będzie obrazu wprowadzającego.
- **Opis obrazu (tekst alternatywny)** Wprowadź odpowiedni opis obrazu
  dla czytników ekranowych.
- **Obraz dekoracyjny** Jeśli nie ma *Opisu obrazu*, a ten przycisk
  nie jest zaznaczony, strona nie przejdzie testów dostępności. Jeśli ten przycisk
  jest zaznaczony, zostanie wstawiony pusty atrybut `alt`. Może to pozwolić stronie
  przejść testy dostępności. Prawdopodobnie najlepiej zawsze używać dobrego, krótkiego
  opisu obrazu.
- **Klasa obrazu** Domyślna klasa to *left*, co oznacza wyrównanie do lewej. Jednak każda
  inna wartość opływania w tym miejscu nie przyniesie efektu, ponieważ nie można jej użyć
  dla elementów siatki ani elementów flex.
- **Podpis obrazu** Wprowadzone tutaj słowa pojawią się jako podpis pod
  obrazem. **Ostrzeżenie:** Nie używaj dokładnie tych samych słów w tekście alternatywnym
  i podpisie. Czytniki ekranowe odczytają tę informację dwukrotnie.
    - Tekst alternatywny powinien zawierać zwięzły opis tego, co znajduje się na obrazie.
    - Podpis powinien zwykle zawierać kontekst łączący obraz z otaczającą treścią
      lub zwracać uwagę na konkretną informację.

### Obraz pełnego artykułu

Te same pola co w przypadku obrazu wprowadzającego, ale obraz jest używany w innym
kontekście. Zobacz poniższe zrzuty ekranu witryny.

### Łącze A

- **Łącze A** Adres URL pierwszego łącza, które ma być wyświetlane w stałym miejscu w tekście artykułu. Może to być pełny adres URL zewnętrznej witryny lub łącze do strony w tej samej witrynie.
- **Tekst łącza A** Wpisz tekst, który ma być użyty dla łącza docelowego.
- **Docelowe okno URL** Wybierz jedną z opcji docelowych:
  - **Użyj globalnego (otwórz w oknie nadrzędnym)**
  - **Otwórz w oknie nadrzędnym** Jest to preferowane zachowanie, ponieważ
    można użyć przycisku przeglądarki *Wstecz*, aby wrócić do poprzedniej strony.
  - **Otwórz w nowym oknie** Niektórzy użytkownicy preferują tę opcję, ale dezorientuje ona użytkowników urządzeń mobilnych, ponieważ
    nie jest oczywiste, że otwarto nowe okno, a ponadto nie ma przycisku *Wstecz*.
  - **Otwórz w wyskakującym oknie** Pojawi się małe wyskakujące okno. Główne okno pozostanie dostępne. Każde kliknięcie łącza otwiera kolejną instancję wyskakującego okna.
  - **Modalne** Otwiera łącze w modalnym wyskakującym oknie. Od Joomla 6 łącze może prowadzić do zewnętrznego źródła lub do ukrytego tekstu w bieżącym artykule. W poniższym przykładzie lokalnym celem łącza byłoby *#my-popup-target*, a tekstem łącza dowolny odpowiedni tekst:
    ```html
    <div class="hidden">
        <div id="my-popup-target">
            <p class="p-3">Lorem ipsum dolor sit amet, cu vis velit signiferumque, eos no possim mollis facilisi.</p>
        </div>
    </div>
    ```

### Łącza B i C

Dokładnie takie samo wprowadzanie danych jak w przypadku łącza A.

## Zrzuty ekranu witryny

Poniższy zrzut ekranu przedstawia układ blogu kategorii z *Obrazem wprowadzającym*. Być może lepiej byłoby użyć obrazu panoramicznego o tej samej wysokości, ale znacznie większej szerokości, aby wykorzystać pustą białą przestrzeń.

![Przykład obrazu wprowadzającego na stronie blogu kategorii](../../../pl/images/articles/article-images-and-links/02-site-intro-image.png)

Poniższy zrzut ekranu przedstawia stronę pojedynczego artykułu z *Obrazem pełnego artykułu*
i Łączem A. Obraz został wyrównany do prawej, a widoczny podpis zawiera
coś, co uzupełnia informacje z opisu, dzięki czemu całość brzmi logicznie dla
czytników ekranowych.

![Przykład obrazu pełnego artykułu na stronie pojedynczego artykułu](../../../pl/images/articles/article-images-and-links/03-site-full-article-image.png)

*Przetłumaczone przez openai.com*

