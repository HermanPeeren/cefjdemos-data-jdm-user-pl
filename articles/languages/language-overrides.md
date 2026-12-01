<!--
{
    "source": "https://docs.joomla.org/J4.x:Language_Overrides",
    "title": "Nadpisywanie j\u0119zyka",
    "description": " ",
    "author": ""
}
-->

## Lokalizacje plików językowych

Większość plików językowych Joomla! znajduje się w folderach językowych: jeden
w głównym katalogu witryny, a drugi w folderze administratora. Każdy język ma
własny podfolder oparty na kodach językowych standardu RFC3066. Każde
rozszerzenie przechowuje swoje tłumaczenia w pliku, którego nazwa pochodzi od
nazwy rozszerzenia. Przykłady:

    siteroot/language/en-GB/com_content.ini
    siteroot/administrator/language/en-GB/com_content.ini
    siteroot/administrator/language/en-GB/com_content.sys.ini

Pliki zawierają wiersze składające się z klucza i jego tłumaczenia:

    COM_CONTENT="Articles"
    COM_CONTENT_ADD_NEW_MENU_ITEM="New Menu Item"
    COM_CONTENT_ARTICLE_CONTENT="Content"
    COM_CONTENT_ARTICLES_TABLE_CAPTION="Table of Articles"
    COM_CONTENT_ARTICLES_TITLE="Articles"

Kod PHP Joomla używa klucza. W czasie wykonywania jest on zastępowany
przetłumaczonym tekstem. Plik .ini zawiera tłumaczenia używane przez
rozszerzenie. Pliki sys.ini zawierają tłumaczenia używane przez Joomla do
zarządzania rozszerzeniem. Plik językowy może zawierać setki wierszy.

Zaleca się, aby rozszerzenia innych firm przechowywały swoje pliki językowe
w folderach językowych wewnątrz rozszerzenia. Dzięki temu są one chronione
przed usunięciem, gdy administrator zdecyduje się odinstalować język. Przykład:

    siteroot/components/com_countrybase/language/en-GB/com_countrybase.ini
    siteroot/administrator/components/com_countrybase/language/en-GB/com_countrybase.ini
    siteroot/administrator/components/com_countrybase/language/en-GB/com_countrybase.sys.ini

**Nigdy nie edytuj żadnego pliku językowego Joomla! ani pliku językowego
rozszerzenia innej firmy! Wszystkie wprowadzone zmiany zostaną utracone przy
następnej aktualizacji. Jeśli chcesz zmienić brzmienie dowolnego elementu
językowego, użyj przeznaczonego do tego komponentu nadpisywania języka.**

Nadpisania językowe zastępują tłumaczenia kluczy językowych rdzenia lub
rozszerzeń. Są to pojedyncze tłumaczenia, jedno lub dwa, a nie cały plik!
Wszystkie nadpisania językowe dla danego języka są przechowywane w jednym pliku:

    siteroot/language/overrides/en-GB.override.ini
    siteroot/language/overrides/fr-FR.override.ini
    siteroot/language/overrides/de-DE.override.ini

    siteroot/administrator/language/overrides/en-GB.override.ini
    siteroot/administrator/language/overrides/fr-FR.override.ini
    siteroot/administrator/language/overrides/de-DE.override.ini

### Kolejność wczytywania języków

Przy każdym wczytaniu strony tłumaczenia en-GB są wczytywane jako pierwsze.
Gwarantuje to, że użytkownicy witryny nie zobaczą nieprzetłumaczonych kluczy.
Jeśli używany jest inny język, jego tłumaczenia są wczytywane w następnej
kolejności i zastępują tłumaczenia en-GB. Inne języki zwykle pozostają w tyle
za en-GB pod względem tworzenia tłumaczeń, dlatego użytkownicy mogą czasami
zobaczyć angielskie słowa lub frazy wśród treści w swoim języku.

Na koniec tłumaczenia są wczytywane z pliku nadpisań językowych. Pozwala to
witrynie używać alternatywnych słów lub fraz odpowiednich dla lokalnych
uwarunkowań.

## Nadpisywanie języka

Czasami możesz chcieć zastąpić pojedynczy przetłumaczony element językowy
czymś lepiej dopasowanym do lokalnych uwarunkowań. Typowym przypadkiem jest
utworzenie nadpisania szablonu lub układu i chęć dodania treści korzystającej
z nowego klucza językowego. Poniższy przykład przedstawia sytuację, w której
do układu wylogowania modułu logowania dodano tekst, co opisano w artykule
o układach szablonu. Alternatywny układ zawiera następujący kod:

```html
<p class="text-center">
Your session will expire at <br><?php echo $endTime; ?>
</p>
```

W przypadku wielojęzycznej witryny używającej języka angielskiego,
francuskiego i niemieckiego kod należy zmienić:

```html
<p class="text-center">
<?php echo Text::_('TPL_CASSIOPEIA_MOD_LOGIN_SESSION_EXPIRES_AT')?><br><?php echo $endTime; ?>
</p>
```

Uwaga: jeśli korzystałeś z samouczka dotyczącego układów szablonu, możesz już
mieć klucz TPL_CASSIOPEIA_MOD_LOGIN_LAYOUT_EXPIRES, który tłumaczy się jako
Expires. Jest on jednak używany w pliku siteroot/administrator/language/overrides.

Nowy klucz można teraz przetłumaczyć na każdy język. Tłumaczenia zostaną
zapisane w folderze siteroot/language/overrides.

- Wybierz **System **→** Panel zarządzania **→** Nadpisania językowe**
- Wybierz język i lokalizację Witryna.
- Wybierz przycisk **Nowy** i wypełnij formularz. W tym przykładzie klucz
  językowy to **TPL_CASSIOPEIA_MOD_LOGIN_SESSION_EXPIRES_AT**, a tekst może
  brzmieć **Twoja sesja wygaśnie o**
- Zapisz formularz i zamknij go.
- Powtórz proces tłumaczenia dla każdego języka.

![formularz edycji nadpisania językowego](../../../pl/images/languages/language-overrides/01-language-overrides-edit.png)

Na koniec sprawdź, czy tłumaczenie zostało zastosowane.

![Wynik nadpisania w formularzu logowania witryny](../../../en/images/languages/language-overrides/02-language-overrides-custom-logout.png)

*Przetłumaczone przez openai.com*

