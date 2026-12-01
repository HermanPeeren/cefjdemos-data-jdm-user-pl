<!--
{
    "source": "https://docs.joomla.org/J6.x:Workflow_Scenarios_Example_2",
    "title": "Przyk\u0142ad przep\u0142ywu pracy 2",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Ten przykład dotyczy dwóch użytkowników, Alicji i Boba, którzy są odpowiednio
przewodniczącą i sekretarzem komitetu. Przepływ pracy obejmuje przygotowywanie
i zatwierdzanie porządków obrad oraz protokołów posiedzeń komitetu. Charlie jest 
członkiem komitetu, który uzyska dostęp do dokumentów komitetu po ich
opublikowaniu. Przepływ pracy korzysta wyłącznie z interfejsu frontendowego.

## Grupy użytkowników

Najpierw utwórz nowe grupy użytkowników, wszystkie jako elementy podrzędne grupy *Registered*.

- **Committee** Element podrzędny grupy *Registered* 
- **Chair** Element podrzędny grupy *Committee*
- **Secretary** Element podrzędny grupy *Committee*

![Niestandardowe grupy użytkowników](../../../pl/images/workflows/workflow-example-2/01-example-2-user-groups.png)

## Poziom dostępu użytkownika

- Utwórz nowy poziom **Committee** i dodaj grupę *Committee* do grup użytkowników z dostępem do wyświetlania.
- Na poziomie dostępu *Special* dodaj grupę *Committee* do grup użytkowników z dostępem do wyświetlania.

![Poziomy dostępu do wyświetlania](../../../pl/images/workflows/workflow-example-2/02-example-2-viewing-access-levels.png)

## Tworzenie użytkowników

- **Alice** w grupie *Chair*.
- **Bob** w grupie *Secretary*.
- **Charlie** w grupie *Committee*.

## Tworzenie przepływu pracy

- **Nazwa** *Committee Workflow*
- **Opis** *Przepływ pracy przygotowywania dokumentów komitetu.*
- **Uprawnienia**
  - **Committee** Wszystkie ustawione jako *Inherited* Niedozwolone (odziedziczone).
  - **Chair** Wszystkie ustawione jako *Allowed* z wyjątkiem *Delete*. Być może...
  - **Secretary** Wszystkie ustawione jako *Allowed* z wyjątkiem *Delete* i *Edit State*.

![Lista przepływów pracy](../../../pl/images/workflows/workflow-example-2/03-example-2-workflows-list.png)

### Tworzenie etapów przepływu pracy

- **Draft** 
  - **Notatka** *Dokumenty w przygotowaniu.* 
  - **Uprawnienia** Wszystkie pozostawione jako *Inherited*.
- **Review**
  - **Notatka** *Dokumenty oczekujące na zatwierdzenie.* 
  - **Uprawnienia** Wszystkie pozostawione jako *Inherited*.
- **Publish**
  - **Notatka** *Opublikowane dokumenty.* 
  - **Uprawnienia** Wszystkie pozostawione jako *Inherited*.

![Etapy przepływu pracy](../../../pl/images/workflows/workflow-example-2/04-example-2-stages-committee-workflow.png)

### Tworzenie przejść przepływu pracy

#### Od Draft do Review

Jest to normalne przejście do przodu w sekwencji etapów.

- **Nazwa** *Draft/Review*
- **Karta przejścia**
  - **Bieżący etap** *Draft*
  - **Docelowy etap** *Review*
  - **Notatka** *Przejście do następnego etapu.*
- **Karta działań przejścia**
  - **Stan wyróżnienia** *- None Selected -*
  - **Stan publikacji** *- None Selected -*
- **Karta powiadomień**
  - **Wyślij powiadomienie** *Yes* Odbiorcy muszą mieć włączoną opcję *Receive System Emails*,
    aby otrzymywać powiadomienia e-mail. 
  - **Dodatkowy tekst wiadomości** Coś specyficznego dla tego przepływu pracy?
  - **Grupy użytkowników** *Chair*
  - **Użytkownicy** Alternatywa dla korzystania z grup użytkowników.
- **Karta uprawnień** Wszystkie ustawione jako **Inherited**.

#### Od Review do Draft

Jest to powrót do wcześniejszego etapu w sekwencji, wywoływany, gdy
przewodnicząca wymaga od sekretarza wykonania dodatkowej pracy. Pola formularza są podobne
do pól Draft/Review, z wyjątkiem notatki oraz odwrócenia wartości *Bieżący etap*
i *Docelowy etap*.

#### Od Review do Publish

Jest to przejście, które zmienia stan elementu z *Unpublished*
na *Published*. Tylko przewodnicząca ma uprawnienia do wykonania tej zmiany.

- **Nazwa** *Review/Publish*
- **Karta przejścia**
  - **Bieżący etap** *Review*
  - **Docelowy etap** *Publish*
  - **Notatka** *Ostateczne przejście do publikacji.*
- **Karta działań przejścia**
  - **Stan wyróżnienia** *- None Selected -*
  - **Stan publikacji** *Published*
- **Karta powiadomień**
  - **Wyślij powiadomienie** *Yes* Odbiorcy muszą mieć włączoną opcję *Receive System Emails*,
    aby otrzymywać powiadomienia e-mail. 
  - **Dodatkowy tekst wiadomości** *Dokument komitetu został opublikowany i jest teraz dostępny do wyświetlenia.*
  - **Grupy użytkowników** *Committee*
  - **Użytkownicy** Alternatywa dla korzystania z grup użytkowników.
- **Karta uprawnień**
  - **Secretary** Ustaw opcję *Execute Transition* jako *Denied*.

#### Od Publish do Review

Jest to zmiana z Publish z powrotem na Review. Czy jest naprawdę konieczna? Opublikowany 
artykuł może nadal być edytowany przez sekretarza lub przewodniczącą. Być może dokument 
komitetu zawierający poufne dane został opublikowany przez pomyłkę.

Jeśli jest wymagana, utwórz przejście podobne do przejścia *Review to Publish*,
ale z odwróconymi etapami, opcją *Transition Actions / Publishing State*
ustawioną jako *Unpublished* oraz ogólnym komunikatem w polu *Additional Message Text*.

#### Archiwizowanie

Jest to przejście wykonywane, gdy dokument komitetu nie jest już potrzebny.
W przepływie pracy pozostaje on na etapie Publish, ale stan artykułu zostaje
zmieniony z Published na Archived.

- **Nazwa** *Archive*
- **Karta przejścia**
  - **Bieżący etap** *Publish*
  - **Docelowy etap** *Publish*
  - **Notatka** *Zmień stan elementu z Published na Archived.*
- **Karta działań przejścia**
  - **Stan wyróżnienia** *- None Selected -*
  - **Stan publikacji** *Archived*
- **Karta powiadomień**
  - **Wyślij powiadomienie** *No* Nie jest to przejście wymagające działania. 
- **Karta uprawnień**
  - **Secretary** Ustaw opcję *Execute Transition* jako *Denied*.

![Przejścia przepływu pracy](../../../pl/images/workflows/workflow-example-2/05-example-2-transitions-committee-workflow.png)

## Utwórz nową kategorię

<div class="alert alert-warning">Ten krok jest naprawdę ważny! Nowe artykuły Komitetu
muszą być tworzone z użyciem tej kategorii, w przeciwnym razie zostanie im przypisany domyślny
przepływ pracy, którego zmiana wymaga uprawnień superużytkownika.</div>

- **Tytuł** *Komitet* 
- **Przepływ pracy** Wybierz *Przepływ pracy Komitetu* z listy przepływów pracy.
- **Uprawnienia** 
  - Autor, Redaktor i Wydawca: Wszystkie ustawione na *Niedozwolone* lub pozostawione jako 
    *Niedozwolone (Odziedziczone)*.
  - Komitet: Wszystkie pozostawione jako *Odziedziczone*.
  - Przewodniczący: Wszystkie z wyjątkiem *Usuwanie* ustawione na *Dozwolone*.
  - Sekretarz: Wszystkie z wyjątkiem *Usuwanie* i *Zmiana stanu* ustawione na *Dozwolone*,

## Utwórz pozycję menu

- **Tytuł** *Artykuły Komitetu*
- **Typ pozycji menu** Lista kategorii
- **Wybierz kategorię** *Komitet*
- **Dostęp** *Komitet*

![Pozycja menu artykułów Komitetu](../../../pl/images/workflows/workflow-example-2/06-example-2-menu-item.png)

## Sprawdź witrynę

Loguj się kolejno jako Alicja, Bob, Charlie i superużytkownik, aby sprawdzić, co mogą zobaczyć:

Alicja, Bob i Charlie mogą zobaczyć pozycję menu, ale nikt inny nie może, nawet 
superużytkownik. Po wybraniu pozycji menu Alicja i Bob mogą zobaczyć tabelę 
artykułów Komitetu, w tym artykuły, które nie zostały opublikowane. Charlie może zobaczyć tylko
tabelę opublikowanych artykułów Komitetu lub komunikat wyjaśniający, jeśli żaden
nie został opublikowany.

Alicja i Bob mogą również zobaczyć odnośnik Edytuj przy każdym artykule oraz przycisk **Nowy artykuł**. 
Zwykle Bob używa go do tworzenia artykułu Komitetu, ale Alicja
również może to zrobić.

![Widok Boba strony listy kategorii artykułów Komitetu](../../../pl/images/workflows/workflow-example-2/07-example-2-committee-papers.png)

### Aby utworzyć i opublikować artykuł Komitetu

- Zaloguj się jako Sekretarz i wybierz przycisk **Nowy artykuł** na stronie 
  *Artykuły Komitetu*.
- Wprowadź tekst i kliknij *Zapisz*. Można to robić podczas kilku sesji edycji, 
  być może przez kilka dni lub tygodni. Artykuł pozostaje nieopublikowany i na etapie Szkic do momentu, aż...
- Wybierz kartę *Publikowanie* w formularzu edycji i ustaw *Etap przepływu pracy* na 
  Uruchom przejście **Szkic/Recenzja**. 
- Wybierz **Zapisz i zamknij**, aby uruchomić przejście.
- Na tym etapie praca Sekretarza jest zakończona, a do Przewodniczącego Komitetu wysłano wiadomość.
- Przewodniczący loguje się, sprawdza artykuł przygotowany do recenzji i używa przejścia 
  **Recenzja/Publikacja**, aby ustawić artykuł jako *Opublikowany*. Na tym etapie praca
  Przewodniczącego jest zakończona, a do członków Komitetu wysyłana jest wiadomość.
- Członkowie Komitetu mogą się zalogować i uzyskać dostęp do opublikowanego artykułu.

*Przetłumaczone przez openai.com*