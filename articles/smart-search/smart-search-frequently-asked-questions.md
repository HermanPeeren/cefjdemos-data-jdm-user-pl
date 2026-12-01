<!--
{
    "source": "https://docs.joomla.org/Smart_Search_Frequently_Asked_Questions",
    "title": "FAQ dotycz\u0105ce inteligentnego wyszukiwania",
    "description": " ",
    "author": ""
}
-->

## Dlaczego warto używać inteligentnego wyszukiwania?

Technologia wyszukiwania znacznie się rozwinęła na przestrzeni lat od czasu
uruchomienia Joomla, a mimo to standardowy, podstawowy komponent
wyszukiwania niewiele się w tym czasie zmienił. Nadal jest bardzo
prymitywny i nie oferuje funkcji wyszukiwania, których użytkownicy
witryn internetowych zdążyli oczekiwać, szczególnie biorąc pod uwagę
powszechność zaawansowanych wyszukiwarek, takich jak Google. Inteligentne
wyszukiwanie pozwala zintegrować część tych bardziej zaawansowanych
funkcji z witryną internetową.

## Dlaczego warto utworzyć dodatek inteligentnego wyszukiwania?

Zasadniczo, jeśli masz rodzaj treści, który nie jest obsługiwany przez
podstawowe komponenty Joomla, a chcesz umożliwić odwiedzającym witrynę
wyszukiwanie tych treści, musisz napisać dodatek inteligentnego
wyszukiwania, aby je obsługiwał. Załóżmy na przykład, że masz komponent,
który przechowuje informacje o różnych gatunkach zwierząt. Komponent
utrzymuje tabelę bazy danych zawierającą pola takie jak nazwa naukowa,
nazwa zwyczajowa, klasyfikacja i opis. W takim przypadku musisz utworzyć
dodatek, który poinformuje indeksator inteligentnego wyszukiwania, jak
indeksować dane w tej tabeli. Oprócz indeksowania poszczególnych słów i
fraz możesz również sprawić, aby dodatek dodawał każdy rekord do mapy
treści, która w tym przypadku może obejmować
<a href="https://en.wikipedia.org/wiki/Taxonomy_(biology)"
rel="nofollow noreferrer noopener">klasyfikacje biologiczne: królestwo, typ,
gromada, rząd i rodzina</a>. Mapy treści można następnie wykorzystywać do
filtrowania wyników wyszukiwania.

## Czy można wybrać wiele węzłów z list rozwijanych filtrów?

Tak, inteligentne wyszukiwanie w pełni to obsługuje. Możesz nawet użyć
dowolnego interfejsu użytkownika, który zechcesz zaprojektować dla
filtrów. Wystarczy przyjrzeć się kodowi dostarczonemu w standardowym
module i komponencie strony frontowej, aby zobaczyć, jak należy to
zrobić.

## Mam dużą witrynę. Czy mogę używać inteligentnego wyszukiwania?

W przypadku dużych witryn lepszym rozwiązaniem może być dedykowana,
samodzielna wyszukiwarka, taka jak Solr, zamiast implementacji opartej
wyłącznie na PHP, używanej w inteligentnym wyszukiwaniu. W tej pierwszej
wersji zaawansowanego wyszukiwania w Joomla prawdopodobnie ujawnią się
problemy związane ze skalowaniem i wydajnością. Podczas aktualizowania
indeksu przy częstych zmianach treści mogą również wystąpić sytuacje
wyścigu. Oczekuje się, że problemy te zostaną dokładniej rozwiązane w
przyszłej wersji Joomla.

## Dlaczego inteligentne wyszukiwanie ma tak wiele tabel?

Inteligentne wyszukiwanie dodaje do instalacji Joomla całkiem sporo
nowych tabel, w tym 16 „tabel mapowania”. Tabele mapowania rozwiązują
relację wiele-do-wielu między terminami wyszukiwania a elementami treści,
które je zawierają. Teoretycznie te 16 tabel można połączyć w jedną, a
w przypadku małych witryn miałoby to znikomy wpływ. Jednak w przypadku
większych witryn miałoby to znaczny wpływ na wydajność, ponieważ tabela
mapowania zawierałaby bardzo dużą liczbę wpisów, a aktualizowanie tak
dużej tabeli może być czasochłonne.

