<!--
{
    "source": "https://docs.joomla.org/Using_A_Sitemap",
    "title": "Korzystanie z mapy witryny",
    "description": " ",
    "author": ""
}
-->

## Korzystanie z mapy witryny

Chociaż wyszukiwarki zazwyczaj mogą znaleźć Twoje strony dzięki temu, że są
połączone z innymi miejscami w internecie, dobrą praktyką jest utworzenie
mapy witryny, która zapewnia wyszukiwarkowym „botom” listę stron w Twojej
witrynie — można ją traktować jak mapę pomagającą znaleźć całą zawartość
witryny. Mapy witryn są ważne nie tylko dla wyszukiwarek, lecz także bardzo
pomocne dla osób z niepełnosprawnościami, które mogą potrzebować prostego
interfejsu do przeglądania struktury witryny i poruszania się po niej bez
korzystania ze struktur menu. <a href="https://www.w3.org/TR/WCAG20-TECHS/G63.html"
rel="nofollow noreferrer noopener">Nota grupy roboczej W3C dotycząca
map witryn</a>

Mapa witryny pełni kilka funkcji:

- Zapewnia uporządkowaną listę przedstawiającą przegląd całej zawartości
  witryny
- Umożliwia odwiedzającym szybkie zapoznanie się ze strukturą witryny
- Zapewnia alternatywny sposób poruszania się po witrynie bez
  konieczności korzystania ze złożonych struktur menu
- Zapewnia wyszukiwarkom możliwość znalezienia zawartości, która może
  nie być dostępna za pośrednictwem struktur menu (np. stron docelowych)

### Rodzaje map witryn

Możliwe jest udostępnianie map witryn dla określonych rodzajów informacji,
w tym:

- Wideo <a href="https://support.google.com/webmasters/answer/80471"
  rel="nofollow noreferrer noopener">Pomoc Google dotycząca map witryn wideo</a>
- Obrazy <a
  href="https://support.google.com/webmasters/answer/answer.py?answer=178636"
]  rel="nofollow noreferrer noopener">Pomoc Google dotycząca map witryn obrazów</a>
- Aktualności <a href="https://support.google.com/news/publisher/answer/75717"
  rel="nofollow noreferrer noopener">Pomoc Google dotycząca map witryn wiadomości</a>
- Międzynarodowe <a
  href="https://support.google.com/webmasters/answer/2620865?hl=en&amp;ref_topic=2370587"
  rel="nofollow noreferrer noopener">Pomoc Google dotycząca międzynarodowych
  map witryn</a>

Te specjalistyczne mapy witryn umożliwiają udostępnianie informacji związanych
z określonym rodzajem mediów — na przykład za pomocą mapy witryny wideo można
podawać informacje o czasie trwania, kategorii i statusie odpowiedniości dla
rodzin; w mapach witryn obrazów można określić temat obrazu, licencję na jego
wykorzystanie oraz rodzaj obrazu.

### Tworzenie mapy witryny

W przypadku witryny statycznej utworzenie mapy witryny polega po prostu na
ręcznym utworzeniu pliku XML zgodnie z odpowiednimi standardami i zapisaniu go
jako pliku XML. W przypadku witryny dynamicznej, której zawartość regularnie
się zmienia, nie jest to właściwie możliwe — za każdym razem, gdy dodasz nową
zawartość, trzeba byłoby ręcznie aktualizować plik mapy witryny!

Z tego powodu w katalogu rozszerzeń Joomla dostępnych jest kilka rozszerzeń map
witryn (<a
href="https://extensions.joomla.org/category/structure-a-navigation/site-map"
rel="noreferrer noopener">Kategoria map witryn w katalogu rozszerzeń Joomla</a>),
które umożliwiają dynamiczne tworzenie mapy witryny zgodnej ze standardami map
witryn oczekiwanymi przez wyszukiwarki.
<a href="https://www.sitemaps.org/"
rel="nofollow noreferrer noopener">Protokół map witryn</a>

