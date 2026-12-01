<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Przyk\u0142ad nadpisania szablonu",
    "description": " ",
    "author": ""
}
-->

## Automatyczne wyświetlanie pól

Każde z dostępnych pól ma opcję oznaczoną jako *Automatyczne wyświetlanie*,
którą można ustawić na jedną z następujących wartości:

* Po tytule
* Przed wyświetlaną treścią
* Po wyświetlanej treści
* Nie wyświetlaj automatycznie

Jeśli wybrana zostanie ostatnia z tych opcji, pole nie będzie wyświetlane, chyba że
utworzysz nadpisanie szablonu, które samodzielnie obsłuży jego wyświetlanie. Możesz też dodać
`{field ID}` w artykule, aby umieścić pole w dowolnym miejscu. Musisz jednak
pamiętać o zrobieniu tego w każdym artykule.

Ten przykład pokazuje, jak utworzyć nadpisanie szablonu dla kontaktu. Opisane
metody mają również zastosowanie do komponentów Treść i Użytkownik.

## Tworzenie nadpisania szablonu

W menu administratora:

* Wybierz **System / Szablony witryny / Cassiopeia — szczegóły i pliki**
* Wybierz kartę **Utwórz nadpisania**.
* Wybierz **com_contact** z panelu *Komponenty*
* Wybierz **Kontakt** z listy dostępnych widoków. Jest to układ dla
pojedynczego kontaktu.

W panelu **Edytor**:
* Wybierz **html / com_contact / contact / default.php**, czyli plik
określający ogólny układ strony pojedynczego kontaktu.
* Przewiń ten plik w dół i zwróć uwagę na serię bloków `<php if (...) : ?>`.
Każdy z nich wyświetli lub ukryje sekcję tekstu w zależności od ustawień kontaktu.
* Zwróć uwagę na wiersze zawierające
```
    <?php echo $this->item->event->afterDisplayTitle; ?> (line 73)
    <?php echo $this->item->event->beforeDisplayContent; ?> (line 98)
    <?php echo $this->item->event->afterDisplayContent; ?> (line 189)
```

Jedna z tych zmiennych lub żadna z nich jest wypełniana w zależności od wartości
pola Automatyczne wyświetlanie.

## Używanie pól w nadpisaniu

Wszystkie pola odpowiadające bieżącemu elementowi są dostępne za pośrednictwem właściwości
`$this->item->jcfields`, która jest tablicą zawierającą następujące
dane dla każdego pola (ten przykład dotyczy pola Edytor):

```php
    Array
    (
        [4] => stdClass Object
            (
                [id] => 4
                [title] => article-editor
                [name] => article-editor
                [checked_out] => 0
                [checked_out_time] => 0000-00-00 00:00:00
                [note] =>
                [state] => 1
                [access] => 1
                [created_time] => 2017-04-07 12:08:59
                [created_user_id] => 856
                [ordering] => 0
                [language] => *
                [fieldparams] => Joomla\Registry\Registry Object
                    (
                        [data:protected] => stdClass Object
                            (
                                [buttons] =>
                                [width] =>
                                [height] =>
                                [filter] =>
                            )

                        [initialized:protected] => 1
                        [separator] => .
                    )

                [params] => Joomla\Registry\Registry Object
                    (
                        [data:protected] => stdClass Object
                            (
                                [hint] =>
                                [render_class] =>
                                [class] =>
                                [showlabel] => 1
                                [disabled] => 0
                                [readonly] => 0
                                [show_on] =>
                                [display] => 2
                            )

                        [initialized:protected] => 1
                        [separator] => .
                    )

                [type] => editor
                [default_value] =>
                [context] => com_content.article
                [group_id] => 0
                [label] => article-editor
                [description] =>
                [required] => 0
                [language_title] =>
                [language_image] =>
                [editor] =>
                [access_level] => Public
                [author_name] => Super User
                [group_title] =>
                [group_access] =>
                [group_state] =>
                [value] => Bar
                [rawvalue] => Bar
            )
    )
```

## Renderowanie pola

Do renderowania każdego pola służy funkcja `FieldsHelper::render()`. Najpierw dodaj instrukcję
`use Joomla\Component\Fields\Administrator\Helper\FieldsHelper;` do
listy instrukcji `use` na początku pliku nadpisania:

```php
defined('_JEXEC') or die;

use Joomla\CMS\Helper\ContentHelper;
use Joomla\CMS\HTML\HTMLHelper;
use Joomla\CMS\Language\Text;
use Joomla\CMS\Layout\FileLayout;
use Joomla\CMS\Layout\LayoutHelper;
use Joomla\CMS\Plugin\PluginHelper;
use Joomla\CMS\Router\Route;
use Joomla\Component\Contact\Site\Helper\RouteHelper;
use Joomla\Component\Fields\Administrator\Helper\FieldsHelper;
```

Następnie, w dowolnym miejscu szablonu, w którym chcesz umieścić pola, użyj
następującego kodu:
```php
<?php foreach ($this->item->jcfields as $field) : ?>
    <?php echo FieldsHelper::render($field->context, 'field.render', array('field' => $field)); ?><br>
<?php endforeach ?>
```

W przypadku surowego nadpisania, które nie tłumaczy etykiety, użyj:
```php
<?php foreach ($this->item->jcfields as $field) : ?>
    <?php echo $field->label . ':' . $field->value; ?><br>
<?php endforeach ?>
```

## Ładowanie poszczególnych pól

Aby dodać poszczególne pola do treści, zacznij od wybrania
konkretnych nazw dla pól niestandardowych za pomocą pola **Nazwa**,
które będzie używane do bezpośredniego odwoływania się do pola w kodzie nadpisania. W
karcie `Opcje` wybierz **Nie** w polu
`Automatyczne wyświetlanie`, aby zapobiec automatycznemu wyświetlaniu pola w którejkolwiek ze standardowych
pozycji.

Następnie, aby włączyć bezpośredni dostęp do pól niestandardowych po nazwie w nadpisaniu,
umieść poniższy kod na początku pliku. Należy to zrobić
w każdym pliku PHP nadpisania, w którym chcesz umieścić poszczególne pola niestandardowe.

```php
<?php foreach($this->item->jcfields as $jcfield) {
    $this->item->jcFields[$jcfield->name] = $jcfield;
} ?>
```

Na koniec należy dodać kod umieszczający pole w miejscu, w którym ma
zostać wyświetlona etykieta lub wartość pola.

Aby dodać **etykietę** pola do nadpisania, wstaw poniższy kod,
zastępując `name-of-field` nazwą pola.

```php
<?php echo $this->item->jcFields['name-of-field']->label; ?>:&nbsp;
```

Aby dodać **wartość** pola do nadpisania, wstaw poniższy kod,
zastępując `name-of-field` nazwą pola.

```php
<?php echo $this->item->jcFields['name-of-field']->rawvalue; ?>
```

Możesz dodać ten kod w dowolnej części nadpisania. Przykłady: treść
elementu div, wartość src w znaczniku `img`, wewnątrz atrybutu klasy CSS
itp.

*Przetłumaczone przez openai.com*