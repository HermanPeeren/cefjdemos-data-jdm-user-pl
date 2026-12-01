<!--
{
    "source": "https://docs.joomla.org/Smart_Search_configuration_options",
    "title": "Opcje inteligentnego wyszukiwania",
    "description": " ",
    "author": ""
}
-->

## Informacje o opcjach

Opcje umożliwiają zarządzanie globalnymi ustawieniami inteligentnego wyszukiwania. Ustawienia
opcji są dziedziczone przez widoki, jednak ustawienia w pozycji menu
zastąpią ustawienia globalne.

Panel opcji jest podzielony na dwie części. Po zakończeniu
wprowadzania zmian wybierz przycisk Zapisz, w przeciwnym razie wybierz przycisk Anuluj,
aby odrzucić wszelkie zmiany.

## Opcje wyszukiwania

Opcje wyszukiwania sterują zachowaniem formularzy wyszukiwania i wyników
wyszukiwania w interfejsie użytkownika Findera.

- **Opis wyniku** — ta opcja określa, czy wyniki wyszukiwania
  powinny być wyświetlane z opisami. Domyślnie: Pokaż.
- **Długość opisu** — ta opcja określa maksymalną liczbę znaków
  w opisach wyników wyszukiwania. Opisy są skracane do maksymalnej długości, ale
  skracanie zawsze odbywa się przy ostatnim znaku spacji, aby nie ucinać
  słów w połowie. Opcja działa tylko wtedy, gdy opcja Opis wyniku jest ustawiona na
  Pokaż. Domyślnie: 255 znaków.
- **Adres URL wyniku** — ta opcja określa, czy wyniki wyszukiwania powinny
  być wyświetlane z adresami URL poniżej opisu (jeśli włączono). Domyślnie: Pokaż.
- **Wyszukiwanie zaawansowane** — ta opcja określa, czy opcje wyszukiwania
  zaawansowanego powinny być wyświetlane. Domyślnie: Pokaż.
- **Rozwiń wyszukiwanie zaawansowane** — opcje wyszukiwania zaawansowanego znajdują się
  w zwijanym kontenerze. Ta opcja określa, czy kontener opcji wyszukiwania
  zaawansowanego powinien być domyślnie rozwinięty. Domyślnie:
  Nie.
- **Filtry daty** — ta opcja określa, czy filtry daty
  powinny być wyświetlane w opcjach wyszukiwania zaawansowanego. Domyślnie: Ukryj.
- **Etykiety wyników** — ta opcja określa, czy wyniki wyszukiwania
  powinny być wyświetlane z etykietami. Wymaga zainstalowania JXtended Labels.
  Domyślnie: Pokaż.
- **Wyróżniaj wyszukiwane hasła** — ta opcja określa, czy wyszukiwane hasła
  powinny być wyróżniane w wynikach wyszukiwania. Domyślnie: Tak.

## Opcje indeksu

Opcje indeksu kontrolują działanie indeksatora używanego do przetwarzania
i analizowania treści na potrzeby wyszukiwania. Większość ustawień, takich jak
mnożnik wagi i opcje stemmingu, nie spowoduje natychmiastowych zmian, ponieważ
są one używane podczas indeksowania, a skutki zmiany tych ustawień będą widoczne
dopiero po usunięciu indeksu i ponownym jego uruchomieniu.

- **Rozmiar partii indeksatora** – Ta opcja określa rozmiar partii indeksatora.
  Indeksator Smart Search dzieli cały proces indeksowania na kilka partii, aby
  zmniejszyć obciążenie serwera i uniknąć limitów pamięci oraz czasu wykonywania
  PHP. Jeśli indeksowane elementy treści są szczególnie krótkie i/lub serwer jest
  szczególnie szybki, indeksator może przetwarzać więcej elementów w jednej
  partii. Jeśli jednak indeksowane elementy treści są szczególnie długie i/lub
  serwer jest szczególnie wolny, indeksator musi przetwarzać mniej elementów
  w jednej partii. Wartość domyślna to 50.
- **Limit tabeli pamięci** – Ta opcja określa limit tabeli pamięci.
  Indeksator Smart Search używa tabel pamięci MySQL do tymczasowego przechowywania
  danych treści zamiast przechowywania ich w buforach pamięci PHP, ponieważ duże
  elementy treści szybko wyczerpują domyślne limity pamięci PHP. Tabele pamięci
  MySQL również mają regulowane limity rozmiaru, a ich dostosowanie nie jest
  niezawodne. To ustawienie służy do obsługi tabel pamięci z mniejszymi niż
  zwykle limitami rozmiaru i powinno być dostosowywane wyłącznie w przypadku
  wystąpienia błędów Table Full podczas indeksowania. Wartość domyślna to 30 000.
  Jeśli występują błędy „table full”, spróbuj **zmniejszyć** ten parametr.
  Optymalna wartość powinna skutkować tabelami pamięci nieco mniejszymi niż
  parametr <a
  href="http://dev.mysql.com/doc/refman/5.1/en/server-system-variables.html#sysvar_max_heap_table_size"
  rel="nofollow noreferrer noopener"><em>max_heap_table_size</em></a>
  w MySQL, którego wartość domyślna wynosi 16 megabajtów.
- **Mnożnik wagi tekstu tytułu** – Ta opcja określa, jaki wpływ tekst tytułu
  ma na ogólny wynik trafności wyniku wyszukiwania. Wartość domyślna to 1,7.
- **Mnożnik wagi tekstu treści** – Ta opcja określa, jaki wpływ tekst treści
  ma na ogólny wynik trafności wyniku wyszukiwania. Wartość domyślna to 0,7.
- **Mnożnik wagi metadanych** – Ta opcja określa, jaki wpływ tekst metadanych
  ma na ogólny wynik trafności wyniku wyszukiwania. Wartość domyślna to 1,2.
- **Mnożnik wagi tekstu ścieżki** – Ta opcja określa, jaki wpływ tekst
  ścieżki/URL ma na ogólny wynik trafności wyniku wyszukiwania. Wartość domyślna
  to 2,0.
- **Mnożnik wagi pozostałego tekstu** – Ta opcja określa, jaki wpływ pozostały
  tekst ma na ogólny wynik trafności wyniku wyszukiwania. Wartość domyślna to 0,3.
- **Stemmer** – Ta opcja określa, jaki stemmer językowy powinien być używany
  podczas indeksowania. Stemmer English Only to implementacja w czystym PHP,
  która nie ma żadnych zależności. Stemmer Snowball wymaga rozszerzenia Stem
  dla PHP, ale zapewnia obsługę 14 języków, w tym duńskiego, niemieckiego,
  angielskiego, hiszpańskiego, fińskiego, francuskiego, węgierskiego,
  włoskiego, norweskiego, niderlandzkiego, portugalskiego, rumuńskiego,
  rosyjskiego i tureckiego. Wartość domyślna to English Only.
- **Włącz rejestrowanie** – tworzy plik dziennika podczas procesu indeksowania.
  Wartość domyślna to nie.

*Przetłumaczone przez openai.com*