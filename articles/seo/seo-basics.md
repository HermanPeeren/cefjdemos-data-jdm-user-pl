<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=seo&filename=seo-basics.md",
    "title": "Podstawy SEO",
    "description": " ",
    "author": ""
}
-->

## Definicja

Optymalizacja dla wyszukiwarek internetowych to proces ulepszania szerokiego zakresu cech witryny internetowej w celu poprawy pozycji, na której jest ona klasyfikowana w wyszukiwarkach.

Proces optymalizacji witryny jest wieloaspektowy, ponieważ na pozycję strony w wyszukiwarce wpływa wiele czynników.

- Zapewnienie odpowiedniej struktury treści za pomocą semantycznego kodu HTML
- Poprawa jakości treści poszczególnych stron.
- Zapewnienie, że witryna może szybko obsługiwać żądania.
- Włączenie przyjaznych wyszukiwarkom adresów URL, aby adresy stron były *czytelne dla ludzi*.
- Dodanie kontekstowych znaczników semantycznych za pomocą danych Schema.

Źródło: [Przewodnik dla początkujących dotyczący optymalizacji pod kątem wyszukiwarek (SEO)](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)

## Struktura witryny i opisowe adresy URL

Na początku istnienia Internetu witryny były zorganizowane jako pojedyncze pliki HTML w hierarchii drzewa. Niektóre witryny nadal są tak zorganizowane. Systemy CMS działają inaczej. Poszczególne strony są składane z treści przechowywanych w tabelach bazy danych. Adresy URL dla pierwszego i drugiego rozwiązania różnią się, na przykład mogą wyglądać tak:

```
https://www.example.com/user/seo/seo-basics.html
https://www.example.com/index.php?option=com_jdocmanual&view=manual&manual=user&heading=seo&filename=seo-basics
```

Oczywiście pierwszy z nich łatwiej zapamiętać i wpisać. Wyszukiwarki preferują takie adresy.

W systemie CMS Joomla adres URL pierwszego rodzaju można skonfigurować w następujący sposób:

1. Utwórz kategorię treści o nazwie **User**.
2. Utwórz kategorię treści o nazwie **SEO**, która jest podrzędna wobec *User*.
3. Utwórz artykuł i przypisz go do kategorii *SEO*.
4. Utwórz element menu **User** typu **Lista kategorii* przy użyciu kategorii *User*.
5. Utwórz element menu **SEO** typu **Lista kategorii** przy użyciu kategorii *SEO*.
6. Skonfiguruj funkcje SEO Joomla w sekcji *Konfiguracja globalna*.

Przetestuj to za pomocą adresu URL SEO: przejdź przez listy User i SEO do strony Podstawy SEO. Okruszki powinny wyświetlać: `You are here: Home / User / SEO / SEO Basics`. Jednak nie stanie się tak, jeśli utworzysz element menu typu Pojedynczy artykuł dla *SEO Basics*!

## Ograniczanie duplikacji

Problem z systemami CMS polega na tym, że ta sama treść może być dostępna pod różnymi adresami URL. W powyższym przykładzie oba adresy URL będą działać (ale nie w tej witrynie), podobnie jak `https://example.com/index.php?option=com_content&view=category&id=18&ItemID=17`. Tylko jeden z nich powinien być rozpoznawany przez wyszukiwarki i ustawiony jako **kanoniczny** adres URL. Ale który i jak?

Wtyczka **System - SEF** zapewnia pewną pomoc. Ma trzy ustawienia:

- **Domena witryny** Jeśli witryna jest dostępna za pośrednictwem więcej niż jednej domeny, wprowadź tutaj preferowaną domenę (czasami określaną jako kanoniczna). **Uwaga:** `https://example.com` i `https://www.example.com` to różne domeny.
- **Ścisła obsługa index.php** Ta opcja umożliwia bardziej rygorystyczną obsługę `index.php` w adresach URL, gdy w Konfiguracji globalnej włączona jest opcja **Używaj przepisywania adresów URL**. Usunie `index.php`, jeśli adres URL nadal je zawiera, i przekieruje przychodzące żądania z `index.php` do wersji bez `index.php`.
- **Końcowy ukośnik adresów URL** Wymuś, aby Joomla używała wyłącznie adresów URL z końcowym ukośnikiem lub bez niego. Po ustawieniu ta opcja wymusi właściwy adres URL za pomocą przekierowań i jest stosowana tylko wtedy, gdy opcja „Dodaj przyrostek do adresu URL” jest wyłączona.