## Dlaczego inteligentne wyszukiwanie zajmuje tak dużo miejsca na dysku?

Utrzymywanie indeksu terminów wyszukiwania wymaga sporo miejsca na
dysku, a jego zapotrzebowanie rośnie wraz z liczbą terminów zawartych w
elementach treści. Ponieważ indeksowane są również frazy, im są one
dłuższe, tym więcej miejsca na dysku jest wymagane. W inteligentnym
wyszukiwaniu w Joomla 2.5 maksymalna długość frazy została ustalona na
3 terminy jako rozsądny kompromis między użytecznością wyszukiwania a
wykorzystaniem miejsca na dysku. Prawdopodobnie w przyszłej wersji
inteligentnego wyszukiwania będzie to parametr, który będzie można
dostosować.

## Dlaczego wpisy w tabelach mapowania nie są równomiernie rozłożone?

Może dziwić, że liczba wpisów w każdej z tabel mapowania nie jest nawet
w przybliżeniu taka sama. Czy wydajność nie poprawiłaby się przy
równomiernym rozkładzie? W rzeczywistości nie, ponieważ między
wydajnością wstawiania a wydajnością wyszukiwania przy równomiernym
rozkładzie zachodzi kompromis — równomierny rozkład sprzyja pierwszej z
nich, ale szkodzi drugiej. Jest to obszar ciągłych badań, a liczba tabel
i algorytm rozkładu mogą ulec zmianie w świetle zdobytych doświadczeń.

## Dlaczego istnieje osobny dodatek treści inteligentnego wyszukiwania?

Jest to po prostu udogodnienie, które ułatwia włączanie lub wyłączanie
wszystkich dodatków inteligentnego wyszukiwania za pomocą jednej
operacji. Uznano to za pożądane, ponieważ inteligentne wyszukiwanie nie
jest domyślnie włączone w Joomla 2.5.

## Dlaczego dodatki inteligentnego wyszukiwania używają osobnych zdarzeń, takich jak *onFinderContentAfterSave*?

Inteligentne wyszukiwanie używa własnych zdarzeń, takich jak
onFinderContentAfterSave, zamiast ogólnego odpowiednika
onContentAfterSave, wyłącznie dla wygody, aby ułatwić włączanie lub
wyłączanie indeksowania inteligentnego wyszukiwania poprzez włączenie lub
wyłączenie pojedynczego dodatku.

## Dlaczego inteligentne wyszukiwanie nie jest domyślnie włączone w Joomla 2.5 i Joomla 3.x?

Ponieważ Joomla 2.5 jest ostatnią wersją z serii 1.x/2.x, musi zachować
wysoki stopień wstecznej kompatybilności z poprzednim wydaniem z tej
serii. Ponieważ inteligentne wyszukiwanie jest czymś zupełnie nowym i nie
ma żadnego podobieństwa do standardowego komponentu wyszukiwania z tej
ani wcześniejszych wersji, uznano, że ważne jest, aby użytkownicy
aktualizujący swoje witryny z wcześniejszych wersji nie byli zmuszani do
zmiany sposobu działania wyszukiwania. W istocie aktywacja inteligentnego
wyszukiwania powinna odbywać się w sposób dokładnie przemyślany.

## Dlaczego nie ma interfejsu API wyszukiwania?

W obecnej wersji inteligentnego wyszukiwania skupiono się na przeniesieniu
kodu ze starego komponentu JXtended Finder do najnowszej wersji Joomla.
Ponieważ kod ten był już uznawany za stabilny, a okno czasowe na jego
przeniesienie było krótkie, uznano, że gruntowny rozwój Findera wykracza
poza zakres wydania Joomla 2.5. W związku z tym kod korzysta z dodatków,
aby uniknąć wprowadzania zmian w podstawowym kodzie CMS, zamiast
opracowywać właściwy interfejs API wyszukiwania. Planujemy utworzyć taki
interfejs API w przyszłej wersji Joomla.

