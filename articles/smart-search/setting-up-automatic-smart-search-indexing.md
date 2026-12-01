<!--
{
    "source": "https://docs.joomla.org/Setting_up_automatic_Smart_Search_indexing",
    "title": "Indeksowanie inteligentnego wyszukiwania",
    "description": " ",
    "author": ""
}
-->

## Automatyczne indeksowanie

Chociaż indeks inteligentnego wyszukiwania jest automatycznie aktualizowany
za każdym razem, gdy elementy treści zostaną zmienione, istnieją pewne sytuacje, w których
konieczne jest ponowne uruchomienie indeksatora. Można to zrobić ręcznie za pomocą przycisku paska narzędzi *Indeks*
na stronie *Inteligentne wyszukiwanie: Indeksowana treść*. Jeśli jednak konieczne jest
automatyczne ponowne indeksowanie treści, można również uruchomić indeksator
z interfejsu wiersza poleceń. Jest to szczególnie wygodne w przypadku uruchamiania
indeksatora z zadania *cron*.

W katalogu cli polecenie wygląda następująco:

```
php joomla.php finder:index
```

Typowy wynik działania indeksatora uruchomionego z wiersza poleceń wygląda następująco:

```sh
    Smart Search INDEXER
    ============================

    Starting Indexer
    Setting up Finder plugins
    Setup 154 items in 0.094 seconds.
     * Processed batch 1 in 0.213 seconds.
     * Processed batch 2 in 0.182 seconds.
     * Processed batch 3 in 0.177 seconds.
     * Processed batch 4 in 0.009 seconds.
    Total Processing Time: 0.676 seconds.
```

## Czyszczenie przed indeksowaniem

Zwykle uruchomienie indeksatora powoduje przyrostową aktualizację
indeksu. Oznacza to, że aktualizuje on tylko indeks tych elementów treści,
które zmieniły się od czasu ostatniej aktualizacji indeksu. Nie usunie
elementów z poprzedniego indeksowania, które pochodziły z odinstalowanych
wtyczek. Jeśli więc konieczne jest całkowite wyczyszczenie wszystkich istniejących
wpisów indeksu przed jego całkowitym odbudowaniem, należy wykonać operację
„wyczyść, a następnie indeksuj”. Aby to zrobić, można dodać argument `-- purge` do wiersza
poleceń, tak jak poniżej

    php joomla.php finder:index -- purge

Należy pamiętać, że ta operacja spróbuje zachować wszystkie skonfigurowane filtry
statyczne, podczas gdy wybranie opcji **Konserwacja→Wyczyść indeks** na pasku narzędzi panelu administracyjnego **nie** zachowa filtrów statycznych.

## Konfigurowanie zadania *cron*

Chociaż szczegóły wykraczają poza zakres tego artykułu, zasadniczo
wystarczy wprowadzić powyższe polecenie do menedżera zadań *cron*
i określić godzinę lub godziny, o których zadanie ma być uruchamiane. Prawdopodobnie
konieczne będzie podanie pełnej ścieżki do indeksatora. Na przykład:

    php /var/www/myjoomla/cli/joomla.php finder:index -- purge

Może być również konieczne podanie pełnej ścieżki do polecenia php, takiej jak `/usr/local/opt/php@8.2/bin/php`.

## Problemy z brakiem pamięci

Jeśli witryna ma szczególnie złożone wymagania dotyczące indeksowania, może się
okazać, że standardowy przydział pamięci nie będzie wystarczający, aby
indeksator mógł zakończyć działanie. Można zwiększyć ilość pamięci przydzielonej
indeksatorowi wiersza poleceń, używając dodatkowego parametru w wierszu
poleceń, jak poniżej:

    php -d memory_limit=256M joomla.php finder:index

Zastąp `256M` wartością odpowiednią dla danej sytuacji.

Indeksator uruchamiany z wiersza poleceń używa tych samych parametrów co indeksator na stronie **Inteligentne
wyszukiwanie: Indeksowana treść**. Parametry można zmienić za pomocą przycisku paska narzędzi Opcje
na tej stronie. Należy pamiętać, że zarówno pola **Rozmiar partii indeksatora**, jak i
**Limit tabeli pamięci** wpływają na ilość pamięci używanej przez indeksator.

*Przetłumaczone przez openai.com*