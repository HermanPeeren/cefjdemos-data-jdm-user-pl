<!--
{
    "source": "https://docs.joomla.org/J4.x:Module_and_Menu_Styles",
    "title": "Style modu\u0142\u00f3w i menu",
    "description": " ",
    "author": ""
}
-->

## Informacje o kaskadowych arkuszach stylów

Strona internetowa wygenerowana przez Joomla! składa się ze znaczników HTML z atrybutami stylów w postaci deklaracji klas. Na przykład nagłówek w artykule może wyglądać tak: `<h3 class="special-warning">Watch Out!</h3>`. 
Ten nagłówek można wyświetlić większą czcionką, z innymi kolorami tekstu i tła, a także z obramowaniem i ikoną ostrzeżenia.
Style klas byłyby zdefiniowane w pliku user.css w szablonie, na przykład:
```css
    h3.special-warning {
      color: #900;
      background-color: #fee;
      border: 1px solid #900;
      padding: 1rem;
      font-size: 2rem;
    }
```

Działa to, ponieważ arkusz stylów user.css jest ładowany jako ostatni, a wszystkie zawarte w nim style mają pierwszeństwo przed takimi samymi stylami w uprzednio załadowanych plikach CSS. Styl `special-warning` nie ma zastosowania do innych znaczników `<h3>`, lecz tylko do tych, które mają tę konkretną klasę. Działa on w obrębie artykułu, ponieważ to tam samodzielnie wpisujesz nazwę klasy.

Co jednak zrobić, jeśli chcesz nadać styl modułowi lub całej stronie? Możesz na przykład zastosować różne kolory tła do różnych modułów lub stron. Możesz też nadać nagłówkowi strony głównej inny wygląd niż nagłówkom na pozostałych stronach. Wszystko to można osiągnąć, dodając nazwy klas w formularzu edycji modułu lub formularzu edycji pozycji menu. Klasy stylów są następnie wprowadzane w pliku user.css.

## Style modułów

Ten prosty przykład stosuje niestandardowe style do modułu logowania i jego tytułu. Na poniższym zrzucie ekranu pokazano nazwy stylów wprowadzone na karcie Zaawansowane formularza edycji Moduły: Logowanie. W polu Klasa modułu ustawiono `make-me-light-green`, a w polu Klasa nagłówka ustawiono `make-me-dark-green`. Należy pamiętać, że w nazwach klas można używać myślników lub podkreśleń, ale spacje oddzielają różne nazwy klas.

![formularz edycji modułu logowania, karta zaawansowanych ustawień, pokazujący niestandardową klasę](../../../en/images/template-tips/module-and-menu-styles/01-templates-edit-module-style.png)

W pliku user.css używane są następujące deklaracje stylów:
```css
    .make-me-light-green {
      background-color: #efe;
      border-color: darkgreen;
    }
    .make-me-dark-green {
      color: darkgreen;
      border-color: #264f71;
    }
```

Zwróć uwagę na kropkę (.), która jest używana w CSS do definiowania klasy o tej nazwie. Kropki nie należy używać w formularzu wprowadzania danych modułu.
Wynik w tym przykładzie jest następujący:

![wygląd witryny ze zmodyfikowanym modułem i narzędziami deweloperskimi](../../../en/images/template-tips/module-and-menu-styles/02-templates-edit-module-style-result.png)

Na dole obrazu widoczny jest panel Narzędzia deweloperskie przeglądarki z zaznaczonym otaczającym moduł Logowanie znacznikiem `<div>`. Można zobaczyć, że niestandardowy styl Klasa modułu został dołączony do stylów już zdefiniowanych w szablonie modułu. W następnym wierszu widać znacznik `<h3>` z niestandardową klasą nagłówka dołączoną do wcześniej zdefiniowanych stylów.

Ten styl modułu może Ci się podobać albo nie! Jest to jednak tylko lekcja pokazująca, jak to zrobić, a nie to, co składa się na dobrą kolorystykę!

## Style stron

Istnieje kilka sposobów dostosowania ogólnego wyglądu strony.
Wszystkie działają za pośrednictwem formularza Menu: Edytuj pozycję:

- Karta Szczegóły zawiera opcję Styl szablonu, za pomocą której można wybrać konkretny szablon do użycia.
- Karta Układ bloga zawiera pola Klasa artykułu wprowadzającego i Klasa artykułu, w których można wpisać nazwę klasy.
- Karta Opcje zawiera pole Wybierz układ, z którego można wybrać jeden z dostępnych układów dla wszystkich pozycji.
- Karta Typ łącza zawiera pola Klasa łącza, Klasa ikony łącza i Klasa obrazu.
- Karta Wyświetlanie strony zawiera pola Klasa strony.

To właśnie ostatni element tej listy został omówiony w tym artykule. Co się stanie po wpisaniu `make-me-aliceblue` w tym polu? W pliku user.css należy następnie wprowadzić:
```css
    .make-me-aliceblue {
      background-color: aliceblue;
    }
```

Klasa zostaje dodana do znacznika body strony:

![wygląd witryny ze zmodyfikowaną stroną i narzędziami deweloperskimi](../../../en/images/template-tips/module-and-menu-styles/03-templates-edit-page-class-result.png)

*Przetłumaczone przez openai.com*