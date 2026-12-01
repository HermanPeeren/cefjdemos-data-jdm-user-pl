<!--
{
    "source": "https://docs.joomla.org/Search_Engine_Friendly_URLs",
    "title": "Przyjazne dla wyszukiwarek adresy URL",
    "description": " ",
    "author": ""
}
-->

## Ścieżki i trasy

Adresy URL przyjazne dla wyszukiwarek mają sens zarówno dla ludzi, jak i dla
wyszukiwarek, ponieważ wyjaśniają ścieżkę do konkretnej strony, do której
prowadzą. **Ścieżka** to lokalizacja pliku w strukturze katalogów lub jej
symulacja w kodzie. Wewnętrznie lokalna część przyjaznego dla wyszukiwarek
adresu URL (część po nazwie domeny) nazywana jest **trasą**. Tworzenie i
przetwarzanie przyjaznych dla wyszukiwarek adresów URL określa się więc jako
**routing**, a odpowiedzialny za to kod nazywa się **routerem**.

Przyjazne dla wyszukiwarek adresy URL można aktywować, wykonując następujące kroki:
* W **Konfiguracji globalnej**
    - ustaw opcję **Przyjazne dla wyszukiwarek adresy URL** na **Tak**.
    - Ustaw opcję **Używaj przepisywania adresów URL** na **Tak**
    - Opcjonalnie: Ustaw opcję **Dodaj przyrostek do adresu URL** na **Tak**.
* W katalogu głównym witryny zmień nazwę pliku htaccess.txt na .htaccess, jeśli
  używasz serwera Apache, lub zapoznaj się z zewnętrzną dokumentacją dotyczącą
  serwera NginX lub innych serwerów.

Przykład routingu można zobaczyć na podstawie kolejnych zmian adresu URL strony
blogu kategorii **Artykuły** w przykładowych danych.

- Przy wyłączonych przyjaznych dla wyszukiwarek adresach URL w Konfiguracji globalnej i wyłączonym pliku .htaccess adres URL wygląda mniej więcej tak: `https://www.example.com/index.php?option=com_content&view=category&layout=blog&id=16&Itemid=125`, a ścieżka okruszków nawigacyjnych pokazuje:<br>
 *Jesteś tutaj: Strona główna / Przykładowe układy / Artykuły*
- Przy włączonych przyjaznych dla wyszukiwarek adresach URL, ale bez przepisywania adresów URL, zmienia się na:
  `https://www.example.com/index.php/sample-layouts/articles`
- Przy włączonych przyjaznych dla wyszukiwarek adresach URL, włączonym przepisywaniu adresów URL i aktywnym pliku .htaccess zmienia się na
  `https://www.example.com/sample-layouts/articles.html` (opcja Dodaj przyrostek do adresu URL
  ustawiona na Tak).

## Liczby w adresach URL nieprzyjaznych dla wyszukiwarek

W części adresu URL zawierającej `id=16&Itemid=125` znajdują się parametry
potrzebne do zlokalizowania wewnętrznego adresu URL i wyświetlenia wymaganej
strony. W tym przypadku pierwsza liczba to identyfikator kategorii, a druga
liczba to identyfikator elementu menu typu Blog kategorii dla tej kategorii.

*Przetłumaczone przez openai.com*