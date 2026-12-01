<!--
{
    "source": "https://docs.joomla.org/Visual_Studio_Code",
    "title": "Dodatki do Visual Studio Code",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

[Visual Studio Code](https://code.visualstudio.com/) to edytor kodu źródłowego 
opracowany przez firmę Microsoft dla systemów Windows, Linux i macOS (w tym komputerów Mac z układem M1). 
Obejmuje obsługę debugowania, wbudowaną kontrolę Git i GitHub, wyróżnianie składni, inteligentne uzupełnianie kodu, fragmenty kodu oraz refaktoryzację kodu.

Główną cechą edytora jest jego rozszerzalność oraz ogromna kolekcja rozszerzeń tworzonych przez użytkowników i samą firmę Microsoft.

Jako ogólne wprowadzenie polecamy prezentację na ten temat:
<a href="https://www.renekreijveld.nl/slides/juglondon/vscode.pdf"
rel="nofollow noreferrer noopener">Tworzenie aplikacji Joomla za pomocą Visual Studio
Code (PDF, 1 MB)</a>, autorstwa René Kreijvelda, programisty Joomla w firmie Destiny B.V., Joomla User
Group London, 16 marca 2021 r.

Na tej stronie przedstawiamy listę zalecanych rozszerzeń do skonfigurowania
VSCode w celu zapewnienia obsługi PHP i Joomla.

Oto lista rozszerzeń zapewniających obsługę PHP w VSCode:

- **PHP Debug** <a
  href="https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-debug"
  rel="nofollow noreferrer noopener">felixfbecker.php-debug</a>. Obsługa
  debugowania PHP za pomocą XDebug.
- **phpcs** <a
  href="https://marketplace.visualstudio.com/items?itemName=ikappas.phpcs"
  rel="nofollow noreferrer noopener">ikappas.phpcs</a>. PHP CodeSniffer
  dla Visual Studio Code.
- **PHP Intelephense** <a
  href="https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client"
  rel="nofollow noreferrer noopener">bmewburn.vscode-intelephense-client</a>.
  Inteligentna obsługa kodu PHP dla Visual Studio Code. Alternatywa: *PHP
  IntelliSense* <a
  href="https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense"
  rel="nofollow noreferrer noopener">felixfbecker.php-intellisense</a>
- **PHPUnit** <a
  href="https://marketplace.visualstudio.com/items?itemName=emallin.phpunit"
  rel="nofollow noreferrer noopener">emallin.phpunit</a>. Uruchamianie testów
  PHPUnit z poziomu VSCode.
- **phpfmt** <a
  href="https://marketplace.visualstudio.com/items?itemName=kokororin.vscode-phpfmt"
  rel="nofollow noreferrer noopener">kokororin.vscode-phpfmt</a>. Brakujące
  rozszerzenie phpfmt dla Visual Studio Code. Formater phpfmt może
  analizować i formatować nawet pliki PHP w wersji 4, jeśli zajdzie taka potrzeba.
- **php cs fixer** <a
  href="https://marketplace.visualstudio.com/items?itemName=junstyle.php-cs-fixer"
  rel="nofollow noreferrer noopener">junstyle.php-cs-fixer</a>: W przypadku
  wyboru <a href="https://www.php-fig.org/psr/psr-2/"
  rel="nofollow noreferrer noopener">PSR-2: przewodnik po stylu kodowania</a>. Rozszerzenie
  PHP CS Fixer dla VS Code, formater PHP, narzędzie do upiększania
  kodu PHP, formatowanie HTML.
- **PHP Namespace Resolver** <a
  href="https://marketplace.visualstudio.com/items?itemName=MehediDracula.php-namespace-resolver"
  rel="nofollow noreferrer noopener">MehediDracula.php-namespace-resolver</a>:
  PHP Namespace Resolver umożliwia importowanie i rozwijanie klas. Można również
  sortować zaimportowane klasy według długości wiersza lub alfabetycznie.
- **PHP Phan (Analyzer)** <a
  href="https://marketplace.visualstudio.com/items?itemName=TysonAndre.php-phan"
  rel="nofollow noreferrer noopener">tysonandre.php-phan</a>. Phan —
  analizator statyczny dla PHP, minimalizujący liczbę fałszywych alarmów.
- **phpmd** <a
  href="https://marketplace.visualstudio.com/items?itemName=linyang95.phpmd"
  rel="nofollow noreferrer noopener">linyang95.phpmd</a>. Rozszerzenie VS Code
  dla PHP wykorzystujące phpmd.

Protokół Git jest natywnie obsługiwany przez VSCode. Istnieją jednak
rozszerzenia usprawniające zarządzanie kodem i repozytoriami. Oto lista
polecanych rozszerzeń do tego zadania:

- **Git History** <a
  href="https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory"
  rel="nofollow noreferrer noopener">donjayamanne.githistory</a>: Historia
  Git, wyszukiwanie i inne funkcje (w tym git log).
- **GitHub** <a
  href="https://marketplace.visualstudio.com/items?itemName=KnisterPeter.vscode-github"
  rel="nofollow noreferrer noopener">KnisterPeter.vscode-github</a>:
  To rozszerzenie vscode integruje się z GitHubem.
- **GitHub Pull Requests and Issues** <a
  href="https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github"
  rel="nofollow noreferrer noopener">GitHub.vscode-pull-request-github</a>:
  Przeglądaj i zarządzaj żądaniami ściągnięcia oraz zgłoszeniami GitHub bezpośrednio w VS
  Code
- **gitignore** <a
  href="https://marketplace.visualstudio.com/items?itemName=codezombiech.gitignore"
  rel="nofollow noreferrer noopener">codezombiech.gitignore</a>: Rozszerzenie
  dla Visual Studio Code, które pomaga w pracy z plikami
  .gitignore.
- **Visual Studio Code Commitizen Support** <a
  href="https://marketplace.visualstudio.com/items?itemName=KnisterPeter.vscode-commitizen"
  rel="nofollow noreferrer noopener">KnisterPeter.vscode-commitizen</a>:
  To rozszerzenie vscode dodaje obsługę Commitizen.

Oto lista rozszerzeń zapewniających obsługę Joomla w VSCode:

- **Joomla Snippets** <a
  href="https://marketplace.visualstudio.com/items?itemName=AnibalSanchez.vs-code-joomla-snippets"
  rel="nofollow noreferrer noopener">anibalsanchez.vs-code-joomla-snippets</a>.
  Snippety dla Joomla. Obejmuje snippety dla Joomla 3.x i Joomla 4.
- **PHP Getters & Setters** <a
  href="https://marketplace.visualstudio.com/items?itemName=phproberto.vscode-php-getters-setters"
  rel="nofollow noreferrer noopener">phproberto.vscode-php-getters-setters</a>.
  Tworzenie getterów i setterów PHP na podstawie właściwości klasy.

Oto lista rozszerzeń obsługujących zdalne programowanie przez SSH:

- **Remote - SSH** <a
  href="https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh"
  rel="nofollow noreferrer noopener">ms-vscode-remote.remote-ssh</a>:
  Rozszerzenie Remote - SSH umożliwia korzystanie z dowolnego zdalnego
  komputera z serwerem SSH jako środowiska programistycznego. Może to znacznie
  uprościć programowanie i rozwiązywanie problemów w wielu różnych sytuacjach. Więcej
  informacji:
  <a href="https://code.visualstudio.com/docs/remote/ssh-tutorial"
  rel="nofollow noreferrer noopener">Zdalne programowanie przez SSH</a>
- **Live Share** <a
  href="https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare"
  rel="nofollow noreferrer noopener">MS-vsliveshare.vsliveshare</a>:
  Visual Studio Live Share umożliwia wspólną edycję i debugowanie
  w czasie rzeczywistym z innymi osobami, niezależnie od używanych języków
  programowania i tworzonych typów aplikacji. Umożliwia natychmiastowe
  (i bezpieczne) udostępnienie bieżącego projektu, a następnie, w razie potrzeby,
  sesji debugowania, instancji terminala, aplikacji internetowych localhost,
  połączeń głosowych i wielu innych elementów!

Oto lista przydatnych rozszerzeń, które są zdecydowanie zalecane w celu ułatwienia
programowania:

- **EditorConfig for VS Code** <a
  href="https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig"
  rel="nofollow noreferrer noopener">editorconfig.editorconfig</a>
  Obsługa EditorConfig w Visual Studio Code
- **change-case** <a
  href="https://marketplace.visualstudio.com/items?itemName=wmaurer.change-case"
  rel="nofollow noreferrer noopener">wmaurer.change-case</a>: Szybka
  zmiana wielkości liter (camelCase, CONSTANT_CASE, snake_case itd.) w
  bieżącym zaznaczeniu lub bieżącym słowie
- **Project Manager** <a
  href="https://marketplace.visualstudio.com/items?itemName=alefragnani.project-manager"
  rel="nofollow noreferrer noopener">alefragnani.project-manager</a>: Pomaga
  łatwo uzyskać dostęp do projektów, niezależnie od tego, gdzie się
  znajdują. Nie przegapisz już żadnego ważnego projektu.

## Konfiguracja debugowania PHP

Rozszerzenie obsługuje najczęściej używane konfiguracje PHP
<a href="https://xdebug.org/"
rel="nofollow noreferrer noopener">XDebug</a>. W pełni integruje wszystkie
funkcje VSCode służące do debugowania skryptów PHP.

Aby skonfigurować rozszerzenie, odwiedź oficjalną dokumentację

Przykładowa konfiguracja debugowania VSCode — typowy plik
launch.json:

    {
        // Use IntelliSense to learn about possible attributes.
        // Hover to view descriptions of existing attributes.
        // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
        "version": "0.2.0",
        "configurations": [

            {
                "name": "Listen for XDebug",
                "type": "php",
                "request": "launch",

                // Server Remote XDebug Port - 9000 is the default XDebug port
                "port": 9000,

                // Server Remote Path -> Local Project Path
                "pathMappings": {
                    "/app/www": "${workspaceRoot}/www"
                }
            },
            {
                "name": "Launch currently open script",
                "type": "php",
                "request": "launch",
                "program": "${file}",
                "cwd": "${fileDirname}",

                // Local XDebug Port - 9000 is the default XDebug port
                "port": 9000
            }
        ]
    }

W odniesieniu do konfiguracji launch.json wymaganej przez
felixfbecker/vscode-php-debug jest to konfiguracja samego PHP
XDebug.

Obecnie środowisko programistyczne może korzystać z xdebug-2 lub
xdebug-3. Różnią się one wymaganymi parametrami. Aby skonfigurować PHP
XDebug, poniżej przedstawiono najczęściej używane ustawienia pliku php.ini.

### Konfiguracja XDebug 2

[XDebug]
    ;;;;;;;;;;;;;;;;;;;
    ; xdebug-2.9.8
    ;;;;;;;;;;;;;;;;;;;
    xdebug.remote_enable = 1
    xdebug.remote_autostart = 1
    ; xdebug.remote_port = 9000

### Konfiguracja XDebug 3

[XDebug]
    ;;;;;;;;;;;;;;;;;;;
    ; xdebug-3.0.0
    ; https://xdebug.org/docs/upgrade_guide
    ;;;;;;;;;;;;;;;;;;;
    xdebug.mode = debug
    xdebug.start_with_request = yes
    xdebug.discover_client_host = true
    ; xdebug.client_port = 9000

Aby dowiedzieć się więcej o wewnętrznym działaniu XDebug podczas łączenia z edytorem,
sprawdź [dokumentację](Xdebug 3 — Dokumentacja).

## Konfiguracja phpcs

Aby skonfigurować rozszerzenie, odwiedź
oficjalną dokumentację.
Rozszerzenie obsługuje najczęściej używane konfiguracje
<a href="https://pear.php.net/package/PHP_CodeSniffer/"
rel="nofollow noreferrer noopener">PHP_CodeSniffer</a>.

Domyślnie PHP_CodeSniffer zawiera kilka standardów kodowania. Po
zainstalowaniu rozszerzenia działa ono ze standardem **PSR2**.

        "phpcs.standard": "PSR2",

Aby skonfigurować rozszerzenie tak, aby stosowało **Joomla! Coding Standards**,
zainstaluj reguły zgodnie z
oficjalnym przewodnikiem
Po zainstalowaniu **Joomla! Coding Standards** skonfiguruj ustawienia
użytkownika zgodnie z poniższym przykładowym ustawieniem:

        "phpcs.standard": "/home/YOUR-USER/.../Joomla",

## Konfiguracja PHP Intelephense

Aby skonfigurować rozszerzenie, odwiedź
dokumentację intelephense.
Rozszerzenie nie wymaga dodatkowej konfiguracji.

VSCode zapewnia podstawową obsługę języka PHP. Dlatego prawdopodobnie
dobrym pomysłem jest wyłączenie domyślnej obsługi, aby uniknąć konfliktów:

        // Disable basic suggestions
        "php.suggest.basic": false,

        // To activate code suggestions in comments
        "editor.quickSuggestions": { "comments": true },

Alternatywnie dostępne jest również bardzo popularne rozszerzenie: **PHP
IntelliSense** <a
href="https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense"
rel="nofollow noreferrer noopener">felixfbecker.php-intellisense</a>
Advanced Autocompletion and Refactoring support for PHP.

## Konfiguracja PHPUnit

Aby skonfigurować rozszerzenie, odwiedź dokumentację vscode phpunit

Rozszerzenie integruje
<a href="https://phpunit.de/"
rel="nofollow noreferrer noopener">PHP Unit</a> z VSCode, dzięki czemu wszystkie
funkcje PHP Unit są zintegrowane z VSCode i mogą być również
parametryzowane na potrzeby dalszej integracji z interfejsem użytkownika.

Przykładowa konfiguracja rozszerzenia:

        "phpunit.preferRunClassTestOverQuickPickWindow": true,
        "phpunit.driverPriority": [
            "Path",
            "Command",
            "Composer",
            "Phar",
            "Ssh",
            "GlobalPhpUnit"
        ],

## Konfiguracja php cs fixer (tylko dla PSR2)

Aby skonfigurować rozszerzenie, odwiedź dokumentację vscode php cs fixer.
Rozszerzenie integruje
<a href="https://github.com/FriendsOfPHP/PHP-CS-Fixer"
rel="nofollow noreferrer noopener">PHP-CS-Fixer</a> z VSCode, dzięki czemu wszystkie
funkcje PHP-CS-Fixer są zintegrowane z VSCode i mogą być również
parametryzowane na potrzeby dalszej integracji z interfejsem użytkownika.

Aby automatycznie stosować PHP-CS-Fixer do plików PHP, skonfiguruj ustawienia
użytkownika w następujący sposób:

        "[php]": {
            "editor.defaultFormatter": "junstyle.php-cs-fixer",
        },
        "php-cs-fixer.onsave": true,

## Konfiguracja PHP Phan (analizatora)

Aby skonfigurować rozszerzenie, odwiedź
oficjalną dokumentację.
Przykładowa konfiguracja rozszerzenia:

        "phan.phpExecutablePath": "/usr/bin/php",
        "phan.analyzedFileExtensions": [
            "php"
        ],

## Konfiguracja phpmd

Aby skonfigurować rozszerzenie, odwiedź
oficjalną dokumentację.
Rozszerzenie nie wymaga dodatkowej konfiguracji.

Przykładowa konfiguracja rozszerzenia:

        "phpmd.command": "php /home/YOUR-USER/.../phpmd/phpmd.phar",
        "phpmd.rules": "/home/YOUR-USER/.../phpmd-rulesets/phpmd_config.xml",

## Konfigurowanie EditorConfig dla VS Code

EditorConfig to format pliku oraz zbiór wtyczek do edytorów tekstu służących
do zachowania spójnych stylów kodowania pomiędzy różnymi edytorami i IDE.

Aby skonfigurować edytor zgodnie z własnymi preferencjami, utwórz plik
.editorconfig:

    ; EditorConfig pomaga programistom definiować i utrzymywać spójne
    ; style kodowania pomiędzy różnymi edytorami i IDE.

    ; Więcej informacji znajdziesz na stronie http://editorconfig.org.
    root = true

    ; Właściwość "end_of_line" może przyjmować wartość lf lub rf
    [*]
    charset = utf-8
    end_of_line = lf
    indent_size = 2
    indent_style = space
    insert_final_newline = true
    trim_trailing_whitespace = true

    # editorconfig-tools nie potrafi ignorować długich ciągów ani adresów URL
    max_line_length = null

    [*.html]
    indent_style = tab

    # PSR-2
    # [*.php]
    # indent_size = 4
    # indent_style = space

    # Joomla! Coding Standards
    [*.php]
    indent_size = 4
    indent_style = tab

    [*.md]
    trim_trailing_whitespace = false

    [*.yml]
    indent_style = space
    indent_size = 2

*Przetłumaczone przez openai.com*