W przeciwnym razie zapoznaj się z wyjaśnieniem dotyczącym **znaczników kanonicznych** autorstwa [Daniela Morella](https://www.danielmorell.com/blog/how-to-create-joomla-canonical-tags).

## Jakość treści

Spraw, aby to, co piszesz, było interesujące i łatwe do przeczytania. Długie akapity często przytłaczają i są trudne do czytania. Jednozdaniowe akapity wyglądają niewłaściwie! Być może powinny być listami punktowanymi. Staraj się, aby akapity miały około trzech wierszy. Przeczytaj to, co napisałeś, i usuń wszystkie niepotrzebne słowa.

Dbaj o aktualność treści i unikaj kopiowania informacji z innych witryn. Jeśli to możliwe, weryfikuj swoje treści.

### Semantyczny HTML

Treść powinna składać się z hierarchii nagłówków i akapitów oraz innych wymaganych elementów (list, tabel itd.). Nie myl struktury z wyglądem — nie używaj więc nagłówka do pogrubiania tekstu ani pogrubionego tekstu do tworzenia nagłówka. Oto przykład semantycznego oznaczenia artykułu:

```html
  <h2>Using headings</h2>
  <p>This is an article about the importance of headings.</p>

  <h2>Why use headings?</h2>
  <p>It is important to use headings so that search engine bots can tell what
  is an <strong>important</strong> part of your article.</p>

  <h3>Types of headings</h3>
  <p>You can use set types of headings, but they should be ordered, and
  structured, within your page.  H1 will be the page title inserted by Joomla,
  with H2 being used for sub-headings of the page.  Any headings within your
  sub-headings should cascade using H3, H4, and H5 as appropriate.</p>

  <h2>Is it hard to implement headings?</h2>
  <p>It is really easy to implement headings, you just use the appropriate
  HTML code.</p>
```

Zwróć uwagę, że *Tytuł* artykułu stanie się nagłówkiem `<h1>`, jeśli będzie to konieczne, dlatego nie używaj go w treści artykułu.

## Przewiduj wyszukiwane hasła

Wybieraj jednoznaczne tytuły stron i nagłówki w obrębie stron. Na przykład, jeśli nie wiesz, czym jest *semantyczny HTML*, lub chcesz uzyskać więcej informacji na ten temat, będą to słowa, które wpiszesz do wyszukiwarki. Pomyśl o osobach, które mogą być zainteresowane dostarczanymi przez Ciebie informacjami. Czego będą szukać? Pamiętaj jednak, aby tytuły i nagłówki były stosunkowo krótkie — niektóre źródła zalecają nie więcej niż 60 znaków.

## Ostrożnie z reklamami

Nic nie zniechęca odwiedzających witrynę bardziej niż reklamy pojawiające się tu, tam i wszędzie oraz przesuwające właściwe informacje przed oczami użytkownika. Reklamy zmieniające się co kilka sekund również irytują i obciążają zasoby użytkownika końcowego. Wiele osób będzie korzystać z blokad reklam!

## Ostrożnie z linkami

Linki są zarówno błogosławieństwem, jak i przekleństwem! Mogą pozytywnie lub negatywnie wpływać na ocenę SEO witryny, zależnie od tego, czy prowadzą do wiarygodnych, czy niewiarygodnych źródeł. Trzeba je również utrzymywać. Możesz mieć linki do wewnętrznych lub zewnętrznych artykułów, które zniknęły, zawierają nieaktualne informacje lub nie są już istotne. Najlepsza rada: umieszczaj link, jeśli strona docelowa przynosi odwiedzającym witrynę rzeczywistą korzyść, i używaj atrybutu linku `nofollow`, jeśli nie chcesz, aby witryna docelowa była kojarzona z Twoją witryną.

Dostępnych jest wiele narzędzi do sprawdzania linków — niektóre są bezpłatne lub oferują model freemium, a inne są płatne, często jako część usługi monitorowania witryny.

## Tytuł i opis strony

W elemencie `<head>` każdej strony powinien znajdować się znacznik `<title>` oraz znacznik `<description>`. Joomla bardzo ułatwia ustawienie innego tytułu dla każdej strony. Niestety równie łatwo można pominąć ustawienie odpowiedniego tytułu i opisu na każdej stronie.

Jako przykład weźmy wspomnianą wcześniej stronę listy kategorii **SEO**. W źródle strony `<title>` ma wartość **SEO**, a element `<description>` nie występuje. W formularzu **Menu: Edytuj pozycję** dla tej pozycji menu znajduje się karta **Wyświetlanie strony** z polem **Tytuł strony w przeglądarce**. Wpisz tam `SEO - Lista artykułów`, a właśnie ten tekst pojawi się w znaczniku `<title>` oraz na karcie przeglądarki.

Na karcie **Metadane**, po ustawieniu pola **Opis meta** na `Lista artykułów na temat optymalizacji dla wyszukiwarek.` dokładnie ten tekst pojawi się w polu `<description>`. Opis jest czasami używany wraz z tytułem strony w wynikach wyszukiwania, dlatego warto zadbać o jego adekwatność.

Więcej informacji:
* Artykuł w magazynie: [Joomla SEO title tags](https://magazine.joomla.org/all-issues/september/joomla-seo-title-tags)
* [Explore the Core: Native SEO Options](https://magazine.joomla.org/all-issues/june/explore-the-core-native-seo-options)

## Optymalizuj obrazy

Nie trzeba dodawać, że atrakcyjne obrazy mogą znacznie uatrakcyjnić witrynę. Jednak zbyt duża liczba zbyt dużych obrazów może skutkować karami SEO. Oto kilka wskazówek:

- Umieszczaj obrazy obok tekstu, który ilustrują.
- Używaj opisowego tekstu **alt**.
- W nazwach obrazów używaj słów oddzielonych myślnikami, na przykład cat-on-hot-tin-roof.jpg.
- Używaj odpowiedniego typu obrazu do danego zastosowania: png w przypadku plakatów, jpg w przypadku fotografii.
- Używaj responsywnych obrazów — istnieje [wtyczka Joomla](https://responsive-images.dgrammatiko.dev/), która dynamicznie tworzy wersje webp obrazów png i jpg w kilku rozmiarach.

*Przetłumaczone przez openai.com*