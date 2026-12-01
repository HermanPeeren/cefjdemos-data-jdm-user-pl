<!--
{
    "source": "https://docs.joomla.org/J6.x:Articles:_Filter_Options",
    "title": "Artyku\u0142y: opcje filtrowania",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Po utworzeniu pierwszego artykułu, opisanego w artykule „Pierwsze kroki”
w sekcji [Dodawanie artykułu](jdocmanual?article=user/getting-started/adding-an-article),
lista artykułów będzie zawierać jeden artykuł. Rok później możesz mieć 
tysiąc artykułów i potrzebować użyć *Opcji filtrowania*, aby znaleźć to, czego potrzebujesz.

Poniższy zrzut ekranu pokazuje artykuły użyte do przygotowania tego zestawu 
samouczków. Rozmiar partii został ustawiony na 5, aby ograniczyć długość
zrzutu ekranu.

*Opcje filtrowania* zostały otwarte, aby pokazać dostępne filtry.

![Lista artykułów](../../../pl/images/articles/articles-filter-options/01-articles-filter-options.png)

Ta lista zawiera ponad 20 artykułów utworzonych podczas instalacji 
*Przykładowych danych wielojęzycznych* oraz kilka dodatkowych artykułów dodanych później.

## Kolejność sortowania

Zwróć uwagę, że domyślna kolejność sortowania to *Malejąco według identyfikatora*. Umieszcza to najnowszy
artykuł na górze listy, czego zwykle oczekujesz. 

## Paginacja

Jeśli liczba artykułów jest większa niż *Rozmiar partii*, pod listą 
wyświetlany jest pasek paginacji. Zawiera ikony umożliwiające przejście do *Pierwszej strony, 
*Poprzedniej strony*, *Następnej strony* lub *Ostatniej strony*. Liczby prowadzą do artykułów 
na stronie o danym numerze. Pasek paginacji jest przydatny, jeśli chcesz przeglądać 
listę artykułów.

## Filtry

Wszystkie filtry działają *Po zmianie*, ale wybrane filtry są zapamiętywane, a
*Opcje filtrowania* pozostają widoczne, dopóki wybrany jest co najmniej jeden filtr.

### Wybierz wyróżnione

- **- Wybierz wyróżnione -** Wybiera zarówno artykuły wyróżnione, jak i niewyróżnione.
- **Artykuły niewyróżnione** Wybiera tylko artykuły niewyróżnione.
- **Artykuły wyróżnione** Wybiera tylko artykuły wyróżnione.

### Wybierz status

Domyślny wybór artykułów obejmuje *Opublikowane* i *Nieopublikowane*.
Umożliwia to przełączanie stanu publikacji za pomocą ikony w kolumnie *Status*.
Elementy *Przeniesione do kosza* i *Zarchiwizowane* są uwzględniane tylko po wybraniu opcji *Wszystkie*.

- **Przeniesione do kosza** Wybiera tylko artykuły przeniesione do kosza. Ikona *Status* pokazuje ikonę kosza, której można użyć do opublikowania elementu. Przycisk *Usuń* na pasku narzędzi umożliwia całkowite usunięcie dowolnego wybranego artykułu. Zostanie wyświetlony komunikat ostrzegawczy. Po usunięciu użyj przycisku *Wyczyść*, aby powrócić do niefiltrowanej listy.
- **Nieopublikowane** Wybiera tylko nieopublikowane artykuły.
- **Opublikowane** Wybiera tylko opublikowane artykuły
- **Zarchiwizowane** Wybiera tylko zarchiwizowane artykuły. Ikona statusu pozwala zmienić status artykułu na Nieopublikowany. Zarchiwizowane artykuły nie są już wymagane, ale można je udostępnić za pomocą pozycji menu *Zarchiwizowane artykuły*.
- **Wszystkie** Wybiera wszystkie artykuły niezależnie od statusu.

Jeśli status artykułu trzeba zmienić w sposób inny niż za pomocą ikony w
kolumnie Status, można to zrobić w formularzu edycji artykułu.

### Wybierz kategorię

Lista rozwijana pokazuje wszystkie kategorie witryny w drzewie podobnym do tego, które
jest używane na stronie listy *Artykuły: Kategorie*. Jeśli wybierzesz pojedynczą kategorię, wybrane zostaną wszystkie
artykuły w tej kategorii oraz wszystkie artykuły w jej podkategoriach, chyba że ustawiony zostanie filtr *Wybierz maksymalną liczbę poziomów*. 

Możesz wybrać wiele kategorii, które nie należą do tego samego drzewa kategorii.

### Wybierz dostęp

Lista rozwijana umożliwia wybór artykułów według określonych *poziomów dostępu*.
Kontrola dostępu jest omówiona w osobnym artykule. W skrócie ogranicza ona
widoczność artykułów w witrynie w następujący sposób:

- **Publiczne** Artykuły dostępne dla wszystkich.
- **Goście** Artykuły dostępne dla osób, które nie są zalogowane.
- **Zarejestrowani** Artykuły dostępne dla osób zalogowanych.
- **Specjalne** Artykuły dostępne dla osób zalogowanych i należących do
  grupy użytkowników, której przypisano dostęp specjalny. 
- **Superużytkownicy** Artykuły ograniczone do osób zalogowanych jako superużytkownicy.

### Wybierz autora

Lista rozwijana umożliwia wybór artykułów konkretnego autora.

- **Brak** Jest to szczególny przypadek, w którym artykuł istnieje, ale jego pierwotny
  autor już nie istnieje. Artykuły mogło tworzyć wielu autorów, którzy
  nie mają już kont użytkowników.
- **Utworzone przeze mnie** Lista własnych artykułów.
- **Imię i nazwisko autora** Lista nazwanych autorów artykułów, która może być dość długa.
  Używane jest prawdziwe imię i nazwisko, a nie nazwa logowania. Wybierz autora, 
  aby wyświetlić jego artykuły.

### Wybierz język

Ten filtr jest dostępny tylko w witrynach wielojęzycznych. Podczas tworzenia artykułu
można przypisać mu język *Wszystkie* albo jeden konkretny język, którego
nazwa i kod kraju znajdują się w polu *Język* formularza wprowadzania danych,
na przykład *Angielski (en-GB)* lub *Hiszpański (es-ES)*. W filtrze języka:

- **Wszystkie** Filtruje artykuły, którym przypisano język *Wszystkie*. Nie
  oznacza to wszystkich artykułów!
- **Nazwa języka (xx-YY)** Lista zainstalowanych języków. Wybierz 
  konkretny język, aby wyświetlić artykuły przypisane do tego języka.

### Wybierz tag

Lista tagów. Wybierz dowolny tag, aby wyświetlić artykuły, które go zawierają. Można wybrać wiele
tagów.

### Wybierz maksymalną liczbę poziomów

Ogranicza listę artykułów do określonej liczby poziomów w
hierarchii. Jeśli nie wybrano żadnej wartości, uwzględniane są wszystkie poziomy. Jeśli ustawiono wartość 1,
uwzględnione zostaną tylko artykuły z pierwszego poziomu drzewa kategorii.

## Wiele filtrów

W przypadku dużych, złożonych witryn może być konieczne użycie wielu filtrów. Filtry są
zapamiętywane w ramach sesji do momentu wylogowania lub wygaśnięcia sesji z powodu
braku aktywności. 

*Przetłumaczone przez openai.com*