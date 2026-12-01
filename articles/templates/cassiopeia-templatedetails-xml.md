<!--
{
    "source": "https://docs.joomla.org/J4.x:Cassiopeia_templateDetails.xml",
    "title": "Cassiopeia templateDetails.xml",
    "description": " ",
    "author": ""
}
-->

## Lokalizacja i przeznaczenie

Przykład pliku `templateDetails.xml` można zobaczyć w sekcji
**System → Szablony witryny → Szczegóły i pliki Cassiopeia**. Można
go tam również edytować, jeśli istnieje ku temu dobry powód. W
przeciwnym razie pozostaw go bez zmian! Każdy szablon ma taki plik, a
szablon potomny początkowo składa się ze struktury plików zawierającej
tylko ten jeden plik.

Plik `templateDetails.xml` zawiera dane potrzebne Joomla! do zarządzania
szablonem i wyświetlania go. Obejmuje to metadane używane do
dostarczania informacji o szablonie, lokalizacje folderów i plików,
pozycje modułów szablonu oraz opcje konfiguracji wybierane przez
użytkownika. Zawartość pliku templateDetails.xml będzie różnić się w
zależności od szablonu.

## Cassiopeia templateDetails.xml

Pliki w formacie XML mają dobrze zdefiniowaną strukturę. Plik XML musi
mieć poprawną składnię, w przeciwnym razie nie będzie działać!

### Format XML

Pierwszy wiersz każdego pliku `templateDetails.xml` musi zaczynać się od
definicji typu dokumentu XML.

Następny wiersz informuje Joomla!, że dane w tym pliku dotyczą
rozszerzenia szablonu witryny. Wszystkie dane szablonu znajdują się
pomiędzy tagiem otwierającym a zamykającym.

```xml
<extension type="template" client="site">
...
</extension>
```

### Metadane

Pierwsza sekcja danych szablonu zwykle definiuje informacje o szablonie,
na przykład: nazwy, daty, dane kontaktowe, prawa autorskie, numer wersji
i opis.

```xml
<extension version="3.1" type="template" client="site">
    <name>cassiopeia</name>
    <version>1.0</version>
    <creationDate>2017-02</creationDate>
    <author>Joomla! Project</author>
    <authorEmail>admin@joomla.org</authorEmail>
    <copyright>(C) 2017 Open Source Matters, Inc.</copyright>
    <description>TPL_CASSIOPEIA_XML_DESCRIPTION</description>
    <inheritable>1</inheritable>
```

Zwróć uwagę, że szablon, który może mieć szablony potomne, ma wartość
dziedziczenia ustawioną na 1. Szablony potomne mają tę wartość ustawioną
na 0. Dane te są używane na liście Szablony: Szablony (witryna), jak
pokazano poniżej.

![lista szablonów witryny](../../../en/images/templates/cassiopeia-templatedetails-xml/01-templates-list.png)

Opis zawiera klucz językowy, a nie rzeczywisty tekst opisu. Klucz jest
zastępowany tekstem pobieranym w czasie wykonywania z pliku językowego.
Pliki językowe są zdefiniowane w sekcji językowej pliku
`templateDetails.xml`.

![formularz edycji stylu szablonu](../../../en/images/templates/cassiopeia-templatedetails-xml/02-templates-edit-style.png)

### Foldery i pliki

Foldery i pliki szablonu Cassiopeia są przechowywane w dwóch
oddzielnych miejscach. Pliki PHP i powiązane z nimi pliki są
przechowywane w folderze site/templates. Pliki multimedialne (css,
obrazy, js i scss) są przechowywane w folderze site/media. Te
lokalizacje są zdefiniowane w pliku XML w następujący sposób:

```xml
    <files>
        <filename>component.php</filename>
        <filename>error.php</filename>
        <filename>index.php</filename>
        <filename>joomla.asset.json</filename>
        <filename>offline.php</filename>
        <filename>templateDetails.xml</filename>
        <folder>html</folder>
    </files>
    <media destination="templates/site/cassiopeia" folder="media">
        <folder>js</folder>
        <folder>css</folder>
        <folder>scss</folder>
        <folder>images</folder>
    </media>
```

Jest to struktura spotykana we wszystkich współczesnych szablonach
Joomla 4 i 5. Można ją zobaczyć w formularzu Szablony: Dostosuj
(Cassiopeia):

![strona dostosowywania szablonu Cassiopeia](../../../en/images/templates/cassiopeia-templatedetails-xml/03-templates-customise-cassiopeia.png)

