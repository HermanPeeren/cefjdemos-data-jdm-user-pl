<!--
{
    "source": "https://docs.joomla.org/J4.x:Media:_Uploading_SVG_files",
    "title": "Przesy\u0142anie plik\u00f3w SVG",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Pliki SVG (Scalable Vector Graphics) nie są domyślnie obsługiwane w Joomla.
Aby komponent Media mógł je obsługiwać, należy wykonać kilka czynności.

## Opcje mediów

W menu administratora:

* Wybierz **Media** z *Panelu głównego* lub z menu *Treść*.
* Wybierz przycisk **Opcje** z *paska narzędzi* Mediów.

Należy zaktualizować 3 pola — wszystkie są listami rozdzielanymi przecinkami, więc
wystarczy dodać przecinek oraz odpowiednią wartość:

- W polu *Dozwolone rozszerzenia* dodaj na końcu już dostępnej
  listy: `,svg`.
- W polu *Dozwolone rozszerzenia obrazów* dodaj na końcu już dostępnej
  listy: `,svg`.
- W polu *Dozwolone typy MIME* dodaj na końcu już dostępnej listy:
  `,image/svg+xml`.
- **Zapisz i zamknij**

Od tej pory powinno być możliwe przesyłanie plików SVG do Menedżera
mediów. Chyba że...

## Joomla nadal uniemożliwia przesyłanie plików SVG?

SVG nie jest rastrowym formatem obrazu (takim jak pliki PNG, które zawierają piksele),
lecz jest zapisany w XML (Extensible Markup Language). Jest oparty na tekście,
może być używany bezpośrednio w DOM (Document Object Model), CSS może zmieniać
właściwości, a JavaScript może dodawać interaktywność.

W związku z tym pliki SVG są podatne na wszystkie wzorce ataków związanych z XML:

- Cross-site scripting — czyli XSS (za pośrednictwem znacznika `<script>` i zdarzeń).
- Wstrzyknięcia HTML (za pośrednictwem elementu `<foreignObject>` — foreignObject umożliwia
  dołączanie elementów z innej przestrzeni nazw XML).
- Odmowa usługi (jeśli element `<xlink:href>` zostanie niewłaściwie użyty).

Od Joomla 4.1 do sprawdzania zawartości każdego pliku SVG przesyłanego za pośrednictwem
Menedżera mediów używane jest narzędzie do oczyszczania. Reguły są rygorystyczne i zapewniają,
że pliki nie mogą zaszkodzić witrynie. Dlatego niektóre pliki mogą wymagać ręcznego
**oczyszczenia** (pamiętaj, że pliki SVG są plikami tekstowymi i można je edytować w edytorze
tekstu) lub użycia zewnętrznego narzędzia, zanim będzie można je pomyślnie przesłać.

**Wskazówka:** te witryny oczyszczają pliki SVG utworzone w programie *Inkscape*:

* [Test oczyszczania SVG](https://svg.enshrined.co.uk/)
* [Oczyszczanie i optymalizacja SVG](https://iconly.io/tools/svg-cleaner)
* [SVGminify.com](https://www.svgminify.com/)

*Przetłumaczone przez openai.com*