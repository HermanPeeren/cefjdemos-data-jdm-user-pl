<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=performance&filename=accessibility-checker.md",
    "title": "Kontroler dost\u0119pno\u015bci",
    "description": " ",
    "author": ""
}
-->

## System — Joomla Accessibility Checker

To podstawowy dodatek, którego można używać do sprawdzania dostępności podczas
tworzenia treści artykułów. Poniższy zrzut ekranu przedstawia niektóre ustawienia
dodatku:

![Ustawienia formularza dodatku](../../../pl/images/performance/accessibility-checker/01-jooa11y-plugin.png)

Po ustawieniu opcji **Zawsze pokazuj** na *Włączone* ikona raportu pojawia się na każdej
stronie witryny. Jest to przydatne podczas tworzenia, ale nigdy nie powinno być
włączone w działającej witrynie. Ustaw tę opcję na *Wyłączone*!

Po ustawieniu opcji *Zawsze pokazuj* na *Włączone* na każdej stronie witryny w
prawym dolnym rogu znajduje się ikona z liczbą problemów. Poniższy zrzut ekranu
przedstawia ikonę wybraną w celu wyświetlenia panelu informacyjnego. Zawiera on
zarys strony, uwagi dotyczące czytelności oraz ostrzeżenia, które można wybierać
pojedynczo. Oto kilka przykładów:

![Sprawdzanie dostępności witryny](../../../pl/images/performance/accessibility-checker/02-jooa11y-problem-1.png)

![Sprawdzanie dostępności edytora](../../../pl/images/performance/accessibility-checker/03-jooa11y-problem-2.png)

## Rozwiązywanie problemów

Accessibility Checker to narzędzie służące do identyfikowania problemów. Nie
naprawia ono problemów — to należy do Ciebie. Kontroler ma kilka ustawień, które
można włączać i wyłączać zależnie od potrzeb. Obejmują one kontrast, etykiety
formularzy, linki (zaawansowane) AAA, czytelność AAA, tryb ciemny oraz filtr
kolorów z symulacją czterech rodzajów zaburzeń widzenia barw.

Więcej informacji znajdziesz w sekcji Przegląd Sa11y

Na przykład w przypadku czytelności wyświetlany jest następujący komunikat:

> Sa11y może oszacować wynik czytelności na podstawie wszystkich akapitów i treści
> list. Dobry wynik czytelności wskazuje, że tekst jest zrozumiały i łatwy do
> przyswojenia. Opiera się on na średniej długości zdań i słów na stronie,
> z wykorzystaniem formuły znanej jako test łatwości czytania Flescha
> (Wikipedia). „Dobry” wynik czytelności mieści się w zakresie od 60 do 100.
> Czasami osiągnięcie dobrego wyniku czytelności może być trudne. Na większości
> stron może pojawić się komunikat „trudne”. Pamiętaj, że ta funkcja służy
> wyłącznie do szacowania czytelności treści. Należy jej używać tylko jako
> punktu odniesienia, a nie jako wskaźnika zgodności. Sa11y oblicza wynik
> czytelności na podstawie całej zawartości akapitów (znaczników `<p>`) i list
> (znaczników `<li>`). Niski wynik nie wpływa na stan zaliczenia lub niezaliczenia
> w Sa11y.

*Przetłumaczone przez openai.com*