### Pozycje modułów

Dostępne pozycje modułów są zdefiniowane w następujący sposób:

```xml
    <positions>
        <position>topbar</position>
        <position>below-top</position>
        <position>menu</position>
        <position>search</position>
        <position>banner</position>
        <position>top-a</position>
        <position>top-b</position>
        <position>main-top</position>
        <position>main-bottom</position>
        <position>breadcrumbs</position>
        <position>sidebar-left</position>
        <position>sidebar-right</position>
        <position>bottom-a</position>
        <position>bottom-b</position>
        <position>footer</position>
        <position>debug</position>
    </positions>
```

Każdy tag tworzy pozycję modułu dostępną na liście pozycji w formularzu
edycji modułu. Prosty format listy pozycji oznacza, że można ją łatwo
dostosować. Aby na przykład dodać nową pozycję modułu do listy
**w szablonie potomnym**, wystarczy dodać nowy tag wewnątrz tagu, używając
unikalnej nazwy zapisanej małymi literami i bez spacji. Pamiętaj, że
spowoduje to dodanie pozycji tylko do formularzy edycji modułu; aby
wyświetlać nową pozycję w interfejsie witryny, konieczne są dodatkowe
zmiany w innych plikach szablonu.

Cassiopeia ma wystarczającą liczbę pozycji szablonu! Jeśli uważasz, że
potrzebujesz dodatkowej, prawdopodobnie się mylisz. Pamiętaj, że do
jednej pozycji można przypisać dowolną liczbę modułów i uporządkować je
na stronie listy Moduły. Dostępne pozycje:

![diagram pozycji szablonu Cassiopeia](../../../en/images/templates/cassiopeia-templatedetails-xml/04-cassiopeia-template-positions.png)

Pozycje modułów można również zobaczyć w dowolnym szablonie: w sekcji
**System → Szablony witryny** wybierz przycisk Opcje na pasku narzędzi.
W formularzu Opcje ustaw pole Podgląd pozycji modułów na Włączone.
Zapisz i zamknij. Przejdź do swojej witryny i dodaj ?tp=1 na końcu
dowolnego adresu URL (lub &tp=1, jeśli w adresie URL znajduje się już
znak ?). Joomla wyświetli wszystkie dostępne pozycje szablonu, nawet te,
które nie zostały użyte:

![pozycje szablonu Cassiopeia](../../../en/images/templates/cassiopeia-templatedetails-xml/05-templates-template-positions-by-tp.png)

### Języki

Pliki językowe umożliwiają tłumaczenie statycznego tekstu w szablonie.
Plik tpl_cassiopeia.ini zawiera tłumaczenia kluczy na tekst dla tekstu,
który będzie wyświetlany użytkownikowi. Plik tpl_cassiopeia.sys.ini
zawiera tłumaczenia kluczy na tekst dla tekstu, który będzie widoczny
dla administratora.

```xml
    <languages folder="language">
        <language tag="en-GB">en-GB/tpl_cassiopeia.ini</language>
        <language tag="en-GB">en-GB/tpl_cassiopeia.sys.ini</language>
    </languages>
```

Pliki językowe dla domyślnego języka angielskiego GB są przechowywane w
folderze site/language/en-GB/. Inne języki byłyby przechowywane w
podobny sposób w plikach z odpowiednim kodem języka ISO, na przykład
fr-FR dla języka francuskiego we Francji lub de-DE dla języka niemieckiego
w Niemczech (który może różnić się od niemieckiego szwajcarskiego i
niemieckiego austriackiego).

### Opcje

Szablon może oferować opcje wyświetlania, które Administrator może wybrać
w formularzu Szablon: Edytuj styl. Na przykład karta
Zaawansowane szablonu Cassiopeia umożliwia Administratorowi
zmianę marki, dodanie logo, wybranie schematu czcionek i nie tylko.

![formularz edycji stylu szablonu — karta zaawansowane](../../../en/images/templates/cassiopeia-templatedetails-xml/06-templates-edit-style-advanced.png)

Opcje szablonu są definiowane w strukturze, która tworzy pola
w zestawach pól. Każdy zestaw pól pojawia się jako karta w formularzu edycji. Taka
struktura tworzy widoczną powyżej kartę Zaawansowane.

```xml
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
                ...
            </fieldset>
        </fields>
    </config>
```

