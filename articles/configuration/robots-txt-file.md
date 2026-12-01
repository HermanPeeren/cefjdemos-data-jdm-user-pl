<!--
{
    "source": "https://docs.joomla.org/Robots.txt_file",
    "title": "Plik robots.txt",
    "description": " ",
    "author": ""
}
-->

## Informacje o robotach

Roboty internetowe, znane również jako crawlery, wędrowcy internetowi lub pająki, to
programy, które automatycznie przemierzają internet. Wśród wielu zastosowań wyszukiwarki
używają ich do indeksowania zawartości internetu.

Plik robots.txt implementuje
[Protokół wykluczania robotów](https://en.wikipedia.org/wiki/Robots_exclusion_standard),
który pozwala administratorowi witryny określić, które części witryny nie powinny
być sprawdzane przez określone agenty użytkownika robotów. Na przykład dostęp do
zawartości stron publicznych jest zwykle dozwolony, ale dostęp do katalogów cgi,
prywatnych i tymczasowych, których stron nie należy indeksować, jest często zabroniony.

## Gdzie umieścić plik *robots.txt*

Standardowy plik *robots.txt* jest dołączony do katalogu głównego Joomla. Plik
*robots.txt* musi znajdować się w katalogu głównym domeny lub subdomeny i
musi nosić nazwę `robots.txt`.

### Joomla w podkatalogu

Plik robots.txt znajdujący się w podkatalogu jest nieprawidłowy. Roboty sprawdzają
ten plik wyłącznie w katalogu głównym domeny. Jeśli witryna Joomla jest
zainstalowana w podkatalogu, takim jak *example.com/joomla/*, plik
*robots.txt* **musi** zostać przeniesiony do katalogu głównego witryny:
*example.com/robots.txt*.

**Uwaga:** W pliku robots.txt nazwa podkatalogu **musi** poprzedzać wszystkie
zabronione ścieżki Joomla. Na przykład regułę zabraniającą dostępu do katalogu `/administrator/`
**należy** zmienić tak, aby brzmiała `Disallow: /joomla/administrator/`.

## Zawartość pliku *robots.txt* Joomla

Oto zawartość [standardowego pliku robots.txt Joomla](https://raw.githubusercontent.com/joomla/joomla-cms/refs/heads/5.2-dev/robots.txt.dist):

```
# If the Joomla site is installed within a folder
# eg www.example.com/joomla/ then the robots.txt file
# MUST be moved to the site root
# eg www.example.com/robots.txt
# AND the joomla folder name MUST be prefixed to all of the
# paths.
# eg the Disallow rule for the /administrator/ folder MUST
# be changed to read
# Disallow: /joomla/administrator/
#
# For more information about the robots.txt standard, see:
# https://www.robotstxt.org/orig.html

User-agent: *
Disallow: /administrator/
Disallow: /api/
Disallow: /bin/
Disallow: /cache/
Disallow: /cli/
Disallow: /components/
Disallow: /includes/
Disallow: /installation/
Disallow: /language/
Disallow: /layouts/
Disallow: /libraries/
Disallow: /logs/
Disallow: /modules/
Disallow: /plugins/
Disallow: /tmp/
```

## Wykluczanie robotów

Możesz wykluczyć katalogi lub zablokować robotom dostęp do swojej witryny, dodając
regułę Disallow do pliku *robots.txt*. Na przykład, aby uniemożliwić robotom
odwiedzanie katalogu */tmp*, dodaj tę regułę:

    Disallow: /tmp/

Zobacz także:

- [Blokowanie dostępu do treści](https://support.google.com/webmasters/topic/4598466?hl=en&amp;ref_topic=9427949)
  w Centrum pomocy Google.

## Sprawdzanie składni

Do sprawdzania składni możesz użyć walidatora plików *robots.txt*. Wypróbuj
jedno z poniższych narzędzi:

- [Przetestuj plik <em>robots.txt</em> za pomocą narzędzia robots.txt Tester](https://support.google.com/webmasters/answer/6062598) firmy Google.
- [<em>robots.txt</em> Checker](http://www.searchenginepromotionhelp.com/m/robots-text-tester/robots-checker.php) firmy Search Engine Promotion Help.

### Informacje ogólne

- [The Web Robots Pages](http://www.robotstxt.org/) to główna witryna poświęcona plikom *robots.txt*.
- [A Standard for Robot Exclusion](http://www.robotstxt.org/orig.html) to oryginalny standard.
- [Specyfikacje znacznika meta robots, data-nosnippet i X-Robots-Tag](https://developers.google.com/search/docs/advanced/robots/robots_meta_tag)

*Przetłumaczone przez openai.com*

