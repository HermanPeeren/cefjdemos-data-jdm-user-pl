<!--
{
    "source": "https://docs.joomla.org/category-list-override.md",
    "title": "Nadpisanie listy kategorii",
    "description": "Dowiedz si\u0119, jak utworzy\u0107 nadpisanie szablonu, aby ulepszy\u0107 uk\u0142ad listy kontakt\u00f3w w kategorii ",
    "author": ""
}
-->

## Lista kontaktów w kategorii

Domyślny układ kontaktów w kategorii jest kontrolowany przez szablon w kodzie
komponentu com_contacts. Domyślny układ wygląda tak:

![komisja kulturalna korzystająca z domyślnego układu i stylu](../../../en/images/contacts/category-list-override/01-contacts-culture-committee.png)

Może to kwestia osobistych preferencji, ale moim zdaniem domyślny układ kontaktów nie jest całkiem
zadowalający. Moje zastrzeżenia:

* Oryginalne obrazy portretowe miały szerokość 500 pikseli i były zdecydowanie zbyt dominujące.
* Nazwa kontaktu nie jest dostatecznie wyróżniona.
* Lista punktowana danych osobowych nie ma nagłówka i wygląda na odizolowaną.
* Rola danej osoby nie ma nagłówka.
* Brakuje pól adresu i kodu pocztowego.
* Dane lokalizacyjne są niekompletne.
* Dane każdego kontaktu są rozmieszczone w tabeli i dość ciasno upakowane na wąskich ekranach.

Jak więc dostosować to do własnych upodobań? Moim rozwiązaniem jest utworzenie nadpisania szablonu
i dodanie niestandardowych stylów. Oto rezultat:

![komisja biznesowa korzystająca z nadpisania szablonu i niestandardowych stylów](../../../en/images/contacts/category-list-override/02-contacts-business-committee.png)

## Nadpisanie układu szablonu

Folder com_contact/tmpl/category zawiera trzy pliki PHP: default.php,
default_children.php i default_items.php. Ostatni plik na tej liście zawiera
układ tabeli dla listy.

Pliki nadpisania są tworzone za pomocą opcji System / Site Templates / Cassiopeia
Details and Files / Create Overrides. Wybierz com_contact, a następnie category.
Folder html będzie wtedy zawierać com_contact/category z trzema wspomnianymi
powyżej plikami szablonu. 

### Zmień plik default.php na mydefault.php

Plik `default.php` zawiera wiersz określający, którego układu użyć dla
każdego pojedynczego rekordu. Wybierz ten plik do edycji i **zmień jego nazwę**
na `mydefault.php` (lub użyj dowolnego prefiksu zamiast `my`). Nie używaj
podkreślenia w nazwie pliku!

Gdy później przejdziesz do formularza Kontakty / Kategoria / Edycja, pole
Układ na karcie Opcje pozwoli Ci wybrać między układem komponentu a układem
nadpisania. Wygląda to tak:

```
---From Global Options---
  Use Global
---From Component---
  Default
---From cassiopeia Template---
  mydefault

```

### Edytuj plik mydefault.php

Wiersz 20 pliku `mydefault.php` zawiera `$this->subtemplatename = 'items';`.
Zmień `items` na `myitems`, aby wiersze od 18 do 23 wyglądały następująco:

```html
<div class="com-contact-category">
    <?php
        $this->subtemplatename = 'myitems';
        echo LayoutHelper::render('joomla.content.category_default', $this);
    ?>
</div>
```

### Zmień plik default_items.php na mydefault_myitems.php

Plik `default_items.php` zawiera układ każdego kontaktu. Należy zmienić jego
nazwę, aby zachować możliwość korzystania z oryginalnego układu. Pierwsza
część nazwy nie ma znaczenia. To część `myitems`, do której odwołuje się plik
`mydefault.php`, jest używana dla układu.

### Edytuj plik mydefault_myitems.php

Sekcja `<table>...</table>` tego pliku obejmuje wiersze od 85 do 204. W ramach
nadpisania układu zastąpiłem znaczniki tabeli następującymi znacznikami siatki
Bootstrap. Na wąskich ekranach trzy kolumny są ułożone jedna pod drugą. Na
ekranach szerszych niż 768 pikseli kolumny są ułożone obok siebie. Zmienione
znaczniki przeniosły pola niestandardowe pod nazwę kontaktu.