## Czy inteligentne wyszukiwanie obsługuje wyszukiwanie fasetowe?

Tak. Zaawansowane wyszukiwanie dostępne na stronie wyników wyszukiwania
oraz moduł inteligentnego wyszukiwania stanowią przykład filtrowania
wyników wyszukiwania w celu uzyskania wyszukiwania fasetowego. Nic nie
stoi na przeszkodzie, aby tworzyć własne warianty tych podstawowych
rozwiązań. Można na przykład zmienić proste listy rozwijane tak, aby
akceptowały wiele zaznaczeń, albo zastąpić listy rozwijane tablicą pól
wyboru.

## Dlaczego wyszukiwanie z użyciem symboli wieloznacznych nie jest obsługiwane?

Stare wyszukiwanie Joomla korzystało z bardzo prymitywnej metody
wyszukiwania opartej na wyszukiwaniu FULLTEXT udostępnianym przez bazę
danych. Metoda ta była bardzo nieefektywna, ale zapewniała prosty sposób
obsługi zapytań zawierających symbole wieloznaczne. Inteligentne
wyszukiwanie udostępnia funkcję autouzupełniania, która jest w praktyce
wyszukiwaniem symboli wieloznacznych wśród terminów indeksu, jednak pełne
wyszukiwanie z użyciem symboli wieloznacznych nie jest obsługiwane ze
względu na ryzyko przeciążenia serwera w przypadku niewłaściwego użycia
tej funkcji. W większości przypadków wyszukiwanie z użyciem symboli
wieloznacznych służy do uwzględniania odmian wyszukiwanego terminu. Na
przykład wyszukiwanie *juggl\** w celu znalezienia zarówno odniesień do
*juggling*, jak i *juggler*. Inteligentne wyszukiwanie stara się uniknąć
potrzeby korzystania z symboli wieloznacznych, obsługując zamiast tego
stemming, czyli sprowadzanie słów do wspólnego rdzenia. Słowa o tym samym
rdzeniu są uznawane za równoważne, dzięki czemu wyszukiwanie słowa
*juggler* zwróci również wystąpienia słowa *juggling* bez konieczności
używania symboli wieloznacznych.

## Czy inteligentnego wyszukiwania można używać w witrynach wielojęzycznych?

Tak, ale nadal pozostaje kilka kwestii do rozwiązania, zwłaszcza w
zakresie obsługi języków azjatyckich.

- Aby zawartość została poprawnie zindeksowana, należy upewnić się, że
  jest ona w całości zakodowana w UTF-8.
- Funkcja *Czy chodziło Ci o?* korzysta z funkcji Soundex w celu znajdowania
  fonetycznie podobnych fraz wyszukiwania. Soundex nie działa jednak
  dobrze w przypadku języków innych niż angielski, a dla wielu języków nie
  działa w ogóle. Obecnie analizujemy alternatywne metody zapewnienia
  tej funkcji.

Jeśli używasz inteligentnego wyszukiwania w witrynie wielojęzycznej i
napotkasz jakiekolwiek problemy, zgłoś je w systemie śledzenia zgłoszeń,
abyśmy mogli lepiej zrozumieć problemy wymagające rozwiązania.

## Czy dodatki Findera *jXTended* będą działać z inteligentnym wyszukiwaniem?

Nie. Dodatki Findera trzeba zaktualizować, aby działały z inteligentnym
wyszukiwaniem. Wprowadzenie zmian nie powinno być jednak trudne, a w
większości przypadków doprowadzi do znacznego zmniejszenia ilości kodu.
Jeśli przyjrzysz się obecnym dodatkom inteligentnego wyszukiwania,
powinieneś zauważyć, że aktualizacja dodatku Findera jest dość prosta.

*Przetłumaczone przez openai.com*