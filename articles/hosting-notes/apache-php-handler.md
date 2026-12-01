<!--
{
    "source": "https://docs.joomla.org/J4.x:Apache_PHP_Handler",
    "title": "Handlery PHP Apache",
    "description": " ",
    "author": ""
}
-->

## Uwagi

Aby określić, której metody serwer internetowy używa do obsługi plików PHP, użyj linków **Administrator / System / Informacje o systemie** i wybierz kartę Informacje o PHP. Wyszukaj na stronie pozycję **Server API**. Typowe sposoby obsługi plików PHP przez serwer internetowy Apache obejmują:

### DSO (mod_php)

- **Zaleta:** jeden z najszybszych dostępnych handlerów.
- **Wada:** działa tylko z jedną wersją PHP; pliki zapisywane przez skrypty PHP są własnością użytkownika Apache **z wyjątkiem** sytuacji, gdy jest używany w połączeniu z mod_ruid2.
- **Rozpoznawanie:** Server API - Apache 2.0 Handler

### CGI/FastCGI

- **Zaleta:** skrypty są uruchamiane jako użytkownik domeny lub subdomeny, bardzo szybki handler.
- **Wada:** wolniejszy niż mod_php, nie można umieszczać zmian konfiguracji PHP w pliku .htaccess.
- **Rozpoznawanie:** Server API - CGI/FastCGI

### FPM/FastCGI

- **Zaleta:** bardzo szybki, zapewnia dodatkowy poziom elastyczności.
- **Wada:** zużywa więcej pamięci niż większość pozostałych, nie można umieszczać zmian konfiguracji PHP w pliku .htaccess.
- **Rozpoznawanie:** Server API - FPM/FastCGI

### LSAPI (mod_lsapi)

LiteSpeed Server Application Programming Interface to handler PHP zaprojektowany specjalnie dla LiteSpeed Web Server, kładący nacisk na wysoką wydajność i efektywność.

- **Zalety:**
   - Zapewnia obsługę buforowania.
   - Jest najbardziej wydajnym handlerem przy niewielkim zużyciu pamięci.
   - Nie wymaga konfiguracji.
   - Może działać z wieloma wersjami PHP w ramach jednej konfiguracji.
   - Obsługuje dyrektywy konfiguracji PHP za pośrednictwem plików .htaccess.
   - Jest bezpieczny, ponieważ skrypty są wykonywane jako właściciel domeny.
- **Wady:**
   - Nie udostępnia wszystkich możliwości LSAPI.
- **Rozpoznawanie:** Server API - ?

Na lokalnym laptopie lub komputerze stacjonarnym można używać mod_php, ale może być konieczne ustawienie użytkownika Apache na własną nazwę użytkownika oraz wskazanie katalogu głównego dokumentów na lokalizację we własnej przestrzeni plików. W przeciwnym razie wystąpią problemy z uprawnieniami do plików i folderów.

W usłudze hostingowej należy używać jednej z alternatyw FastCGI lub LSAPI. Usługi hostingowe mogą oferować możliwość wyboru.

*Przetłumaczone przez openai.com*