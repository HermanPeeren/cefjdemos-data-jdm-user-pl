<!--
{
    "source": "https://docs.joomla.org/Debugging_a_translation",
    "title": "Debugowanie t\u0142umaczenia",
    "description": " ",
    "author": ""
}
-->

## Pliki językowe Joomla

Za każdym razem, gdy tekst ma zostać wyświetlony na ekranie, programiści Joomla wstawiają stałą językową, taką jak JYES lub JNO. Podczas renderowania pliki językowe są ładowane wraz z tłumaczeniami w odpowiednim języku. Pliki językowe zawsze mają rozszerzenie `.ini`. W pliku languages/en-GB/joomla.ini można znaleźć kilka podstawowych przykładów. Wiersze rozpoczynające się od średnika są ignorowane. Można ich używać do umieszczania komentarzy. Pozostałe wiersze składają się z par klucz="wartość". Każdy język ma ten sam zestaw kluczy, ale wartości są odpowiednimi tłumaczeniami.

Każde rozszerzenie Joomla ma własne pliki językowe, więc łącznie są ich setki. Czasami występują problemy, takie jak brakujące stałe językowe, błędnie zapisane stałe językowe lub błędy składni w ciągach tłumaczeń, które mogą unieważnić cały plik językowy.

## Debugowanie języka

Joomla udostępnia kilka przydatnych mechanizmów debugowania, które mogą ułatwić lokalizowanie nieprzetłumaczonych ciągów i diagnozowanie problemów z tłumaczeniami językowymi w zainstalowanych rozszerzeniach. Aby je wypróbować:

Z panelu głównego:

* Wybierz przycisk **Konfiguracja globalna** w panelu *System*.
* Wybierz panel *System* i ustaw opcję **Debugowanie języka** na **Tak**.
* Opcja **Wyświetlanie języka** jest zwykle ustawiona na **Wartość**. Jeśli zostanie ustawiona na **Stała**, układ zostanie zaburzony przez długie stałe, które nie są zawijane.

Po włączeniu debugowania języka wszystkie wartości, które można tłumaczyć, są wyświetlane w otoczeniu specjalnych znaków wskazujących ich status:

* `**Joomla CMS**` Tekst otoczony dwiema gwiazdkami oznacza, że w pliku językowym znaleziono dopasowanie, a stała została przetłumaczona.
* `??Joomla CMS??` Tekst otoczony parami znaków zapytania oznacza, że stałą można tłumaczyć, ale nie znaleziono jej odpowiednika w pliku językowym.
* `Joomla CMS` Tekst bez otaczających znaków oznacza, że wartości nie można tłumaczyć.                                                           |

## Debugowanie systemu

Dodatkowe informacje dotyczące debugowania języka można uzyskać, aktywując debugowanie systemu.

Z panelu głównego:

* Wybierz **Wtyczki**, a następnie znajdź i włącz wtyczkę **System - Debug**.
* Ponownie wybierz panel główny, a następnie...
* Wybierz przycisk **Konfiguracja globalna**.
* Wybierz panel *System* i ustaw opcję **Debugowanie systemu** na **Tak**.

Po włączeniu **Debugowania systemu** wszystkie ekrany zawierają dodatkowe informacje debugowania u dołu każdej strony. Można je rozwinąć za pomocą ikony Joomla, a górną krawędź przeciągnąć w pionie, aby wyświetlić więcej wierszy.

Informacje debugowania są pogrupowane pod kilkoma nagłówkami:

* **J! Info** Podstawowe informacje o instalacji.
* **Żądanie** Pola żądania serwera.
* **Sesja** Informacje o sesji
* **Profil** Czas potrzebny na wykonanie kodu do poszczególnych punktów oznaczeń w kodzie.
* **Zapytania** Zapytania SQL wykonane podczas procesu tworzenia strony.
* **Załadowane.** Lista wszystkich plików językowych załadowanych podczas procesu tworzenia strony, zawierająca również pełne informacje o ścieżkach. Może to być przydatne do sprawdzenia, czy załadowano oczekiwane pliki.
* **Nieprzetłumaczone** Lista wszystkich znalezionych nieprzetłumaczonych stałych oraz prawdopodobna lokalizacja pliku na podstawie miejsca wywołania tłumaczenia.
* **Błędy**

## Wtyczka System - Debug

Ta wtyczka systemowa kontroluje to, co jest wyświetlane po aktywowaniu debugowania w **Konfiguracji globalnej**. Istnieją trzy ustawienia istotne dla tłumaczy.

Na karcie **Język**:

![wtyczka systemowa debugowania](../../../pl/images/languages/debugging-a-translation/01-languages-debug-plugin.png)

* **Błędy podczas analizowania plików językowych** Wyświetla błąd, jeśli nie można załadować pliku językowego.

- **Pliki językowe**. Jeśli ustawiono na *Pokaż*, to ...
- **Ciąg językowy**. Jeśli ustawiono na *Pokaż*, to ...
- **Usuń pierwsze słowo**.
- **Usuń z początku**
_ **Usuń z końca**

**Poniższe wyjaśnienie wymaga poprawy!**

Należy pamiętać, że nieprzetłumaczone ciągi wyświetlają tylko wartość przekazaną do odpowiedniej metody **Text**. Na przykład dla następującego kodu:

    echo Text::_( 'Reports Import Configuration' );

Jeśli ciąg nie jest przetłumaczony, zostanie wyświetlony jako:

    # /administrator/components/com_reports/views/reports/tmpl/default.php
    REPORTS IMPORT CONFIGURATION=Reports Import Configuration

Jeśli prefiks klucza Strip jest ustawiony na „Reports”, wyświetlanie zmieni się nieznacznie:

    # /administrator/components/com_reports/views/reports/tmpl/default.php
    REPORTS IMPORT CONFIGURATION=Import Configuration

Należy pamiętać, że wyświetlana ścieżka jest tylko najlepszym przybliżeniem opartym na wywołaniu funkcji PHP
*debug_backtrace*. Czasami jest dokładna, czasami nie, a ponadto zdarzają się przypadki, w których nie można określić żadnego pliku. W takich przypadkach należy kierować się własnym osądem.

*Przetłumaczone przez openai.com*