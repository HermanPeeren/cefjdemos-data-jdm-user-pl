<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=system&filename=backup.md",
    "title": "Kopia zapasowa",
    "description": " ",
    "author": ""
}
-->

## Wypadki się zdarzają!

Tworzenie i utrzymanie strony internetowej wymaga dużo czasu, wysiłku i pieniędzy.
Szkoda byłoby stracić to wszystko w wyniku nieszczęśliwego wypadku. Wykonywanie kopii
zapasowych jest łatwe w przypadku przeciętnych stron. Duże lub specjalistyczne strony
prawdopodobnie wymagają specjalistycznej porady.

## Strategia tworzenia kopii zapasowych

Witryny Joomla! składają się z dwóch części:

* **Plików** znajdujących się w drzewie katalogów głównych Joomla. Pomiędzy aktualizacjami
  pliki mogą się zbytnio nie zmieniać, ponieważ dotyczą głównie kodu. Mogą być dodawane
  nowe obrazy i dokumenty, a także nadpisania szablonu.
* **Bazy danych** znajdującej się w innym miejscu na serwerze hosta. Baza danych zawiera
  większość treści witryny i może często się zmieniać, gdy użytkownicy dodają lub edytują
  treści.

Każdy właściciel witryny potrzebuje strategii odzyskiwania witryny na wypadek katastrofy.
Częstą poradą na forach jest **przywrócenie ostatniej kopii zapasowej**. Zdecyduj więc,
co i jak często chcesz tworzyć kopie zapasowe.

Usługi hostingowe często wykonują **migawki** witryn klientów i mogą być w stanie
przywrócić witrynę do stanu z wczoraj, zeszłego tygodnia lub zeszłego miesiąca. Może to
jednak obejmować wszystko, co znajduje się na koncie, na przykład pocztę i inne pakiety
oprogramowania. Nie polegaj na tym w procesie odzyskiwania witryny Joomla.

W tym artykule opisano kilka popularnych **bezpłatnych** metod tworzenia kopii zapasowych
witryn Joomla. Możesz zdecydować się na płatne narzędzia i/lub usługi tworzenia kopii
zapasowych, ale nie zostały one tutaj omówione.

## Akeeba Backup

Jeśli użyjesz menu administratora, aby przejść do **System / Install Extensions
/ Install From Web**, pierwszym elementem na liście będzie *Akeeba Backup*. Znajduje się
na pierwszym miejscu, ponieważ ma największą liczbę pozytywnych recenzji. Nie trzeba
dodawać, że ma bardzo długą historię i nienaganną reputację. Dostępna jest wersja
bezpłatna oraz płatna wersja z dodatkowymi funkcjami. Jest to powszechny model biznesowy
twórców rozszerzeń. Nie obawiaj się! Wersja bezpłatna jest łatwa w użyciu, nie zawiera
rozpraszających elementów i jest wystarczająca dla większości witryn. Jej działanie:

* Akeeba Backup analizuje instalację, aby określić optymalne ustawienia do utworzenia
  pliku kopii zapasowej.
* Tworzy złożony plik kopii zapasowej zawierający wszystkie pliki witryny i zawartość
  bazy danych.
* Przechowuje kopie zapasowe ze znacznikami czasu, które można odpowiednio zarządzać,
  pobierać lub usuwać.
* Pobierany plik ma rozszerzenie .jpa. Zaleca się użycie FTP do jego pobrania.
* Istnieje oddzielna aplikacja Akeeba Kickstart do rozpakowywania pliku .jpa.
  Wszystko to opisano na stronie Akeeba Manage Backups.
* Po rozpakowaniu witryna jest instalowana za pomocą instalatora Akeeba w kolejności
  podobnej do instalacji Joomla.
* Instalator zmienia konfigurację, aby umożliwić przywrócenie w innej lokalizacji,
  i prosi o podanie danych nowej bazy danych.

Jedynym problemem, który może wystąpić, jest bardzo duży rozmiar pliku kopii zapasowej.
Jeśli zezwolisz na gromadzenie kopii zapasowych, możesz przekroczyć limit miejsca na pliki.

Wypróbuj! Nic to nie kosztuje i zajmuje minuty, a nie godziny.

## Narzędzia hosta

Większość usług hostingowych udostępnia narzędzia do tworzenia kopii zapasowych. Przykład:

### cPanel

Na stronie **Tools** element *Files* zawiera odnośnik *Backup*. Strona **Backup**
zawiera trzy opcje:

