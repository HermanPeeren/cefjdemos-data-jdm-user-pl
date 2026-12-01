<!--
{
    "source": "https://docs.joomla.org/Cache",
    "title": "Pami\u0119\u0107 podr\u0119czna",
    "description": " ",
    "author": ""
}
-->

## Dla administratorów

Jako administrator Joomla umożliwia buforowanie części witryny. Możesz wybrać
buforowanie całych stron internetowych lub tylko ich części. W tym przewodniku
wyjaśniono, jak to zrobić.

Na stronie internetowej witryny Joomla można buforować 3 rzeczy:

1.  Całą stronę – pamięć podręczna strony
2.  Dane wyjściowe komponentu Joomla dla tej strony internetowej – określane jako
    pamięć podręczna widoku
3.  Dane wyjściowe modułów wyświetlanych na tej stronie – określane jako pamięć
    podręczna modułów

Dostępnych jest kilka ustawień pamięci podręcznej, które pozwalają kontrolować,
co jest buforowane:

1.  Wtyczka systemowa „System – Pamięć podręczna strony”
2.  Konfiguracja globalna, karta System, Ustawienia pamięci podręcznej. Tutaj opcja
    Pamięć podręczna systemu może być ustawiona na:
    - WYŁ. – buforowanie wyłączone
    - WŁ. – buforowanie konserwatywne
    - WŁ. – buforowanie progresywne
3.  Wiele modułów ma w swoich opcjach kartę Zaawansowane, w której opcję
    Buforowanie można ustawić na *Użyj globalnych* lub *Bez buforowania*

Jak opisano poniżej, istnieją również reguły buforowania zaimplementowane
w kodzie Joomla, nad którymi nie masz kontroli.

Pamięć podręczną można wyczyścić, wybierając menu Administrator → System → Wyczyść pamięć
podręczną. Ogólnie można przyjąć, że Joomla ma 3 poziomy pamięci podręcznej,
uszeregowane według rosnącej intensywności:

1.  Buforowanie konserwatywne
2.  Buforowanie progresywne
3.  Buforowanie stron

Ponadto programiści Joomla mogą korzystać z mechanizmów buforowania do przechowywania
wyników zapytań do bazy danych, na przykład w celu zwiększenia responsywności
witryny, ale wykracza to poza zakres możliwości administratora.

## Buforowanie stron

Aby włączyć tę funkcję, przejdź do Administrator → Rozszerzenia → Wtyczki. Następnie znajdź
wtyczkę System – Pamięć podręczna strony i włącz ją. Oznacza to, że strony witryny
będą teraz buforowane, a gdy zostaną ponownie zażądane, zostanie wyświetlona strona
z pamięci podręcznej zamiast jej generowania przez Joomla na podstawie informacji
z bazy danych. Strona z pamięci podręcznej będzie wyświetlana do momentu wygaśnięcia –
zgodnie z parametrem *Czas pamięci podręcznej* w Administrator → Konfiguracja globalna →
karta System → Ustawienia pamięci podręcznej.

Jeśli czytasz tę stronę jako samouczek i chcesz przetestować buforowanie stron,
najlepiej ustaw ustawienia pamięci podręcznej w Konfiguracji globalnej na:

- Obsługa pamięci podręcznej – Plik
- Ścieżka do folderu pamięci podręcznej – pozostaw puste
- Czas pamięci podręcznej – 15 (domyślnie 15 minut)
- Buforowanie specyficzne dla platformy - Nie
- Pamięć podręczna systemu – WYŁ. – buforowanie wyłączone

Aby sprawdzić, czy buforowanie stron działa, przejdź do strony witryny,
na której wyświetlany jest artykuł. Po wyświetleniu tej strony w systemie plików
powinien znajdować się katalog `cache/page` z plikiem o nazwie w rodzaju
`xxx-cache-page-yyy.php`, gdzie xxx i yyy to długie ciągi skrótów.
Joomla musi przechowywać osobne strony pamięci podręcznej dla osobnych adresów URL,
dlatego drugi ciąg cyfr szesnastkowych jest skrótem adresu URL strony internetowej,
dzięki czemu nazwa pliku jest unikatowa dla tej strony.

Następnie użyj funkcji administracyjnych, aby zmienić tekst tego artykułu,
i ponownie wyświetl stronę witryny. Powinna zostać wyświetlona wersja z pamięci podręcznej,
a nie zmodyfikowany tekst.

