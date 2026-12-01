<!--
{
    "source": "https://docs.joomla.org/Smart_Search_content_change_test_plan",
    "title": "Plan test\u00f3w Smart Search",
    "description": " ",
    "author": ""
}
-->

Poniżej przedstawiono ogólny plan testów obejmujący (głównie) aktualizowanie
indeksu Smart Search, gdy występują różne rodzaje aktualizacji treści.

Smart Search należy przetestować dla każdego obsługiwanego podstawowego typu treści.
Są to:

- Artykuły
- Kategorie
- Kontakty
- Kanały informacyjne
- Łącza internetowe

Dla każdego z powyższych typów treści należy przetestować następujące elementy:

## Zmiany tekstu

Zmiana różnych pól tekstowych w elemencie treści powinna zmienić
wyszukiwane terminy w indeksie (z jednym istotnym wyjątkiem opisanym poniżej).
Nie ma potrzeby testowania wszystkich pól tekstowych dla danego typu treści,
ponieważ jeśli działa to dla jednego pola, będzie działać dla wszystkich, więc
wystarczy wybrać jedno dla każdego typu treści. Poniżej wymieniono pola tekstowe
indeksowane dla podstawowych komponentów:

- Artykuły
  - Tytuł
  - Alias
  - Tekst artykułu
  - Opis metadanych
  - Słowa kluczowe metadanych
  - Autor metadanych
  - Autor
  - Alias autora
- Kategorie
  - Tytuł
  - Alias
  - Opis
  - Łącze ??? (nie ma pewności, czy istnieje takie pole)
  - Opis metadanych
  - Słowa kluczowe metadanych
  - Autor metadanych
  - Autor
- Kontakty
  - Nazwa
  - Alias
  - Nazwa powiązanego użytkownika
  - Inne informacje
  - Stanowisko (jeśli włączono w Opcjach)
  - Adres (jeśli włączono w Opcjach)
  - Miasto (jeśli włączono w Opcjach)
  - Region (jeśli włączono w Opcjach)
  - Kraj (jeśli włączono w Opcjach)
  - Kod pocztowy (jeśli włączono w Opcjach)
  - Telefon (jeśli włączono w Opcjach)
  - Faks (jeśli włączono w Opcjach)
  - E-mail (jeśli włączono w Opcjach)
  - Telefon komórkowy (jeśli włączono w Opcjach)
  - Strona internetowa (jeśli włączono w Opcjach)
- Kanały informacyjne
  - Tytuł
  - Alias
  - Łącze
  - Opis metadanych
  - Słowa kluczowe metadanych
  - Autor metadanych
  - Autor
  - Alias autora
- Łącza internetowe
  - Tytuł
  - Alias
  - URL
  - Opis
  - Opis metadanych
  - Słowa kluczowe metadanych
  - Autor metadanych
  - Autor
  - Alias autora

Aby przeprowadzić test, po prostu dodaj losowy ciąg znaków, taki jak „xyz”,
wśród większej ilości zwykłego tekstu i w pobliżu jego początku, a następnie
spróbuj wyszukać ten termin w części witryny.

- losowy ciąg znaków powinien pojawić się na liście autouzupełniania podczas jego wpisywania.
- losowy ciąg znaków powinien pojawić się 3 razy na liście autouzupełniania.
  - samodzielnie
  - razem z następnym występującym po nim słowem
  - razem z 2 następnymi występującymi po nim słowami
- element treści zawierający losowy ciąg znaków powinien pojawić się
  na liście wyników wyszukiwania.
- losowy ciąg znaków powinien zostać wyróżniony w wynikach wyszukiwania,
  pod warunkiem że został wpisany w pobliżu początku tekstu (ponieważ tekst
  w wynikach wyszukiwania jest skrócony).

Usuń losowy ciąg znaków z tekstu: Spowoduje to usunięcie 3 terminów/fraz
wyszukiwania z indeksu. Wyszukiwanie dowolnego z 3 terminów wyszukiwania
nie powinno zwrócić żadnych wyników.

