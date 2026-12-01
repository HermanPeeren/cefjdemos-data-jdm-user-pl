<!--
{
    "source": "https://docs.joomla.org/J6.x:Workflow_Scenarios_Example_1",
    "title": "Przyk\u0142ad przep\u0142ywu pracy 1",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Przepływ pracy składa się z *etapów* i *przejść* między tymi etapami. W przypadku każdego
artykułu w bazie danych zapisywany jest bieżący etap, który służy do identyfikowania
przepływu pracy i przejść używanych przez ten przepływ pracy.

Pojedyncza witryna może mieć wiele przepływów pracy. W tym miejscu jako przykład
wykorzystano *przepływ pracy biuletynu*, aby wyjaśnić, jak trzy osoby pełniące różne role
mogą być zaangażowane w tworzenie artykułu biuletynu. W przykładzie wykorzystano
domyślne grupy użytkowników Joomla: Autor, Redaktor i Publikujący. Wiąże się z tym
problem: Autor może wyświetlać tylko opublikowane artykuły, więc nie może ponownie
edytować nieopublikowanych artykułów. Sposób uniknięcia tego problemu opisano w
[Przykładzie 2](jdocmanual?article=user/workflows/workflow-example-2).

![Lista przepływów pracy](../../../pl/images/workflows/workflow-example-1/01-example-1-workflows-list.png)

Zauważ, że *Podstawowy przepływ pracy* jest ustawiony jako *Domyślny*. Może to mieć
problematyczne konsekwencje, które zostaną omówione w dalszej części tego artykułu!

## Użytkownicy

- *Arthur* to użytkownik przypisany do **grupy Autor** Joomla. Może tworzyć nowe
  artykuły i edytować własne artykuły, ale nie może edytować artykułów napisanych przez
  innych użytkowników ani zmieniać stanu artykułów. Nie może więc publikować własnych
  artykułów. Jego zadaniem jest tworzenie wersji roboczych nowych artykułów.
- *Eddie* to użytkownik przypisany do **grupy Redaktor** Joomla. Może edytować
  artykuły utworzone przez dowolnego użytkownika, w tym Arthura i siebie. Nie może
  również zmieniać stanu artykułu. Jego zadaniem jest przeglądanie artykułów
  przesłanych przez Eddiego, sprawdzanie ich poprawności, pisowni i gramatyki, jakości
  obrazów i tak dalej.
- *Pru* to użytkowniczka przypisana do **grupy Publikujący** Joomla. Może robić
  wszystko, co mogą robić Eddie i Arthur. Ponadto może zmieniać stan artykułu. Jej
  zadaniem jest zdecydowanie, czy artykuł nadaje się do publikacji, oraz jego
  opublikowanie.

## Etapy

W tym przepływie pracy występują cztery etapy:

![Lista przepływów pracy](../../../pl/images/workflows/workflow-example-1/02-example-1-workflow-stages.png)

- **Wersja robocza** to etap tworzony przez Arthura dla nowego artykułu.
- **Przegląd** to etap, na którym Eddie przejmuje artykuł, aby sprawdzić treść.
- **Zatwierdzenie** to etap, na którym Pru przejmuje artykuł, aby zdecydować, czy
  jest wystarczająco dobry do opublikowania.
- **Publikacja** to etap, na którym artykuł został zatwierdzony i opublikowany.

Formularze wprowadzania danych etapu nie wymagają większych wyjaśnień — zawierają jedynie
nazwę i opis.

## Przejścia

Między każdym etapem wymagane są dwa przejścia: jedno umożliwiające cofnięcie etapu,
jeśli na poprzednim etapie potrzebna jest dodatkowa praca, oraz drugie umożliwiające
przejście do następnego etapu. Dodatkowe przejścia są wymagane do obsługi usunięcia
artykułu:

![Lista przepływów pracy](../../../pl/images/workflows/workflow-example-1/03-example-1-workflow-transitions.png)

- **Wersja robocza/Przegląd**, aby przenieść etap z Wersji roboczej do Przeglądu.
- **Przegląd/Wersja robocza**, aby cofnąć etap z Przeglądu do Wersji roboczej.
- **Przegląd/Zatwierdzenie**, aby przenieść etap z Zatwierdzenia do Przeglądu.
- **Zatwierdzenie/Przegląd**, aby cofnąć etap z Zatwierdzenia do Przeglądu.
- **Przegląd/Publikacja**, aby przenieść artykuł do etapu Publikacja i zmienić jego
  stan na *Opublikowany*.
- **Publikacja**, aby ustawić stan artykułu na *Opublikowany*, gdy przejście jest
  wykonywane przez Autora lub Redaktora.
- **Wycofaj publikację**, aby zmienić stan artykułu na *Nieopublikowany*.
- **Archiwizuj**, aby zmienić stan artykułu na *Zarchiwizowany*.
- **Przenieś do kosza**, aby zmienić stan artykułu na *W koszu*.

Ostatnie trzy przejścia umożliwiają Pru zmianę stanu artykułu, gdy nie jest już potrzebny.

### Edycja przejścia

Formularz wprowadzania daty ma cztery karty, zaczynając od karty *Przejście*:

![Lista przepływów pracy](../../../pl/images/workflows/workflow-example-1/04-example-1-edit-transition.png)

- **Nazwa** Najlepiej użyć w nazwie etapów bieżącego i docelowego.
- **Bieżący etap** Etap przed wykonaniem przejścia.
- **Docelowy etap** Etap po wykonaniu przejścia.
- **Uwaga** Wszelkie wyjaśnienia pomagające opisać przejście.

#### Karta *Działania przejścia*:

![Lista przepływów pracy](../../../pl/images/workflows/workflow-example-1/05-example-1-edit-transition-actions.png)

- **Stan wyróżnienia** Określ wyróżniony stan, jaki element powinien mieć po
  wykonaniu tego przejścia. Pozostaw wartość *-Nie wybrano-* w przypadku, gdy
  użytkownik, który prawdopodobnie wykona to przejście, nie ma uprawnień do
  wyróżniania artykułów.
- **Stan publikacji** Określ opublikowany stan, jaki element powinien mieć po
  wykonaniu tego przejścia. Pozostaw wartość *-Nie wybrano-* w przypadku, gdy
  użytkownik, który prawdopodobnie wykona to przejście, nie ma uprawnień do
  zmiany stanu artykułu.

#### Karta *Powiadomienia*:

![Lista przepływów pracy](../../../pl/images/workflows/workflow-example-1/06-example-1-edit-transition-notification.png)

- **Wyślij powiadomienie** Ustaw tę opcję na *Tak* tam, gdzie powiadomienia są konieczne, na przykład gdy Arthur musi powiadomić Eddiego, że artykuł jest gotowy do sprawdzenia.
- **Dodatkowy tekst wiadomości** Jest to ogólny dodatkowy tekst pomocny dla odbiorcy.
- **Grupy użytkowników** Możesz wybrać wysyłanie powiadomienia do jednej lub większej liczby grup użytkowników albo do żadnej z nich i zamiast tego wysłać powiadomienie do poszczególnych osób.
- **Użytkownicy** Wybierz poszczególnych użytkowników z listy użytkowników.

#### Karta *Uprawnienia*:

Zwróć uwagę, że dla użytkownika *Autor* opcja *Wykonaj przejście* jest ustawiona na Dozwolone (Dziedziczone). Nie zmieniaj tych ustawień dla innych przejść, których Autor nie powinien używać, ponieważ wpłynie to również na Redaktorów i Wydawców.

## Kategoria artykułu

Każdy artykuł jest przypisywany do przepływu pracy przy pierwszym zapisaniu. Jeśli artykuł zostanie najpierw przypisany do kategorii, dla której wybrano przepływ pracy, zostanie przypisany do tego przepływu pracy. W przeciwnym razie zostanie przypisany do domyślnego przepływu pracy. Może to być kłopotliwe, ponieważ komponent przepływu pracy nie udostępnia metody zmiany przepływu pracy po jego przydzieleniu. Można go zmienić jako superużytkownik za pomocą działania wsadowego na stronie listy artykułów.

### Utwórz kategorię Newslettera

Do wyświetlania Newslettera jako bloga kategorii oraz zapewnienia, że artykuły Newslettera będą przypisywane do przepływu pracy Newslettera, potrzebna jest nowa kategoria Newslettera.

![Lista przepływów pracy](../../../pl/images/workflows/workflow-example-1/07-example-1-newsletter-category.png)

## Pozycja menu Newslettera

Aby odwiedzający witrynę mogli zobaczyć Newsletter, musi on być stroną główną albo być powiązany z pozycją menu. Na potrzeby tego przykładu utwórz nową pozycję menu typu *Blog kategorii*, używając kategorii *Newsletter*.

Przetestuj pozycję menu witryny. Prawdopodobnie będzie to pusta strona z następującym komunikatem:

<div class="alert alert-info">
W tej kategorii nie ma artykułów. Jeśli na tej stronie wyświetlane są podkategorie, mogą one zawierać artykuły.
</div>

## Zaloguj się jako Arthur

Pamiętasz Arthura, Autora? Po zalogowaniu na stronie Newslettera powinien być widoczny przycisk **Nowy artykuł**. Wybierz go, aby utworzyć nowy artykuł.

### Utwórz artykuł

Wypełnij formularz edycji artykułu tak jak w przypadku dowolnego artykułu. Jednak przed pierwszym zapisaniem otwórz kartę *Publikowanie*.

- **Etap przepływu pracy** powinien być ustawiony na **Wykonaj przejście** *Wersja robocza/Sprawdzenie*.
- **Kategoria** powinna być ustawiona na *Newsletter*.

Po zakończeniu edycji artykułu wybierz *Zapisz* lub *Zapisz i zamknij*.

<div class="alert alert-danger">Po zamknięciu artykułu Arthur nie będzie mógł ponownie go edytować, ponieważ użytkownicy należący do grupy Autorzy nie mogą wyświetlać nieopublikowanych artykułów.</div>

## Zaloguj się jako Eddie

Eddie, Redaktor, ma uprawnienia do wyświetlania nieopublikowanych artykułów, dlatego strona Newslettera wyświetla mu wszystkie nieopublikowane elementy, które może edytować.

### Sprawdź artykuł

Wybierz artykuł utworzony przez Eddiego i wprowadź wszelkie zmiany wymagane, aby go ulepszyć. Gdy uznasz, że jest gotowy, na karcie *Publikowanie*:

- **Etap przepływu pracy** powinien być ustawiony na **Wykonaj przejście** *Sprawdzenie/Zatwierdzenie*.

W przeciwieństwie do Arthura, który po zapisaniu nie może zobaczyć swojego artykułu, Eddie może ponownie wyświetlać i edytować artykuł. Może również ustawić przejście dla następnego etapu na Zatwierdź/Opublikuj. Przejście zadziała, ale artykuł nie zostanie opublikowany, ponieważ Eddie nie ma uprawnienia do publikowania.

## Zaloguj się jako Pru

Po ustawieniu etapu Zatwierdzenie w przepływie pracy Pru powinna otrzymać wiadomość z prośbą o podjęcie działania. Zaloguj się więc jako Pru, aby sprawdzić artykuł i ustawić jego etap przepływu pracy na **Wykonaj przejście** *Publikuj*. Wybierz *Zapisz i zamknij* artykuł, aby zobaczyć opublikowany rezultat. Wyloguj się, aby zobaczyć rezultat bez łącza Edytuj.

Na marginesie: potrzebny jest kolejny etap umożliwiający Pru cofnięcie etapu z Publikuj do Sprawdzenie, jeśli będzie chciała, aby Eddie coś poprawił.

## Przepływ pracy zaplecza

Grupy użytkowników Autor, Redaktor i Wydawca są przeznaczone do użytku w interfejsie frontowym. 
Problem Arthura polega na tym, że nie może uzyskać dostępu do swoich artykułów roboczych z poziomu
interfejsu frontowego, ponieważ jego grupa użytkowników nie ma dostępu do wyświetlania
nieopublikowanych artykułów. 

Możesz zezwolić na dostęp do zaplecza wszystkim członkom tych grup w następujący sposób:

- Przejdź do strony **Konfiguracja globalna**.
- Wybierz kartę **Uprawnienia**.
- Wybierz *Autor* i ustaw opcję **Logowanie administratora** na *Dozwolone*.
- **Zapisz**
- Przejdź do strony **Artykuły: Opcje**.
- Wybierz kartę **Uprawnienia**.
- Wybierz *Autor* i ustaw opcję **Dostęp do interfejsu administracyjnego** na *Dozwolone*.

Umożliwi to Arthurowi, Eddiemu i Pru logowanie się do zaplecza z dostępem do
elementów treści. Znacznie uproszczony pulpit główny:

![Pulpit główny Arthura](../../../pl/images/workflows/workflow-example-1/08-example-1-backend-home.png)

Arthur ma jednak dostęp do swoich artykułów roboczych:

![Lista artykułów Arthura](../../../pl/images/workflows/workflow-example-1/09-example-1-backend-articles.png)

Zauważ, że Arthur nie może edytować ostatniego elementu na liście, ponieważ nie jest
to jeden z jego własnych artykułów. Tytuł artykułu nie jest powiązany. Podobnie Arthur
nie może edytować żadnej z istniejących kategorii, ponieważ nie ma do tego uprawnień
i one również nie są powiązane. Może utworzyć nową kategorię, ale jest ona Nieopublikowana
i nie może jej opublikować!

## Rozwiązanie problemu z nieprawidłowym przepływem pracy

Jeśli przypiszesz artykuł do nieprawidłowego przepływu pracy, dostępne są dwie metody
rozwiązania tego problemu.

### Metoda superużytkownika

- Przejdź do listy **Artykuły**.
- Zaznacz pole wyboru problematycznego artykułu.
- Wybierz przycisk **Działania** na pasku narzędzi.
- Wybierz z listy przycisk **Przetwarzanie wsadowe**.
- Wybierz opcję **Zmień etap** w oknie dialogowym *Przetwarzanie wsadowe wybranych artykułów*.
- Wybierz odpowiedni docelowy przepływ pracy i etap.
- Wybierz przycisk **Przetwórz**.

![Lista artykułów Arthura](../../../en/images/workflows/workflow-example-1/10-example-1-backend-batch.png)

### Metoda awaryjna

Alternatywnie możesz edytować tabelę bazy danych za pomocą phpMyAdmin lub podobnego narzędzia.

Wymagane informacje:

- Identyfikator artykułu z ostatniej kolumny listy artykułów.
- Identyfikator etapu w wymaganym przepływie pracy z ostatniej kolumny
  listy etapów wybranego przepływu pracy.

W phpMyAdmin:

- Przejrzyj tabelę #__workflow_associations, aby znaleźć wartość item_id zawierającą
  identyfikator artykułu.
- Zmień wartość stage_id na identyfikator etapu wyszukany w wymaganym przepływie pracy.

Wróć do listy artykułów i sprawdź, czy problematyczny element korzysta teraz
z prawidłowego przepływu pracy.

*Przetłumaczone przez openai.com*