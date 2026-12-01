<!--
{
    "source": "https://docs.joomla.org/Moving_the_site_among_directories",
    "title": "Przenoszenie katalogu instalacyjnego",
    "description": " ",
    "author": ""
}
-->

Często instalujesz Joomla w podkatalogu, a następnie chcesz przenieść
ją na wyższy poziom katalogów. Oto krótki poradnik, jak to zrobić.

Załóżmy, że Joomla została zainstalowana w następującym folderze:
public_html/tryjoomla. Teraz, gdy witryna spełnia Twoje oczekiwania, chcesz
przenieść ją do public_html.

1. Przenieś wszystkie pliki z podkatalogu (tj.
    public_html/tryjoomla) do katalogu nadrzędnego (tj. public_html).
    Możesz użyć ulubionego klienta FTP lub panelu sterowania udostępnianego
    przez usługę hostingową.
2. Pobierz plik configuration.php i otwórz go w edytorze tekstu.
3. Po prostu usuń nazwę folderu tryjoomla ze ścieżki. Znajdź
    następujące wiersze
    ```
    var $live_site = '';
    var $log_path = '/home/username/public_html/tryjoomla/administrator/logs';
    var $tmp_path = '/home/username/public_html/tryjoomla/tmp';
    var $ftp_root = 'public_html/tryjoomla';
    ```

    Zmień na:
    ```
    var $live_site = '';
    var $log_path = '/home/username/public_html/administrator/logs';
    var $tmp_path = '/home/username/public_html/tmp';
    var $ftp_root = 'public_html';
    ```

    Uwaga: Zmienna \$live_site rzadko wymaga przypisania wartości. Jeśli jednak
    podczas instalacji przypisano jej wartość, również zmień tę ścieżkę.
    ```
    var $live_site = 'http://www.example.com/tryjoomla';
    ```

    Zmień na:
    ```
    var $live_site = 'http://www.example.com';
    ```

4. Sprawdź plik .htaccess swojej witryny. Tam również należy usunąć
    podfolder. Dyrektywa RewriteBase powinna być zakomentowana. Sprawdź,
    czy istnieje reguła RewriteRule zawierająca starą nazwę podkatalogu.
5. Sprawdź, czy w panelu sterowania usługą hostingową nie ma przekierowań
    do starego podkatalogu.
6. Jeśli pamięć podręczna jest włączona, zaloguj się do panelu administracyjnego
    (który będzie teraz dostępny pod adresem `http://www.example.com/administrator`, a nie
    `http://www.example.com/tryjoomla/administrator`). Przejdź do
    System / Pamięć podręczna i usuń wszystkie pliki pamięci podręcznej.

*Przetłumaczone przez openai.com*