<!--
{
    "source": "https://docs.joomla.org/J4.x:Using_the_CLI",
    "title": "Korzystanie z CLI",
    "description": " ",
    "author": ""
}
-->

## Interfejs wiersza poleceń (CLI)

Jeśli masz dostęp do terminala serwera, na którym działa Twoja witryna, możesz
używać CLI Joomla do wykonywania rutynowych zadań bez konieczności używania
danych logowania użytkownika Joomla. Nawet bez dostępu do terminala, na przykład
na niektórych kontach hostingu współdzielonego, możesz uruchamiać polecenia CLI
za pomocą zadań cron. Polecenia CLI są często szybsze lub wygodniejsze niż ich
odpowiedniki wykonywane za pośrednictwem interfejsu administratora Joomla (lub
cPanel). Kopia zapasowa witryny oraz przełączanie witryny w tryb offline/online
to przykłady sytuacji, w których możesz preferować użycie CLI.

Rdzeń Joomla zawiera około 30 przydatnych poleceń, a więcej możesz dodać za
pomocą dodatkowych rozszerzeń. Możesz na przykład pobierać zewnętrzne dane,
takie jak dane geolokalizacyjne lub kursy walut, na potrzeby niestandardowego
komponentu.

## Korzystanie z CLI

CLI jest używane przez wywołanie pliku wykonywalnego php w wierszu poleceń. Często
różni się on od pliku używanego przez serwer WWW, taki jak Apache. Jeśli
korzystasz z zadania cron, może być konieczne podanie pełnej ścieżki do pliku
wykonywalnego php, na przykład:

    /usr/local/bin/php /home/username/public_html/[optional subfolder]/cli/joomla.php

W przeciwnym razie, korzystając z wiersza poleceń terminala, przejdź do katalogu
cli Joomla i rozpocznij pracę, uruchamiając polecenie bez parametrów:

    cd /home/username/public_html/[optional subfolder]/cli
    php joomla.php

![Lista poleceń](../../../en/images/command-line-interface/using-the-cli/01-cli-command-list.png)

Wypróbuj także kilka poleceń pomocy, aby zapoznać się z tym, czego można się
spodziewać:

    php joomla.php help
    php joomla.php list
    php joomla.php help cache:clean
    php joomla.php help config:get

Każdy opis pomocy i ciąg użycia jest zapisany na stałe w plikach biblioteki
Console lub we wtyczkach innych firm.

Wypróbuj kilka prostych poleceń wykonujących działania:

    php joomla.php config:get debug
    php joomla.php cache:clean
    php joomla.php site:down
    php joomla.php site:up

## Opcje

Jeśli wywołujesz polecenia z zadania cron, możesz nie chcieć wyświetlać żadnych
danych wyjściowych:

    php joomla.php -q cache:clean

Pamiętaj, że opcje mogą używać spacji lub znaku =, ale zmienne muszą używać
znaku =:

    php joomla.php session:gc --application administrator
    php joomla.php session:gc --application=administrator

    php joomla.php config:set debug=true

## Polecenia

Krótkie wyjaśnienie każdego polecenia rdzenia.

### Pamięć podręczna

Wyczyść wygasłe wpisy z pamięci podręcznej systemu:

    php joomla.php cache:clean --help
    php joomla.php cache:clean

![Dane wyjściowe polecenia czyszczenia pamięci podręcznej](../../../en/images/command-line-interface/using-the-cli/02-cli-cache-clean.png)

php joomla.php cache:clean expired

![Dane wyjściowe polecenia czyszczenia wygasłych wpisów pamięci podręcznej](../../../en/images/command-line-interface/using-the-cli/03-cli-cache-clean-expired.png)

### Konfiguracja

Pobierz lub ustaw zmienną konfiguracyjną, jedną ze zmiennych w pliku
configuration.php lub grupę zmiennych. Prawidłowe grupy to db, session,
mail,

    php joomla.php config:get debug --help
    php joomla.php config:get debug

![Dane wyjściowe polecenia pobrania wartości debug z konfiguracji](../../../en/images/command-line-interface/using-the-cli/04-cli-get-debug.png)

php joomla.php config:set debug=true

![Dane wyjściowe polecenia ustawienia wartości debug w konfiguracji](../../../en/images/command-line-interface/using-the-cli/05-cli-set-debug.png)

php joomla.php config:get --group session

![Dane wyjściowe polecenia pobrania grupy session z konfiguracji](../../../en/images/command-line-interface/using-the-cli/06-cli-config-get-group-session.png)

### Rdzeń

Sprawdź dostępność aktualizacji lub zaktualizuj Joomla.

    php joomla.php core:check-updates --help
    php joomla.php core:check-updates

![Dane wyjściowe polecenia sprawdzania aktualizacji rdzenia](../../../en/images/command-line-interface/using-the-cli/07-cli-check-updates.png)

php joomla.php core:update --help
    php joomla.php core:update

