<!--
{
    "source": "https://docs.joomla.org/J4.x:Template_Basics",
    "title": "Podstawy szablon\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

W Joomla! szablon to zbiór plików, które wspólnie definiują wygląd
witryny. Joomla 4 udostępnia dwa szablony: Atum to szablon
administracyjny używany do zarządzania witryną, a Cassiopeia to
szablon witryny używany przez jej odwiedzających. Dostępnych jest wiele
innych szablonów witryn oferowanych przez niezależnych dostawców —
bezpłatnie lub za niewielką opłatą. Istnieje wręcz cała branża zajmująca
się dostarczaniem specjalistycznych szablonów witryn.

Typowy szablon witryny zawiera pliki PHP służące do rozmieszczania treści
oraz pliki CSS służące do stylizowania treści. Często występują także
dodatkowe pliki, takie jak obrazy używane w układzie oraz pliki
JavaScript wykorzystywane do obsługi elementów witryny, takich jak
łącza i przyciski. Poniższy zrzut ekranu przedstawia foldery i pliki
szablonu Cassiopeia w nowej instalacji Joomla 4:

![szablony dostosowują stronę cassiopeia](../../../en/images/templates/template-basics/01-templates-customise-cassiopeia.png)

Zwróć uwagę, że pliki PHP znajdują się w folderze witryny
/templates, a pliki multimedialne w folderze witryny /media.

## Pozycje szablonu

Szablon witryny definiuje pozycje głównej treści, na przykład
pojedynczego artykułu lub układu bloga z wyróżnionymi artykułami, a także
wszelkich modułów wyświetlanych nad główną treścią, pod nią, po jej
lewej lub prawej stronie. Poniższa ilustracja przedstawia pozycje
dostępne w szablonie Cassiopeia:

![diagram pozycji szablonu](../../../en/images/templates/template-basics/02-cassiopeia-template-positions.png)

Pozycje szablonu można także wyświetlić w dowolnym szablonie, ustawiając
opcję Podgląd pozycji modułów na Włączone w formularzu Szablon:
Opcje, a następnie dodając ?tp=1 do adresu URL. Jeśli adres URL zawiera
już ciąg zapytania, należy zamiast tego dodać &tp=1.

## Stylizacja użytkownika

Cassiopeia oferuje kilka opcji, które można zmienić, aby wpłynąć na
wygląd witryny (istnieje osobny artykuł na temat dostosowywania
Cassiopei). Mogą one nie wystarczyć do realizacji Twoich potrzeb. Możesz
wprowadzić własne zmiany wyglądu za pomocą arkusza stylów user.css.
Musisz utworzyć go samodzielnie w formularzu Szablony:Dostosuj. Wybierz
pozycję Nowy plik i wprowadź nazwę pliku: user, wybierz typ pliku: .css,
a następnie wybierz css z listy folderów. Potem wybierz nowo utworzony
plik user.css w formularzu Edycja i wprowadź style, na przykład aby
ustawić ciemnozielony kolor nagłówków:
```css
    h1, h2, h3, h4, h5, h6 {
      color: darkgreen;
    }
```

## Nadpisywanie szablonów

Oprócz ogólnego układu definiowanego przez szablon witryny każdy
komponent lub moduł ma własny szablon określający jego wygląd w ramach
ogólnego układu. Takie szablony znajdują się w folderze tmpl wewnątrz
komponentu lub modułu. Niektóre dodatki również mają szablony. Istnieją
także układy, które można wywołać z dowolnego typu rozszerzenia.

Czasami jeden z tych szablonów *rozszerzenia* nie odpowiada Twoim
upodobaniom. W takim przypadku możesz utworzyć nadpisanie szablonu. Jest
to kopia kodu używanego do generowania układu rozszerzenia, którą można
zmienić zgodnie z własnymi potrzebami. Poniższy zrzut ekranu przedstawia
formularz Szablon: Dostosuj — Utwórz nadpisania:

![nadpisywanie szablonów](../../../en/images/templates/template-basics/03-cassiopeia-customisation-create-overrides.png)

Cassiopeia ma już zainstalowane niektóre nadpisania. Może się to wydawać
problemem. Jeśli zmienisz którykolwiek z domyślnych plików Cassiopei,
Twoje zmiany zostaną nadpisane (a więc utracone) podczas następnej
aktualizacji Joomla. Rozwiązaniem są szablony potomne.

## Alternatywne układy

Szablon lub nadpisanie szablonu definiuje wygląd rozszerzenia w
konkretnym pliku, takim jak default.php. W niektórych przypadkach możesz
chcieć wybrać między układem domyślnym a układem alternatywnym. Na
przykład menu umieszczone w pozycji górnej zwykle wymaga innego układu
niż to samo menu umieszczone w pozycji bocznej. W module menu, na karcie
Zaawansowane formularza edycji modułu, znajduje się parametr Układ,
który umożliwia wybranie jednego z dostępnych układów alternatywnych.
Istnieje osobny samouczek dotyczący alternatywnych układów szablonów.

## Szablony potomne

Szablon potomny korzysta z plików szablonu nadrzędnego, z wyjątkiem
plików znajdujących się w szablonie potomnym. Możesz na przykład mieć
różne pliki user.css w szablonie nadrzędnym i potomnym, aby poszczególne
strony mogły mieć różne schematy kolorów. Możesz też skopiować plik
index.php z szablonu nadrzędnego do potomnego i zmodyfikować go, aby
szablon potomny generował inny układ niż nadrzędny. Istnieje osobny
samouczek dotyczący szablonów potomnych.

*Przetłumaczone przez openai.com*