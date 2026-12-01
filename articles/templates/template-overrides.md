<!--
{
    "source": "https://docs.joomla.org/J4.x:Template_Overrides",
    "title": "Nadpisywanie szablon\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Rozszerzenia Joomla definiują wygląd danych wyjściowych za pomocą plików
szablonów, które zawierają znaczniki HTML oraz znaczniki HTML generowane
przez PHP, a także plików CSS definiujących układ, schemat kolorów,
czcionki i tak dalej. Może to być idealnie dopasowane do Twoich potrzeb,
szczególnie że możesz zmienić wygląd za pomocą własnych stylów CSS.
Czasami chcesz wyświetlać dodatkowe informacje lub być może mniej
informacji. W tym celu musisz utworzyć nadpisanie szablonu.

Wiele rozszerzeń Joomla ma dość złożone szablony danych wyjściowych,
które trudno odczytać. Aby zająć się niektórymi z nich, potrzebujesz
dobrej znajomości HTML, PHP i CSS. Dlatego ten artykuł ilustruje proces
tworzenia nadpisania formularza wylogowania, który znajduje się
w rzeczywistości w module logowania, mod_login. Właściciel witryny chce,
aby formularz wylogowania wyświetlał czas, w którym nastąpi automatyczne
wylogowanie po okresie bezczynności.

## Przykład: nadpisanie szablonu dla mod_login

Zacznij od wybrania w menu administratora pozycji **System → Szablony → Szablony witryny**, a następnie wybierz pozycję Szczegóły i pliki Cassiopeia. Zostanie otwarty formularz Szablony: Dostosuj (Cassiopeia):

![karta witryny dostosowywania szablonu Cassiopeia](../../../en/images/templates/template-overrides/01-templates-customise-cassiopeia.png)

**Ważne:** nie edytuj żadnego z plików dostarczonych wraz
z szablonem Cassiopeia. Przy następnej aktualizacji Joomla pliki te mogą
zostać nadpisane, a wprowadzone przez Ciebie zmiany zostaną utracone.

Folder html to miejsce, w którym znajdują się nadpisania. Po rozwinięciu
folderu html zobaczysz, że istnieją już nadpisania dla układów,
mod_custom, mod_menu i tinymce. Rozwiń każdy z nich, aby zobaczyć, co się
w nich znajduje. Na tym etapie nie ma jeszcze mod_login.

## Tworzenie nadpisań

Wybierz kartę Utwórz nadpisania, aby zobaczyć listę modułów, komponentów,
dodatków i układów, dla których możesz utworzyć nadpisania:

![karta nadpisań dostosowywania szablonu Cassiopeia](../../../en/images/templates/template-overrides/02-cassiopeia-customisation-create-overrides.png)

Wybierz pozycję mod_login. Pliki PHP szablonu mod_login zostaną
skopiowane do folderu html, a Ty wrócisz do karty Edytor.
Rozwiń foldery html i mod_login. Zobaczysz pliki default.php
i default_logout.php.

Nie potrzebujesz pliku default.php, ponieważ jest to nadpisanie formularza
logowania. Wybierz go, a następnie przycisk **Usuń plik** na pasku
narzędzi. W oknie dialogowym alertu potwierdź, że chcesz usunąć plik.

Zwróć uwagę, jak łatwo można usunąć pliki, jeśli zmienisz zdanie. Za pomocą
przycisku Zarządzaj folderami możesz również usuwać całe foldery. Uważaj,
aby nie usunąć czegoś, czego nie utworzyłeś samodzielnie.

## Edycja default_logout.php

Na karcie Edytor wybierz plik default_logout.php. Zwróć uwagę na przyciski
w prawym górnym rogu: Pokaż oryginalny plik i Pokaż różnice. W przypadku
poniższego zrzutu ekranu dla tego drugiego ustawiono wartość Tak, aby
pokazać kilka wierszy kodu dodanych w pobliżu początku pliku. Te wiersze
kodu obliczają, kiedy sesja użytkownika wygaśnie po załadowaniu strony
zawierającej formularz wylogowania.

![karta nadpisań dostosowywania szablonu Cassiopeia](../../../en/images/templates/template-overrides/03-cassiopeia-customisation-edit-logout-override.png)

Obszar różnic pokazuje dodane wiersze z zielonym tłem oraz usunięte
wiersze z czerwonym tłem. W tym przypadku nie ma usuniętych wierszy.
Kod pokazano tutaj, na wypadek gdybyś chciał go skopiować i wypróbować
samodzielnie.

```php
    use Joomla\CMS\Factory;

    date_default_timezone_set('Europe/London');
    $config = Factory::getContainer()->get('config');
    $lifetime = $config->get('lifetime', 0);
    $time = time() + $lifetime * 60;
    $endTime = date('H:i:s', $time); // time() returns a time in seconds already
```

Dalej w pliku nadpisania, w wierszu 36, dodano kilka kolejnych wierszy,
aby wyświetlić żądany komunikat:

```html
<p class="text-center">
Your session will expire at <br><?php echo $endTime; ?>
</p>
```

Zapisz i ponownie załaduj stronę witryny zawierającą formularz wylogowania.

![karta nadpisań dostosowywania szablonu Cassiopeia](../../../en/images/templates/template-overrides/04-cassiopeia-customisation-logout-override-result.png)

Po każdym ponownym załadowaniu strony powinno być widać zmianę formularza
wylogowania. Ale co zrobić, jeśli zmienisz zdanie? Albo jeśli chcesz mieć
różne opcje dla różnych grup użytkowników? Witaj w układach — tematowi
temu poświęcony jest osobny artykuł.

## Inne nadpisania

Karta Utwórz nadpisania formularza Szablony: Dostosuj (Cassiopeia) służy
do tworzenia dowolnych elementów danych wyjściowych Joomla, dla których
możliwe jest utworzenie nadpisań. Nazwy folderów nadpisań najczęściej
zaczynają się od com\_, mod\_ lub plg\_. Należy pamiętać, że druga część
nazwy folderu nadpisania dodatku oznacza grupę dodatków. Oto przykładowy
wybór folderów nadpisań:

![karta nadpisań dostosowywania szablonu Cassiopeia](../../../en/images/templates/template-overrides/05-templates-customise-example-override-folder.png)

## Nadpisywanie układów

Małe pliki układów są często używane dla poszczególnych elementów
stron Joomla!. Przycisk „Czytaj więcej” artykułu, obraz wprowadzenia i
pełny obraz są przykładami elementów generowanych przez własne pliki
układów. Te mikroukłady znajdują się w folderze /layouts. Na przykład
w widoku kategorii typu Blog plik blog_item.php zawiera kod
umieszczający tytuł artykułu, obraz wprowadzenia, tekst wprowadzenia,
a także różne inne istotne części strony. Odbywa się to za pomocą
wywołania LayoutHelper, do którego jako parametr przekazywany jest
układ, który ma zostać użyty. Oto przykład wywołania wstawiającego
tytuł artykułu w układzie blog:

```php
<?php echo LayoutHelper::render('joomla.content.blog_style_default_item_title', $this->item); ?>
```

Lokalizację pliku dla tego konkretnego elementu można znaleźć,
zastępując kropki symbolami ukośnika, dodając na początku /layouts/ i
na końcu .php:

```php
    JOOMLAROOT/layouts/joomla/content/blog_style_default_item_title.php
```

Po utworzeniu pliku nadpisania znajduje się on w:

```php
    JOOMLAROOT/templates/cassiopeia/html/layouts/joomla/content/blog_style_default_item_title.php
```

## Dalsze informacje

- Podstawy szablonów
- Foldery i pliki szablonu Cassiopeia
- Dostosowywanie szablonu Cassiopeia
- Nadpisywanie szablonów
- Układy szablonów
- Uproszczony szablon Cassiopeia — studium przypadku — prosty szablon oparty 
  na Cassiopeia

*Przetłumaczone przez openai.com*