Większość tych rozszerzeń działa poprzez wybór pozycji menu, które mają zostać
uwzględnione w mapie witryny, oraz określenie, jak często się zmieniają (zobacz
Częstotliwość aktualizacji). Możliwe jest również uwzględnienie podstron z tych
pozycji menu (na przykład pozycja menu może prowadzić do strony bloga kategorii,
ale możesz chcieć wyświetlić wszystkie artykuły widoczne na tej stronie jako
osobne pozycje — innym przykładem może być pozycja menu wskazująca stronę
kategorii sklepu, a w mapie witryny chcesz umieścić kategorię, a następnie każdy
znajdujący się w niej produkt jako osobny odnośnik).

### Częstotliwość aktualizacji

Chociaż możesz ręcznie określić w mapie witryny, jak często roboty wyszukiwarek
powinny odwiedzać Twoją witrynę, większość wyszukiwarek ma wbudowane systemy,
które automatycznie dostosowują częstotliwość ponownych wizyt na podstawie tego,
jak często zmieniała się dana strona.

Na przykład jeśli poinformujesz boty wyszukiwarki, aby odwiedzały Twoją stronę
codziennie, ale podczas wizyty przez tydzień nic się na niej nie zmieniło, mogą
odpowiednio dostosować częstotliwość ponownych wizyt i nie wracać tak często,
jak je o to prosiłeś. W razie potrzeby możesz za pośrednictwem różnych portali
dla webmasterów poprosić o zmianę częstotliwości ponownych wizyt.

Sugeruje to zatem, że jeśli Twoja zawartość regularnie się zmienia, Twoja
witryna będzie „skanowana” częściej — dzięki temu zawartość zostanie
zaindeksowana szybciej niż w przypadku witryn, które często się nie zmieniają.

Zazwyczaj rozsądne jest określenie rzadszego indeksowania stron statycznych niż
tych, które regularnie się zmieniają. Na przykład statyczny artykuł tekstowy
może mieć ustawioną częstotliwość aktualizacji raz w miesiącu, podczas gdy
strona bloga lub aktualności może mieć ustawioną częstotliwość aktualizacji raz
dziennie albo raz w tygodniu, w zależności od tego, jak często dodajesz nową
zawartość.

### Mapy witryny HTML

Mapa witryny HTML to zasadniczo spis treści witryny, który można
udostępnić odwiedzającym witrynę. Służy to dwóm celom:

1.  Zapewnia miejsce, z którego odwiedzający mogą łatwo przejść do
    dowolnej treści w witrynie, nawet jeśli nie jest ona łatwo dostępna
    za pomocą innych elementów nawigacyjnych witryny
2.  Zapewnia centralne repozytorium odnośników do treści w witrynie,
    które może być łatwo indeksowane przez wyszukiwarki
3.  Umożliwia użytkownikom z niepełnosprawnościami szybkie poruszanie się
    po witrynie za pomocą prostej listy odnośników zamiast złożonych menu

Co najmniej mapa witryny powinna zawierać odnośniki do głównych sekcji i stron
witryny, ale im bardziej szczegółowa będzie, tym lepiej.

Dostępne są wspomniane wcześniej rozszerzenia, które automatycznie tworzą mapy
witryny na podstawie treści Joomla.

### Mapy witryny XML

Mapy witryny XML to łatwy sposób dla webmasterów na informowanie wyszukiwarek
o nowych i istniejących stronach w ich witrynach, które są dostępne do
indeksowania. W najprostszej postaci mapa witryny jest plikiem XML zawierającym
adresy URL witryny wraz z dodatkowymi metadanymi dotyczącymi każdego adresu URL
(kiedy został ostatnio zaktualizowany, jak często zwykle się zmienia i jak
ważny jest w porównaniu z innymi adresami URL w witrynie), aby wyszukiwarki
mogły inteligentniej indeksować witrynę.

Korzystanie z protokołu map witryny nie gwarantuje, że strony internetowe
zostaną uwzględnione w wyszukiwarkach, ale dostarcza robotom indeksującym
wskazówek, które pomagają lepiej indeksować witrynę.

1.  Mapa witryny XML zawiera listę odnośników do treści w witrynie,
    które mogą być łatwo indeksowane przez wyszukiwarki
2.  Możliwe jest tworzenie określonych map witryny XML dla wiadomości,
    adresów URL mobilnych, obrazów i filmów

Dostępne są rozszerzenia, które automatycznie tworzą mapy witryny XML
na podstawie treści Joomla.

*Przetłumaczone przez openai.com*