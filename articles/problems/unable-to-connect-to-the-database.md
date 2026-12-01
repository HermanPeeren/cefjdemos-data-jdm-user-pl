<!--
{
    "source": "https://docs.joomla.org/Unable_to_connect_to_the_database",
    "title": "Po\u0142\u0105czenie z baz\u0105 danych",
    "description": " ",
    "author": ""
}
-->

## Błąd braku możliwości połączenia

Jeśli podczas **instalacji** pojawi się błąd „**Nie można połączyć się z bazą danych**”, sprawdź, czy dane bazy MySQL/MariaDB zostały wprowadzone poprawnie. Skrypt **instalacyjny** nie pozwoli kontynuować, dopóki dane nie będą prawidłowe.

Pamiętaj, że podczas instalacji nie należy tworzyć użytkownika bazy danych ani hasła. Należy utworzyć je wcześniej.

Jeśli błąd wystąpi po przeniesieniu witryny na inny serwer, sprawdź następujące elementy pliku *configuration.php*. Standardowe ustawienia bazy danych są następujące:

    public $dbtype = 'mysqli';
    public $host = 'localhost';
    public $user = 'yourdbuser';
    public $password = 'yourdbpassword';
    public $db = 'yourdbname';
    public $dbprefix = 't6q6i_';

Jeśli błąd wystąpi w witrynie, która wcześniej działała, przyczyn może być kilka — czasem tymczasowych, a czasem przypadkowych.

## Najczęstsze usterki

1.  Czasami ten komunikat pojawia się, gdy MySQL/MariaDB przestał działać na serwerze. Administrator serwera może tymczasowo wyłączyć MySQL/MariaDB w celu przeprowadzenia konserwacji. W takich okolicznościach witryna prawdopodobnie wkrótce znów zacznie działać.
2.  Użytkownik bazy danych został usunięty. W takim przypadku należy ponownie utworzyć użytkownika bazy danych z taką samą nazwą użytkownika i hasłem, jakie były używane podczas pierwszej instalacji Joomla. Użyj panelu zarządzania domeną, aby to zrobić, lub skontaktuj się z administratorem serwera.
3.  Zmieniono nazwę użytkownika lub hasło bazy danych.

*Przetłumaczone przez openai.com*