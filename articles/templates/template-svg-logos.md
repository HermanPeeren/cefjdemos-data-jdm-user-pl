<!--
{
    "source": "https://docs.joomla.org/J4.x:Template_SVG_Logos",
    "title": "Szablonowe logotypy SVG",
    "description": " ",
    "author": ""
}
-->

## Logo Cassiopeia

Domyślny szablon witryny Joomla 4, Cassiopeia, używa słowa CASSIOPEIA
jako logo marki. Pojawia się ono na górze każdej strony, chyba że ustawisz
opcję Markę na Nie w formularzu Szablony: Edytuj styl, na karcie
Zaawansowane, albo użyjesz tytułu zamiast grafiki. To słowo jest w rzeczywistości
plikiem Skalowanej Grafiki Wektorowej (SVG). Możesz wybrać alternatywną grafikę,
ale utworzenie i użycie alternatywnego logo SVG jest dość skomplikowane. Ten krótki zestaw
instrukcji może pomóc.

## Inkscape

Inkscape to aplikacja do grafiki wektorowej o otwartym kodzie źródłowym,
działająca na wielu platformach, co oznacza, że możesz pobrać ją bezpłatnie i używać
w systemie Linux, Mac lub Windows. Aby rozpocząć, przejdź do witryny Inkscape i pobierz
wersję dla swojego laptopa lub komputera stacjonarnego. Uruchom Inkscape i możesz już
utworzyć logo marki SVG. Poniższy zrzut ekranu przedstawia Inkscape w trakcie tworzenia
nowego logo SVG.

![tworzenie logo w Inkscape](../../../en/images/templates/template-svg-logos/01-templates-svg-logos-inkscape.png)

## Instrukcje

Na potrzeby tego artykułu potrzebne jest logo wyświetlające **GREEN CASSIOPEIA** w
takim samym rozmiarze jak **CASSIOPEIA** w domyślnym logo, czyli o wysokości 32 pikseli:

1.  Uruchom Inkscape, ustaw wygodny rozmiar okna, wybierz Widok /
    Powiększenie / Powiększ stronę
2.  Wybierz narzędzie Tekst, oznaczone literą A na lewym pasku narzędzi
3.  Wybierz Arial, Pogrubienie, 40 i px
4.  Przeciągnij, aby zdefiniować pole zajmujące większość szerokości strony
5.  Wpisz tekst: GREEN CASSIOPEIA
6.  Wybierz Widok / Powiększenie zaznaczenia
7.  Wybierz narzędzie Zaznaczanie, oznaczone strzałką — u góry lewego
    paska narzędzi
8.  Zablokuj wartości rozmiaru poziomego i pionowego — symbol kłódki na
    górnym pasku
9.  Ustaw jednostkę miary na px
10. Zmień wysokość na 32 — zobaczysz, że logo zmieni rozmiar
11. Wybierz Ścieżka / Obiekt na ścieżkę — nie będzie widocznej zmiany, ale słowa
    nie będą już tekstem
12. Wybierz Plik / Właściwości dokumentu
13. Wybierz Zmień rozmiar do zawartości
14. Pomniejsz widok, aby uzyskać lepszy podgląd
15. Ustaw Wypełnienie na biały — kliknij biały kwadrat na dolnej palecie
    kolorów
16. Plik / Zapisz jako
    local-site-root/images/headers/green-cassiopeia-optimised.svg
    1.  Jeśli zapiszesz plik w innym miejscu, do przesłania plików svg będziesz musieć
        użyć menedżera plików lub FTP. Komponent Media może używać plików SVG,
        ale obecnie nie będzie ich przesyłać.
17. Wybierz Zoptymalizowany SVG (.svg) z listy typów plików u dołu
    okna dialogowego Zapisywanie.
18. Zapisz, wybierz OK dla wszystkich ustawień domyślnych w formularzu
    Zoptymalizowane wyjście SVG
19. Ustaw niektóre opcje administratora Joomla, aby zezwolić na używanie plików SVG
20. Przejdź do Treść / Media / Opcje
    1.  Dopisz do Dozwolonych rozszerzeń: ,svg
    2.  Dopisz do Dozwolonych rozszerzeń obrazów (typy plików): ,svg
    3.  Dopisz do Dozwolonych typów MIME: ,image/svg+xml
21. Zapisz i zamknij
22. Przejdź do System / Szablony witryny / Opcje
    1.  Dopisz do Prawidłowych formatów obrazów: ,svg
23. Zapisz i zamknij
24. Przejdź do System / Style szablonów witryny
25. Wybierz swój szablon
26. Na karcie Zaawansowane, w polu Logo użyj opcji Wybierz, aby znaleźć nowo utworzone
    logo
27. Zapisz i odśwież stronę witryny

![wynik tworzenia logo w Inkscape](../../../en/images/templates/template-svg-logos/02-templates-svg-logos-inkscape-result.png)

*Przetłumaczone przez openai.com*