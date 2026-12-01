<!--
{
    "source": "https://docs.joomla.org/Installing_an_extension",
    "title": "Instalowanie rozszerzenia",
    "description": " ",
    "author": ""
}
-->

## Dokumentacja rozszerzenia

Przed rozpoczęciem zawsze warto przeczytać dokumentację związaną
z rozszerzeniem. Większość rozszerzeń ma strony główne i fora, dlatego
dobrym pomysłem jest najpierw je odwiedzić. Jeśli rozszerzenie zawiera
plik README, należy go przeczytać. Mogą w nim znajdować się specjalne
instrukcje dotyczące instalacji lub konfiguracji.

## System / Instalowanie / Rozszerzenia

Formularz System / Instalowanie / Rozszerzenia jest dość dobrze opisany na
ekranie pomocy. Mniej oczywiste jest to, że każda z metod instalacji
jest wtyczką. We wczesnych wydaniach Joomla 4 wtyczka Instaluj z internetu
znajdowała się na początku listy i możliwe, że nadal tak jest
w zaktualizowanych wersjach. Umieszczenie tej metody na początku jest
niewygodne, jeśli zwykle korzystasz z jednej z pozostałych metod, ponieważ
pobieranie danych z witryny Katalogu rozszerzeń Joomla zajmuje kilka sekund.

Aby zmienić kolejność:

- Przejdź do **Pulpit główny / Wtyczki**
- Wybierz **instalator** z rozwijanego filtra **Wybierz typ**.
- Wybierz ikonę **Kolejność sortowania**, aby wyświetlić uchwyty
  sortowania (pionowy wielokropek).
- Przeciągnij element **Instalator - Instaluj z internetu** na dół
  listy.
- Wróć do **System / Instalowanie / Rozszerzenia**, aby zobaczyć wynik.

Możesz teraz użyć jednej ze standardowych metod instalacji.

### Prześlij plik pakietu

W przypadku większości rozszerzeń i większości użytkowników procedura będzie
następująca:

- Pobierz rozszerzenie na komputer lokalny jako pakiet w formacie zip.
- Na zapleczu swojej witryny Joomla (w panelu administracyjnym) wybierz
  **System → Instalowanie → Rozszerzenia**.
- Na karcie **Prześlij plik pakietu** wybierz przycisk *Przeglądaj w poszukiwaniu pliku*
  i wybierz pakiet rozszerzenia na komputerze lokalnym lub przeciągnij
  plik z menedżera plików.
- Proces przesyłania i instalacji rozpocznie się automatycznie.
- Niektóre rozszerzenia mogą zawierać dodatkowe instrukcje dotyczące instalacji.
- Pamiętaj, że moduły i wtyczki zwykle trzeba włączyć, zanim zaczną działać.

### Instaluj z katalogu

Niektóre rozszerzenia mogą być zbyt duże, aby użyć metody Prześlij plik pakietu.
Zwykle wynika to z ograniczenia *Maksymalny rozmiar przesyłanego pliku* ustawionego
przez usługodawcę hostingu. W takim przypadku możesz użyć metody Instaluj z katalogu.

- Utwórz tymczasowy katalog na lokalnym dysku twardym i rozpakuj
  archiwum rozszerzenia w tym tymczasowym katalogu.
- Korzystając z FTP, prześlij zawartość tego katalogu (w tym pliki
  i podkatalogi) do katalogu /tmp w katalogu głównym Joomla na serwerze,
  tak aby ścieżka wyglądała na przykład tak: /tmp/acmeextension.
- W polu Katalog instalacji podaj katalog serwera, do którego
  przesłano pliki i podkatalogi pakietu, na przykład
  /home/username/public_html/tmp/acmeextension.
- Wybierz przycisk **Sprawdź i zainstaluj**, a Joomla! zainstaluje zawartość
  wskazanego katalogu.

### Instaluj z adresu URL

Zamiast pobierać plik zip na komputer lokalny, możesz po prostu użyć
adresu URL pobierania. Joomla pobierze plik zip bezpośrednio, pomijając
etapy pobierania i przesyłania stosowane w poprzednich metodach.

### Instaluj z internetu

Ta opcja umożliwia zainstalowanie rozszerzenia bezpośrednio z Katalogu
rozszerzeń Joomla!. Początkowa lista jest uporządkowana według liczby
recenzji, ale możesz wybrać kategorię, aby szybko znaleźć listę rozszerzeń,
które mogą odpowiadać Twoim potrzebom.

## System / Instalowanie / Wykrywanie

Jak opisano na ekranie pomocy, funkcja Wykrywanie umożliwia instalowanie
rozszerzeń, które są zbyt duże dla niektórych systemów, zwłaszcza
w środowiskach niedrogiego hostingu współdzielonego. Mniej oczywiste może być
to, że konieczne może być utworzenie katalogów w różnych miejscach usługi
hostingowej, zazwyczaj:

- Prześlij pliki witryny do siteroot/components/com_mybigcomponent
- Prześlij pliki administratora do
  siteroot/administrator/components/com_mybigcomponent
- Prześlij multimedia (css i javascript) do siteroot/media/com_mybigcomponent
- Prześlij pliki językowe witryny do siteroot/language/en-GB, jeśli nie znajdują
  się w katalogu językowym w katalogu witryny komponentu.
- Prześlij pliki językowe administratora do
  siteroot/administrator/language/en-GB, jeśli nie znajdują się w katalogu
  językowym w katalogu administratora komponentu.

Po wykonaniu tych czynności funkcja Wykrywanie powinna znaleźć komponent
i umożliwić jego instalację, a komponent może rzeczywiście działać.

## Języki instalacji systemu

Domyślnym językiem jest angielski GB. Nie można go usunąć ani zainstalować.
Może nie być to oczywiste, ale każda strona najpierw ładuje odpowiednie ciągi
en-GB, aby klucze językowe używane przez programistów nie pojawiały się w
wyniku strony. Jeśli użytkownik wybrał język inny niż angielski, ładowany jest
język użytkownika, zastępując ciągi angielskie. Jeśli język nie został w pełni
przetłumaczony, wynikiem będzie mieszanka języka użytkownika i ciągów
angielskich. Może to wyglądać dziwnie, ale jest lepsze niż mieszanka języka
użytkownika i kluczy używanych przez programistów.

Z listy dostępnych języków wybierz ten, który chcesz zainstalować.
Niektóre są oznaczone zielonym przyciskiem, wskazującym, że są aktualne
względem bieżącej wersji Joomla. Inne są oznaczone żółtym przyciskiem, wskazującym,
że nie są jeszcze w pełni aktualne. Mimo to kontynuuj instalację. W niektórych
miejscach możesz zobaczyć angielskie słowa tam, gdzie powinny znajdować się
słowa w wybranym języku. Mogą jednak występować rzadko.

*Przetłumaczone przez openai.com*