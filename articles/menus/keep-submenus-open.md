<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "Pozostawianie podmenu otwartych",
    "description": " ",
    "author": ""
}
-->

Moduł menu może służyć do wyświetlania menu poziomego (zwykle u góry strony) lub menu pionowego (zwykle na pasku bocznym, po lewej lub prawej stronie). W menu poziomym (u góry) nie jest pożądane pozostawianie podmenu otwartego. Dlatego domyślnym zachowaniem modułu menu jest zamykanie podmenu podczas ładowania strony.

## Zachowanie przełącznika *otwarte*

Jednak w menu pionowym (na pasku bocznym) często pożądane jest pozostawienie otwartego podmenu, gdy zawiera ono aktywny element menu. W Joomla 6.0 wprowadzono nową klasę CSS `nav-active-open`, która umożliwia kontrolowanie, czy podmenu aktywnego elementu menu ma być automatycznie otwierane podczas ładowania strony. Ustawienie tej klasy umożliwia teraz osiągnięcie tego efektu. Klasę ustawia się w module za pomocą zaplecza administracyjnego.

![ustawienie klasy menu w zapleczu administracyjnym nav-active-open dla przełącznika pozostającego otwartym dla aktywnego menu](../../../pl/images/menus/keep-submenus-open/01-menu-class-setting.png)

## Jak utworzyć menu na pasku bocznym bez przełącznika rozwijania

Jeśli chcesz pozostawić wszystkie podmenu otwarte, nie potrzebujesz przełącznika rozwijania. Zamiast tego użyj [nadpisania szablonu](jdocmanual?article=user/templates/template-overrides).

Tak tworzy się to konkretne nadpisanie szablonu:

1. Zacznij od wybrania w menu administratora pozycji System → Szablony → Szablony witryny, a następnie wybierz pozycję Szczegóły i pliki Cassiopeia. Otworzy się formularz Szablony: Dostosuj (Cassiopeia).

2. Przejdź do karty Utwórz nadpisania i wybierz mod_menu:

![wybór nadpisania szablonu modułu menu](../../../pl/images/menus/keep-submenus-open/02-create-override-select-mod-menu.png)

Spowoduje to skopiowanie wszystkich plików układu menu z modułu menu do nadpisania. Następnie powrócisz do karty Edytor.

3. Na karcie Edytor rozwiń pozycje w sekcji HTML → mod_menu.  Znajdziesz tam plik `default.php`. Otwórz plik i skopiuj jego zawartość w bezpieczne miejsce. Zamknij plik.

4. Utwórz nowy plik w folderze html → mod_menu. Jego nazwa nie może zawierać podkreślenia. W tym przykładzie nowy plik nosi nazwę `treedefault.php`. Dzięki temu możesz wybrać domyślny układ menu lub ten alternatywny układ menu w dowolnym module menu. Na poniższej liście plików nadpisania oryginał jest zaznaczony na czerwono, a nowa alternatywa na zielono.

![karta edycji nadpisania mod_menu — otwarty plik default.php](../../../pl/images/menus/keep-submenus-open/03-edit-mod-menu.png)

4. Edytuj nowy plik układu. Poniższe kroki są wymienione w odwrotnej kolejności, aby zachować numery wierszy podczas procesu edycji:

Zmień wiersz 104 tak, aby zawierał następującą treść:

```
        echo '<ul class="list-unstyled ps-3" aria-hidden="false">';
```

Dzięki temu menu pozostanie otwarte, a podmenu zostanie wcięte.

Zastąp wiersze 98–101 poleceniem `break`

```php
                    echo '<button class="mod-menu__toggle-sub" aria-expanded="false">' .
                 break;
                    '<span class="icon-chevron-down" aria-hidden="true"></span>' .
                    '<span class="visually-hidden">' . Text::sprintf('MOD_MENU_TOGGLE_SUBMENU_LABEL', $item->title) . '</span>' .
                    '</button>';
```

Usuń wiersze 93–94

