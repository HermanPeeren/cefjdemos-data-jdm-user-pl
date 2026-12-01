<!--
{
    "source": "https://docs.joomla.org/J4.x:Home_Page_in_Different_Style",
    "title": "Strona g\u0142\u00f3wna w innym stylu",
    "description": " ",
    "author": ""
}
-->

## Strona główna witryny

Stronę główną witryny można wybrać z dowolnego typu elementu menu, wybierając
szarą ikonę w kolumnie Strona główna na dowolnej liście elementów menu. Spróbuj
wprowadzić zmianę! Wyświetl zmianę w witrynie w osobnej karcie lub
oknie przeglądarki. Możesz łatwo przywrócić poprzednie ustawienia. Jeśli chcesz
mieć wyróżniającą się stronę główną, możesz wybrać typ elementu menu Pojedynczy
artykuł, typ elementu menu Blog kategorii, typ elementu menu Wyróżnione artykuły
lub coś innego.

Załóżmy, że chcesz nadać stronie głównej charakterystyczny wygląd,
nieco inny od wszystkich pozostałych stron witryny. Dostępnych jest wiele
różnych metod dostosowywania wyglądu strony głównej:

- Za pomocą modułów przypisanych wyłącznie do strony głównej.
- Za pomocą niestandardowych stylów.
- Za pomocą nadpisania lub układu szablonu.
- Za pomocą osobnego szablonu lub szablonu potomnego używanego wyłącznie dla
  elementu menu strony głównej.
- Więcej...?

## Przykład: dane przykładowe Cassiopeia

Dane przykładowe Cassiopeia tworzą stronę główną za pomocą typu elementu menu
**Wyróżnione artykuły**. Jest ona ułożona w sposób przedstawiony na
poniższym zrzucie ekranu (wprowadzono kilka drobnych zmian w poszczególnych
artykułach, aby zrzut ekranu wyglądał lepiej).

![strona główna korzystająca z Cassiopei i danych przykładowych](../../../en/images/template-tips/home-page-in-different-style/01-templates-home-page-style-cassiopeia-sample-data.png)

Tak osiągnięto ten układ:

### Moduł obrazu

Duży obraz pod paskiem menu znajduje się w niestandardowym module o nazwie Obraz,
przypisanym do pozycji banner w szablonie Cassiopeia

![niestandardowy moduł używany w stylu danych przykładowych](../../../en/images/template-tips/home-page-in-different-style/02-templates-home-page-style-custom-module-image.png)

Na karcie Przypisanie do menu moduł jest przypisany wyłącznie do strony głównej:

![karta przypisania niestandardowego modułu do menu](../../../en/images/template-tips/home-page-in-different-style/03-templates-home-page-style-custom-module-menu-assignment.png)

Obraz tła jest wybierany na karcie Opcje formularza edycji modułu
Niestandardowy.

Na karcie Zaawansowane w polu Układ wybrano element `banner`. Układ
banner jest układem szablonu:

### Układ szablonu

Domyślny układ modułu w
`siteroot/modules/mod_custom/tmpl/default.php` nie wyświetla modułu
w żądany sposób. Alternatywny układ znajduje się w
`siteroot/templates/cassiopeia/html/mod_custom/banner.php`. Ponieważ plik `banner.php`
nie jest obecny w kodzie niestandardowego modułu, działa jako układ, który
można wybrać, a nie jako nadpisanie używane zawsze. W module Obraz można wybrać
układ domyślny, zapisać i ponownie załadować witrynę, aby zobaczyć różnicę.
Przełącz z powrotem na układ banner i ponownie zapisz, aby
przywrócić normalne działanie.

Istnieją osobne artykuły dotyczące nadpisań i układów.

### Moduł Aktualności

Pod dużym obrazem znajdują się trzy małe pola, każde z obrazem i
tekstem poniżej. Są one tworzone za pomocą modułu Artykuły — Aktualności
w pozycji top-a szablonu. Moduł jest ustawiony na wyświetlanie 3 elementów. Jego
przypisanie do menu obejmuje wyłącznie stronę główną. Na karcie Zaawansowane
dla pola Układ ustawiono wartość poziomy, a dla pola Styl modułu wartość
noCard.

![moduł aktualności](../../../en/images/template-tips/home-page-in-different-style/04-templates-home-page-style-newsflash-module-image.png)

Na tym kończy się wyjaśnienie, jak utworzono stronę główną z danych
przykładowych Cassiopei.

## Więcej opcji

Możesz zechcieć zrobić jeszcze więcej. Inny schemat kolorów dla strony
głównej, znak wodny lub niestandardowy układ. Oto kilka pomysłów:

### Wyświetlanie strony

W formularzu Element menu: Edytuj dla menu strony głównej wybierz kartę
Wyświetlanie strony. Pole Klasa strony jest zwykle puste. Wszystko, co
zostanie tu wpisane, stanie się dodatkową klasą w

elemencie strony. Na przykład wpisanie `fancyhome` spowoduje następujący
wynik na stronie głównej dla tej jednej strony:
```html
<body class="site com_content wrapper-static view-featured no-layout no-task itemid-101 fancyhome has-sidebar-right">
```

Następnie możesz utworzyć plik user.css za pomocą **System **→** Szablony
witryny **→** Szczegóły i pliki Cassiopei**. Wybierz przycisk `Nowy plik`
i utwórz plik user.css w folderze css. Następnie wprowadź style w formularzu
edycji user.css. Przykład:
```css
    .fancyhome {
      background-color: #f8fff8;
    }
```

Nada to stronie głównej jasnozielone tło. Użyj
\#f8f8ff; aby uzyskać jasnoniebieskie tło lub \#ffffee, aby uzyskać
jasnożółte tło. Za pomocą stylu fancyhome możesz zrobić wiele innych rzeczy,
ale potrzebujesz dobrej znajomości CSS.

### Alternatywne szablony strony głównej

Możesz zainstalować alternatywne szablony witryny, uzyskane od dostawców
szablonów zewnętrznych. Możesz także tworzyć szablony potomne, które działają
w podobny sposób. W obu przypadkach możesz wybrać, który szablon ma być
domyślny dla wszystkich stron, a który ma być używany wyłącznie dla strony
głównej.

- W menu administratora wybierz **System → Style szablonów witryny**.
- Wybierz szablon, którego chcesz użyć dla strony głównej. Musi to być jeden
  z szablonów, które nie są wybrane jako szablon domyślny.
- Na karcie Przypisanie do menu wybierz wyłącznie element menu strony głównej.
  Wszystko, co nie zostanie tutaj wybrane, będzie nadal korzystać z szablonu
  domyślnego.
- Możesz wybrać niektóre opcje na karcie Zaawansowane, ale różnią się one
  w zależności od szablonu i nie są tutaj omawiane.

Istnieją inne artykuły dotyczące dostosowywania Cassiopei.

*Przetłumaczone przez openai.com*