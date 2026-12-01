<!--
{
    "source": "https://docs.joomla.org/J4.x:Articles_and_categories",
    "title": "Podstawowe poj\u0119cia",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Aby rozpocząć pracę z Joomla, należy poznać niektóre z podstawowych elementów składowych: artykuły, kategorie, pozycje menu, menu i moduły. Zostały one tutaj krótko opisane, jeśli chcesz przejść do działania i utworzyć własne treści.

## Artykuły

W Joomla! artykuł to samodzielna jednostka informacji pisemnej przeznaczona do wyświetlenia w witrynie internetowej. Zwykle zawiera tekst, ale może również zawierać obrazy i inne rodzaje treści. W przypadku wielu witryn Joomla! artykuły stanowią większość prezentowanych informacji.

Należy pamiętać, że treść witryny jest całkowicie oddzielona od jej formatowania, czyli od sposobu, w jaki wygląda ona na stronie. Dlatego najlepiej postrzegać artykuły jako czystą treść, niezależną od sposobu prezentacji. Ten sam artykuł może być wyświetlany przy użyciu różnych czcionek, kolorów, nagłówków i tła, a także w różnych miejscach na stronie — wszystko zależy od innych ustawień w systemie CMS Joomla!.

## Kategorie

Wyobraź sobie bibliotekę bez systemu klasyfikacji: książki są po prostu układane na półkach w kolejności, w jakiej do niej trafiają. Nie jest to zbyt pomocne, jeśli biblioteka ma miliony książek, a Ty szukasz czegoś na temat historii, ogrodnictwa lub nauki. Taki sam argument dotyczy artykułów. Jeśli masz dziesiątki, setki lub tysiące artykułów, naprawdę potrzebujesz metody ich klasyfikowania, aby łatwo znaleźć to, czego potrzebujesz. Do tego właśnie służą kategorie.

Kategoria Joomla! może zawierać zarówno artykuły, jak i kategorie w strukturze przypominającej drzewo. Jeśli kategoria znajduje się w innej kategorii, nazywa się ją podkategorią tej kategorii. Podkategorie również mogą mieć własne podkategorie, chociaż mało prawdopodobne jest, aby potrzebna była struktura głębsza niż trzy lub cztery poziomy.

Na przykład, jeśli artykuły dotyczą przyrody, możesz sklasyfikować je w następujący sposób:

- Zwierzęta
  - Ptaki
    - Jastrzębie
    - Zięby
    - Mewy
  - Ssaki
    - Małpy człekokształtne
    - Małpy
    - Gryzonie
- Rośliny
  - Kwiaty
    - Stokrotki
    - Róże
  - Drzewa
    - Dęby
    - Wiązy

W tym przykładzie kategoria Zwierzęta może zawierać artykuły o zwierzętach ogólnie, a także podkategorie dla artykułów dotyczących różnych rodzajów zwierząt.

Kategorie umożliwiają również wybranie artykułów, które mają być wyświetlane na poszczególnych stronach witryny. Dlatego możesz chcieć umieścić w tej samej kategorii wszystkie artykuły, które mają znajdować się na tej samej stronie.

Artykuł może znajdować się tylko w jednej kategorii w drzewie kategorii. Możesz na przykład mieć kategorię o nazwie Rośliny, a w niej podkategorię o nazwie Drzewa i inną o nazwie Kwiaty. Artykuły o kwiatach zostaną przypisane do kategorii Kwiaty, a artykuły o drzewach — do kategorii Drzewa. Nie można umieścić jednego artykułu jednocześnie w kategoriach Kwiaty i Drzewa. Jeśli masz artykuł dotyczący obu tych tematów, umieść go w kategorii Rośliny. W niektórych sytuacjach możesz potrzebować bardziej elastycznego sposobu klasyfikowania artykułów. Właśnie wtedy przydatne są tagi. Zostały one omówione w innym miejscu.

Kategorie są również używane przez inne komponenty, w tym Banery, Kontakty i Kanały informacyjne. Kategorie te są całkowicie niezależne od kategorii artykułów i konfiguruje się je na innych stronach panelu administracyjnego Joomla! Dlatego gdy widzisz informacje o kategoriach, mogą one dotyczyć kategorii artykułów albo kategorii przeznaczonych dla tych innych komponentów.

## Pozycje menu

Nowe artykuły mogą nie być widoczne w witrynie. Do kontrolowania ich wyświetlania potrzebne są pozycje menu. Pozycje menu są podstawowymi jednostkami nawigacji w witrynie Joomla! Po przejściu na stronę witryny większość pozycji menu prowadzi do innych stron tej witryny.

Istnieje wiele typów pozycji menu. Najprostszym z nich jest pozycja menu Pojedynczy artykuł, która prowadzi do strony zawierającej tylko jeden artykuł. Innym rodzajem pozycji menu jest Blog kategorii. Prowadzi on do strony wyświetlającej wszystkie artykuły z danej kategorii. W obu przypadkach adres URL strony docelowej jest określany przez pozycję menu. Układ strony docelowej (czyli sposób organizacji treści na stronie) również jest określany przez pozycję menu. Na przykład w przypadku Blogu kategorii można wyświetlić wprowadzenie do każdego artykułu. Te wprowadzenia nazywane są zajawkami. Zajawki można wyświetlać w jednej lub kilku kolumnach. Można również dostosować ich kolejność. Artykuły mogą być wyświetlane chronologicznie, począwszy od najnowszego. W takim przypadku po przypisaniu nowego artykułu do wybranej kategorii zostanie on automatycznie wyświetlony na stronie jako pierwszy artykuł.

Strona główna witryny jest często pozycją menu typu Blog kategorii albo pozycją menu typu Wyróżnione artykuły.

## Menu

Menu to kontener na pozycje menu. Standardowa instalacja Joomla! tworzy dla Ciebie Menu główne z pojedynczą pozycją menu oznaczoną jako Strona główna. W wielu przypadkach będziesz używać tylko jednego menu, ale możesz mieć ich więcej. Menu mogą mieć strukturę drzewa, w której niektóre pozycje są nadrzędne względem innych.

## Moduły

Moduły to niewielkie rozszerzenia używane do specjalnych celów. Aby wyświetlić menu na stronie internetowej, należy przypisać je do modułu menu. Następnie można określić położenie menu na stronie (nad, pod lub obok głównej zawartości strony). Formularz logowania to inny typ modułu, często wyświetlany po prawej stronie głównej zawartości strony.

*Przetłumaczone przez openai.com*