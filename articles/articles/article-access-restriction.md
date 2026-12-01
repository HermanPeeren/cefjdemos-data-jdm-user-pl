<!--
{
    "source": "https://docs.joomla.org/J6.x:Article_Access_Restriction",
    "title": "Artyku\u0142: Ograniczenie dost\u0119pu",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Istnieje kilka powodów ograniczania dostępu do artykułów w witrynie internetowej.
Niektóre treści mogą być prywatne dla określonych użytkowników, takich jak członkowie komitetu.
Witryna może również zawierać komercyjne treści dostępne za opłatą. Joomla udostępnia 
potężny system list kontroli dostępu (ACL) do ograniczania dostępu. Jest on 
opisany w osobnym artykule na temat [Kontroli dostępu](jdocmanual?article=user/users/access-control)
w sekcji Użytkownik tego podręcznika. 

Ten artykuł opisuje implementację ograniczenia dostępu w formularzu 
*Artykuł: Edycja*. 

## Ograniczenie według poziomu dostępu

Joomla udostępnia poziomy dostępu widoczne na poniższym zrzucie ekranu:

![Poziomy dostępu użytkowników](../../../pl/images/articles/article-access-restriction/01-article-access-user-groups.png)

Poziomy dostępu pojawiają się na karcie *Treść* formularza *Artykuł: Edycja*.

- **Publiczny** Może być wyświetlany przez wszystkich — zarówno użytkowników zalogowanych, jak i użytkowników,
  którzy nie są zalogowani.
- **Gość** Ten poziom dostępu ogranicza dostęp do użytkowników, którzy **NIE**
  są zalogowani.
- **Zarejestrowany** Ten poziom ogranicza dostęp do użytkowników, którzy są zalogowani.
  Artykuł z ustawionym poziomem *Dostęp* na *Zarejestrowany* będzie wymagał zalogowania od strony frontowej,
  zanim artykuł będzie można wyświetlić.
- **Specjalny** Ten poziom ogranicza dostęp do użytkowników, którzy są zalogowani i
  należą do określonej grupy użytkowników innej niż Zarejestrowani. Ponadto można
  rozróżniać treści, do których dostęp mają niektórzy zalogowani użytkownicy,
  a inni nie. Typowym przykładem może być witryna, w której do uzyskania dostępu
  do dodatkowych treści wymagana jest subskrypcja.
- **Superużytkownicy** Ustawienie tego poziomu oznacza, że dostęp do artykułu może mieć tylko superużytkownik.
  Może to być używane w przypadku artykułów dotyczących zarządzania witryną.

Należy pamiętać, że ta lista dotyczy **wyświetlania** treści lub posiadania uprawnień do jej wyświetlania.
Można tworzyć dodatkowe poziomy dostępu i grupy użytkowników, aby dostosować, kto
może zobaczyć poszczególne treści.

## Częściowe ograniczenie dostępu za pomocą „Czytaj więcej”

Czasami możesz chcieć ograniczyć dostęp do artykułu, ale umożliwić nieograniczony
dostęp do jego fragmentu wprowadzającego. Jest to często stosowany sposób wdrażania płatnego
dostępu do treści komercyjnych. Procedura:

- Znajdź artykuł, którego dostęp ma być częściowo ograniczony, na liście *Artykuły* i otwórz
  go do edycji.
- Wstaw *Podział strony* po pierwszym akapicie. Narzędzie Podział strony znajduje się w pobliżu
  dolnej części listy *Treść CMS* w formularzu edycji artykułu TinyMCE.
- Ustaw poziom *Dostęp* artykułu na *Zarejestrowany*.
- Wybierz **Zapisz i zamknij** na pasku narzędzi.

### Indywidualne ograniczanie dostępu do artykułów

Otwórz pozycję menu *Blog kategorii* lub *Polecane artykuły*, w której artykuł
będzie wyświetlany.

- Na karcie **Opcje** ustaw **Nieautoryzowane łącza** na **Tak**. Znajduje się ono na
  dole listy opcji.
- Wybierz **Zapisz i zamknij** na pasku narzędzi.

### Globalne ograniczanie dostępu do artykułów

* Ustaw odpowiednie kategorie na poziom wyświetlania *Publiczny*, w przeciwnym razie pozycje menu
  nie będą widoczne dla użytkowników, którzy nie są zalogowani.
* Ustaw artykuły w odpowiednich kategoriach na poziom wyświetlania Zarejestrowany. Można
  to zrobić, wybierając artykuły i używając przycisku *Operacje wsadowe*.
* Przejdź do **Treść → Artykuły → Opcje**
* Na karcie Artykuły ustaw **Nieautoryzowane łącza** na **Tak**. Jeśli ustawiono Tak, 
  łącza do zarejestrowanych treści będą wyświetlane nawet wtedy, gdy użytkownik nie jest zalogowany. 
  Aby uzyskać dostęp do pełnego elementu, trzeba będzie się zalogować.

**Uwaga:** Tekst w artykule bez podziału *Czytaj więcej* jest traktowany w całości jako tekst wprowadzający.
Jeśli masz artykuł, który ma być ograniczony wyłącznie do użytkowników zarejestrowanych,
ale nie zawiera podziału Czytaj więcej, cały artykuł będzie widoczny dla wszystkich użytkowników. Dodaj więc podział Czytaj więcej do artykułu!

*Przetłumaczone przez openai.com*