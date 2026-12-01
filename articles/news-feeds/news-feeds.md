<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=news&filename=news-feeds.md",
    "title": "Kana\u0142y informacyjne",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie do kanałów informacyjnych

Dawniej powszechną praktyką było wyświetlanie przez jedną witrynę elementów
informacyjnych ze zdalnych witryn na stronie lub w panelu. Przeglądarki miały
nawet wbudowane czytniki wiadomości, które służyły właśnie do tego celu. Czasy
się zmieniają i główne przeglądarki nie oferują już tej możliwości. Pojawiły
się też nowe metody udostępniania treści witryny, szczególnie w serwisach
społecznościowych.

Metoda udostępniania wiadomości to *Really Simple Syndication*, zwykle
oznaczana skrótem **RSS**, i nadal ma swoje miejsce w promocji witryn. Poniższy
zrzut ekranu przedstawia program *NetNewsWire*, bezpłatny czytnik RSS o otwartym
kodzie źródłowym dla komputerów Mac. Dla innych platform dostępne są inne
czytniki RSS. Na ilustracji wybrano kanał RSS **Joomla! Announcements**. Na
liście znajduje się dziesięć ogłoszeń wraz z tytułem i krótkim opisem.
Wybrane ogłoszenie jest wyświetlone w całości w prawej kolumnie.

![Kanał RSS ogłoszeń Joomla](../../../en/images/news-feeds/news-feeds/01-news-netnewswire-display.png)

Wyobraź sobie, co jeden lub więcej kanałów RSS może zrobić dla Twojej witryny!

## Konfigurowanie kanału informacyjnego

Twoja witryna ma skonfigurowane kanały informacyjne zaraz po instalacji. Nowo
zainstalowana witryna Joomla 5 ma następujące dwa wiersze w pobliżu początku
źródła strony głównej:

```
<link href="/j51/index.php?format=feed&amp;type=rss" rel="alternate" type="application/rss+xml" title="Home">
<link href="/j51/index.php?format=feed&amp;type=atom" rel="alternate" type="application/atom+xml" title="Home">
```

Te wiersze pozwalają systemom automatycznym korzystać z kanałów RSS lub Atom.
Atom to późniejsza i nieco inna specyfikacja syndykacji wiadomości. Wiersze te
będą obecne na wszystkich stronach **Wyróżnionych** i stronach typu
**Blog kategorii**, ale nie na większości innych typów stron. Jeśli chcesz,
możesz wyłączyć dołączanie tych kanałów RSS.

## Przełączanie łącza kanału RSS

Globalne ustawienie łącza kanału RSS znajduje się na karcie **Integracja** na
stronie Opcje artykułów. Ustaw je zgodnie z potrzebą na *Pokaż* lub *Ukryj*.
Wartością domyślną jest **Pokaż**.

Ustawienie globalne można zastąpić w pozycji menu typu „Blog kategorii”. Ponownie
wybierz kartę *Integracja* i ustaw *Łącze kanału RSS* na *Pokaż* lub *Ukryj*.

Kanała RSS nie można ukryć na stronie głównej z wyróżnionymi artykułami (błąd?)!

## Moduł kanałów syndykacji

Istnieje podstawowy moduł, który można umieścić na stronach Wyróżnionych lub
Blogu kategorii, aby udostępnić łącze syndykacji. Wypełnij pola na karcie
Moduł. Większość z nich ma odpowiednie wartości domyślne. Jeśli pole Etykieta
pozostanie puste, domyślną etykietą w języku angielskim będzie *Feed Entries*.
Na karcie *Przypisanie do pozycji menu* wybierz **Na wszystkich stronach**.
Moduł będzie wyświetlany tylko na stronach Wyróżnionych i Blogu kategorii.

![Wprowadzanie danych kanałów syndykacji](../../../pl/images/news-feeds/news-feeds/02-news-syndication-feeds-form.png)

Pamiętaj, aby przypisać moduł do *Pozycji* i ustawić go jako *Opublikowany*.

W widoku strony witryny moduł wyświetla łącze. Nie jest ono przeznaczone do
klikania, chyba że masz skonfigurowany lokalny czytnik wiadomości. Łącze należy
skopiować, aby użyć go w czytniku wiadomości w innej witrynie lub aplikacji
czytnika wiadomości.

![Wyświetlanie kanałów syndykacji](../../../pl/images/news-feeds/news-feeds/03-news-syndication-feeds-display.png)

Zwróć uwagę, że łącze dotyczy elementów na danej stronie. Jeśli więc Twoja
witryna ma kilka stron typu Blog kategorii, będzie mieć kilka różnych kanałów
RSS.

*Przetłumaczone przez openai.com*