Zmiana artykułu (lub innego elementu Joomla) nie czyści pamięci podręcznej strony
dla stron internetowych, na których wyświetlany jest ten artykuł. Aby wyczyścić pamięć
podręczną strony, przejdź do Administrator → System → Wyczyść pamięć podręczną. Kliknij
pole wyboru obok grupy pamięci podręcznej o nazwie „page” i naciśnij przycisk Usuń.
Po ponownym wyświetleniu strony powinna ona pokazywać zmieniony tekst.

Jeśli witryna ma funkcję taką jak koszyk zakupowy, zastosowanie buforowania stron
spowoduje problemy, ponieważ strony muszą wyświetlać to, co klient już wybrał,
zamiast wyświetlać stronę z pamięci podręcznej, która jest wspólna dla wszystkich.
Możesz jednak skonfigurować wtyczkę System – Pamięć podręczna strony tak, aby wykluczyć
buforowanie określonych pozycji menu lub określonych adresów URL i zakresów adresów URL
(w karcie Zaawansowane), dzięki czemu buforowane będą tylko rzeczywiście statyczne strony.

## Buforowanie konserwatywne

Buforowanie konserwatywne umożliwia buforowanie wyników widoków komponentów
oraz wyników tych modułów, które obsługują buforowanie. Należy jednak pamiętać,
że działa ono tylko na stronach, które nie są buforowane przy użyciu pamięci
podręcznej stron. W przypadku tych stron buforowana jest cała strona
internetowa, a buforowanie konserwatywne nie jest nawet brane pod uwagę.

Aby włączyć buforowanie konserwatywne:

1. Przejdź do Administrator → System → Konfiguracja globalna → karta System i
   w sekcji Ustawienia pamięci podręcznej ustaw Pamięć podręczna systemu na WŁ. – buforowanie konserwatywne
2. Przejdź do Administrator → Rozszerzenia → Moduły i wybierz moduły, które
   mają być buforowane. Jeśli dany moduł obsługuje buforowanie, na karcie
   Zaawansowane powinna być dostępna opcja Buforowanie, w której można ustawić:

- Użyj globalnych – ten moduł będzie buforowany (ponieważ opcja globalna
  została ustawiona na buforowanie konserwatywne)
- Bez buforowania – ten moduł nie będzie buforowany.

(Należy pamiętać, że Czas buforowania w Konfiguracji globalnej jest podawany
w minutach, natomiast Czas buforowania w ustawieniach modułu jest podawany
w sekundach).

Aby sprawdzić, czy buforowanie działa, przejdź do swojej witryny, **upewnij
się, że jesteś wylogowany**, i przejdź do strony internetowej wyświetlającej
artykuł. Sprawdź system plików — powinien znajdować się w nim folder
`cache/com_content` zawierający plik pamięci podręcznej.

Znajdziesz również inne katalogi, takie jak `cache/com_languages` (ponieważ
wyświetlenie strony wymaga wczytania bieżącego języka, który również zostanie
zbuforowany), a także katalogi związane z pamięcią podręczną modułów, np.
`cache/com_modules`. Są one wynikiem użycia pamięci podręcznej, które
programiści zaimplementowali w aplikacji Joomla.

Jeśli edytujesz i zapiszesz ten artykuł, a następnie odświeżysz stronę witryny,
tym razem wyświetlony zostanie zaktualizowany tekst. Dzieje się tak dlatego,
że po każdym zapisaniu zmian Joomla czyści pamięć podręczną tego artykułu.

Możesz jednak zademonstrować, że pamięć podręczna działa, edytując plik
pamięci podręcznej w katalogu `cache/com_content` za pomocą prostego edytora
tekstu. Korzystając z edytora, zmień jedną literę w tekście artykułu w pliku
pamięci podręcznej i zapisz plik. Następnie po odświeżeniu strony internetowej
powinna być widoczna zmiana wprowadzona w pliku pamięci podręcznej.

Jak wybrać, które widoki komponentów mają być buforowane i w jakich
okolicznościach? Niestety, nie można tego zrobić. Jest to określane przez
programistów komponentów rdzenia Joomla i zapisane w kodzie PHP komponentu.
Kryteria różnią się w zależności od komponentu. Można jednak łatwo sprawdzić,
jakie kryteria są używane, ponieważ w przypadku każdego komponentu witryny są
one zapisane w pliku `DisplayController.php` witryny. Na przykład w chwili
tej wersji dokumentu (Joomla w wersji 5) dla komponentu Kontakty znajdziemy
w pliku `components/com_contact/src/Controller/DisplayController.php`