Usuń element treści: Spowoduje to usunięcie wszystkich terminów/fraz
wyszukiwania używanych w elemencie treści z indeksu, z wyjątkiem sytuacji,
w których te terminy/frazy wyszukiwania są nadal używane w innych elementach
treści.<sup>[\[1\]](#cite_note-1)</sup>

Usunięty element treści nie powinien pojawić się na żadnej liście wyników wyszukiwania.

## Zmiany stanu elementu treści

Znajdź element treści wymaganego typu za pomocą Smart Search. Następnie wykonaj
następujące testy:

- Przenieś element do kosza i ponów wyszukiwanie. Element nie powinien już pojawiać się
  w wynikach wyszukiwania.
- Opublikuj element ponownie i ponów wyszukiwanie. Element powinien ponownie pojawić się
  w wynikach wyszukiwania.
- Wycofaj publikację elementu i ponów wyszukiwanie. Element nie powinien już pojawiać się
  w wynikach wyszukiwania.
- Zarchiwizuj element i ponów wyszukiwanie. Element powinien ponownie pojawić się w
  wynikach wyszukiwania.

## Zmiany mapy treści (taksonomii)

Chociaż zmiany kategorii są szczególnym przypadkiem zmian mapy treści,
należy również przetestować zmiany gałęzi mapy treści niezwiązanych z kategoriami,
ponieważ zmiany kategorii wykonują inny fragment kodu. Poniżej wymieniono
pola niezwiązane z kategoriami, które podlegają mapom treści w podstawowych
komponentach:

- Artykuły
  - Autor
  - Kategoria
  - Język
- Kontakty
  - Kategoria
  - Kraj
  - Język
  - Region
- Kanały informacyjne
  - Kategoria
  - Język
- Łącza internetowe
  - Kategoria
  - Język

Wybierz jedno z powyższych pól (jeśli jedno działa, wszystkie będą działać dla danego typu treści),
odpowiednie dla typu treści, i sprawdź, czy:

- zmiana pola powoduje pojawienie się elementu w wynikach wyszukiwania z użyciem
  odpowiedniej listy rozwijanej (w wyszukiwaniu zaawansowanym) dla zmienionego pola.
  <sup>[\[2\]](#cite_note-2)</sup>
- element treści nie pojawia się w wynikach wyszukiwania przy użyciu starej wartości
  tego pola.

Usuń element treści i sprawdź, czy nie pojawia się już w wynikach wyszukiwania
przy użyciu odpowiedniego filtra z listy rozwijanej. Należy pamiętać, że **nie**
oczekuje się usunięcia nieużywanego węzła z odpowiedniej listy rozwijanej filtra.
<sup>[\[3\]](#cite_note-3)</sup>

## Zmiany stanu kategorii

Zmiana stanu kategorii, do której należy element, powinna
zaktualizować indeks tego elementu. Ponadto zmiana stanu kategorii
nadrzędnej kategorii, do której należy element, również powinna
zaktualizować indeks tego elementu. Aby to przetestować, znajdź lub
utwórz element o następującej strukturze:

    Kategoria A zawierająca Kategorię A.1 zawierającą element treści

Zmień status Kategorii A.1 i wykonaj następujące testy:

- Przenieś Kategorię A.1 do kosza i ponownie wykonaj wyszukiwanie. Element
  nie powinien już pojawiać się w wynikach wyszukiwania.
- Ponownie opublikuj Kategorię A.1 i ponownie wykonaj wyszukiwanie. Element
  powinien ponownie pojawić się w wynikach wyszukiwania.
- Wycofaj publikację Kategorii A.1 i ponownie wykonaj wyszukiwanie. Element
  nie powinien już pojawiać się w wynikach wyszukiwania.
- Zarchiwizuj Kategorię A.1 i ponownie wykonaj wyszukiwanie. Element powinien
  ponownie pojawić się w wynikach wyszukiwania.

Przywróć Kategorię A.1, następnie zmień status Kategorii A i wykonaj
następujące testy:

- Przenieś Kategorię A do kosza i ponownie wykonaj wyszukiwanie. Element
  nie powinien już pojawiać się w wynikach wyszukiwania.
- Ponownie opublikuj Kategorię A i ponownie wykonaj wyszukiwanie. Element powinien
  ponownie pojawić się w wynikach wyszukiwania.
- Wycofaj publikację Kategorii A i ponownie wykonaj wyszukiwanie. Element nie powinien
  już pojawiać się w wynikach wyszukiwania.
- Zarchiwizuj Kategorię A i ponownie wykonaj wyszukiwanie. Element powinien
  ponownie pojawić się w wynikach wyszukiwania.

## Zmiany poziomu dostępu elementu treści

Zmień poziom dostępu elementu treści na taki, którego użytkownik części
frontowej witryny nie powinien móc zobaczyć.

- sprawdź, czy element treści nie pojawia się na listach wyników wyszukiwania.

Zmień poziom dostępu z powrotem na taki, który użytkownik części
frontowej witryny powinien móc zobaczyć.

- sprawdź, czy element treści pojawia się teraz na listach wyników wyszukiwania.

Pamiętaj, że wyszukiwane terminy znajdujące się w elemencie treści będą nadal
pojawiać się na liście autouzupełniania, nawet jeśli użytkownik nie ma dostępu
do samego elementu treści. Jest to oczekiwane zachowanie, choć jest to coś,
czemu być może powinniśmy się przyjrzeć. <sup>[\[4\]](#cite_note-4)</sup>

## Zmiany poziomu dostępu kategorii

Zmiana poziomu dostępu kategorii, do której należy element, powinna
zaktualizować indeks tego elementu. Ponadto zmiana poziomu dostępu
kategorii nadrzędnej kategorii, do której należy element, również powinna
zaktualizować indeks tego elementu. Aby to przetestować, znajdź lub
utwórz element o następującej strukturze:

    Kategoria A zawierająca Kategorię A.1 zawierającą element treści

Wykonaj następujące testy:

- Zmień poziom dostępu Kategorii A.1 na taki, którego użytkownik części
  frontowej witryny nie powinien móc zobaczyć.
  Sprawdź, czy element treści nie pojawia się na listach wyników wyszukiwania.
- Zmień poziom dostępu Kategorii A.1 z powrotem na taki, który użytkownik
  części frontowej witryny powinien móc zobaczyć.
  Sprawdź, czy element treści pojawia się teraz na listach wyników wyszukiwania.
- Zmień poziom dostępu Kategorii A na taki, którego użytkownik części
  frontowej witryny nie powinien móc zobaczyć.
  Sprawdź, czy element treści nie pojawia się na listach wyników wyszukiwania.
- Zmień poziom dostępu Kategorii A z powrotem na taki, który użytkownik
  części frontowej witryny powinien móc zobaczyć.
  Sprawdź, czy element treści pojawia się teraz na listach wyników wyszukiwania.

## Zmiany stanu inteligentnego wyszukiwania

Na ekranie Administrator → Komponenty → Inteligentne wyszukiwanie → Mapy treści
można zmienić stan publikacji/wycofania publikacji gałęzi i węzłów map
treści. Należy wykonać następujące testy:

- Wycofaj publikację gałęzi mapy treści (np. Autor).
  Sprawdź, czy lista rozwijana filtrów dla tej gałęzi nie jest już widoczna
  w wyszukiwaniu zaawansowanym.
- Wycofaj publikację węzła mapy treści (w opublikowanej gałęzi). Na przykład
  „Zwierzęta” w gałęzi „Kategoria”.
  Sprawdź, czy węzeł nie znajduje się na liście rozwijanej filtrów dla tej gałęzi
  w wyszukiwaniu zaawansowanym.

Na ekranie Administrator → Komponenty → Inteligentne wyszukiwanie → Indeksowana treść
wykonaj następujący test:

- Wycofaj publikację elementu treści.
  Sprawdź, czy element treści nie pojawia się już w wynikach wyszukiwania.

Na ekranie Administrator → Rozszerzenia → Menedżer dodatków wykonaj
następujący test:

- Ustaw filtr „Wybierz typ” na „finder” lub „inteligentne wyszukiwanie”.
- Wybierz jeden z dodatków typu treści i wycofaj jego publikację.
  Wszystkie dane tego typu treści powinny zostać usunięte z indeksu.

Uwaga: Jeśli ponownie opublikujesz dodatek, dane nie zostaną ponownie dodane
do indeksu. Jest to oczekiwane zachowanie. Aby przywrócić dane, musisz
ponownie uruchomić indeksowanie.

*Przetłumaczone przez openai.com*