<!--
{
    "source": "https://docs.joomla.org/J4.x:Updating_from_an_existing_version",
    "title": "Aktualizacja wersji",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

**Pamiętaj: Zawsze wykonuj kopię zapasową witryny przed aktualizacją.**

Zalecanym sposobem aktualizacji instalacji Joomla! jest użycie *Komponentu
aktualizacji Joomla*.

Standardowa instalacja Joomla 4 i nowszych wersji po zalogowaniu zawiera
pomocny panel powiadomień na pulpicie głównym. Możesz od razu sprawdzić, czy
dostępna jest aktualizacja oraz jaki jest jej numer wersji.

Komunikat o aktualizacji wyświetlany w panelu powiadomień zależy od
*Kanału aktualizacji* ustawionego na stronie *Joomla Update: Opcje* oraz
bieżącej wersji *pomniejszej*. Po ustawieniu **Kanału aktualizacji** na
**Domyślny** wyświetlane są powiadomienia o aktualizacjach w ramach bieżącej
wersji *głównej*. Po ustawieniu parametru na *Joomla Next* możesz zaktualizować
system do najnowszej bieżącej wersji, a następnie wybrać przycisk
**Sprawdź aktualizacje**, aby sprawdzić, czy dostępna jest kolejna wersja
*główna*.

Chociaż Joomla powiadomi Cię, gdy dostępna będzie aktualizacja, jej wykonanie
należy do Ciebie. Jest to prosty proces, który należy przeprowadzić przy
najbliższej okazji, aby utrzymać witrynę w aktualnym stanie.

## Dostęp do komponentu aktualizacji

Jeśli panel powiadomień jest wyświetlany na pulpicie głównym, wybierz przycisk
**Dostępna wersja x.y.z — Aktualizuj teraz!**, aby przejść do komponentu
aktualizacji.

![powiadomienie o aktualizacji Joomla na pulpicie głównym](../../../en/images/migration/version-update/01-version-update-notification-home-dashboard.png)

Alternatywnie, aby uzyskać dostęp do komponentu aktualizacji z menu
administratora, wybierz **System**, aby przejść do **pulpitu systemu**.

![powiadomienie o aktualizacji Joomla na pulpicie systemu](../../../en/images/migration/version-update/02-version-update-notification-system-dashboard.png)

Pulpit systemu zawiera *panel aktualizacji*, który obejmuje łącze Joomla
wyświetlające numer dostępnej wersji aktualizacji. Wybierz łącze **Joomla**,
aby przejść do komponentu aktualizacji.

## Wykonywanie aktualizacji

Joomla! 4 i 5 udostępniają kontrolę wstępną aktualizacji pod kątem aktualizacji
wersji pomniejszych. Ten widok komponentu aktualizacji Joomla wyświetla
specyfikację techniczną serwera, na którym znajduje się witryna, oraz
rozszerzenia podstawowe i innych firm korzystające z serwera aktualizacji,
w formie listy.

**Uwaga:** Ekran *kontroli wstępnej aktualizacji* nie jest wyświetlany, jeśli
witryna korzysta z bieżącej wersji **pomniejszej**.

![kontrola wstępna aktualizacji Joomla](../../../en/images/migration/version-update/03-version-update-pre-update-check.png)

Zwróć szczególną uwagę na wyniki kontroli i podejmij działania w celu
rozwiązania wszelkich wyróżnionych problemów przed aktualizacją. Przed
aktualizacją Joomla może być konieczne zaktualizowanie, wyłączenie lub
odinstalowanie niezgodnych rozszerzeń.

Często wyświetlane są ostrzeżenia dotyczące *zalecanych ustawień*, ponieważ
zależą one od konkretnego serwera i hostingu. Prawdopodobnie występowały one
już podczas instalacji Joomla i najpewniej nie uniemożliwią ukończenia
aktualizacji.

*Pamiętaj o przypomnieniu, że zdecydowanie zaleca się wykonanie kopii zapasowej,
jeśli nie została jeszcze utworzona!*

Pod przyciskiem aktualizacji znajduje się łącze. W większości przypadków możesz
je zignorować. Udostępnia ono opcję ręcznego przesłania plików aktualizacji,
jeśli serwer znajduje się za zaporą sieciową lub z innego powodu nie może
połączyć się z serwerami aktualizacji Joomla.

Po przejrzeniu kontroli wstępnej aktualizacji i upewnieniu się, że wszystko jest
w porządku, wybierz **Aktualizuj**.

### Potwierdzanie aktualizacji

![strona rozpoczęcia aktualizacji](../../../en/images/migration/version-update/04-version-update-start-update.png)

Zaznacz pole wyboru, aby potwierdzić, że utworzono kopię zapasową i sprawdzono,
czy rozszerzenia są zgodne, a następnie kliknij przycisk **Rozpocznij
aktualizację**.

### Postęp aktualizacji

![strona postępu aktualizacji](../../../en/images/migration/version-update/05-version-update-progress.png)

Po rozpoczęciu aktualizacji pojawi się pasek postępu, gdy pliki Joomla będą
aktualizowane.

### Ukończenie

![strona ukończenia aktualizacji](../../../en/images/migration/version-update/06-version-update-completion.png)

Gdy pasek postępu osiągnie 100%, komunikat systemowy potwierdzi, że witryna
została zaktualizowana, oraz wyświetli numer wersji. Numer wersji zostanie
również zaktualizowany na górnym pasku narzędzi, obok nazwy witryny.

Kliknij przycisk **Wstecz**, aby powrócić do komponentu aktualizacji Joomla,
w którym można ponownie sprawdzić dostępność aktualizacji.

## Kontrole po aktualizacji

Po zakończeniu aktualizacji należy przeprowadzić kilka kontroli, aby upewnić
się, że wszystko przebiegło zgodnie z oczekiwaniami, nie występują żadne błędy
i nie zaszły zmiany wymagające dalszych działań.

### Kontrola strony frontowej

Przejdź do strony frontowej witryny i sprawdź, czy działa oraz wyświetla się
tak jak przed aktualizacją. Użyj kombinacji *Shift + Odśwież*, aby wymusić
ponowne załadowanie przez przeglądarkę wszelkich zmian w arkuszach stylów
i skryptach.

### Kontrole systemu

Z menu bocznego wybierz **System**, aby przejść do pulpitu systemu.
Zawiera on przegląd bieżącego stanu witryny Joomla.

![pulpit systemu po aktualizacji](../../../en/images/migration/version-update/07-version-update-after-update.png)

W tym przykładzie widzimy, że od czasu aktualizacji mamy dwa elementy,
które wymagają uwagi. Są one oznaczone etykietą zawierającą liczbę.
Liczba wskazuje, ile elementów wymaga uwagi. Kliknięcie każdego z nich
pozwoli je naprawić.

**Uwaga:** Pulpit systemu wykonuje sprawdzenie za każdym razem, gdy strona jest
ładowana. Należy pamiętać, że ustawienia pamięci podręcznej przeglądarki mogą
mieć na to wpływ. Dobrą praktyką jest wyczyszczenie pamięci podręcznej
przeglądarki podczas sprawdzania za pomocą
*Shift + Odśwież*.

### Sprawdzanie bazy danych

Przejdź do **System → Konserwacja → Baza danych**. Jeśli baza danych jest
aktualna, powinien zostać wyświetlony ekran podobny do poniższego:

![sprawdzanie bazy danych po aktualizacji bez problemów](../../../en/images/migration/version-update/08-version-update-after-update-database-check-no-problems.png)

Jeśli baza danych nie jest aktualna, zostanie wyświetlony ekran zawierający listę
znalezionych problemów, podobny do poniższego:

![sprawdzanie bazy danych po aktualizacji z problemami](../../../en/images/migration/version-update/09-version-update-after-update-database-check-problems.png)

W takim przypadku wybierz *Nazwę* problematycznego rozszerzenia, a następnie
przycisk Aktualizuj strukturę na pasku narzędzi. Joomla zaktualizuje bazę danych,
aby naprawić wymienione problemy, a następnie ponownie wyświetli ekran. Jeśli
naprawa się powiodła, zostanie wyświetlona informacja, że baza danych jest aktualna.

**Uwaga:** Jeśli nadal występują błędy, upewnij się, że wszystkie tabele bazy danych
są zaznaczone.

## Wykrywanie rozszerzeń systemu

W niektórych przypadkach podczas aktualizacji do nowej wersji Joomla dodawane są
nowe rozszerzenia rdzenia. Jeśli wystąpiły problemy z aktualizacją bazy danych,
rozszerzenia te mogły nie zostać poprawnie zainstalowane. Aby to sprawdzić,
przejdź do **System → Wykrywanie**. Następnie wybierz ikonę Wykrywanie
na pasku narzędzi. Ekran powinien wyglądać następująco:

![ekran wykrywania bez rozszerzeń do zainstalowania](../../../en/images/migration/version-update/10-version-update-after-update-discover.png)

Jeśli tak jest, oznacza to, że wszystkie nowe rozszerzenia dodane podczas aktualizacji
zostały poprawnie zainstalowane w bazie danych.

Jeśli istnieją niezainstalowane rozszerzenia, zostaną one wyświetlone podobnie jak
na poniższym ekranie:

![ekran wykrywania z wykrytymi rozszerzeniami do zainstalowania](../../../en/images/migration/version-update/11-version-update-after-update-discover-found.png)

W takim przypadku zaznacz pola wyboru i kliknij ikonę Instaluj
na pasku narzędzi. Joomla zainstaluje rozszerzenie lub rozszerzenia, a następnie wyświetli
ekran bez wykrytych rozszerzeń. W tym momencie nowe rozszerzenia
zostały zainstalowane w bazie danych.

## Rozwiązywanie problemów

Jeśli masz jakiekolwiek pytania, problemy lub błędy przed aktualizacją, w jej trakcie lub po niej,
zadaj je na
[forum Migracja i aktualizacja do Joomla! 4.x](https://forum.joomla.org/viewforum.php?f=812).

Jeśli podczas procesu aktualizacji wystąpią problemy lub błędy, oto kilka
wskazówek.

- Wyczyść pamięć podręczną przeglądarki. Po aktualizacji mogły nastąpić zmiany w CSS lub
  JavaScript, które trzeba będzie ponownie załadować w przeglądarce internetowej.
- Jeśli po aktualizacji zostaną wyświetlone komunikaty o błędach bazy danych, sprawdź
  odnośnik **System → Panel konserwacji → Baza danych**. W niektórych
  przypadkach wystąpienie błędu bazy danych uniemożliwia wykonanie wszystkich
  aktualizacji bazy danych. W takim przypadku możesz uruchomić je za pomocą odnośnika Baza danych,
  a następnie użyć metody **System → Instalacja → Wykrywanie**,
  aby sprawdzić i zainstalować nowe rozszerzenia.
- Proces aktualizacji tworzy lub uzupełnia plik dziennika o nazwie
administrator/logs/joomla_update.php, który można otworzyć w edytorze tekstu,
  aby zobaczyć kroki zapisane w dzienniku. Zostaną w nim wyświetlone główne etapy (pobieranie pliku zip,
  instalacja, wykonywanie instrukcji SQL, czyszczenie), mniej więcej tak:

```
2024-04-17T09:13:16+00:00    INFO 127.0.0.1    update    Update started by user Jimmy (139). Old version is 5.0.3.
2024-04-17T09:13:18+00:00    INFO 127.0.0.1    update    Downloading update file from ...
2024-04-17T09:13:28+00:00    INFO 127.0.0.1    update    File Joomla_5.1.0-Stable-Update_Package.zip downloaded.
2024-04-17T09:13:28+00:00    INFO 127.0.0.1    update    Starting installation of new version.
2024-04-17T09:13:40+00:00    INFO 127.0.0.1    update    Finalising installation.
2024-04-17T09:13:40+00:00    INFO 127.0.0.1    update    Start of SQL updates.
2024-04-17T09:13:40+00:00    INFO 127.0.0.1    update    The current database version (schema) is 5.0.0-2023-09-11.
... Lots of individual SQL queries
2024-04-17T09:13:41+00:00    INFO 127.0.0.1    update    End of SQL updates.
2024-04-17T09:13:41+00:00    INFO 127.0.0.1    update    Uninstalling extensions
2024-04-17T09:13:41+00:00    INFO 127.0.0.1    update    Deleting removed files and folders.
2024-04-17T09:13:44+00:00    INFO 127.0.0.1    update    Cleaning up after installation.
2024-04-17T09:13:44+00:00    INFO 127.0.0.1    update    Update to version 5.1.0 is complete.
```

*Przetłumaczone przez openai.com*