```php
    public function display($cachable = false, $urlparams = [])
    {
        if ($this->app->getUserState('com_contact.contact.data') === null) {
            $cachable = true;
        }
```

Oznacza to, że widoki związane z kontaktami będą mogły być buforowane, chyba że
istnieją dane sesji oznaczone kluczem com_contact.contact.data — tak będzie,
jeśli w sesji użytkownika użytkownik wyświetlił formularz kontaktowy (np. na
stronie wskazywanej przez pozycję menu typu Kontakty → Pojedynczy kontakt).

Odpowiedni plik dla artykułów `components/com_content/src/Controller/DisplayController.php`
zawiera:

```php
    public function display($cachable = false, $urlparams = false)
    {
        $cachable = true;

        /**
         * Set the default view name and format from the Request.
         * Note we are using a_id to avoid collisions with the router and the return page.
         * Frontend is a bit messier than the backend.
         */
        $id    = $this->input->getInt('a_id');
        $vName = $this->input->getCmd('view', 'categories');
        $this->input->set('view', $vName);

        $user = $this->app->getIdentity();

        if (
            $user->get('id')
            || ($this->input->getMethod() === 'POST'
            && (($vName === 'category' && $this->input->get('layout') !== 'blog') || $vName === 'archive'))
        ) {
            $cachable = false;
        }
```

Wyrażenie `$user->get('id')` ma wartość true, jeśli jest to zalogowany
użytkownik. Oznacza to, że artykuły nigdy nie są buforowane dla zalogowanych
użytkowników. Kolejne wyrażenia dotyczą innych warunków, w których buforowanie
nie jest wykonywane, nawet jeśli użytkownik nie jest zalogowany.

W ten sposób można sprawdzić okoliczności, w których wykonywane jest
buforowanie, jednak zmiana tych ustawień nie jest zalecana. Można również
zademonstrować, że moduły są buforowane, używając modułu Joomla Okruszki,
upewniając się, że jest on wyświetlany w którymś z położeń modułów na stronie
internetowej, ustawiając jego opcję Buforowanie i ręcznie edytując zbuforowany
plik w katalogu `cache/mod_breadcrumbs`.

## Buforowanie progresywne

Podobnie jak buforowanie konserwatywne, buforowanie progresywne zapisuje
w pamięci podręcznej wyniki widoków komponentów i modułów. Różnica funkcjonalna
między nimi polega na tym, że w przypadku buforowania progresywnego **dla
wylogowanych użytkowników wszystkie moduły są zawsze buforowane**. W takim
przypadku ustawienie opcji *Bez buforowania* dla modułu nie przynosi żadnego
skutku. Jeśli opcja przechowywania pamięci podręcznej jest ustawiona na
*Plik*, plik pamięci podręcznej modułów (wyniki wszystkich modułów są
przechowywane w jednym pliku) można znaleźć w katalogu `cache/com_modules`.

Aby włączyć buforowanie progresywne, przejdź do Administrator → System →
Konfiguracja globalna → karta System i w sekcji *Ustawienia pamięci podręcznej*
ustaw *Pamięć podręczna systemu* na *WŁ. – buforowanie progresywne*.

Jeśli chodzi o warunki buforowania widoków komponentów rdzenia Joomla,
**nie ma różnicy między buforowaniem konserwatywnym i progresywnym**.
Wbrew temu, co można przeczytać na niektórych stronach internetowych i
w odpowiedziach na pytania w serwisie Stack Overflow, nie jest tak, że
buforowanie konserwatywne dotyczy sytuacji, gdy użytkownik nie jest zalogowany,
a buforowanie progresywne sytuacji, gdy użytkownik jest zalogowany.

## Podsumowanie

Podsumowanie typów buforowania przedstawiono poniżej.

### Buforowanie całych stron

- **Konfiguracja**: wbudowana wtyczka (Administrator → Rozszerzenia →
  Menedżer wtyczek → System — Pamięć podręczna stron)
