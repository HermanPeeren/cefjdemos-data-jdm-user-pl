<!--
{
    "source": "https://docs.joomla.org/Smart_Search_on_large_sites",
    "title": "Inteligentne wyszukiwanie w du\u017cych witrynach",
    "description": " ",
    "author": ""
}
-->

## Indeksowanie witryny

Smart Search działa poprzez tworzenie i utrzymywanie niezależnego indeksu
terminów wyszukiwania w kilku tabelach bazy danych. Problem w przypadku dużych witryn
polega na tym, że proces indeksowania może znacznie obciążać procesor, pamięć i dysk.
Nawet po początkowym utworzeniu indeksu aktualizacje przyrostowe
również mogą być wymagające. Dobrą wiadomością jest to, że odpytywanie indeksu jest
stosunkowo szybkie i lekkie.

Smart Search jest odpowiednie dla większości witryn Joomla. Jednak
wyszukiwanie stanowi szczególne wyzwanie w przypadku dużych witryn. Należy pamiętać,
że Smart Search to czysta implementacja wyszukiwarki w PHP, a w przypadku
szczególnie dużych witryn lepszym rozwiązaniem może być użycie samodzielnej
wyszukiwarki, takiej jak Solr.

Aby używać Smart Search w dużej witrynie, prawdopodobnie trzeba będzie dostosować
niektóre ustawienia konfiguracji. Poniżej przedstawiono ogólne wskazówki
dotyczące tego, na co zwrócić uwagę i jakie ustawienia można spróbować zmienić.

## Zawsze używaj indeksatora CLI

Ponieważ początkowy proces indeksowania może trwać długo, najlepiej
uruchomić indeksator z wiersza poleceń, aby uniknąć problemów związanych
z upływem czasu sesji przeglądarki. Indeksator CLI nie zakończy się z powodu
przekroczenia limitu czasu, niezależnie od tego, jak długo potrwa jego działanie,
i można go łatwo przerwać w przypadku wystąpienia problemów. Ponadto komunikaty
o błędach są widoczne w indeksatorze CLI, podczas gdy mogą być ukryte podczas
uruchamiania go z poziomu panelu administracyjnego.

Aby użyć CLI, otwórz terminal, przejdź do folderu cli w katalogu głównym
witryny i wydaj następujące polecenie:

```
php joomla.php finder:index
```

## Przetwarzanie partiami

Indeksator dzieli zadanie indeksowania na partie elementów treści. Domyślnie
rozmiar partii jest ustawiony na 50, co oznacza, że w każdej partii zostanie
zindeksowanych maksymalnie 50 elementów treści. Zwiększenie rozmiaru partii
może potencjalnie przyspieszyć proces indeksowania, ale spowoduje większe
zużycie pamięci i prawdopodobnie większe wykorzystanie tymczasowej przestrzeni
dyskowej.

## Problemy z brakiem pamięci

Jeśli indeksatorowi zabraknie pamięci, spróbuj wprowadzać następujące
zmiany pojedynczo, aż problem zostanie rozwiązany.

1.  Zmniejsz rozmiar partii. Jeśli masz szczególnie duże elementy treści,
    indeksatorowi może zabraknąć pamięci nawet przy przetwarzaniu pojedynczego
    elementu treści, więc początkowo spróbuj zmniejszyć tę wartość do 5, a jeśli
    nadal będzie brakować pamięci, zmniejsz ją do 1.
2.  Jeśli możesz przydzielić indeksatorowi więcej pamięci, zrób to. Możesz
    zwiększyć ilość pamięci przydzielanej indeksatorowi wiersza poleceń,
    używając dodatkowego parametru w wierszu poleceń. Na przykład, aby zwiększyć
    limit pamięci do 256 Mb, użyj następującego polecenia, zastępując
    *256M* największą ilością pamięci, jaką można bezpiecznie przydzielić
    procesowi w systemie.
```php
    php -d memory_limit=256M joomla.php finder:index
```

3.  Spróbuj ustalić, które elementy treści powodują brak pamięci
    indeksatora. Jeśli nie jest to oczywiste, możesz spróbować wyłączyć wszystkie
    dodatki Smart Search z wyjątkiem jednego. Uruchamianie indeksatora z tylko
    jednym włączonym dodatkiem naraz powinno ujawnić, który typ lub które typy
    treści powodują problem. W ostateczności rozważ podzielenie kilku
    wyjątkowo dużych elementów treści na osobne elementy. Jeśli problem dotyczy
    niestandardowego typu treści, przejrzyj kod dodatku i rozważ indeksowanie
    mniejszej części dostępnej treści dla każdego elementu.

## Problemy z brakiem miejsca na dysku

Tabele indeksu Smart Search mogą szybko się rozrosnąć! Tabela
*#__finder_links_termsX* zawiera jeden wiersz na każdy termin lub frazę dla każdego elementu treści, a pojedynczy
artykuł Joomla zawierający 1000 słów zazwyczaj powoduje dodanie
około 3000 wierszy do tych tabel. Drugi artykuł o podobnej wielkości
doda podobną liczbę wierszy, nawet jeśli oba artykuły zawierają te same słowa.
Witryna z dziesiątkami tysięcy artykułów, z których niektóre mogą zawierać
tysiące słów, prawdopodobnie będzie miała w tej tabeli mapowania miliony
wierszy. W takich okolicznościach nie jest niczym niezwykłym, że tabele
indeksu zajmują kilka gigabajtów przestrzeni dyskowej.

Indeks zawiera opcję wyboru między precyzją wyszukiwania a rozmiarem indeksu. Gdy w opcjach globalnych komponentu włączona jest funkcja „Wyszukiwanie fraz”, indeks będzie większy, ale umożliwi również uzyskiwanie bardziej precyzyjnych wyników wyszukiwania. Jej wyłączenie oznacza znacznie mniejszy indeks, ale także brak możliwości wyszukiwania całych fraz.

## Uwagi

1.  Obecnie nie ma blokady współbieżności, która uniemożliwiałaby jednoczesne
    uruchomienie indeksatora przez więcej niż jeden proces. Niemal
    na pewno doprowadzi to do uszkodzenia indeksu. Nawet zapisanie zmian
    w elemencie treści przez kogoś podczas wykonywania pełnego indeksowania
    może potencjalnie uszkodzić indeks.

*Przetłumaczone przez openai.com*