*  **Full Backup:** Pełna kopia zapasowa tworzy archiwum wszystkich plików i konfiguracji
   witryny. Możesz użyć tego pliku, aby przenieść konto na inny serwer lub zachować lokalną
   kopię plików.
* **Partial Backup**
    - Pobierz kopię zapasową katalogu domowego
    - Pobierz kopię zapasową bazy danych (wraz z listą baz danych)

Dostępne są również opcje **Restore** każdego z tych typów kopii zapasowych. Mogą być
także dostępne opcje tworzenia automatycznych kopii zapasowych.

Poszczególne foldery można kompresować w różnych formatach odpowiednich do pobrania za
pomocą menedżera plików cPanel. Bazę danych można wyeksportować za pomocą phpMyAdmin.
Żadna z tych metod nie została tutaj omówiona.

## Narzędzia lokalne

Czasami może być konieczne utworzenie lokalnej kopii zapasowej witryny na laptopie lub
komputerze stacjonarnym w biurze. Możesz na przykład chcieć skopiować witrynę z/do usługi
hostingowej z/do lokalnego komputera. Jeśli masz lokalną instalację Joomla, możesz użyć
Akeeba Backup zgodnie z powyższym opisem. W przeciwnym razie możesz utworzyć osobne kopie
zapasowe bazy danych i plików Joomla.

### mysqldump

Jeśli używasz MySQL, prawdopodobnie masz dostępne narzędzie wiersza poleceń *mysqldump*.
Wypróbuj to polecenie:

```bash
/usr/local/mysql/bin/mysqldump -u root -p dbname > ~/tmp/dbname-dump.sql
```

gdzie `root` to użytkownik mający dostęp do bazy danych, a `dbname` to nazwa bazy danych,
którą chcesz wyeksportować. Może pojawić się monit o wprowadzenie hasła.

Możesz również przekierować dane wyjściowe do polecenia zip lub gzip:
```bash
/usr/local/mysql/bin/mysqldump -u root -p dbname | gzip > ~/tmp/dbname-dump.sql.gz
```

### phpMySQL

Aby wykonać to samo zadanie za pomocą lokalnej instalacji phpMyAdmin, otwórz ją
i wybierz bazę danych, którą chcesz wyeksportować. Wybierz przycisk **Export**
u góry ekranu. Domyślnie szybki eksport (*Quick*) używa formatu wyjściowego SQL.
Wybierz przycisk **Export**, aby to wypróbować. Zostanie wyświetlona prośba o
wskazanie pliku wyjściowego.

Jeśli wybierzesz opcję *Custom*, będziesz mieć możliwość wybrania opcji
kompresji danych wyjściowych: brak kompresji, zip lub gzip. Wypróbuj
skompresowany eksport i wybierz przycisk **Export**.

Musisz **sprawdzić** wyeksportowaną bazę danych. Utwórz nową bazę danych, na
przykład `animporttest`, aby znajdowała się blisko początku listy baz danych.
Po wybraniu nowej, pustej bazy danych użyj przycisku **Import** u góry ekranu.
W formularzu importu użyj opcji **Browse**, aby znaleźć wyeksportowany plik,
a następnie wybierz przycisk **Import**.

Warto było wykonać tę **kontrolę**. Eksport gzip obejmował tylko trzy tabele.
Eksport zip zadziałał poprawnie. Było to widoczne w rozmiarach wyeksportowanych
plików. Plik zip miał 4 MB, ale plik gzip tylko 75 KB. Gdzieś musi być jakiś
błąd!

### Zip i Gzip

Te narzędzia wiersza poleceń są dość powszechne i często używa się ich za
pośrednictwem interfejsów graficznych. Na przykład w Finderze na komputerze Mac
mogę wybrać katalog zawierający witrynę Joomla, kliknąć prawym przyciskiem myszy
i wybrać polecenie **Compress**. Utworzenie archiwum zip zajmuje kilka sekund i
nie wpływa na oryginał.

## Przywracanie kopii zapasowej

Typowe zalecenia z forum Joomla:

* Nie przywracaj kopii zapasowej na uszkodzonej witrynie.
* Opróżnij bazę danych, usuwając wszystkie tabele, albo utwórz nową bazę danych
  i przypisz do niej użytkownika bazy danych.
* Usuń wszystkie katalogi i pliki znajdujące się w głównym katalogu Joomla.

## Akeeba Quickstart