```
<div class="container-fluid text-center border border-2">
<?php $nrows = 0; foreach ($this->items as $i => $item) : ?>
    <?php if ($item->published !== 1 ||
        (!empty($item->publish_up) && strtotime($item->publish_up) > strtotime(Factory::getDate())) ||
        (!empty($item->publish_down) && strtotime($item->publish_down) < strtotime(Factory::getDate()))) { continue; } ?>
        <div class="row cat-list-row<?php echo $nrows % 2; $nrows += 1; ?> align-items-center">
            <div class="col-12 col-md-3">
                <?php if ($this->params->get('show_image_heading')) : ?>
                    <?php if ($item->image) : ?>
                        <?php echo LayoutHelper::render(
                            'joomla.html.image',
                            [
                                'src'   => $item->image,
                                'alt'   => 'official image of ' . $item->name,
                                'class' => 'contact-thumbnail img-thumbnail',
                            ]
                        ); ?>
                    <?php endif; ?>
                <?php endif; ?>
            </div>
            <div class="col-12 col-md-3">
                <div class="parliament-committee-fields">
                <a href="<?php echo Route::_(RouteHelper::getContactRoute($item->slug, $item->catid, $item->language)); ?>">
                    <span class="fs-2"><?php echo $this->escape($item->name); ?></span>
                </a>
                    <?php echo $item->event->beforeDisplayContent; ?>
                </div>
            </div>
            <div class="col-12 col-md-6 text-start">
                <?php if ($this->params->get('show_position_headings') && !empty($item->con_position)) : ?>
                    <strong><?php echo Text::_('COM_CONTACT_FIELD_INFORMATION_POSITION_LABEL'); ?></strong><br>
                    <?php echo $item->con_position; ?><br>
                <?php endif; ?>
                <?php if ($this->params->get('show_suburb_headings')) : ?>
                    <?php $location = []; ?>
                    <?php if (!empty($item->address)) : ?>
                        <?php $location[] = $item->address; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->suburb)) : ?>
                        <?php $location[] = $item->suburb; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->state)) : ?>
                        <?php $location[] = $item->state; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->postcode)) : ?>
                        <?php $location[] = $item->postcode; ?>
                    <?php endif; ?>
                        <strong><?php echo Text::_('COM_CONTACT_FIELD_INFORMATION_ADDRESS_LABEL'); ?></strong><br>
                    <?php echo implode("<br>\n", $location); ?><br>
                <?php endif; ?>
                <?php if (!empty($item->misc)) : ?>
                    <?php echo $item->misc; ?>
                <?php endif; ?>
            </div>
        </div>
    <?php endforeach; ?>
</div>
```

## Stylowanie

Klasy stylów Bootstrap można zdefiniować w pliku `mydefault_myitems.php`.
Na przykład `<span class="fs-2">...</span>` służy do zwiększenia rozmiaru czcionki
nazwy kontaktu. Inne style można dodać w pliku `user.css`, na przykład
dostosowanie list punktowanych wyświetlanych wyłącznie w obrębie tagu, który
ma klasę `contactList`.

Oto style wprowadzone w pliku user.css w celu uzyskania układu
komisji biznesowej przedstawionego powyżej.

```
.contact-thumbnail {
  max-width: 200px;
  margin-right: 1rem;
}
a:has(.contact-thumbnail) {
  font-weight: 700;
  font-size: larger;
}
#contactList ul {
  list-style-type: none;
  padding-left: 0;
}
.cat-list-row0 {
  background-color: #efefef;
}
.cat-list-row0:hover, .cat-list-row1:hover  {
  background-color: #ddd;
}
div.parliament-committee-fields {
  text-align: left;
  margin-top: 1rem;
}
div.parliament-committee-fields ul.fields-container {
  list-style-type: none;
  padding-left: 0;
}
div.parliament-committee-fields ul.fields-container span.field-label {
  font-weight: 700;
}
```

*Przetłumaczone przez openai.com*