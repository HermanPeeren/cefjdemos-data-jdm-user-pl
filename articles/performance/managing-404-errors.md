<!--
{
    "source": "https://docs.joomla.org/Managing_404_Errors",
    "title": "Zarz\u0105dzanie b\u0142\u0119dami 404",
    "description": " ",
    "author": ""
}
-->

## Dlaczego błąd 404 Not Found ma znaczenie

Najczęstszym problemem witryn internetowych, które mają trudności z uzyskaniem
wysokich pozycji w wynikach wyszukiwarek, jest liczba błędów „nie znaleziono” –
powszechnie określanych jako błędy *404*, ponieważ jest to kod stanu zwracany,
gdy nie można znaleźć strony.

Po pierwsze, istnieją uzasadnione powody występowania błędów 404 – na przykład gdy masz
stronę wydarzenia, które już się odbyło, lub usługi, której już nie świadczysz. W takich
przypadkach strona zostanie ostatecznie usunięta z indeksu wyszukiwarek i nie będzie już
powiązana z Twoją witryną.

Problem pojawia się, gdy masz dużo błędów 404 – na przykład gdy wycofasz publikację
kategorii zawierającej setki artykułów. Z perspektywy wyszukiwarki nie jest to dobre
doświadczenie dla jej użytkowników, ponieważ trafiają oni na Twoją witrynę, a informacji,
o której wyszukiwarka powiedziała im, że się tam znajduje, nie ma. Dlatego posiadanie
zbyt wielu błędów 404 w witrynie nie jest dobrym pomysłem.

## Google Search Central

Pierwszym krokiem jest ustalenie, ile ich masz – można to zrobić za pomocą
[Search Central](https://developers.google.com/search) firmy Google. Jest to bezpłatny
zestaw narzędzi, który umożliwia analizowanie witryny oraz szybkie wykrywanie problemów,
błędów i usterek. Zaleca się zarejestrowanie każdej zarządzanej witryny w Search Central,
aby otrzymywać powiadomienia o wszelkich problemach.

Po odwiedzeniu Search Central znajdziesz sekcję pokazującą błędy adresów URL w wynikach
wyszukiwania – wyświetla ona listę błędów 404 znalezionych przez Google w Twojej witrynie
oraz wykres pokazujący, jak sytuacja zmieniała się w czasie. Jeśli wykres zaczyna rosnąć,
sprawdź, dlaczego stron, które wcześniej znajdowały się w witrynie, nie można już znaleźć.

Jeśli w witrynie wystąpił tymczasowy problem, możesz oznaczyć błędy jako naprawione.

![narzędzia dla webmasterów](../../../en/images/performance/managing-404-errors/01-404-discovery.png)

## Rozwiązywanie problemów

Wykrywanie to tylko jedna część procesu. Po znalezieniu problematycznych adresów URL należy
coś z tym zrobić (jeśli wymagają naprawy!) – przekierować stronę na inną stronę w witrynie,
przywrócić oryginalną stronę albo sprawdzić, co spowodowało błąd 404.

Jeśli chcesz przekierować stronę, możesz użyć wtyczki System - Redirect do gromadzenia
brakujących stron oraz komponentu System / Redirects do przekierowywania brakujących stron
na istniejące strony.

## Monitorowanie problemów

Jeśli chcesz monitorować ruch związany z błędami 404, najlepszym sposobem na zrobienie tego
w Analytics jest sprawdzenie, co dzieje się w przypadku wystąpienia błędu 404. W większości
przypadków tytuł strony zmienia się na 404 – możemy więc utworzyć niestandardowy segment,
który będzie filtrował ruch według tytułu 404 i informował, jaki jest adres strony docelowej.
Powinno to umożliwić monitorowanie błędów 404 i aktywne zarządzanie nimi, a także zapewnić,
że użytkownicy witryny nie będą trafiać na niedziałające linki.

![Alerty Analytics dotyczące ruchu 404](../../../en/images/performance/managing-404-errors/02-404-analytics-alerts.png)

![Alerty Analytics — przegląd odbiorców](../../../en/images/performance/managing-404-errors/03-404-analytics-alerts-2.png)

Google umożliwia również konfigurowanie alertów w Analytics. Alerty pozwalają otrzymywać
wiadomości e-mail po wystąpieniu określonych zdarzeń. W tym przypadku możemy skonfigurować
alert, aby otrzymywać powiadomienie, jeśli w okresie tygodnia liczba błędów 404 wzrośnie
o więcej niż 5% – może to oznaczać problem z witryną wymagający zbadania.

To świetny sposób na bieżące monitorowanie sytuacji, nawet jeśli nie logujesz się, aby
sprawdzać swój pulpit nawigacyjny!

![Alerty Analytics — wiadomość e-mail](../../../en/images/performance/managing-404-errors/04-404-analytics-alerts-email.png)

## Monitorowanie błędów za pomocą pulpitu nawigacyjnego

Możesz również zainstalować pulpit nawigacyjny o nazwie *Data Integrity
Dashboard*, który pokazuje informacje o błędach 404 oraz inne metryki, które mogą Cię
interesować. Wystarczy wyszukać *Data Integrity Dashboard* w galerii Google
Analytics i wybrać profil, dla którego chcesz go zainstalować.

![Integralność danych](../../../en/images/performance/managing-404-errors/05-404-data-integrity.png)

*Przetłumaczone przez openai.com*