Jeśli używasz Akeeba Backup, użyj Akeeba Quickstart, aby przywrócić kopię
zapasową.
* Zapoznaj się z [samouczkiem wideo](http://akee.ba/abrestoreanywhere).
* Pobierz Akeeba Quickstart (PDF 94 KB)
bezpłatnie.
* Sprawdź, czy przywrócona witryna działa prawidłowo!

Akeeba Quickstart przywraca zarówno bazę danych, jak i pliki Joomla. Inne
metody przywracają bazę danych i pliki Joomla oddzielnie.

## Przywracanie bazy danych

Jeśli masz kopię zapasową bazy danych, najlepiej użyć narzędzi systemowych do
jej przywrócenia. *phpMyAdmin* może zainstalować bazy danych o umiarkowanym
rozmiarze, ale w przypadku dużych baz danych może zabraknąć mu czasu lub pamięci.

Jeśli korzystasz z cPanelu w usłudze hostingowej, możesz zaimportować bazę
danych ze strony *Backup / Restore*. Nie opisano tego tutaj.

Jeśli masz dostęp do wiersza poleceń — w usłudze hostingowej albo na lokalnym
laptopie lub komputerze stacjonarnym — możesz użyć wiersza poleceń `mysql` do
wykonania importu. Prześlij archiwum bazy danych do tymczasowej lokalizacji
poza drzewem witryny internetowej i rozpakuj je, tak aby uzyskać nazwę pliku
kończącą się na `.sql`. Następnie użyj następującego polecenia:
```
mysql -u dbusername -p -D dbname < db_dump_file.sql
```

Zastąp `dbusername`, `dbname` i `db_dumo_file.sql` rzeczywistymi wartościami
swojej witryny. Może zostać wyświetlona prośba o podanie nazwy użytkownika i
hasła bazy danych. Może to potrwać chwilę, ale proces powinien zakończyć się
pomyślnie.

## Przywracanie plików

Jest to prosta kwestia rozpakowania skompresowanego pliku z ostatniej kopii
zapasowej. Z wyjątkiem tego, że czasami nie jest to takie proste. W zależności
od systemu operacyjnego i wybranej metody zarchiwizowane katalogi i pliki mogą
pojawić się w bieżącym katalogu albo w nowym katalogu, lub może zostać
wyświetlona prośba o wskazanie katalogu docelowego. Dopóki nie będziesz wiedzieć,
jak zachowuje się Twój system, najlepiej może być umieścić archiwum w pustym
katalogu, rozpakować je tam, a następnie przenieść zawierający je katalog w
miejsce, w którym powinien się znaleźć.

Niektórzy użytkownicy wolą używać SFTP do przesyłania plików do usługi
hostingowej z plików archiwum rozpakowanych lokalnie. Plików są tysiące, więc
jest to dość czasochłonne.

W głównym katalogu witryny znajduje się plik o nazwie `configuration.php`.
Zawiera on nazwę bazy danych i dane uwierzytelniające dostępu. Upewnij się, że
są one prawidłowe dla przywróconej witryny. Plik ma ustawione uprawnienia dostępu
na 444. Należy je zmienić na 644, aby można było zapisać wszelkie potrzebne
zmiany.

Jeśli wszystko pójdzie dobrze, przywrócona witryna powinna działać i znajdować
się w stanie, w jakim była w momencie tworzenia kopii zapasowej.

## Kopiowanie witryny

Istnieje kilka dobrych powodów, aby skopiować całą witrynę z jednego serwera na
inny. Na przykład eksperci z forum często zalecają użytkownikom utworzenie
lokalnej wersji witryny na laptopie lub komputerze stacjonarnym do celów
testowych, takich jak wypróbowywanie nowych rozszerzeń lub projektów. Czasami
ktoś decyduje się na przejście do nowej usługi hostingowej ze względu na koszty
lub wydajność.

Niezależnie od powodu proces jest stosunkowo prosty: utwórz kopię zapasową
oryginalnej witryny i przywróć ją w witrynie docelowej. Należy zwrócić uwagę na
kilka kwestii:

* Upewnij się, że host docelowy spełnia minimalne wymagania techniczne Joomla.
  Zwykle oznacza to odpowiednie wersje serwera, PHP i bazy danych.
* Po instalacji może się okazać, że niektóre niezbędne moduły nie zostały
  włączone. Większość usług hostingowych rozwiąże takie problemy na żądanie.

*Przetłumaczone przez openai.com*