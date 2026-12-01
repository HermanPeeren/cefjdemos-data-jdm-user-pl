<!--
{
    "source": "https://docs.joomla.org/Purging_expired_cache_files",
    "title": "Czyszczenie wygas\u0142ej pami\u0119ci podr\u0119cznej",
    "description": " ",
    "author": ""
}
-->

## Pliki pamięci podręcznej

Pliki pamięci podręcznej to pliki tymczasowe tworzone w celu poprawy
wydajności witryny. Należy zadbać o to, aby pliki pamięci podręcznej, które
wygasły i nie są już potrzebne, zostały usunięte z systemu.
W przeciwnym razie w końcu zabraknie miejsca na dysku.

Wygasłe pliki pamięci podręcznej można usunąć z poziomu interfejsu administratora lub
interfejsu wiersza poleceń (CLI).

## Czyszczenie — metoda administratora

Na *Pulpicie głównym*
* Wybierz opcję **Pamięć podręczna** w panelu *System*.
* Na stronie *Konserwacja: Wyczyść pamięć podręczną* wybierz przycisk **Wyczyść wygasłą pamięć podręczną**
na pasku narzędzi.

## Czyszczenie — metoda wiersza poleceń

Otwórz okno terminala i przejdź do katalogu cli w katalogu głównym witryny.
Jeśli nie wiesz, jakie polecenia CLI są dostępne, wydaj następujące polecenie:
```bash
php joomla.php
```

Zostanie wyświetlona lista dostępnych poleceń. Polecenie `cache` to:
```bash
php joomla.php cache:clean
```

Powinien zostać wyświetlony zielony komunikat potwierdzający lub czerwony komunikat o błędzie.

## Automatyczne czyszczenie wygasłych plików pamięci podręcznej

Możesz automatycznie usuwać wygasłe pliki pamięci podręcznej za pomocą zadania cron. Usługi hostingowe ułatwiają to, udostępniając formularz umożliwiający wybranie częstotliwości uruchamiania zadania oraz polecenia, które ma być używane. Możesz więc ustawić zadanie cron tak, aby uruchamiało się codziennie o godzinie 05:00, za pomocą następującego polecenia:
```
 /usr/local/bin/ea-php82 /home/username/public_html/cli/joomla.php cache:clean
 ```

Większość menedżerów zadań *cron* umożliwia podanie adresu e-mail, na który zostanie wysłany wynik działania crona. Jeśli nie chcesz otrzymywać wiadomości, dodaj ` > /dev/null 2>&1`
na końcu polecenia.

Wersja PHP używana w wierszu poleceń często różni się od tej używanej do
udostępniania witryny. Może być niezgodna z Joomla. Dlatego użyj pełnej
ścieżki do wersji PHP, której chcesz użyć, zamiast samego `php`.

*Przetłumaczone przez openai.com*