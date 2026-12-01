<!--
{
    "source": "https://docs.joomla.org/How_do_you_put_a_module_inside_an_article%3F",
    "title": "Modu\u0142y wewn\u0105trz artyku\u0142\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Zazwyczaj chcesz w jakiś sposób powiązać moduły z artykułami.
Moduły są zwykle przypisywane do pozycji modułów, a pozycje modułów
pojawiają się gdzieś na stronie internetowej zgodnie z ustawieniami szablonu.
Czasami jednak przydatne jest faktyczne osadzenie modułu w
artykule. Joomla ma do tego celu wtyczkę o nazwie *Content - Load Modules*. Po
włączeniu moduł można osadzić w artykule na trzy różne sposoby:

```
    {loadposition position,[style]}
    {loadmodule mod_type,the title,[style]}
    {loadmoduleid moduleId}
```

Gdzie `style` oznacza jedną z wartości stylu modułu dostępnych na karcie
Zaawansowane formularza wprowadzania danych modułu, na przykład html, outline, table, card lub noCard.

## loadposition

Aby wstawić moduł wewnątrz artykułu, opublikuj moduł w określonej
pozycji, a następnie załaduj tę pozycję w artykule w następujący sposób:

1. Utwórz moduł i ustaw jego pozycję na ***myposition***.
    ***myposition*** może być dowolną wartością, która nie koliduje z
    istniejącą pozycją szablonu. W formularzu edycji modułu wpisz
    pozycję ***myposition*** i naciśnij Enter zamiast wybierać ją z listy rozwijanej.
2. Przypisz moduł do **Wszystkich** pozycji menu. Dzięki temu będzie on
    zawsze wyświetlany, niezależnie od tego, w jaki sposób odwiedzający dotarł
    do artykułu. Moduł nie zostanie wyświetlony, dopóki nie użyjesz polecenia
    załadowania modułu w artykule.
3. Edytuj artykuł i wstaw tekst ***{loadposition myposition}*** w
    miejscu, w którym ma pojawić się moduł.

**Uwaga:** Jeśli wtyczka *Content - Load Modules* jest wyłączona, tekst
*{loadposition myposition}* będzie wyświetlany w artykule bez zmian. Ponadto nazwa
pozycji powinna składać się wyłącznie z małych liter. Wielkość liter w stylu CamelCase
spowoduje błąd.

## loadmodule

Składnia *{loadmodule yyy}* wyszukuje pierwszy moduł, którego **typ**
odpowiada ciągowi „yyy”. Możesz więc załadować moduł *mod_login*,
umieszczając w tekście {loadmodule login}. Typ nie jest jednak oczywisty!
Na przykład przełącznik języka ma typ **languages**. Aby znaleźć typ,
musisz przejrzeć listę folderów modułów za pomocą menedżera plików/eksploratora i
usunąć część *mod_* z nazwy folderu.

Jeśli chcesz załadować konkretną instancję modułu, ponieważ masz więcej
niż jeden moduł logowania, np. o nazwach Login 1, Login 2 itd., musisz użyć
{loadmodule mod_modType, modTitle}, gdzie **mod_modType** będzie mieć wartość mod_login, a
**modTitle** będzie nazwą/tytułem nadanym instancji tego modułu.
W powyższym przykładzie otrzymasz więc **{loadmodule mod_login Login 2}**.

Możesz również dodać styl używany do renderowania modułu. Aby to zrobić,
dodaj styl jako trzeci parametr, na przykład {loadmodule login,Login 2,xhtml}.
Jeśli nie dodasz stylu, żaden nie zostanie użyty.

## loadmoduleid

Składnia *{loadmoduleid z}* wyszukuje moduł, którego `id` odpowiada
liczbie `z`. Możesz więc załadować moduł o identyfikatorze 200, umieszczając
w tekście *{loadmoduleid 200}*. Ten wariant nie używa dodatkowych parametrów,
takich jak parametr `style`.

## Przycisk edytora

Jeśli wtyczka editor-xtd *Button - Module* jest aktywna, możesz użyć
przycisku edytora *Module*, aby łatwiej wstawiać opisane powyżej znaczniki do
treści edytora. Lista modułów ma przycisk w kolumnie Tytuł do wstawiania
według identyfikatora oraz przycisk w kolumnie Pozycja do wstawiania według pozycji.

## Moduły wewnątrz modułów

Możliwe jest dołączenie modułu do modułu *Custom HTML*. Są one
przetwarzane przez wtyczki treści w taki sam sposób jak artykuły.

Mogą wystąpić problemy z formatowaniem, ponieważ styl modułu *Custom HTML*
będzie otaczał styl dołączonego modułu. Z tego powodu przycisk edytora *Module*
nie jest dostępny w modułach typu *Custom*.

*Przetłumaczone przez openai.com*