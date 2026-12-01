<!--
{
    "source": "https://docs.joomla.org/J4.x:Joomla_Standard_Font_Awesome_Fonts",
    "title": "Czcionki ikon Font Awesome",
    "description": " ",
    "author": ""
}
-->

## Ikony w standardowych szablonach

Standardowe szablony, Cassiopeia (witryna) i Atum (zaplecze), oferują zestaw bezpłatnych ikon z Font Awesome.
Z powodów historycznych mamy dwie różne klasy CSS umożliwiające dostęp do ikon. Ponadto klasa *prefiksu* Font Awesome różni się w przypadku standardowych ikon ***Joomla*** i ikon ***Brand***.

## Jak używać ikon

### Standardowe ikony Font Awesome

Ikon Font Awesome można używać w kodzie HTML w dowolnej z następujących form:

```html
    <i class="fa fa-!name!"></i>
    <i class="fa fa-!name! large-icon"></i>
    <i class="fa fa-!name!" style="font-size: 48px;"></i>

    <span class="fa fa-!name! large-icon"></span>
```

Element `<i>` zawierający klasy jest preferowany zamiast elementu `<span>`!

Zastąp `!name!` jedną z nazw ikon z listy **FA Icons - Joomla**. Jeśli nie określono klasy rozmiaru czcionki ani stylu, czcionka ikon będzie miała taki sam rozmiar jak jej kontener (akapit, lista, nagłówek, ...)

Rzeczywistej klasie `fa-!name!` towarzyszy klasa prefiksu. Klasa prefiksu `fa` jest skrótem od `fas`, który z kolei jest skrótem od `fa-solid`; zamiast niej można użyć tej ostatniej.

### Ikony marek Font Awesome

Ikony marek Font Awesome różnią się od standardowych ikon pierwszą częścią nazwy klasy, która ma postać `fab`, a nie `fa`. 

```html
    <i style="font-size: 48px;" class="fab fa-!name!"></i>

    <span class="fab fa-!name! large-icon"></span>
```

Zastąp `!name!` jedną z nazw ikon z listy **FA Icons - Brands**.

Część prefiksu to „fab”, co jest skrótem od „fa-brands”; zamiast niej można użyć tej ostatniej.

### Zamienniki ikon IcoMoon w Font Awesome

Ikony z J3! (IcoMoon) zostały zastąpione mniejszym podzbiorem ikon Font Awesome. Można ich używać w następujących formach:

```html
    <i style="font-size: 48px;" class="icon-!name!"></i>

    <span class="icon-!name! large-icon"></span>
```

Zastąp `!name!` jedną z nazw ikon z listy **FA Icons - IcoMoon**.

Częścią prefiksu jest `icon-` (przykłady: `icon-calendar`, `icon-file`). Każda z poniższych form wyświetli ikonę Joomla!:

```html
    <span class="icon-joomla large-icon"></span>

    <span class="icon-joomla" style="font-size:24px;"> </span>
```

## Rozmiar czcionki

Ponieważ ikony są czcionkami, ich rozmiar można kontrolować za pomocą dodanej instrukcji `class` lub `style`. Klasę należy zdefiniować w pliku arkusza stylów .css lub .less.

## Źródła CSS

W Joomla pliki CSS można znaleźć w następujących ścieżkach:

Szablon Atum:

```
    media\templates\administrator\atum\css\vendor\fontawesome-free\fontawesome.css
```

Szablon Cassiopeia:

```
    media/system/css/joomla-fontawesome.css

    media/system/scss/joomla-fontawesome.scss 
```

## Dostępne ikony w Joomla!

Font Awesome Free 6.7.2

Zapoznaj się z oddzielnymi listami:

- Standardowe ikony Joomla w Font Awesome
- Ikony marek Font Awesome
- Ikony zastępujące ikony IcoMoon w Font Awesome
*Przetłumaczone przez openai.com*