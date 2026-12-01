<!--
{
    "source": "https://docs.joomla.org/J4.x:Template_Layouts",
    "title": "Uk\u0142ady szablon\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Struktury plików układów

W **szablonie** każde rozszerzenie generujące dane wyjściowe html umieszcza kod
wyjściowy w pliku szablonu w strukturze plików rozszerzenia, często w
folderze o nazwie tmpl. Przykłady:

- /modules/mod_login/tmpl/default.php
- /modules/mod_login/tmpl/default_logout.php
- /components/com_content/tmpl/article/default.php
- /plugins/content/vote/tmpl/vote.php

W przypadku **nadpisania szablonu** plik o tej samej nazwie jest tworzony w
strukturze plików szablonu i używany zamiast pliku w strukturze plików
rozszerzenia. Odpowiednie przykłady:

- /templates/cassiopeia/html/mod_login/default.php
- /templates/cassiopeia/html/mod_login/default_logout.php
- /templates/cassiopeia/html/com_content/article/default.php
- /templates/cassiopeia/html/plg_content_vote/vote.php

Pozwala to dostosować dane wyjściowe do własnych potrzeb. Nie można jednak
wybrać, czy nadpisanie ma być używane. Jest ono zawsze używane.

W przypadku **alternatywnego układu szablonu** tworzysz plik o innej nazwie
niż oryginalna, ale w tym samym folderze szablonu. Nowa nazwa nie może
zawierać znaku podkreślenia. Tworzysz także każdy plik, którego nazwa ma
taką samą pierwszą część jak nazwa oryginalna. Przykład:

- /templates/cassiopeia/html/mod_login/expires.php
- /templates/cassiopeia/html/mod_login/expires_logout.php

Możesz wtedy wybrać, czy użyć oryginalnego układu domyślnego, czy układu
alternatywnego. Wyboru dokonuje się w formularzu edycji modułu lub
komponentu (karta Zaawansowane dla modułów, karta Opcje dla
artykułów). Należy pamiętać, że nie wszystkie rozszerzenia obsługują
nadpisania lub alternatywne układy.

**Uwaga:** wtyczki nie udostępniają mechanizmu wyboru alternatywnych
układów.

## Alternatywne układy modułów

Utworzenie alternatywnego układu dla modułu jest podobne do utworzenia
nadpisania szablonu dla modułu. W obu przypadkach tworzysz folder
o nazwie `templates/.../html/`. Na przykład folder dla nadpisania szablonu
lub alternatywnego układu „mod_login” dla szablonu Cassiopeia
będzie mieć nazwę `templates/cassiopeia/html/mod_login/`.

Istnieją dwie ważne różnice między nadpisaniem szablonu a alternatywnym
układem. Pierwszą z nich jest nazwa pliku. W przypadku nadpisania szablonu
plik powinien mieć nazwę `default.php`, aby odpowiadać nazwie pliku
w jądrze. W przypadku alternatywnego układu używasz innej nazwy. Jedyna
zasada mówi, że **nazwa pliku nie może zawierać znaków podkreślenia**.

Drugą ważną różnicą jest to, że w przeciwieństwie do plików nadpisania
szablonu, które są używane automatycznie za każdym razem, gdy moduł jest
wyświetlany z użyciem szablonu zawierającego nadpisanie, plik alternatywnego
układu jest używany tylko wtedy, gdy wybierzesz go jako parametr w ustawieniach
parametrów modułu.

### Przykład — mod_login

- Przejdź do **System **→** Szablony witryny **→** Szczegóły i pliki
  Cassiopeia**
- Wybierz kartę **Utwórz nadpisania**.
- Z listy modułów wybierz element **mod_login**.
- Na karcie Edytor wybierz **html **→** mod_login**, aby wyświetlić nowo
  utworzone kopie szablonów danych wyjściowych mod_login.
- Zmień nazwę **default.php** na inną, bez znaku podkreślenia,
  w tym przykładzie na **expires.php**.
- Zmień nazwę **default_logout.php** na **expires_logout.php**.

Masz teraz dwa pliki o dokładnie takiej samej zawartości jak oryginały.
Zmień zawartość pliku expires_logout.php, aby po każdym załadowaniu strony
dodawał komunikat informujący użytkownika, o której godzinie sesja wygaśnie.

W wierszu 16, bezpośrednio pod istniejącymi instrukcjami use, dodaj
następujący kod:

    use Joomla\CMS\Factory;

    date_default_timezone_set('Europe/London');
    $config = Factory::getContainer()->get('config');
    $lifetime = $config->get('lifetime', 0);
    $time = time() + $lifetime * 60;
    $endTime = date('H:i:s', $time); // time() returns a time in seconds already

A w wierszu 36, bezpośrednio za wierszem zawierającym instrukcję endif,
dodaj następujący kod:

```html
<p class="text-center">
Your session will expire at <br><?php echo $endTime; ?>
</p>
```

Zamknij pliki Cassiopeia. Wybierz **Treść **→** Moduły witryny** i
otwórz moduł logowania. Na karcie Zaawansowane, w elemencie Układ,
znajdziesz możliwość wyboru między **-- Z modułu -- / Domyślny** a 
**-- Z szablonu cassiopeia -- / expires**.

![moduł logowania pokazujący alternatywne układy](../../../en/images/templates/template-layouts/01-layouts-module-login.png)

Jednym ze sposobów wykorzystania tej funkcji może być utworzenie dwóch
formularzy logowania: jednego z dostępem Publicznym, a drugiego z dostępem
Super użytkowników. W tym drugim wybierz opcję **expires**, a tylko
Super użytkownicy będą widzieć przypomnienie o czasie wygaśnięcia sesji.

Należy pamiętać, że jeśli alternatywny układ zostanie określony na ekranie
parametrów modułu, plik alternatywnego układu modułu będzie używany dla tego
modułu niezależnie od tego, jaki szablon jest używany do wyświetlenia strony,
na której moduł jest wyświetlany. Administrator musi więc upewnić się, że
plik układu będzie działał zgodnie z oczekiwaniami we wszystkich szablonach,
w których ten moduł może być wyświetlany.

### Tłumaczenie

Nazwę pliku można przetłumaczyć za pomocą nadpisywania języka. Spróbuj
wykonać następującą procedurę:

- Wybierz **System **→** Panel zarządzania **→** Nadpisywanie języka**
- Wybierz swój język oraz lokalizację Administratora.
- Wybierz przycisk **Nowy** i wypełnij formularz. W tym przykładzie
  kluczem językowym jest **TPL_CASSIOPEIA_MOD_LOGIN_LAYOUT_EXPIRES**,
  a tekstem może być **Login / Logout with expire time**
- Zapisz i zamknij, a następnie wróć do formularza modułu logowania.

![formularz edycji nadpisywania języka](../../../en/images/templates/template-layouts/02-layouts-language-override-form.png)

Pole formularza wyboru układu modułu z przetłumaczonym tekstem
**expires**:

![wybór alternatywnych układów modułu](../../../en/images/templates/template-layouts/03-layouts-example-translated.png)

## Alternatywne układy komponentów

Alternatywne układy komponentów działają podobnie jak układy modułów.
Plik jest umieszczany w tym samym folderze, w którym umieszcza się plik
nadpisania szablonu. Na przykład aby utworzyć alternatywny układ artykułu
dla szablonu „cassiopeia”, należy umieścić plik w folderze
`templates/cassiopeia/html/com_content/article/`. Podobnie jak w przypadku
układów modułów, plik nie może mieć takiej samej nazwy jak plik
rdzeniowy i nie może zawierać znaków podkreślenia w nazwie. Ponadto w tym
folderze nie powinien znajdować się plik XML o takiej samej nazwie.
(Omówimy pliki XML poniżej, w sekcji Alternatywne układy pozycji menu).

Można ustawić globalną wartość układów komponentu w oknie Opcje
komponentu. Na przykład w oknie Artykuł: Opcje znajduje się parametr
*Wybierz układ*, jak pokazano poniżej:

![formularz opcji artykułów z listą alternatywnych układów](../../../en/images/templates/template-layouts/04-layouts-articles-options.png)

Podobnie jak w przypadku układów modułów, układy komponentu są wyświetlane
jako opcje parametrów na ekranie edycji poszczególnych komponentów. Na
przykład w przypadku artykułu parametr jest wyświetlany na karcie
Artykuły: Edytuj opcje, jak pokazano poniżej.

![formularz edycji artykułu z listą alternatywnych układów](../../../en/images/templates/template-layouts/05-layout-article-edit.png)

Podobnie jak w przypadku innych parametrów, ustawienie Użyj globalnych
spowoduje użycie ustawienia z parametru Opcje. Ustawienie Z komponentu –
domyślne spowoduje użycie domyślnego układu komponentu. Alternatywne
układy utworzone dla różnych szablonów są wyświetlane pod nagłówkiem
każdego szablonu.

Nazwy plików można tłumaczyć. Poniższy wiersz:
```ini
    TPL_CASSIOPEIA_COM_CONTENT_ARTICLE_LAYOUT_MYLAYOUT="Title Only No XML"
```

przetłumaczy plik o nazwie „mylayout.php” jako „Tylko tytuł, bez XML”.

Można mieć więcej niż jeden plik dla układu. Początkowy plik musi mieć
nazwę bez znaków podkreślenia, a wszystkie dodatkowe pliki muszą zawierać
znaki podkreślenia.

Alternatywne układy komponentów mogą być używane w przypadku artykułów,
kontaktów lub kanałów informacyjnych.

Alternatywne układy komponentów są używane tylko wtedy, gdy spełnione są
dwa warunki: (1) zostały określone w parametrach komponentu oraz (2) nie
ma pozycji menu dla tego konkretnego komponentu. Na przykład jeśli dla
danego artykułu skonfigurowano co najmniej jedną pozycję menu typu
„Pojedynczy artykuł”, alternatywny układ tego artykułu nie zostanie użyty.
Zamiast niego zostanie użyty układ określony w pozycji menu. Jest to
zgodne z ogólnym sposobem działania parametrów komponentu, w którym
bardziej szczegółowe ustawienie (w tym przypadku pozycja menu pojedynczego
artykułu) zastępuje mniej szczegółowe ustawienie (w tym przypadku
parametry artykułu).

## Alternatywne układy kategorii

Alternatywne układy kategorii działają tak jak układy komponentów. Zasady
określania plików układów są takie same. Jedyną różnicą jest to, że folder
jest folderem kategorii, a nie folderem komponentu. Na przykład alternatywny
układ kategorii kontaktów dla szablonu cassiopeia należy umieścić w folderze
`templates/cassiopeia/html/com_contact/category`.

Układy kategorii można ustawić globalnie, na ekranie Opcje każdego
komponentu. Poniżej znajduje się przykład z formularza Kontakty: Opcje /
Kategoria:

![formularz opcji komponentu kontaktów z wyświetlonymi alternatywnymi układami](../../../en/images/templates/template-layouts/06-layouts-contacts-options.png)

Alternatywne układy kategorii są wyświetlane podczas dodawania lub edytowania
kategorii w formularzu Komponent: Edytuj kategorię / Opcje, jak pokazano
poniżej.

![formularz opcji komponentu kontaktów z wyświetlonymi alternatywnymi układami](../../../en/images/templates/template-layouts/07-layouts-contacts-category-options.png)

Alternatywne układy kategorii mogą być używane w przypadku artykułów,
banerów, kontaktów i kanałów informacyjnych.

Podobnie jak w przypadku układów komponentów, układ kategorii zostanie
użyty tylko wtedy, gdy:

1.  zostanie wybrany w parametrach globalnych lub parametrze kategorii.
2.  nie ma pozycji menu przeznaczonej konkretnie dla tej kategorii.

Jeśli dla konkretnej kategorii skonfigurowano pozycję menu, zamiast
alternatywnego układu kategorii zostanie użyty układ wybrany w menu.

## Kategoria artykułów: Blog i Lista

W przypadku artykułów dostępne są dwa podstawowe układy kategorii: Blog i
Lista. Każdy z tych układów pojawia się na karcie Kategoria formularza
Artykuły: Opcje, w sekcji „Z komponentu”. Na liście pojawiają się również
układy alternatywne, umożliwiające wybranie układu Blog, Lista lub układu
alternatywnego jako domyślnego układu kategorii — globalnie lub podczas
edycji pojedynczej kategorii artykułów.

![formularz opcji komponentu kontaktów pokazujący układy alternatywne](../../../en/images/templates/template-layouts/08-layouts-articles-options-category.png)

Oznacza to, że podobnie jak w przypadku innych opcji układu można
kontrolować, czy odnośniki do kategorii artykułów używają układu blogu czy
listy. Należy pamiętać, że podobnie jak inne parametry układu, ta opcja
zostanie zastosowana tylko wtedy, gdy dla kategorii nie istnieje element
menu pojedynczej kategorii.

## Alternatywne elementy menu

Alternatywne elementy menu różnią się od pozostałych jedną istotną cechą.
Aby utworzyć alternatywny układ elementu menu, należy dołączyć plik XML,
którego nazwa odpowiada nazwie początkowego pliku układu. Na przykład aby
utworzyć alternatywny element menu o nazwie „myarticle” dla artykułu w
szablonie cassiopeia, należy utworzyć dwa pliki w folderze
`templates/cassiopeia/html/com_content/article` o nazwach
`myarticle.php` i `myarticle.xml`. Jeśli chcesz dołączyć więcej plików
układu, dodaj te pliki, używając podkreśleń w nazwach.

Plik XML używa tego samego formatu co podstawowe pliki XML elementów menu.
Dzięki temu można nie tylko utworzyć dostosowany układ dla tego elementu
menu, ale również utworzyć niestandardowe parametry. Można na przykład
ukryć niektóre parametry lub dodać nowe.

Alternatywne elementy menu pojawiają się po wybraniu typu elementu menu,
jak pokazano poniżej.

![lista wyboru elementu menu](../../../en/images/templates/template-layouts/09-layouts-menu-blog-menu-creation.png)

Alternatywne elementy menu są używane i działają tak samo jak standardowe
elementy menu. Ponieważ są już oparte na dostosowanych układach,
nadpisania szablonów nie mają zastosowania do alternatywnych elementów
menu.

Jak wskazano powyżej, układy elementów menu mają pierwszeństwo przed
alternatywnymi układami komponentu lub kategorii.

Tłumaczenie alternatywnych elementów menu odbywa się za pomocą następujących
znaczników w plikach XML. Format to
`"TPL_"<template name>_<component>_<view>_<menu item name>_<tag type>`. Na
przykład poniższe wiersze przetłumaczą tytuł, opcję i opis alternatywnego
elementu menu o nazwie „catmenuitem”.
```
    TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_TITLE="cassiopeia Custom Category Layout"
    TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_OPTION="cassiopeia Custom"
    TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_DESC="Description for cassiopeia custom category layout."
```

Te ciągi należy dodać do pliku
`administrator/language/overrides/en-GB.override.ini`, ale można również
użyć opisanego powyżej formularza Nadpisania języka.

Plik catmenuitem.xml rozpoczynałby się od:

```xml
<?xml version="1.0" encoding="utf-8"?>
<metadata>
   <layout title="TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_TITLE" option="TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_OPTION">
      <help
         key = "JHELP_MENUS_MENU_ITEM_ARTICLE_SINGLE_ARTICLE"
      />
      <message>
         <![CDATA[TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_DESC]]>
      </message>
   </layout>
```

## Sterowanie szablonem dla alternatywnych elementów menu

Jak omówiono powyżej, obecność pliku XML sprawia, że alternatywny układ
staje się elementem menu. Format pliku XML jest taki sam jak format
podstawowych plików XML elementów menu. Za pomocą tego pliku XML można
dodać parametry, które mają być uwzględnione dla tego elementu menu. Mogą
być takie same jak w jednym z podstawowych elementów menu, można też
pominąć podstawowe parametry lub dodać nowe. Należy pamiętać, że jeśli
dodasz nowe parametry, mogą one być używane w pliku układu, ale nie będą
używane w podstawowych plikach modelu ani widoku.

Możliwe jest również nadpisanie ustawień parametrów podstawowych.
Przykładem jest kontrolowanie, z którymi szablonami może być wyświetlany
alternatywny układ elementu menu. W niektórych przypadkach możesz chcieć
zezwolić na wyświetlanie niestandardowego elementu menu z dowolnym
szablonem witryny. W innych przypadkach możesz chcieć ograniczyć układ
tego elementu menu do jednego konkretnego szablonu. W takiej sytuacji
wystarczy dodać następujący parametr do pliku XML elementu menu:

```xml
<fields>
  <field
    name="template_style_id"
    type="templatestyle"
    label="COM_MENUS_ITEM_FIELD_TEMPLATE_LABEL"
    description="COM_MENUS_ITEM_FIELD_TEMPLATE_DESC"
    filter="int"
    template="cassiopeia"
    class="inputbox">
  </field>
 </fields>
 ```

Spowoduje to nadpisanie podstawowego parametru `template_style_id`.
Ustawienie szablonu jako „cassiopeia” w tym przypadku ograniczy użytkownika
do wybierania wyłącznie stylów szablonów dla szablonu „cassiopeia”.

## Dalsze informacje

-  Podstawy
  szablonów
-  Foldery i pliki szablonu Cassiopeia
-  Dostosowywanie szablonu
  Cassiopeia
-  Nadpisania
  szablonów
-  Układy
  szablonów
-  Uproszczony szablon Cassiopeia — studium
  przypadku —
  prosty szablon oparty na Cassiopeia

*Przetłumaczone przez openai.com*