```php
                    echo '<span class="icon-chevron-down" aria-hidden="true">' .
                        '</span></button>';
```

Usuń wiersze 66–71

```php
    // The next item is deeper - add toggle only here it is a heading or separator
    if ($item->deeper && (int) $item->level === $startLevel && in_array($item->type, ['separator', 'heading'])) {
        // Add a toggle button.
        echo '<button class="mod-menu__toggle-sub" aria-expanded="false">';
    }
```

Usuń wiersze 15–20

```php
/** @var Joomla\CMS\WebAsset\WebAssetManager $wa */
$wa = $app->getDocument()->getWebAssetManager();
$wa->getRegistry()->addExtensionRegistryFile('mod_menu');
$wa->usePreset('mod_menu.menu');
```

Oto kompletny plik nadpisania `treedefault.php`:

```
<?php

/**
 * @package     Joomla.Site
 * @subpackage  mod_menu
 *
 * @copyright   (C) 2009 Open Source Matters, Inc. <https://www.joomla.org>
 * @license     GNU General Public License version 2 or later; see LICENSE.txt
 */

defined('_JEXEC') or die;

use Joomla\CMS\Helper\ModuleHelper;
use Joomla\CMS\Language\Text;

$tagId      = $params->get('tag_id', '') ?: 'mod-menu' . $module->id;
$id         = ' id="' . htmlspecialchars($tagId, ENT_QUOTES, 'UTF-8') . '"';
$startLevel = (int) $params->get('startLevel', 1);

// The menu class is deprecated. Use mod-menu instead
?>
<ul<?php echo $id; ?> class="mod-menu mod-list nav <?php echo $class_sfx; ?>">
<?php foreach ($list as $i => &$item) {
    $itemParams = $item->getParams();
    $class      = 'nav-item item-' . $item->id;

    if ($item->id == $default_id) {
        $class .= ' default';
    }

    if ($item->id == $active_id || ($item->type === 'alias' && $itemParams->get('aliasoptions') == $active_id)) {
        $class .= ' current';
    }

    if (in_array($item->id, $path)) {
        $class .= ' active';
    } elseif ($item->type === 'alias') {
        $aliasToId = $itemParams->get('aliasoptions');

        if (count($path) > 0 && $aliasToId == $path[count($path) - 1]) {
            $class .= ' active';
        } elseif (in_array($aliasToId, $path)) {
            $class .= ' alias-parent-active';
        }
    }

    if ($item->type === 'separator') {
        $class .= ' divider';
    }

    if ($item->deeper) {
        $class .= ' deeper';
    }

    if ($item->parent) {
        $class .= ' parent';
    }

    echo '<li class="' . $class . '">';

    switch ($item->type) :
        case 'separator':
        case 'component':
        case 'heading':
            require ModuleHelper::getLayoutPath('mod_menu', 'default_' . $item->type);
            break;
        default:
            require ModuleHelper::getLayoutPath('mod_menu', 'default_url');
            break;
    endswitch;

    // The next item is deeper.
    if ($item->deeper) {
        // Check type - add only on first level
        // @todo aria-label - set in menu item ???
        if ((int) $item->level === $startLevel) {
            switch ($item->type) {
                case 'heading':
                case 'separator':
                    break;

                default:
                    break;
            }
        }
        echo '<ul class="list-unstyled ps-3" aria-hidden="false">';
    } elseif ($item->shallower) {
        // The next item is shallower.
        echo '</li>';
        echo str_repeat('</ul></li>', $item->level_diff);
    } else {
        // The next item is on the same level.
        echo '</li>';
    }
}
?></ul>
```

## Wynik

Wynikiem jest zwykła lista, bez funkcji przełącznika dla modułu menu na pasku bocznym, pokazana tutaj po lewej stronie:

![wynik z nadpisaniem szablonu — zwykła lista bez przycisków przełącznika i ich funkcjonalności](../../../pl/images/menus/keep-submenus-open/05-site-result.png)

*Przetłumaczone przez openai.com*