Poszczególne opcje są definiowane za pomocą znacznika `<field>`. Każdy `<fieldset>`
oraz każdy parametr `<field>` w obrębie `<fieldset>` wymaga unikatowej
nazwy zdefiniowanej za pomocą atrybutu **name**. Ta nazwa
definiuje sam parametr i służy do przekazywania ustawień do plików
interfejsu użytkownika. Każdy parametr zawiera również atrybut
**label** oraz atrybut **description**. Tekst etykiety pojawia się przy parametrze na ekranie ustawień i określa, do czego służy dane ustawienie, natomiast bardziej szczegółowe informacje można umieścić w opisie.

Pole parametru może być praktycznie dowolnym typem elementu formularza wraz
z odpowiadającymi mu opcjami. Wybiera się go za pomocą atrybutu **type**. Wszelkie
niezbędne opcje, takie jak wybór przycisku radiowego lub listy wyboru,
są definiowane w znacznikach `<option>`. Nazwy klas CSS można definiować za pomocą atrybutu **class**, a wartość domyślną można zdefiniować za pomocą atrybutu **default**.

Poniżej znajdują się definicje opcji w domyślnym szablonie Cassiopeia. W
tym przykładzie wszystkie etykiety, opisy i opcje korzystają z definicji
ciągów językowych z plików językowych zdefiniowanych w poprzedniej
sekcji, a także z niektórych ciągów z rdzenia Joomla!, dzięki czemu można je
tłumaczyć na różne języki w razie potrzeby.

```xml
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="logoFile"
                    type="media"
                    default=""
                    label="TPL_CASSIOPEIA_LOGO_LABEL"
                    showon="brand:1"
                />

                <field
                    name="siteTitle"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TITLE"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="siteDescription"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TAGLINE_LABEL"
                    description="TPL_CASSIOPEIA_TAGLINE_DESC"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="useFontScheme"
                    type="groupedlist"
                    label="TPL_CASSIOPEIA_FONT_LABEL"
                    default="0"
                    >
                    <option value="0">JNONE</option>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_LOCAL">
                        <option value="media/templates/site/cassiopeia/css/global/fonts-local_roboto.css">Roboto (local)</option>
                    </group>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_WEB">
                        <option value="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@100;300;400;700&amp;display=swap">Fira Sans (web)</option>
                        <option value="https://fonts.googleapis.com/css2?family=Noto+Sans:wght@100;300;400;700&amp;family=Roboto:wght@100;300;400;700&amp;display=swap">Roboto + Noto Sans (web)</option>
                    </group>
                </field>

                <field
                    name="noteFontScheme"
                    type="note"
                    description="TPL_CASSIOPEIA_FONT_NOTE_TEXT"
                    class="alert alert-warning"
                />

                <field
                    name="colorName"
                    type="filelist"
                    label="TPL_CASSIOPEIA_COLOR_NAME_LABEL"
                    default="colors_standard"
                    fileFilter="^custom.+[^min]\.css$"
                    exclude="^colors.+"
                    stripext="true"
                    hide_none="true"
                    hide_default="true"
                    directory="media/templates/site/cassiopeia/css/global/"
                    validate="options"
                    >
                    <option value="colors_standard">TPL_CASSIOPEIA_COLOR_NAME_STANDARD</option>
                    <option value="colors_alternative">TPL_CASSIOPEIA_COLOR_NAME_ALTERNATIVE</option>
                </field>

                <field
                    name="fluidContainer"
                    type="radio"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    label="TPL_CASSIOPEIA_FLUID_LABEL"
                    >
                    <option value="0">TPL_CASSIOPEIA_STATIC</option>
                    <option value="1">TPL_CASSIOPEIA_FLUID</option>
                </field>

                <field
                    name="stickyHeader"
                    type="radio"
                    label="TPL_CASSIOPEIA_STICKY_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="backTop"
                    type="radio"
                    label="TPL_CASSIOPEIA_BACKTOTOP_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
            </fieldset>
        </fields>
    </config>
```

W tym przykładzie znacznik `<fieldset name="advanced">` obejmuje wszystkie
parametry i używa atrybutu **name** do
utworzenia karty *Zaawansowane* w interfejsie. Aby
utworzyć kolejną kartę w interfejsie, wystarczy dodać kolejny znacznik `<fieldset>` z innym atrybutem **name**. Mając to na uwadze, można
stosunkowo łatwo utworzyć w szablonie dowolną liczbę dodatkowych kart i parametrów.

