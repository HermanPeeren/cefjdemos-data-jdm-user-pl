<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=performance&filename=page-analysis.md",
    "title": "Analiza strony",
    "description": " ",
    "author": ""
}
-->

## Lighthouse

> Lighthouse to otwarte narzędzie automatyczne służące do poprawy jakości
stron internetowych. Można je uruchomić dla dowolnej strony internetowej — publicznej
lub wymagającej uwierzytelnienia. Oferuje audyty wydajności, dostępności,
progresywnych aplikacji internetowych, SEO i innych aspektów.

Jest dostępne jako dodatek do przeglądarek Google Chrome i Firefox, a także można je
uruchamiać z wiersza poleceń. Jest to przydatne podczas testowania w lokalnym
środowisku programistycznym.

Więcej informacji można znaleźć w witrynie Lighthouse dla deweloperów Chrome.

Narzędzia można używać online w witrynie PageSpeed Insights.

Poniższy zrzut ekranu przedstawia pierwszą część raportu PageSpeed Insights:

![Raport PageSpeed Insights](../../../en/images/performance/page-analysis/01-performance-pagespeed-insights.png)

## Usprawnienia wydajności

Druga część raportu sugeruje sposoby poprawy wydajności:

* **Wyeliminuj zasoby blokujące renderowanie** — potencjalna oszczędność 540 ms.
Szczerze mówiąc, to zbyt dużo pracy za zbyt małą korzyść.
* **Włącz kompresję tekstu** Potencjalna oszczędność 11 KiB. W sekcji Global
Configuration, w panelu Server, ustaw opcję GZip Page Compression na *Yes*. Pozostaną
jeszcze małe pliki JavaScript i CSS, które trzeba zminimalizować i skompresować.
* **Ogranicz nieużywany kod CSS** Potencjalna oszczędność 62 KiB. Winowajcami są
template.min.css i joomla-fontawesome.min.css, ale oznacza to dostosowywanie
kodu CSS dla każdej strony w witrynie, co jest zbyt podatną na błędy pracą za zbyt
małą korzyść.
* **Udostępniaj zasoby statyczne przy użyciu wydajnej polityki pamięci podręcznej** — znaleziono 21 zasobów.
Udostępniono odnośniki, w tym odnośniki specyficzne dla Joomla.

Ogólny wniosek jest taki, że niektóre sugestie warto wdrożyć, a innych
nie.

## Raport mobilny a komputerowy

Raport dla komputerów zwykle różni się od raportu dla urządzeń mobilnych. W tym przypadku
zidentyfikowano kilka dodatkowych problemów:

* **Ustaw prawidłowy rozmiar obrazów** — potencjalna oszczędność 48 KiB. Znacznik obrazu jest
w rzeczywistości zoptymalizowany za pomocą obrazów WebP o szerokości 768 i 1200 pikseli. Wygląda na to,
że potrzebne jest coś pomiędzy.

## Dostępność

* **Odnośniki nie mają rozpoznawalnej nazwy** Dotyczy to strzałek w lewo i w prawo na dole strony,
które służą do przechodzenia do przodu lub do tyłu. Tekst pominięto, aby uniknąć problemów z tłumaczeniem. Trzeba to jeszcze raz przemyśleć!
* **Elementy dotykowe nie mają wystarczającego rozmiaru ani odstępów** Dotyczy to
rozmiaru elementów menu w lewej i prawej kolumnie. Potrzebują większych odstępów w pionie — konieczna jest
modyfikacja CSS.

## Najlepsze praktyki i SEO

Chociaż zarówno w wersji mobilnej, jak i komputerowej uzyskały wynik 100, należy je sprawdzać ponownie
po każdej zmianie projektu.

## Podsumowanie

Wszystkie problemy w tej witrynie zostały naprawione z wyjątkiem rozdzielenia plików CSS i
minimalizacji małych plików JavaScript i CSS komponentów.
*Przetłumaczone przez openai.com*

