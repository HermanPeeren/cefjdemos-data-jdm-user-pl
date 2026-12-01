<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=extensions&filename=vulnerable-extensions.md",
    "title": "Podatne rozszerzenia",
    "description": " ",
    "author": ""
}
-->

## Źródła rozszerzeń

Każdy może napisać i rozpowszechniać rozszerzenie Joomla! jako usługę dla
globalnej społeczności. Takie rozszerzenia **firm trzecich** można znaleźć na
stronach internetowych profesjonalnych twórców rozszerzeń, prywatnych stronach
blogowych, w serwisach GitHub i podobnych repozytoriach oraz na stronie
Katalogu rozszerzeń Joomla.

## Podatne rozszerzenia

Bardzo niewiele źródeł oferuje celowo złośliwe rozszerzenia. Zwykle
**podatne rozszerzenie** to takie, w którym po pierwszym wydaniu wykryto
(lub do którego przyczyniło się) występowanie luki w zabezpieczeniach.

Podatne rozszerzenia niekoniecznie są źle napisane. Wraz z rozwojem sieci
zmieniają się wymagania techniczne i powszechnie akceptowane praktyki
programistyczne. Aktywnie rozwijane projekty wydają nowe wersje swoich
rozszerzeń wraz ze zmianą wymagań i szybko naprawiają zgłoszone luki.

Jeśli obawiasz się któregokolwiek ze swoich rozszerzeń, zapoznaj się z
listą podatnych rozszerzeń Joomla
(VEL), która zawiera informacje o ponad 240, w większości starych,
rozszerzeniach.

## Narzędzie JED Checker

Jeśli obawiasz się rozszerzenia, którego nie ma na liście VEL, możesz użyć
rozszerzenia JED Checker.
Jest to rozszerzenie służące do sprawdzania rozszerzeń zgłaszanych do
umieszczenia na liście Katalogu rozszerzeń Joomla. Instaluje się je tak jak
każde inne rozszerzenie. Podczas użycia przyjmuje ono plik zip rozszerzenia i
sprawdza jego zawartość pod kątem zgodności ze standardami JED. Jest niezwykle
przydatne nawet w przypadku rozszerzeń, których nie ma na liście JED. Oto
przykładowy zrzut ekranu:

![wynik działania jed checker](../../../en/images/extensions/vulnerable-extensions/01-extensions-jed-checker.png)

400 plików PHP bez informacji o licencji GPL znajduje się w bibliotekach firm
trzecich objętych inną licencją. 30 plików zidentyfikowanych przez skrypt
Joomla Anti-Malware Scan również znajduje się w tych bibliotekach firm trzecich.
Należy jeszcze zająć się plikami, w których brakuje zabezpieczenia JEXEC!

## Usuwanie podatnego rozszerzenia

### Utwórz listę plików do usunięcia

Jeśli możesz go znaleźć, odczytaj plik XML rozszerzenia, aby dokładnie ustalić,
które katalogi, pliki i tabele bazy danych zostały dodane do systemu.
Plik XML znajduje się w oryginalnym archiwum zip użytym podczas procesu
instalacji rozszerzenia. Na przykład archiwum zip rozszerzenia o nazwie
mod_vulnerable zawierałoby plik XML o nazwie mod_vulnerable.xml
i mogłoby zawierać listę plików taką jak poniżej:

```
    mod_vulnerable.php
    mod_vulnerable/vulnerable_file.txt
    mod_vulnerable/another_vulnerable_file.txt
    mod_vulnerable/yet_another_vulnerable_file.txt
    mod_vulnerable/index.html
```

### Odinstaluj za pomocą instalatora Joomla

Korzystając z instalatora w zapleczu administracyjnym Joomla!, odinstaluj
podatne rozszerzenie. Może być również konieczne odinstalowanie powiązanych
modułów, komponentów lub dodatków.

### Sprawdź, czy proces odinstalowywania został zakończony

Nie ufaj rozszerzeniu, że bezpiecznie usunie wszystkie swoje pliki. Porównaj
katalogi i pliki w systemie z listą XML rozszerzenia, aby upewnić się,
że wszystkie powiązane pliki zostały rzeczywiście usunięte.

### Opcjonalnie usuń powiązane tabele bazy danych

Sprawdź bazę danych i usuń wszystkie tabele utworzone przez rozszerzenie. Aby
ułatwić proces aktualizacji do nowych wersji, wiele skryptów odinstalowujących
nie usuwa powiązanych tabel bazy danych. Listę tabel można znaleźć w pliku XML
każdego rozszerzenia.

Jeśli planujesz zainstalować bezpieczniejszą, zgodną wersję tego samego
rozszerzenia i chcesz ponownie wykorzystać istniejące dane, zwykle możesz
pozostawić tabele bazy danych bez zmian.

### Usuń odnośniki w menu

Samo usunięcie odnośników w menu do rozszerzenia lub wyłączenie publikacji modułu
**nie wystarczy**, aby zabezpieczyć witrynę! Dopóki pliki rozszerzenia
znajdują się na serwerze, jesteś narażony na atak. Zwróć uwagę, że w poniższych
przykładach atakujący może ominąć plik indeksu Joomla!, aby bezpośrednio
zaatakować dowolny plik dowolnego rozszerzenia.

```
    www.your_site.org/components/com_bad_component/vulnerable_file.php
    www.your_site.org/modules/mod_bad_module/vulnerable_file.php
```

*Przetłumaczone przez openai.com*