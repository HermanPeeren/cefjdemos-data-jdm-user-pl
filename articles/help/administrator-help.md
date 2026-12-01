<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=help&filename=administrator-help.md",
    "title": "Pomoc administratora",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Prawie wszystkie strony administratora Joomla mają pasek narzędzi zawierający
przycisk **Pomoc** w pobliżu prawego górnego rogu strony. Jedynie pulpity nie
mają paska narzędzi, a zatem także przycisku Pomoc.

Wiele stron ma również przycisk oznaczony **Przełącz pomoc w tekście**.
Wyświetla on lub ukrywa opis pola, jeśli jest dostępny. Jego celem jest
ograniczenie bałaganu, a jednocześnie zapewnienie przypomnienia tam, gdzie
może to być pomocne. Nie będzie on tutaj szerzej omawiany.

Przycisk **Pomoc** powoduje otwarcie nowego okna przy użyciu adresu URL
osadzonego w przycisku. Przykład:
```
data-url="https://help.joomla.org/proxy/index.php?keyref=Help51:Articles&lang=en"
```

W tym przypadku zawartość strony pomocy pochodzi ze źródła zewnętrznego.

## Źródło pomocy — witryna MediaWiki

MediaWiki to oprogramowanie używane przez Wikipedię. Jest to pakiet wolnego
oprogramowania o otwartym kodzie źródłowym (FOSS), który wykorzystuje PHP i
MySQL, podobnie jak Joomla. Możesz pobrać go i zainstalować samodzielnie. W
teorii możesz utworzyć własny serwer pomocy i używać go zamiast wspólnego
serwera pomocy Joomla. W praktyce musisz wiedzieć, że strony MediaWiki
wymagają przetworzenia, aby można je było wyświetlać jako strony pomocy.

Właśnie do tego służy **proxy**. Pobiera ono wymaganą stronę z instalacji
MediaWiki i przygotowuje ją do wyświetlenia jako stronę pomocy. Oryginalną
stronę MediaWiki możesz zobaczyć w tym przykładzie:
https://docs.joomla.org/Help5.x:Articles
i możesz ją edytować, jeśli zauważysz coś nieprawidłowego.

## Globalny adres URL pomocy

Plik **configuration.php** w katalogu głównym instalacji Joomla zawiera
zmienną `$helpurl`:

```
$helpurl = 'https://help.joomla.org/proxy/index.php?keyref=Help{major}{minor}:{keyref}&lang={langcode}';
```

Po wybraniu przycisku Pomoc każdy z elementów w nawiasach klamrowych zostaje
zastąpiony. Wartości {major} i {minor} to ustawienia wersji używanej
instalacji. {langcode} to kod aktualnie wybranego języka administratora,
którym może być en, de lub fr.

Zmienna {keyref} to nazwa pliku strony na serwerze pomocy, bez jej przestrzeni
nazw. W przypadku strony Articles odpowiednia nazwa pliku to *Articles*.

**Uwaga:** `https://docs.joomla.org/` to witryna służąca do edytowania stron
pomocy. Natomiast `https://help.joomla.org/proxy` to witryna służąca do
pobierania stron pomocy.

Nie ma możliwości zmiany domyślnego adresu URL serwera pomocy z poziomu
formularzy globalnej konfiguracji administratora, ale można go zmienić za
pomocą edytora tekstu.

Pełna lista dostępnych kodów zastępowania:

| Kod           | Zostanie zastąpiony przez                                                        |
|---------------|----------------------------------------------------------------------------------|
| {app}         | Nazwa aplikacji (np. „Administrator” w panelu administracyjnym Joomla)          |
| {component}   | Nazwa komponentu (np. „com_content” w menedżerze artykułów)                     |
| {keyref}      | Odniesienie klucza ekranu pomocy (po przejściu przez system tłumaczeń)          |
| {major}       | Główny numer wersji Joomla (np. „5” w Joomla 5.6).                              |
| {minor}       | Pomniejszy numer wersji Joomla (np. „1” w Joomla 5.1)                           |
| {maintenance} | Numer wersji konserwacyjnej Joomla (np. „3” w Joomla 5.1.1).                   |
| {language}    | Pełny kod języka (np. „en-GB”)                                                  |
| {langcode}    | Część kodu języka będąca znacznikiem języka (np. „en”, jeśli pełny kod to „en-GB”) |
| {langregion}  | Część kodu języka będąca znacznikiem regionu (np. „GB”, jeśli pełny kod to „en-GB”) |

## Globalna pomoc w przyszłości

Wykorzystanie witryny MediaWiki do dostarczania stron pomocy jest pewnym
obciążeniem dla osób utrzymujących dokumentację, a procedura może się zmienić
w przyszłości. Jeśli nastąpi zmiana, jest prawdopodobne, że źródło będzie
składać się z gotowych plików HTML dostępnych po prostej zmianie domeny
źródłowej $helpurl.

## Lokalna pomoc dla niestandardowego komponentu

Jeśli masz niestandardowy komponent i swobodnie poruszasz się w edytowaniu
kodu źródłowego PHP oraz tworzeniu treści, możesz utworzyć własne, indywidualne
strony pomocy. Jako przykład weźmy komponent Jdocmanual. Jako niestandardowy
komponent nie ma on stron pomocy w witrynie MediaWiki docs.joomla.org. Komponenty
firm trzecich nie mogą stamtąd udostępniać stron pomocy.

Przyjrzyj się temu fragmentowi kodu z
administrator/components/com_jdocmanual/src/View/Manual/ViewHtml.php:
```
        $tmpl = $app->input->getCmd('tmpl');
        if ($tmpl !== 'component') {
            ToolbarHelper::help('jdocmanual', true);
        }
```

Specyfikacja wywołania ToolbarHelper::help jest następująca:
```
@param $ref: The name of the target file (excluding the file extension).
@param $useComponent: Use the help file in the component directory.
@param $url: Use this URL instead of any other.
@param $component: Name of component to get Help (null for current component)
function Toolbar::help(
    string $ref,
    bool $useComponent = false,
    string $url = null,
    string $component = null
): HelpButton
Writes a help button for a given option (opens a popup window).
```

W tym przykładzie **$ref** to nazwa pliku, który ma zostać użyty, w tym
przypadku `'jdocmanual'` (musi odpowiadać wielkości liter w nazwie pliku
docelowego), a **$useComponent** ma wartość `true`, co oznacza, że używana
strona pomocy będzie znajdować się w plikach komponentu pod adresem
administrator/component/com_jdocmanual/help/en-GB/jdocmanual.html

Korzystanie z pliku pomocy znajdującego się w komponencie powinno oznaczać, że
pomoc nigdy nie będzie niedostępna i być może zawsze będzie aktualna.

## Zdalna pomoc niestandardowego komponentu

Podczas tworzenia przycisku Pomoc można było ustawić $useComponent = false i ustawić
adres URL wskazujący konkretną lokalizację we własnej witrynie lub w witrynie zdalnej.

```
    ToolbarHelper::help('jdocmanual', false, 'http://example.com/help/en-GB/jdocmanual.html');
```

Potrzebna jest więc tylko strona HTML z odpowiednią nazwą, umieszczona we właściwym
miejscu.

*Przetłumaczone przez openai.com*