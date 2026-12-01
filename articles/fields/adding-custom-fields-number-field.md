<!--
{
    "source": "https://docs.joomla.org/localhost",
    "title": "Pole liczbowe",
    "description": " ",
    "author": ""
}
-->

## Cel

Pole liczbowe umożliwia wprowadzanie liczby rzeczywistej z opcją dołączenia waluty lub innego symbolu przed liczbą albo po niej. Kontrolka może być używana jako pole liczb całkowitych ze strzałkami zwiększania i zmniejszania oraz domyślnym zakresem od 1 do 100. Można jednak wprowadzać do pola wartości rzeczywiste, dodatnie lub ujemne. Przykład: wartość `99.99` może być sformatowana tak, aby użytkownik końcowy widział `£99.99`. Wartość `-273.15` może być wyświetlana użytkownikowi końcowemu jako `-273.15C`.

## Tworzenie pola

### Karta ogólne

![Tworzenie pola liczbowego](../../../pl/images/fields/adding-custom-fields-number-field/01-fields-number-edit.png)

- **Typ** Liczba, którego nie można zmienić po wybraniu.
- **Nazwa** Unikalna nazwa pola.
- **Etykieta** Tłumaczalna etykieta pola.
- **Opis** Opcjonalny tłumaczalny opis pola.
- **Wymagane** Ustaw na *Tak*, jeśli to pole jest wymagane.
- **Używaj tylko w podformularzu** *Tak lub *Nie*.
- **Wartość domyślna** Opcjonalna wartość domyślna.
- **Minimum** Minimalna wartość, którą można wybrać za pomocą strzałek w górę/w dół; domyślnie 1. Może to być liczba ujemna, dlatego ustaw tę wartość poniżej najniższej oczekiwanej liczby, **w przeciwnym razie wybranie strzałki w dół może usunąć istniejącą liczbę**.
- **Maksimum** Maksymalna wartość, którą można wybrać za pomocą strzałek w górę/w dół; domyślnie 100. Ustaw tę wartość powyżej najwyższej oczekiwanej liczby, **w przeciwnym razie wybranie strzałki w górę może usunąć istniejącą liczbę**.
- **Przyrost kroku** Wielkość przyrostu dodawanego do bieżącej wartości pola lub odejmowanego od niej za pomocą strzałek w górę/w dół. Może to być liczba całkowita — domyślnie 1 — albo liczba dziesiętna, na przykład 0.01. **Ustaw najmniejszą wartość, o jaką chcesz zwiększać lub zmniejszać wartość**.
- **Formatuj jako walutę** Jeśli ta opcja jest wybrana, dostępne są dodatkowe pola:
    - **Symbol waluty** Może to być pojedynczy symbol, taki jak `£` lub `$`, albo ciąg znaków, taki jak `&deg;C`, który jest wyświetlany jako *&deg;C*.
    - **Położenie symbolu** Wybierz *Przed* lub *Po* liczbie.
    - **Liczba miejsc dziesiętnych** Zazwyczaj 2 dla walut, ale w innych kontekstach może być inna.

### Karta opcji

#### Panel opcji formularza:

- **Tekst zastępczy** Tekst zastępczy wyświetlany wewnątrz pola jako wskazówka dla użytkownika dotycząca wymaganego wpisu.
- **Klasa pola** Opcjonalna klasa dodawana do pola formularza wprowadzania danych.
- **Klasa etykiety** Opcjonalna klasa dodawana do etykiety pola formularza.
- **Edytowalne w** Dozwolone interfejsy edycji: *Witryna*, *Administrator* lub *Oba*.
- **Atrybut Showon** Warunkowe wyświetlanie lub ukrywanie pola w zależności od wartości innych pól.

#### Panel opcji wyświetlania:

- **Klasa wyświetlania** Klasa kontenera pola w danych wyjściowych.
- **Klasa wartości** Klasa wartości pola w danych wyjściowych.
- **Etykieta** *Pokaż* lub *Ukryj* etykietę w danych wyjściowych. Jeśli ustawiono opcję Pokaż:
    - **Klasa etykiety (dane wyjściowe)** Klasa etykiety w danych wyjściowych.
- **Automatyczne wyświetlanie** Określa, czy i gdzie wyświetlać pole:
    - **Po tytule**
    - **Przed wyświetlaną treścią**
    - **Po wyświetlanej treści**
    - **Nie wyświetlaj automatycznie**
- **Prefiks** Tekst wyświetlany przed wartością pola.
- **Sufiks** Tekst wyświetlany po wartości pola.
- **Układ** Lista dostępnych układów.
- **Wyświetlaj tylko do odczytu** Wybór opcji *Dziedzicz*, *Tak* lub *Nie*.

#### Panel inteligentnego wyszukiwania

- **Indeks wyszukiwania** Wybór, czy używać wyszukiwania, oraz metody wyszukiwania.

### Karty publikowania i uprawnień

Zawartość tych kart jest oczywista i została omówiona w innym miejscu.

## Wprowadzanie danych

Wprowadzanie danych: po prostu wpisz żądaną wartość. Ten przykład przedstawia temperaturę wrzenia argonu:

![Wprowadzanie danych w polu liczbowym](../../../pl/images/fields/adding-custom-fields-number-field/02-fields-number-data-entry.png)

**Uwaga:** jeśli wprowadzona liczba wykracza poza minimalny i maksymalny zakres ustawiony w opcjach tworzenia pola, etykieta wyświetlana po najechaniu kursorem w przeglądarce poinformuje Cię o tym, ale przekazane informacje nie są egzekwowane. Możesz wprowadzić liczbę spoza zakresu i zostanie ona zaakceptowana.

## Wyświetlanie danych

Poniższy obraz przedstawia wyświetlanie elementu z wartością ujemną:

![Wyświetlanie pola liczbowego w witrynie](../../../pl/images/fields/adding-custom-fields-number-field/03-fields-number-site.png)

*Przetłumaczone przez openai.com*