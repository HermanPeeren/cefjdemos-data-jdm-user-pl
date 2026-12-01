<!--
{
    "source": "https://docs.joomla.org/J4.x:Create_and_Manage_Article_Categories",
    "title": "Artyku\u0142y: Kategorie",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Wyobraź sobie bibliotekę bez systemu klasyfikacji: książki są po prostu
układane na półkach w kolejności, w jakiej zostały otrzymane. Nie jest to zbyt
pomocne, jeśli biblioteka ma miliony książek, a Ty szukasz czegoś na temat
historii, ogrodnictwa lub nauki. Ten sam argument dotyczy artykułów. Jeśli masz
dziesiątki, setki lub tysiące artykułów, naprawdę potrzebujesz metody ich
klasyfikowania, aby łatwo znaleźć to, czego potrzebujesz. Do tego właśnie służą
kategorie.

Kategoria Joomla! może zawierać zarówno artykuły, jak i podkategorie w
strukturze przypominającej drzewo, zagnieżdżonej na dowolnej głębokości, chociaż
mało prawdopodobne jest, abyś chciał wykraczać poza głębokość trzech lub czterech
poziomów. Jeśli na przykład Twoje artykuły dotyczą przyrody, możesz
sklasyfikować je następująco:

- Zwierzęta
  - Ptaki
    - Jastrzębie
    - Zięby
    - Mewy
  - Ssaki
    - Małpy człekokształtne
    - Małpy
    - Gryzonie
- Rośliny
  - Kwiaty
    - Stokrotki
    - Róże
  - Drzewa
    - Dęby
    - Wiązy

W tym przykładzie kategoria *Zwierzęta* może zawierać artykuły o zwierzętach
ogólnie, a także podkategorie z artykułami o różnych rodzajach zwierząt.

Joomla udostępnia jedną domyślną kategorię o nazwie Nieprzypisane. Każdy
artykuł, który nie został przypisany do utworzonej przez Ciebie konkretnej
kategorii, staje się częścią kategorii Nieprzypisane. Tworzysz kategorie
zgodnie z potrzebami, aby dopasować je do tematyki swoich artykułów.

Artykuł może należeć tylko do jednej kategorii. W pewnych sytuacjach to nie
wystarcza. Załóżmy na przykład, że chcesz znaleźć książki wszelkiego rodzaju
napisane w określonym języku, wszystkie trujące rośliny lub wszystkie
niebezpieczne zwierzęta. W takich przypadkach przydatne są tagi. Zostały one
omówione w innym miejscu.

### Korzystanie z kategorii

Na stronie administratora *Artykuły* formularz *Opcje filtrowania* zawiera
rozwijaną listę **- Wybierz kategorię -**, która wyświetla drzewo kategorii,
umożliwiając filtrowanie artykułów według wybranej kategorii. Możesz również
utworzyć typy pozycji menu *Blog kategorii* i *Lista kategorii*, aby wyświetlać
odwiedzającym witrynę artykuły z wybranej kategorii.

## Dodawanie kategorii i podkategorii

Istnieje kilka sposobów przejścia do strony *Artykuły: Nowa kategoria*:

- Za pośrednictwem **Panelu głównego** wybierz **symbol plus (+)** po prawej stronie
  odnośnika *Kategorie artykułów*. Ten ostatni prowadzi do strony listy
  *Artykuły: Kategorie*.
- Za pośrednictwem **menu administratora** wybierz pozycję *Treść*, aby rozwinąć listę,
  a następnie wybierz **symbol plus (+)** po prawej stronie odnośnika
  *Kategorie*.
- Za pośrednictwem **panelu Treść** wybierz ikonę panelu po prawej stronie
  odnośnika *Treść* w menu administratora, a następnie w panelu *Treść*
  wybierz **symbol plus (+)** po prawej stronie odnośnika *Kategorie*.
- Za pośrednictwem **Artykuły: Kategorie** przejdź dowolną z opisanych dróg do strony listy i
  wybierz przycisk **Nowa** na pasku narzędzi.

Poniższy zrzut ekranu przedstawia odnośnik *Kategorie artykułów* w Panelu głównym,
prowadzący do listy kategorii, oraz znajdujący się obok *symbol plus*, który prowadzi do
formularza *Artykuły: Nowa kategoria*.

![Ikona dodawania kategorii wyróżniona w panelu głównym](../../../pl/images/articles/articles-categories/01-category-add-via-home-dashboard.png)

## Formularz Artykuły: Nowa kategoria

![Formularz edycji nowej kategorii artykułów](../../../pl/images/articles/articles-categories/02-article-category-edit.png)

Powyższy zrzut ekranu przedstawia wypełniony formularz. Tylko dwa pola
wymagają wprowadzenia treści. Wszystkie pozostałe mają wartości domyślne lub
puste, które możesz na razie pozostawić i uzupełnić później, gdy zajdzie taka
potrzeba.

- **Tytuł** To jedyne pole obowiązkowe. Powinien być krótki, ale
  opisowy dla kategorii.

### Karta Kategoria

- **Opis** Chociaż nie jest obowiązkowy, ten tekst może być wyświetlany na stronach
  list kategorii witryny kontrolowanych przez pozycje menu. Być może będziesz musiał
  wrócić później i zaktualizować opis.
- **Nadrzędna** Jeśli ustawiono *- Brak nadrzędnej -*, ten nowy element może stać się nadrzędną
  kategorią dla innych kategorii. Jeśli jako nadrzędną wybrano inną kategorię,
  ten nowy element jest podkategorią.
- **Status** Domyślnie nowa kategoria otrzymuje status *Opublikowana*. Status kategorii można zmienić
  na *Opublikowana*, *Nieopublikowana*, *Zarchiwizowana* lub *W koszu*.
  [Do zrobienia] Wyjaśnij, co się dzieje, gdy kategoria jest nieopublikowana...
- **Dostęp** Domyślnie dostęp jest ustawiony na *Publiczny*. Inne opcje
  ograniczenia dostępu to *Gość*, *Zarejestrowany*, *Specjalny* i *Superużytkownicy*.
  [Do zrobienia] Wyjaśnij, jak można używać dostępu do kategorii...
- **Język** W witrynach wielojęzycznych ustawienie *Wszystkie* sprawi, że nowa
  kategoria będzie niezależna od języka witryny. Jeśli zostanie ustawiony konkretny
  język, będzie dostępna tylko na stronach używających tego języka.
- **Tagi** Jeśli ich używasz, możesz dodać do kategorii jeden tag lub więcej.
  Ustawianie tagów na poziomie kategorii to dobry sposób na zachowanie spójności. W tym
  samouczku utworzono tag *Przyroda* i użyto go do filtrowania list, aby wyświetlać tylko
  elementy związane z samouczkami.
- **Notatka** i **Notatka wersji** Użyj ich do dodania odpowiednich notatek, jeśli zajdzie taka potrzeba.

### Karta Opcje

Ustawienia na tej karcie wpływają na wygląd tej kategorii na stronach witryny.

- **Układ** Odnosi się do rozmieszczenia treści na stronie. W zależności od używanego komponentu i szablonu może być dostępny wybór układów.
  [Do zrobienia] Przykłady...
- **Obraz** Możesz użyć obrazu jako ikony, aby ta kategoria była natychmiast rozpoznawalna na liście kategorii. Jeśli obraz jest używany w tym celu, *Opis obrazu (tekst alternatywny)* nie jest potrzebny, ale należy zaznaczyć pole wyboru *Brak opisu*.

### Zapisz i zamknij

- **Zapisz i zamknij** Aby zakończyć edycję tej kategorii. Lub z listy rozwijanej...
  - **Zapisz i nowa** Zapisz tę kategorię i otwórz nowy formularz edycji dla nowej kategorii. Możesz na przykład rozpocząć tworzenie drzewa kategorii, dodając kategorię *Małpy* z kategorią *Ssaki* jako jej nadrzędną.
  - **Zapisz w menu jako listę** ...
  - **Zapisz w menu jako blog** ...
  - **Zapisz jako kopię** ...

Zamknięcie formularza edycji prowadzi do strony listy **Artykuły: Kategorie**.

![Lista kategorii przefiltrowana według tagu Natura](../../../pl/images/articles/articles-categories/03-categories-list.png)

### Zapisz w menu jako listę

Wybranie tej pozycji z rozwijanej listy *Zapisz i zamknij* spowoduje zapisanie i 
zamknięcie formularza edycji kategorii oraz otwarcie nowego formularza pozycji menu ze wszystkimi danymi
potrzebnymi do utworzenia *listy kategorii* dla tej kategorii. Możesz zmienić *Tytuł*. Na przykład może to być *Lista artykułów o ssakach*, aby było
jasne, że prawdopodobnie będzie to lista artykułów.

Na karcie *Wyświetlanie strony* spróbuj ustawić pole *Pokaż nagłówek strony* na wartość *Pokaż*.
Spowoduje to wyświetlenie *Listy artykułów o ssakach* jako pogrubionego nagłówka u góry strony,
nadając jej ogólnie bardziej kompletny wygląd.

### Zapisz w menu jako blog

Wybranie tej pozycji z rozwijanej listy *Zapisz i zamknij* spowoduje zapisanie i 
zamknięcie formularza edycji kategorii oraz otwarcie nowego formularza pozycji menu ze wszystkimi danymi
potrzebnymi do utworzenia *bloga kategorii* dla tej kategorii. Możesz zmienić *Tytuł*. Na przykład może to być *Blog artykułów o ssakach*, aby wyróżnić najnowsze
artykuły o ssakach.

Na karcie *Wyświetlanie strony* spróbuj ustawić pole *Pokaż nagłówek strony* na wartość *Pokaż*.
Spowoduje to wyświetlenie *Bloga artykułów o ssakach* jako pogrubionego nagłówka u góry strony,
nadając jej ogólnie bardziej kompletny wygląd.

Poniższy zrzut ekranu przedstawia widok strony bloga kategorii w witrynie w trakcie tworzenia.

![Strona bloga kategorii Ssaki](../../../pl/images/articles/articles-categories/04-category-blog-site-view.png)

## Wskazówki

- Kategorie artykułów można również tworzyć z poziomu artykułu.
- Pamiętaj, że artykuł można przypisać tylko do jednej kategorii.
- Ponieważ zarówno kategorie nadrzędne, jak i podkategorie mogą mieć kolejne
  podkategorie, należy starannie planować i organizować kategorie. Skomplikowana
  hierarchia kategorii może stać się trudna w zarządzaniu.
- Inną metodą grupowania treści w Joomla jest użycie komponentu
  **Tagi**, który umożliwia dodawanie wielu tagów do artykułów.
  Korzystanie z kategorii i tagów może pomóc zminimalizować liczbę
  podkategorii oraz zapewnia efektywny sposób strukturyzowania treści
  witryny i udostępniania odwiedzającym większej liczby funkcji ułatwiających
  nawigowanie po treściach witryny.

*Przetłumaczone przez openai.com*