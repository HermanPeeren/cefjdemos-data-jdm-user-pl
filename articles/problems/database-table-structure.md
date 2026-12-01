<!--
{
    "source": "https://docs.joomla.org/J4.x:Fix_%22Database_Table_Structure_NOT_Up_to_Date%22_before_Update",
    "title": "Struktura tabeli bazy danych",
    "description": " ",
    "author": ""
}
-->

## Zgłoszone błędy

Podczas aktualizowania Joomla! struktura tabeli bazy danych musi być aktualna,
zanim proces będzie mógł się rozpocząć. Jeśli tak nie jest, pojawia się
ostrzeżenie *Kontrola przed aktualizacją Joomla*.

Jednak po przejściu do **System → Konserwacja → Baza danych** nie ma
dostępnego żadnego wpisu. Zgłaszano to w kilku wersjach Joomla! 4.x.

## Przyczyna

Problem jest spowodowany pustą tabelą `#__schemas` w bazie danych. Najprawdopodobniej
dzieje się tak, gdy instancja Joomla! nie została zainstalowana za pomocą
oficjalnego instalatora Joomla!, lecz za pomocą niestandardowego skryptu, który
nie wprowadził wszystkich wymaganych danych.

## Jak naprawić

Możesz to naprawić, dodając brakującą wartość do tabeli. Korzystając z phpMyAdmin
(lub innego klienta bazy danych), przejdź do tabeli `#__extensions`. Wyszukaj
name='files_joomla' i zapisz wartość extension_id (w naszym przypadku *211*).

Następnie musisz sprawdzić, który najnowszy skrypt SQL jest zainstalowany. Przejdź do
`administrator/components/com_admin/sql/updates/mysql` i pobierz nazwę pliku
z najwyższym numerem wersji. W tym przykładzie załóżmy, że
*4.0.3-2021-09-05.sql* jest plikiem z najwyższym numerem wersji. Teraz
musisz dodać tę wartość jako drugi element zapytania insert:

    INSERT INTO `#__schemas` (`extension_id`, `version_id`) VALUES
    (211, '4.0.3-2021-09-05');

lub w przypadku PostgreSQL:

    INSERT INTO "#__schemas" ("extension_id", "version_id") VALUES
    (211, '4.0.3-2021-09-05');

Przed uruchomieniem instrukcji zastąp `#__` prefiksem swojej bazy danych.

Następnie w menu Administratora przejdź do
**System → Konserwacja → Baza danych** i napraw tabele.

Aktualizacja powinna teraz działać zgodnie z oczekiwaniami.

*Przetłumaczone przez openai.com*