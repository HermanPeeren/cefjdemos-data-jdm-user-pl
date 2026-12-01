<!--
{
    "source": "https://jdocmanual.org/",
    "title": "Hosting DDEV: Mac",
    "description": "Dowiedz si\u0119, jak skonfigurowa\u0107 laptopa do tworzenia i testowania Joomla za pomoc\u0105 DDEV i kontener\u00f3w Docker, kt\u00f3re umo\u017cliwiaj\u0105 szybk\u0105 zmian\u0119 wersji PHP, bazy danych i serwera WWW ",
    "author": ""
}
-->

## Wprowadzenie

Hostowanie publicznej witryny internetowej na laptopie nie jest praktyczne! Jednak wielu twórców witryn używa laptopa lub komputera stacjonarnego do testowania i eksperymentowania. Może to być bezpłatne i nietrudne dla każdego, kto chce się uczyć. W tym artykule przedstawiono podstawowe kroki. Uważaj jednak, ponieważ możesz znaleźć wiele innych artykułów na ten temat, z których niektóre opisują nieaktualne technologie!

Na końcu będziesz w stanie utworzyć tyle witryn internetowych, ile potrzebujesz do celów testowych i deweloperskich. Gdy będziesz zadowolony, możesz wdrożyć witrynę deweloperską na publicznym serwerze internetowym. Ta część nie została tutaj omówiona.

Treść artykułu opiera się na krokach wymaganych podczas instalacji na komputerze Macbook Pro. Na komputerze z systemem Windows lub Linux powinno to wyglądać bardzo podobnie.

### Podziękowania

Ten artykuł powstał na podstawie prezentacji René Kreijvelda przedstawionych na Joomla World Conference 2026 oraz w Joomla User Group London (listopad 2026). Wybrane materiały:

