<!--
{
    "source": "https://docs.joomla.org/J4.x:Workflow",
    "title": "Proces publikacji",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

W Joomla przepływ pracy to sekwencja etapów w cyklu życia artykułu — od
powstania do usunięcia. Etapy są zwykle wykonywane przez różne osoby
o różnych zakresach odpowiedzialności. Na przykład w świecie gazet
redaktor prowadzący otrzymuje materiał od reportera i sprawdza jego dokładność,
gramatykę, czytelność oraz długość, a także być może inne elementy. Następnie
przekazuje materiał redaktorowi, który może go zaakceptować lub odrzucić,
zdecydować, gdzie umieścić go w gazecie itd.

Komponent Przepływ pracy służy do dodawania **etapów** do artykułów w celu
rozszerzenia statycznych stanów (nieopublikowany, opublikowany, przeniesiony do
kosza i zarchiwizowany) o **przejścia**. Stany statyczne i przejścia są
rejestrowane osobno, dzięki czemu przepływy pracy można włączać lub wyłączać
w razie potrzeby bez wpływu na stan elementów treści. Przepływy pracy można
włączać lub wyłączać na stronie *Artykuły: Opcje*, na karcie *Integracja*.

Dostępna jest strona samouczka zawierająca instrukcje tworzenia przykładowego
przepływu pracy: [Scenariusze przepływu pracy](jdocmanual?article=user/workflows/workflow-scenarios).

## Terminy i definicje

- *Przepływ pracy:* Przepływ pracy to kompletna sekwencja etapów. Można utworzyć kilka różnych przepływów pracy do różnych celów. Komponent Przepływ pracy zawiera *Podstawowy przepływ pracy*, a przykładowe dane Blog zawierają bardziej złożony *Przepływ pracy bloga*.
- *Etap:* Etap to lokalizacja w ramach przepływu pracy. Na przykład nieopublikowany artykuł może znajdować się na Etapie 1: W przygotowaniu lub Etapie 2: Gotowy do sprawdzenia itd. W bazie danych zapisywany jest etap, na którym znajduje się element.
- *Przejście:* Przejście to zmiana z jednego etapu na inny, często na następny etap przepływu pracy, ale może prowadzić także do poprzedniego lub początkowego etapu.
- *Stan:* Stan artykułu może być nieopublikowany, opublikowany, przeniesiony do kosza lub zarchiwizowany. Stan można zmienić, wykonując przejście przepływu pracy, pod warunkiem że użytkownik ma uprawnienia do zmiany stanu.
- *Kategoria:* Gdy używane są przepływy pracy, można wybrać określony przepływ pracy dla kategorii w formularzu *Artykuł: Edytuj kategorię*, na karcie *Przepływ pracy*.

## Lista przepływów pracy

Gdy przepływy pracy są włączone, listę dostępnych przepływów pracy można wyświetlić,
wybierając w menu administratora pozycję **Treść → Przepływy pracy**.

![Lista przepływów pracy](../../../pl/images/workflows/workflow/01-workflows-list.png)

- **Stan** przepływu pracy może mieć wartość Włączony, Wyłączony lub Przeniesiony do kosza.
- **Nazwa** jest odnośnikiem do formularza edycji przepływu pracy.
- Element **Domyślny** jest używany dla nowych elementów, które nie są przypisane do kategorii z określonym przepływem pracy.
- Element **Etapy** jest przyciskiem pokazującym liczbę etapów i odnośnikiem do listy etapów przepływu pracy.
- Element **Przejścia** jest przyciskiem pokazującym liczbę przejść i odnośnikiem do listy przejść przepływu pracy.
- **ID** to numeryczna wartość przepływu pracy używana wewnętrznie.

## Etapy

Dostęp do etapów można uzyskać z poziomu listy *Przepływy pracy*. Wybierz żółty przycisk
pokazujący liczbę etapów.

![Lista etapów przepływu pracy](../../../pl/images/workflows/workflow/02-workflow-stages-list.png)

Wybierz nazwę etapu, aby go edytować.

![Formularz edycji etapu przepływu pracy](../../../pl/images/workflows/workflow/03-workflow-stage-edit.png)

## Przejścia

W przepływach pracy artykuły przechodzą z jednego etapu do innego. Przejściami zarządza się
za pomocą listy *Przejścia*.

![Lista przejść](../../../pl/images/workflows/workflow/04-workflow-transitions-list.png)

- *Bieżący etap* określa, gdzie rozpoczyna się to przejście.
- *Docelowy etap* określa, gdzie kończy się to przejście.

### Etapy przejścia

Etapy *Bieżący* i *Docelowy* ustawia się w formularzu *Edycja przejścia*:

![Formularz edycji przejścia](../../../pl/images/workflows/workflow/05-workflow-transition-edit.png)

Karta *Działania przejścia* służy do określenia, jaki będzie *Stan* elementu
po zakończeniu przejścia.

![Formularz edycji przejścia — karta działań](../../../pl/images/workflows/workflow/06-workflow-transition-edit-actions-tab.png)

- **Stan wyróżnienia** Określa, czy element będzie *wyróżniony*.
- **Stan publikacji** Wybierz stan docelowy z listy.

Karta *Powiadomienia o przejściu* służy do określenia, czy dla danego stanu
zostanie wysłane powiadomienie. Na przykład jeśli artykuł został napisany,
ale wymaga korekty, można wysłać wiadomość e-mail z powiadomieniem do redaktora.

![Formularz edycji przejścia — karta powiadomień](../../../pl/images/workflows/workflow/07-workflow-transition-edit-notifications-tab.png)

- **Wyślij powiadomienie** Jeśli zostanie ustawiona wartość *Tak*, pojawią się dodatkowe pola.
- **Dodatkowy tekst wiadomości** Dodaj dodatkowy tekst wiadomości lub użyj ciągu językowego, aby tekst wiadomości można było tłumaczyć.
- **Grupy użytkowników** Wybierz odbiorców powiadomienia, na przykład wszystkich użytkowników należących do grupy *Redaktor*.
- **Użytkownicy** Wybierz pojedynczych użytkowników, którzy otrzymają to powiadomienie.

### Uprawnienia

Karta uprawnień kontroluje dostęp do tego przejścia dla wybranych grup użytkowników.
Zwykle uprawnienia są dziedziczone z uprawnień określonych w ustawieniach uprawnień
*Artykuły: Opcje*.

### Wtyczki przejść przepływu pracy

Wtyczki przepływu pracy służą do działań wywoływanych przez przejścia. Przejdź do 
**System → Wtyczki** i zmień filtr *- Wybierz typ -* na *workflow*.
Każdą z tych wtyczek można wyłączyć, jeśli nie jest wymagana.

![Lista wtyczek przepływu pracy](../../../pl/images/workflows/workflow/08-workflow-plugins.png)

- **Wyróżnianie w przepływie pracy** To działanie zmienia status artykułu
  *Wyróżniony* z *Tak* na *Nie*.
- **Powiadomienie przepływu pracy** To działanie powiadamia użytkownika,
  że zmiana etapu wymaga uwagi.
- **Publikowanie w przepływie pracy** To działanie zmienia stan
  artykułu z jednego na inny spośród *Opublikowany*, *Nieopublikowany*, *Przeniesiony do kosza* lub *Zarchiwizowany*. Jeśli użytkownik nie ma uprawnień do zmiany stanu, działanie zakończy się niepowodzeniem
  z komunikatem wyjaśniającym. Przejście, które zażądało zmiany stanu,
  nadal zakończy się powodzeniem!

## Kategorie

Artykuły można przypisywać do kategorii. Kategorie odpowiadają określonemu
przepływowi pracy i można je dostosowywać na różne sposoby. Można ustawić status,
kategorię nadrzędną, a także ograniczyć dostęp i uprawnienia.
Ta opcja nie znajduje się na ekranie przepływów pracy. Aby z niej skorzystać,
przejdź do **Treść → Kategorie**. Następnie otwórz dowolną kategorię
i wybierz kartę *Przepływy pracy*.

![Przepływ pracy kategorii podczas edycji artykułu](../../../pl/images/workflows/workflow/09-workflow-categories-blog.png)

### Przykład

Niektóre artykuły muszą być dostępne wyłącznie dla administratorów lub użytkowników
o wyższej randze.

- Utwórz kategorię o nazwie *Ograniczone*
- Ustaw wszystkie uprawnienia na *Dozwolone* dla administratorów i użytkowników o wyższej randze. 
- Przenieś odpowiednie artykuły do kategorii *Ograniczone*.

Pozwala to uniknąć ustawiania uprawnień dla poszczególnych artykułów,

## Wersjonowanie

Gdy przepływ pracy jest włączony, pola zarządzane przez przepływ pracy są wykluczane
z wersjonowania (takie jak „stan” i „wyróżniony”), aby uniknąć konfliktów uprawnień.

## Przykłady

Dostępne są przykłady ilustrujące sposób używania przepływów pracy dla
różnych grup użytkowników:

- [Przykład 1](jdocmanual?article=user/workflows/workflow-example-1) wykorzystuje
  domyślne grupy użytkowników Autor, Redaktor i Wydawca do przygotowania elementów
  do biuletynu.
- [Przykład 2](jdocmanual?article=user/workflows/workflow-example-2) wykorzystuje
  niestandardowe grupy użytkowników do przygotowania elementów na posiedzenia komisji.

*Przetłumaczone przez openai.com*

