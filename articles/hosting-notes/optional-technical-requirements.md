<!--
{
    "source": "https://docs.joomla.org/J4.x:Optional_Technical_Requirements",
    "title": "Opcjonalne wymagania techniczne",
    "description": " ",
    "author": ""
}
-->

Ta strona zawiera *opcjonalne* wymagania techniczne, które nie są wymagane
do zainstalowania i uruchomienia Joomla!, ale są wymagane przez niektóre wewnętrzne interfejsy API. Lista
została utworzona dla Joomla 4.

| Element                   | Opis                                                                                                                                             |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| **Aplikacja**             |                                                                                                                                                 |
| JApplicationDaemon        | Wymaga `ext/pcntl` i `ext/posix` PHP                                                                                                             |
| **Archiwum**              |                                                                                                                                                 |
| BZ2                       | Wymaga `ext/bz2` PHP                                                                                                                            |
| GZip                      | Wymaga `ext/zlib` PHP                                                                                                                           |
| Zip                       | Wymaga `ext/zip` lub `ext/zlib` PHP                                                                                                              |
| **Pamięć podręczna**      |                                                                                                                                                 |
| APC                       | Wymaga `ext/apc` PHP w PHP 5.3 lub 5.4, `ext/apcu` w PHP 5.5 lub 5.6, nieobsługiwane w PHP 7.x (Uwaga: TO NALEŻY SPRAWDZIĆ)                    |
| APCu                      | Wymaga `ext/apcu` PHP w PHP 5.3+                                                                                                                 |
| CacheLite                 | Wymaga pakietu PEAR Cache_Lite (testowane z wersją 1.7.16, będzie działać z wersją 1.8)                                                          |
| Memcache                  | Wymaga `ext/memcache` PHP oraz serwera Memcache (Uwaga: rozszerzenie Memcache nie jest zgodne z PHP 7.x)                                        |
| Memcached                 | Wymaga `ext/memcached` PHP oraz serwera Memcached                                                                                                |
| Redis                     | Wymaga `ext/redis` PHP oraz serwera Redis                                                                                                        |
| Wincache                  | Wymaga `ext/wincache` PHP (tylko Windows)                                                                                                        |
| XCache                    | Wymaga `ext/xcache` PHP                                                                                                                         |
| **Adaptery klientów**     |                                                                                                                                                 |
| LDAP                      | Wymaga `ext/ldap` PHP                                                                                                                           |
| HTTP/Curl                 | Wymaga `ext/curl` PHP                                                                                                                           |
| HTTP/Socket               | Wymaga włączenia funkcji `fsockopen()` w PHP                                                                                                    |
| HTTP/Stream               | Wymaga funkcji `fopen()` w PHP oraz włączenia `allow_url_fopen`                                                                                 |
| **Kryptografia**          |                                                                                                                                                 |
| JCrypt                    | Wymaga `ext/mcrypt` PHP dla wszystkich szyfrów z wyjątkiem SodiumCipher, który wymaga `ext/sodium`                                              |
| JKeychain                 | Wymaga `ext/openssl` PHP                                                                                                                        |
| **Baza danych**           |                                                                                                                                                 |
| Microsoft SQL Azure       | Wymaga `ext/sqlsrv` PHP (rozszerzenie dla PHP 5.x obsługuje tylko Windows, zgodna z systemem Linux wersja rozszerzenia jest dostępna dla PHP 7.x) |
| Microsoft SQL Server      | Wymaga `ext/sqlsrv` PHP (rozszerzenie dla PHP 5.x obsługuje tylko system Windows, wersja rozszerzenia zgodna z systemem Linux jest dostępna dla PHP 7.x) |
| MySQL                     | Wymaga `ext/mysql` PHP (nieobsługiwane w PHP 7.x)                                                                                             |
| MySQLi                    | Wymaga `ext/mysqli` PHP                                                                                                                     |
| Oracle                    | Wymaga `ext/pdo` PHP z obsługą Oracle (dostępne tylko dla 3PD; CMS nie będzie z nim działać)                                                |
| PDO MySQL                 | Wymaga `ext/pdo` PHP z obsługą MySQL                                                                                                     |
| PostgreSQL                | Wymaga `ext/pgsql` PHP                                                                                                                      |
| SQLite                    | Wymaga `ext/pdo` PHP z obsługą SQLite (dostępne tylko dla 3PD; CMS nie będzie z nim działać)                                                |
| **Obraz**                 |                                                                                                                                                 |
|                           | Wymaga `ext/gd` PHP                                                                                                                         |
|                           | Wymaga `ext/fileinfo` PHP                                                                                                                   |
| **Sesja**               |                                                                                                                                                 |
| APC                       | Wymaga `ext/apc` PHP w wersji 5.3 lub 5.4, `ext/apcu` w wersji 5.5 lub 5.6, nieobsługiwane w PHP 7.x (Uwaga: TO WYMAGA SPRAWDZENIA)               |
| Memcache                  | Wymaga `ext/memcache` PHP oraz serwera Memcache (Uwaga: rozszerzenie Memcache nie jest zgodne z PHP 7.x)                               |
| Memcached                 | Wymaga `ext/memcached` PHP oraz serwera Memcached                                                                                           |
| Wincache                  | Wymaga `ext/wincache` PHP (tylko Windows)                                                                                                    |
| XCache                    | Wymaga `ext/xcache` PHP                                                                                                                     |
| **OPCJONALNE USPRAWNIENIA** |                                                                                                                                                 |
| **Ciągi znaków**                |                                                                                                                                                 |
| mbstring                  | Włącz `ext/mbstring` PHP, aby biblioteka phputf8 mogła korzystać z natywnych funkcji                                                                     |

*Przetłumaczone przez openai.com*