- [DDEV](https://ddev.com/): środowiska deweloperskie PHP i Node.js oparte na Dockerze
- [ddev-joomla](https://code.kreijveld.com/renekreijveld/ddev-joomla): skrypty Bash wspierające Joomla w DDEV
- [DDevUI](https://github.com/shiv122/ddev-ui): dopracowana, wieloplatformowa aplikacja komputerowa do zarządzania lokalnymi środowiskami deweloperskimi DDEV — wszystko, co robi interfejs CLI ddev, za pomocą pięknie zaprojektowanego interfejsu użytkownika. 
- [Slajdy JWC26](https://us.list-manage.com/Ndc6Qb5YBGy?e=a88658a555&c2id=b04f3e04fc4297f655d67625b31cf25b&m=TRmKJynz6liF7Ml2rzDVm58MEFhV6rD255g_EmZuqwcgXBCxo7t_tHT63zh0): Tworzenie Joomla za pomocą DDEV

## Czym jest DDEV i jak go zainstalować

DDEV to oparta na Dockerze platforma deweloperska dla PHP i Node.js, zapewniająca odizolowane środowiska dla poszczególnych projektów, takie jak różne wersje PHP i baz danych.

- DDEV jest bezpłatny ...
- Instrukcje są dostępne [online](https://ddev.com/get-started).

![Witryna DDEV](../../../en/images/hosting-local/ddev-hosting/01-ddev-site.png)

Nie martw się, jeśli masz już zainstalowany serwer internetowy, bazy danych i PHP. DDEV nie będzie z nimi kolidować.

### 1. Zainstaluj dostawcę Dockera Orbstack za pomocą Homebrew

Homebrew to bezpłatny menedżer pakietów open source dla systemów macOS (i Linux/WSL), który za pomocą polecenia brew w Terminalu instaluje, aktualizuje i usuwa oprogramowanie oraz narzędzia deweloperskie. Rozwiązuje złożone łańcuchy zależności i automatyzuje zarządzanie oprogramowaniem za pomocą pojedynczych poleceń w terminalu. Instaluje pakiety we własnej strukturze katalogów — zazwyczaj w /opt/homebrew na komputerach Mac z układami Apple Silicon lub w /usr/local na komputerach Mac z procesorami Intel — bez rozrzucania plików po całym systemie. Więcej informacji i instrukcje instalacji znajdziesz na [stronie Homebrew](https://brew.sh/).

OrbStack to lekka aplikacja na macOS, która uruchamia kontenery Docker, maszyny wirtualne Linux i jednowęzłowe klastry Kubernetes, zużywając mniej pamięci i mocy procesora niż Docker Desktop. Jest to aplikacja przeznaczona wyłącznie dla komputerów Mac, która nie jest bezpłatna do użytku profesjonalnego. Inne platformy oferują inne rozwiązania. Aby zainstalować ją za pomocą Homebrew:

```
brew install orbstack docker
```

Tak wygląda jako aplikacja:

![Zrzut ekranu Orbstack](../../../en/images/hosting-local/ddev-hosting/02-orbstack.png)

### 2. Potwierdź, że Docker jest zainstalowany

```
docker version

*Response:*
Client: Docker Engine - Community
    Version:           29.10.0
    ...
Server: Docker Engine - Community
    Engine:
    Version:          29.8.2
...
```

### 3. Zainstaluj DDEV

```
brew install ddev/ddev/ddev
...
```

### 4. Utwórz lokalny urząd certyfikacji

```
mkcert -install
    ... problem, so
brew install nss (and do mkcert -install again)
```

### 5. Utwórz katalog na wszystkie projekty

```
cd ~
mkdir ddev
```

### 6. Utwórz katalog dla pierwszego projektu

```
mkdir ddev/jdev1
```

### 7. Przejdź do katalogu projektu

```
cd ddev/jdev1
```

### 8. Skonfiguruj projekt

```
ddev config
    ...
    Use project root as site root and joomla as a project type
```

### 9. Uruchom projekt

```
ddev start
```

### 10. Otwórz projekt

Spowoduje to uruchomienie preferowanej przeglądarki i otwarcie karty ze skonfigurowaną witryną.

```
ddev launch (this will throw a 403 error because Joomla has not been installed)
```

### 11. Pobierz Joomla

Można to zrobić na dwa sposoby:

- Pobierz najnowszą wersję Joomla do standardowej instalacji użytkownika
```
curl -sL https://www.joomla.org/latest > joomla.zip
unzip -q -o joomla.zip && rm $_
ddev config
ddev launch
```

- Sklonuj repozytorium Joomla dla wersji odpowiedniej do testowania, w której wymagane są zmiany w JavaScript i CSS. Najpierw jednak zainstaluj git.
```
cd ..
git clone https://github.com/joomla/joomla-cms.git
mv joomla-cms jdev2
cd jdev2
... Follow the instructions in the joomla-cms repository README

ddev config
ddev launch
```

### 12. Zainstaluj Joomla

Jest to standardowa sekwencja instalacji, z wyjątkiem tego, że wszystkie cztery dane uwierzytelniające bazy danych to **db**.

Masz teraz w pełni funkcjonalną witrynę Joomla!

## ddev-joomla

Jest to zestaw wieloplatformowych skryptów dostępnych w każdym projekcie Joomla DDEV. Łączy powtarzalne zadania w pojedyncze polecenia. Przykłady obejmują tworzenie nowych witryn, zmianę wersji PHP, tworzenie kopii zapasowych i inne czynności. Jest to oprogramowanie open source, które aktualizuje się automatycznie.

### Instalacja

```
sudo /bin/zsh -c "$(curl -fsSL https://code.kreijveld.com/renekreijveld/ddev-joomla/raw/branch/main/installer/ddev-joomla-installer.sh)"
```

Zmień właściciela pliku .config/ddevjoomla/config, aby odpowiadał użytkownikowi.

Więcej informacji znajdziesz w [Instrukcji instalacji](https://code.kreijveld.com/renekreijveld/ddev-joomla/wiki/1.-Installation). Oto przykład jednowierszowego polecenia instalującego nową witrynę:

```
jaddsite -n joomlademo -p 8.5 -j -a
... 
    Where 
    -n = sitename
    -p = php version
    -j = download and install joomla
    -a = add Adminer (db management tool)
```

Pełna lista narzędzi:

```
jddev 3.6, written by René Kreijveld.
Overview of all available ddev-joomla scripts.

jaddsite -- Add a new Joomla site to DDEV.
jdelsite -- Permanently delete a DDEV Joomla website and its files.
jclone -- Clone an existing DDEV Joomla project to a new project name.
jphpswitch -- Switch the PHP version of an existing DDEV Joomla project.
jlatest -- Download and extract a Joomla release into the current folder.
jdbdump -- Export the DDEV database to a SQL dump file.
jdbdumpall -- Export the DDEV database of all Joomla projects to SQL dump files.
jdbdumptable -- Export one table from the DDEV database to a SQL dump file.
jdbimp -- Import a SQL dump file into the DDEV database.
jbackup -- Full backup of a Joomla site (database dump + archive).
jbackupall -- Full backup of all DDEV Joomla projects (database dump + archive).
jxdb -- Displays xdebug status and enables or disables xdebug.
jddev-vsc-xdb -- Show the default VSCode launch.json for debugging with Xdebug.
joomlainfo -- Displays info about the Joomla project and shows DDEV description.
jsetconfig -- Set the essential DDEV values in the configuration.php of the current Joomla site.
jlistjoomlas -- List all Joomla sites found under the configured root folder.
gosite -- Navigate to the document root of a Joomla site.
setrights -- Set correct file (644) and folder (755) permissions recursively.
jddev-update -- Update all ddev-joomla scripts from the ddev-joomla repository main branch.
jddev-status -- Show the ddev-joomla configuration and the state of the installation.
```

Przykład: zmień wersję PHP, a następnie sprawdź ją za pomocą `joomlainfo`:

![zrzut ekranu z danymi joomlainfo](../../../en/images/hosting-local/ddev-hosting/04-joomlainfo.png)

## DDevUI

Jest to opcjonalny interfejs graficzny do zarządzania lokalnymi środowiskami programistycznymi DDEV — *wszystko, co robi interfejs CLI ddev, za pośrednictwem pięknie zaprojektowanego interfejsu użytkownika*.

### Instalacja DDevUI

```
brew install --cask shiv122/tap/ddevui
```

Następnie uruchom go z listy dostępnych aplikacji.

![zrzut ekranu ddevui](../../../en/images/hosting-local/ddev-hosting/03-ddevui.png)

## Debugowanie za pomocą Xdebug

Debugowanie polega na ustawieniu punktu przerwania w kodzie za pomocą ulubionego środowiska IDE, a następnie uruchomieniu kodu do tego punktu przez załadowanie strony internetowej. Polecenia umożliwiające uzyskanie stanu oraz włączenie lub wyłączenie xdebug:
```
jxdb
    response: xdebug disabled
jxdb on
    response: Enabled xdebug
jxdb off
    reponse: Disabled xdebug
```

W katalogu głównym projektu utwórz folder .vscode oraz plik launch.json. Utwórz zawartość za pomocą `jddev-vsc-xdb` i wklej wynik do pliku launch.json. Ustaw punkt przerwania w VSCode, pamiętając o ustawieniu `jxdb on`, a następnie ponownie załaduj odpowiednią stronę. Wykonywanie powinno zatrzymać się w punkcie przerwania.

## Dodatki

DDEV oferuje wiele dodatkowych narzędzi. Istnieje duże prawdopodobieństwo, że potrzebujesz narzędzia do zarządzania bazą danych, takiego jak phpMyAdmin lub Adminer. Pełna lista narzędzi:

```
ddev add-on list | more
    response: paged table of add-ons
ddev add-on list | grep phpMyAdmin
    response: │ ddev/ddev-phpmyadmin │ Web-based phpMyAdmin interface for MySQL, │

# in the root of a site:
ddev add-on get ddev/ddev-phpmyadmin
    response: 
    ...
    You can now use 'ddev phpmyadmin' to launch PhpMyAdmin
    ...
ddev phpmyadmin
    response: a few seconds and phpMyAdmin appears in a new browser tab
```

## Testowanie poczty e-mail

Mailpit jest domyślnie zainstalowany w DDEV. Aby go uruchomić:

```
ddev mailpit
    response: a browser tab opens with the Mailpit GUI.
```

Przejdź do strony konfiguracji globalnej w witrynie Joomla i wyślij wiadomość testową z użyciem ustawień domyślnych. Następnie przejdź do karty Mailpit i sprawdź, czy wiadomość testowa dotarła.

*Przetłumaczone przez openai.com*

