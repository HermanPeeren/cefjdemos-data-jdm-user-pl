<!--
{
    "source": "https://docs.joomla.org/Entering_raw_HTML_in_editors",
    "title": "Filtry HTML",
    "description": " ",
    "author": ""
}
-->

## Znacznik textarea HTML

W języku HTML wielowierszowe pole wejściowe jest znane jako textarea. Dowolny tekst
między znacznikami otwierającym i zamykającym jest wyświetlany jako tekst, który
może zawierać znaczniki HTML.
Przykład:
```
<textarea><p class="poem">The quick brown fox<br>
jumps over the lazy dog.</textarea>
```

Edytory, takie jak TinyMCE lub Code Mirror, używają JavaScriptu do nałożenia na
textarea innego widoku, aby umożliwić wprowadzanie danych WYSIWYG lub
wyróżnianie składni. Przycisk Przełącz znajdujący się pod polem edytora przełącza
między widokiem textarea a widokiem WYSIWYG.

Widoki edytora są używane w przypadku zawartości artykułów i niektórych modułów.
Należy jednak pamiętać, że nie wszystkie znaczniki HTML i atrybuty (takie jak
class="xyz") są dozwolone dla wszystkich użytkowników. Niektóre lub wszystkie
z nich mogą zniknąć po zapisaniu zawartości pola textarea lub pola edycji.

Jest to spowodowane mechanizmami filtrowania, znajdującymi się w konfiguracji
globalnej Joomla! lub w konfiguracji edytora. Filtr edytora można ominąć,
wybierając *Brak edytora* w ustawieniach *Profilu użytkownika*. Nie można
ominąć filtrów globalnych, ale można je zmienić zgodnie z potrzebami witryny.

## Wybór edytora użytkownika

Możesz wybrać jeden z dostępnych edytorów, w tym Brak, w swoim profilu
użytkownika, dostępnym za pośrednictwem menu Konto użytkownika / Edytuj profil
w prawym górnym rogu ekranu administratora. Formularz Edytuj: Profil zawiera
kartę Ustawienia podstawowe z polem umożliwiającym wybór edytora. Zwykle jest ono
ustawione na *- Użyj domyślnego -*, którym zazwyczaj jest TinyMCE. Możesz wybrać
*Edytor — brak*. Spowoduje to ominięcie filtrowania znaczników HTML i atrybutów,
które nie są dozwolone w ustawieniach konfiguracji TinyMCE.

**Ostrzeżenie:** jeśli wybierzesz *Edytor — brak*, aby utworzyć zawartość
zawierającą znaczniki HTML niedozwolone przez filtr edytora, a następnie
przełączysz się z powrotem na edytor domyślny, zachowaj ostrożność i nie edytuj
ponownie tej zawartości ani nie zapisuj jej, ponieważ utracisz wszystkie
przefiltrowane znaczniki i atrybuty. Łatwo zrobić to przypadkowo i nie pojawi się
żadne ostrzeżenie.

## Konfiguracja globalna: filtry tekstu

Na stronie głównej kokpitu wybierz Konfiguracja globalna, a następnie kartę
Filtry tekstu. W ustawieniach domyślnych dla grup użytkowników Gość, Publiczny
i Zarejestrowany wybrano opcję *Brak HTML*. Każda z tych grup może mieć możliwość
wypełnienia pola tekstowego, na przykład w formularzu kontaktowym, w którym
użytkownik proszony jest o podanie dodatkowych informacji o problemie, dlatego
automatyczne usuwanie wszystkich znaczników HTML jest zwykle właściwe. Pozostałe
grupy, z wyjątkiem Superużytkowników, są ograniczone przez Domyślną listę
zabronionych. Superużytkownicy nie podlegają filtrowaniu.

![globalna konfiguracja filtrów tekstu](../../../pl/images/editors/html-filters/01-global-configuration-filters-tab.png)

Uwagi wyjaśniają, co obejmuje domyślna lista zabronionych oraz jak używać
pozostałych list.

## Konfiguracja TinyMCE dla filtrów tekstu

Edytory są implementowane jako dodatki w Joomla. Edytor CodeMirror nie ma
ustawień filtrów tekstu. Aby dostosować edytor TinyMCE, znajdź go i wybierz
na liście dodatków. Mniej więcej w połowie długiej listy ustawień znajdziesz
pole o nazwie *Użyj filtra tekstu Joomla*, które domyślnie jest ustawione na
**Wyłączone**. Kolejne trzy pola to
* **Zabronione elementy** — lista znaczników, które zawsze będą usuwane. Domyślna
  lista *script,applet,iframe* obejmuje elementy związane z zagrożeniami
  bezpieczeństwa.
* **Dozwolone elementy** — użyj tej listy, aby ograniczyć dozwolone znaczniki do
  podzbioru wszystkich typowych znaczników HTML. Przykład: `a[href|target=_blank],strong/b,div[align],br`
* **Rozszerzone dozwolone elementy** — użyj tej listy, aby dodać element do
  istniejącego domyślnego zestawu reguł lub zmodyfikować element w domyślnym
  zestawie reguł. Przykład:
  `img[class|src|border=0|alt|title|hspace|vspace|width|height|align|onmouseover|onmouseout|name]`

Więcej informacji można znaleźć w dokumentacji TinyMCE.

Aby ominąć filtry tekstu TinyMCE i używać filtrów tekstu Joomla, ustaw opcję
*Użyj filtra tekstu Joomla* na **Włączone**. Opisane powyżej trzy dodatkowe pola
znikną, ponieważ nie są używane.

*Przetłumaczone przez openai.com*