![Dane wyjściowe polecenia aktualizacji rdzenia](../../../en/images/command-line-interface/using-the-cli/08-cli-core-update.png)

### Baza danych

Eksportuj lub importuj bazę danych. Możesz eksportować lub importować wszystkie
tabele albo wybraną tabelę. Nie używaj tej funkcji do importowania wszystkich
tabel witryny wielojęzycznej. Istnieje problem, który może całkowicie
uniemożliwić działanie inteligentnego wyszukiwania.

    php joomla.php database:export --help
    php joomla.php database:export --table f4rc2_banners --folder /home/username/tmp/mydb (jedna tabela)
    php joomla.php database:export --folder /home/username/tmp/mydb (wszystkie tabele)

    php joomla.php database:import --help
    php joomla.php database:import --table /home/username/tmp/mydb/f4rc2_banners (jedna tabela)
    [ERROR] The /home/username/tmp/mydb/f4rc2_banners.xml file does not exist.
    php joomla.php database:import --folder /home/username/tmp/mydb (wszystkie tabele w tym folderze)

### Rozszerzenia

Wyświetlanie listy, wyszukiwanie, instalowanie lub usuwanie rozszerzeń.

    php joomla.php extension:list --help
    php joomla.php extension:list
    php joomla.php extension:list --type component
    php joomla.php extension:list --type file
    php joomla.php extension:list --type language
    php joomla.php extension:list --type library
    php joomla.php extension:list --type module
    php joomla.php extension:list --type package
    php joomla.php extension:list --type plugin
    php joomla.php extension:list --type template

    php joomla.php extension:discover --help
    php joomla.php extension:discover
    php joomla.php extension:discover:list
    php joomla.php extension:discover:install --eid=

    php joomla.php extension:install --help
    php joomla.php extension:install --path=
    php joomla.php extension:install --url=

    php joomla.php extension:remove --help
    php joomla.php extension:remove

### Wyszukiwarka

Czyści i ponownie buduje indeks (filtry wyszukiwania zostają zachowane).

    php joomla.php finder:index --help
    php joomla.php finder:index
    php joomla.php finder:index purge

![Dane wyjściowe czyszczenia indeksu wyszukiwarki](../../../en/images/command-line-interface/using-the-cli/09-cli-finder-index-purge.png)

### Harmonogram

Wyświetlanie listy zaplanowanych zadań, zmiana ich stanu lub uruchamianie zadań.

    php joomla.php scheduler:list --help
    php joomla.php scheduler:list

    php joomla.php scheduler:state --help
    php joomla.php scheduler:state (interactive prompt for task id)

    php joomla.php scheduler:run --help
    php joomla.php scheduler:run --id ID
    php joomla.php scheduler:run --all

### Sesja

Wykonuje czyszczenie nieużywanych danych sesji.

    php joomla.php session:gc --help
    php joomla.php session:gc
    php joomla.php session:gc --application administrator

    php joomla.php session:metadata:gc --help
    php joomla.php session:metadata:gc

### Witryna

Przełącza witrynę do trybu offline lub online.

    php joomla.php site:down --help
    php joomla.php site:down

    php joomla.php site:up --help
    php joomla.php site:up

### Aktualizacje

Sprawdza oczekujące aktualizacje rozszerzeń. Usuwa stare pliki, które powinny
zostać usunięte podczas aktualizacji Joomla.

    php joomla.php update:extensions:check --help
    php joomla.php update:extensions:check

    php joomla.php update:joomla:remove-old-files --help
    php joomla.php update:joomla:remove-old-files

![Dane wyjściowe usuwania starych plików Joomla podczas aktualizacji](../../../en/images/command-line-interface/using-the-cli/10-cli-update-remove-old-files.png)

### Użytkownik

Wyświetlanie listy użytkowników i zarządzanie nimi.

    php joomla.php user:list --help
    php joomla.php user:list

    php joomla.php user:add --help
    php joomla.php user:add --username cinderella --name Cinderella --email cinders@localhost --usergroup Manager (prompt for password)
    php joomla.php user:add (prompts for data)

![Dane wyjściowe dodawania użytkownika z monitami](../../../en/images/command-line-interface/using-the-cli/11-cli-add-user.png)

php joomla.php user:addtogroup --help
    php joomla.php user:addtogroup (prompts for data)
    php joomla.php user:addtogroup --usernam=cinderella --group=Manager

    php joomla.php user:removefromgroup --help
    php joomla.php user:removefromgroup (prompts for data)
    php joomla.php user:removefromgroup --usernam=cinderella --group=Manager

    php joomla.php user:reset-password --help
    php joomla.php user:reset-password (prompts for data)
    php joomla.php user:reset-password --username=cinderella (prompts for password)

    php joomla.php user:delete --help
    php joomla.php user:delete (prompts for username)
    php joomla.php user:delete --username=cinderella (prompts for confirmation - y to confirm)

*Przetłumaczone przez openai.com*