Jednym z potencjalnych zastosowań dodatkowych parametrów jest użycie ich w nadpisaniach lub układach dla szablonów nadrzędnych lub podrzędnych.

## Podsumowanie

Oto plik templateDetails.xml używany przez Cassiopeia:

```xml
<?xml version="1.0" encoding="utf-8"?>
<extension type="template" client="site">
    <name>cassiopeia</name>
    <version>1.0</version>
    <creationDate>2017-02</creationDate>
    <author>Joomla! Project</author>
    <authorEmail>admin@joomla.org</authorEmail>
    <copyright>(C) 2017 Open Source Matters, Inc.</copyright>
    <description>TPL_CASSIOPEIA_XML_DESCRIPTION</description>
    <inheritable>1</inheritable>
    <files>
        <filename>component.php</filename>
        <filename>error.php</filename>
        <filename>index.php</filename>
        <filename>joomla.asset.json</filename>
        <filename>offline.php</filename>
        <filename>templateDetails.xml</filename>
        <folder>html</folder>
    </files>
    <media destination="templates/site/cassiopeia" folder="media">
        <folder>js</folder>
        <folder>css</folder>
        <folder>scss</folder>
        <folder>images</folder>
    </media>
    <positions>
        <position>topbar</position>
        <position>below-top</position>
        <position>menu</position>
        <position>search</position>
        <position>banner</position>
        <position>top-a</position>
        <position>top-b</position>
        <position>main-top</position>
        <position>main-bottom</position>
        <position>breadcrumbs</position>
        <position>sidebar-left</position>
        <position>sidebar-right</position>
        <position>bottom-a</position>
        <position>bottom-b</position>
        <position>footer</position>
        <position>debug</position>
    </positions>
    <languages folder="language">
        <language tag="en-GB">en-GB/tpl_cassiopeia.ini</language>
        <language tag="en-GB">en-GB/tpl_cassiopeia.sys.ini</language>
    </languages>
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="logoFile"
                    type="media"
                    default=""
                    label="TPL_CASSIOPEIA_LOGO_LABEL"
                    showon="brand:1"
                />

                <field
                    name="siteTitle"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TITLE"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="siteDescription"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TAGLINE_LABEL"
                    description="TPL_CASSIOPEIA_TAGLINE_DESC"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="useFontScheme"
                    type="groupedlist"
                    label="TPL_CASSIOPEIA_FONT_LABEL"
                    default="0"
                    >
                    <option value="0">JNONE</option>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_LOCAL">
                        <option value="media/templates/site/cassiopeia/css/global/fonts-local_roboto.css">Roboto (local)</option>
                    </group>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_WEB">
                        <option value="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@100;300;400;700&amp;display=swap">Fira Sans (web)</option>
                        <option value="https://fonts.googleapis.com/css2?family=Noto+Sans:wght@100;300;400;700&amp;family=Roboto:wght@100;300;400;700&amp;display=swap">Roboto + Noto Sans (web)</option>
                    </group>
                </field>

                <field
                    name="noteFontScheme"
                    type="note"
                    description="TPL_CASSIOPEIA_FONT_NOTE_TEXT"
                    class="alert alert-warning"
                />

                <field
                    name="colorName"
                    type="filelist"
                    label="TPL_CASSIOPEIA_COLOR_NAME_LABEL"
                    default="colors_standard"
                    fileFilter="^custom.+[^min]\.css$"
                    exclude="^colors.+"
                    stripext="true"
                    hide_none="true"
                    hide_default="true"
                    directory="media/templates/site/cassiopeia/css/global/"
                    validate="options"
                    >
                    <option value="colors_standard">TPL_CASSIOPEIA_COLOR_NAME_STANDARD</option>
                    <option value="colors_alternative">TPL_CASSIOPEIA_COLOR_NAME_ALTERNATIVE</option>
                </field>

                <field
                    name="fluidContainer"
                    type="radio"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    label="TPL_CASSIOPEIA_FLUID_LABEL"
                    >
                    <option value="0">TPL_CASSIOPEIA_STATIC</option>
                    <option value="1">TPL_CASSIOPEIA_FLUID</option>
                </field>

                <field
                    name="stickyHeader"
                    type="radio"
                    label="TPL_CASSIOPEIA_STICKY_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="backTop"
                    type="radio"
                    label="TPL_CASSIOPEIA_BACKTOTOP_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
            </fieldset>
        </fields>
    </config>
</extension>
```

*Przetłumaczone przez openai.com*