- **Buforuje**: każdą całą stronę witryny
- **Na podstawie**: adresu URL
- **Więcej informacji**:
  - Opcjonalne buforowanie w przeglądarce: buforuje również w przeglądarce/
    komputerze odwiedzających
  - Buforuje strony tylko dla gości (nie dla zalogowanych użytkowników).
    Zachowaj ostrożność podczas korzystania z tej wtyczki, jeśli masz
    interaktywną witrynę, w której chcesz serwować treści na podstawie
    informacji z sesji/pliku cookie, a nie wyłącznie na podstawie samego
    adresu URL. Funkcje takie jak koszyk zakupowy nie będą działać.

### Buforowanie widoków

- **Konfiguracja**: Konfiguracja globalna -\> Pamięć podręczna
- **Buforuje**: każdy widok komponentu
- **Na podstawie**: adresu URL, widoku, parametrów, ...
- **Więcej informacji**: Deweloperzy komponentów muszą uwzględnić tę
  funkcję w swoim kodzie, aby działała. W większości przypadków nie jest to
  realizowane. Główny komponent treści Joomla korzysta z tej funkcji, ale
  tylko dla gości witryny, mimo że nie jest to wymagane w przypadku każdego
  komponentu.

### Buforowanie modułów

- **Konfiguracja**: Konfiguracja globalna -\> Pamięć podręczna
- **Buforuje**: każdy moduł (indywidualnie konfigurowany za pomocą
  parametrów zaawansowanych każdego modułu)
- **Na podstawie**: identyfikatora modułu, poziomów dostępu użytkownika oraz
  parametru *Itemid* w żądaniu HTTP
- **Więcej informacji**: W niektórych modułach należy wyłączyć tę funkcję,
  aby uniknąć problemów

### Dodatkowe buforowanie

Jeśli chcesz zapoznać się z innymi systemami i możliwościami buforowania,
warto sprawdzić rozszerzenia innych firm związane z buforowaniem.

### Silniki lub magazyny buforowania

- **Konfiguracja**: Konfiguracja globalna -\> Pamięć podręczna

Tutaj możesz wybrać system, którego witryna ma używać do całego
buforowania. Dostępne opcje to między innymi: APC, Eaccelorator, File,
Memcache, Redis, XCache.

APC na przykład buforuje również kod bajtowy PHP.

## Dla deweloperów

<div class="alert alert-warning">
Ta sekcja wymaga aktualizacji dla Joomla! 4/5.
</div>

Klasa **JCache** umożliwia korzystanie z wielu różnych rodzajów i poziomów
buforowania. Poniższe podklasy zostały utworzone specjalnie w tym celu,
ale możesz dodać własne lub używać głównej klasy na wiele różnych sposobów.

Nie zapominaj, że pierwszy napotkany poziom pamięci podręcznej zastąpi
każdy głębszy poziom buforowania. Przypuszczam, że zbyt wiele poziomów
również przynosi efekt przeciwny do zamierzonego (*wymaga jeszcze
weryfikacji*).

- **JCacheView** buforuje i zwraca wynik danego widoku (w MVC).
  Identyfikator pamięci podręcznej jest automatycznie generowany na
  podstawie URI, określonego widoku i jego określonej metody, ale możesz
  również podać własny.

Można to zrobić automatycznie za pomocą funkcji `display` kontrolera
bazowego. Na przykład w kontrolerze komponentu:

    class DeliciousController extends JController {
        function display() {
            parent::display(true); //true asks for caching.
        }
    }

Należy również uwzględnić niektóre parametry adresu URL. Sprawdź ten
[wątek na Joomla StackExchange](http://joomla.stackexchange.com/questions/5781/how-can-i-use-joomlas-cache-with-my-components-view/7000#7000)

Pamiętaj również, że żadne aktualizacje (takie jak liczba odsłon lub
odwiedzin) NIE będą wykonywane (chyba że dodasz je poza tą metodą, a tym
samym poza dowolną głębszą częścią MVC).

- **JCachePage** buforuje i zwraca treść strony.
- **JCacheCallback** buforuje i zwraca wynik oraz rezultaty funkcji lub
  metod.

Jeśli chcesz buforować zapytania, jest to odpowiednia klasa do tego celu,
jak pokazano tutaj: Używanie buforowania w celu przyspieszenia
kodu

- **JCacheOutput** buforuje i zwraca dane wyjściowe.

Służy to raczej do buforowania określonej części kodu PHP. Działa jak
bufor wyjściowy, ale z buforowaniem.

*Tłumaczenie: openai.com*