<!--
{
    "source": "https://docs.joomla.org/J4.x:Privacy_Workflow",
    "title": "Proces obs\u0142ugi prywatno\u015bci",
    "description": " ",
    "author": ""
}
-->

## Tworzenie żądania

Przetwarzanie żądań dotyczących danych osobowych jest głównym celem
komponentu prywatności. Użytkownicy mogą poprosić o podsumowanie swoich
danych osobowych lub o usunięcie wszystkich swoich danych osobowych.
Żądanie można utworzyć za pośrednictwem formularza żądania przez
uwierzytelnionego użytkownika lub przez superużytkownika.

W tym kontekście użytkownik oznacza każdą osobę fizyczną lub organizację,
która złożyła żądanie, niezależnie od tego, czy posiada zarejestrowane
konto użytkownika. Na przykład żądania mogą pochodzić od osób fizycznych
lub organizacji, które zostały dodane do witryny jako kontakty.

Dane osobowe są oparte na adresach e-mail, a automatyczne przetwarzanie
jest ograniczone do rozszerzeń, które zgłaszają obsługę prywatności.

*WAŻNE* Aby tworzyć i przetwarzać żądania dotyczące informacji, witryna
MUSI mieć możliwość wysyłania wiadomości e-mail, ponieważ właściciel
informacji musi potwierdzić żądanie.

### Żądanie uwierzytelnionego użytkownika

Zarejestrowani użytkownicy mogą przesłać żądanie dotyczące informacji za
pośrednictwem odnośnika menu *Żądanie informacji dotyczących prywatności*,
dostępnego wyłącznie po zalogowaniu. Dobrym miejscem na taki odnośnik
jest to samo menu, w którym znajduje się odnośnik do witryny
**Polityka prywatności**. Często preferowanym miejscem jest dolne menu w
stopce witryny. Podczas przesyłania żądania dotyczącego informacji
użytkownik musi podać:

- Typ żądania: Eksportuj lub Usuń, wybrany z listy rozwijanej.

![żądanie użytkownika dotyczące procesu obsługi prywatności](../../../pl/images/privacy/privacy-workflow/01-privacy-workflow-user-request.png)

Po przesłaniu zostanie wyświetlony komunikat informujący, że żądanie
zostało zaakceptowane, a wiadomość e-mail z weryfikacją jest w drodze:

![zaakceptowane żądanie użytkownika dotyczące procesu obsługi prywatności](../../../pl/images/privacy/privacy-workflow/02-privacy-workflow-user-request-accepted.png)

lub że *Nie można utworzyć żądania dotyczącego informacji. Istnieje już
aktywne żądanie dotyczące informacji dla tego adresu e-mail i typu
żądania. Skontaktuj się z właścicielem witryny, aby uzyskać informacje o
tym żądaniu.*

### Tworzenie przez superużytkownika

Na stronie **Prywatność: Żądania dotyczące informacji** każdy
superużytkownik może utworzyć nowe żądanie dotyczące informacji. Jest to
jedyny sposób tworzenia żądań dotyczących informacji dla użytkowników,
którzy NIE mają kont w witrynie. Aby utworzyć żądanie:

- Wybierz **Użytkownicy → Prywatność → Żądania** z menu
  administratora.
- Wybierz przycisk **Nowe** na pasku narzędzi.
- W polu **E-mail** wprowadź adres e-mail użytkownika.
- W polu **Typ żądania** wybierz Eksportuj lub Usuń z listy rozwijanej.
- **Zapisz i zamknij**.

Po utworzeniu żądania nie można go edytować. Można je jedynie
unieważnić lub przetworzyć.

## Potwierdzanie żądania

Po utworzeniu żądania, niezależnie od sposobu jego utworzenia, użytkownik
otrzyma wiadomość e-mail zawierającą odnośnik do formularza potwierdzenia.

![potwierdzenie żądania użytkownika w procesie obsługi prywatności](../../../pl/images/privacy/privacy-workflow/03-privacy-workflow-user-request-confirm.png)

Użytkownik musi wprowadzić token podany w wiadomości e-mail i przesłać
formularz. Token jest ważny przez 24 godziny. Jeśli żądanie nie zostanie
potwierdzone w tym czasie, zostanie oznaczone jako **Unieważnione** na
liście żądań dotyczących prywatności i trzeba będzie przesłać nowe
żądanie.

Po potwierdzeniu żądania przez użytkownika do superużytkowników zostanie
wysłana wiadomość e-mail informująca, że wymagane jest działanie.

- Wybierz **Użytkownicy → Prywatność → Żądania** z menu
  administratora.
- Żądania wymagające działania zostaną oznaczone jako **Potwierdzone**.

![lista żądań dotyczących informacji w procesie obsługi prywatności](../../../pl/images/privacy/privacy-workflow/04-privacy-workflow-information-requests-list.png)

## Przetwarzanie żądania eksportu

Po potwierdzeniu żądania eksportu superużytkownicy mają dostępne dwa
działania.

- Eksportuj dane: spowoduje zebranie wszystkich danych dotyczących
  podmiotu żądania dotyczącego informacji i utworzenie pliku XML, który
  zostanie pobrany na komputer. Jest to przydatne, ponieważ pozwala
  właścicielom witryny przejrzeć wyeksportowane dane przed wysłaniem ich
  użytkownikowi.
- Wyślij eksport danych e-mailem: spowoduje zebranie wszystkich danych
  dotyczących podmiotu żądania dotyczącego informacji, utworzenie pliku
  XML (takiego samego jak utworzony przez działanie Eksportuj dane) oraz
  wysłanie użytkownikowi wiadomości e-mail z dołączonym plikiem
  wyeksportowanych danych.

**Ważne:** Działanie eksportu może zbierać dane tylko z rozszerzeń, które
obsługują prywatność. Dlatego superużytkownik zajmujący się żądaniem
powinien przejrzeć eksport i w razie potrzeby uwzględnić dane zawarte w
rozszerzeniach przechowujących dane osobowe, ale nieobsługujących
prywatności.

## Przetwarzanie żądania usunięcia

Po potwierdzeniu żądania usunięcia superużytkownicy mają do
dyspozycji tylko jedno działanie.

- Usuń dane: Ten proces zanonimizuje i/lub usunie dane związane z
  osobą, której dotyczą informacje. W przypadku żądań, w których właściciel
  informacji ma również zarejestrowane konto użytkownika, ten proces
  zanonimizuje nazwę, nazwę użytkownika i adres e-mail konta, a także
  zablokuje możliwość zalogowania się na konto oraz wyloguje użytkownika
  z witryny, jeśli w momencie przetwarzania żądania jest on zalogowany.

**Ważne:** Działanie usuwania może gromadzić dane wyłącznie z rozszerzeń
obsługujących prywatność. Dlatego superużytkownik, który obsługuje
żądanie, powinien przejrzeć eksport i w razie potrzeby ręcznie
zanonimizować lub usunąć dane zawarte w rozszerzeniach przechowujących
dane osobowe, ale nieobsługujących prywatności.

Po wybraniu przycisku **Usuń dane** pojawi się komunikat potwierdzający
**Dane usunięte**, ale lista Prywatność: Żądania dotyczące informacji
pozostanie bez zmian. Dane użytkownika zostaną usunięte lub
zanonimizowane, ale dane w tabelach \#\_\_action_logs, \#\_\_messages i
\#\_\_privacy_requests nie zostaną zmienione (zobacz poniżej).

## Kończenie żądania

Po przetworzeniu żądania należy oznaczyć je jako ukończone.
Oznacza to, że żądanie zostało zrealizowane i nie ma już żadnych
dalszych działań do wykonania.

- Na liście **Prywatność: Żądania dotyczące informacji** wybierz adres e-mail
  przetwarzanego żądania.
- W formularzu **Prywatność: Przegląd żądania dotyczącego informacji**:
  - Przejrzyj dane.
  - Jeśli nie wykonano tego wcześniej w widoku listy, wybierz odpowiedni przycisk
    **Eksportuj**, **Wyślij e-mailem** lub **Usuń** z paska narzędzi.
- Wybierz przycisk **Ukończ** z paska narzędzi (lub przycisk **Unieważnij**,
  jeśli żądanie zostanie uznane za nieprawidłowe),

![prywatność — przegląd żądania dotyczącego informacji](../../../pl/images/privacy/privacy-workflow/05-privacy-workflow-review-information-request.png)

## Na koniec

Aby usunąć dane dziennika działań użytkowników:

- W menu administratora wybierz **Użytkownicy → Dziennik działań użytkowników**.
- Wyszukaj nazwę użytkownika lub adres e-mail usuniętego użytkownika.
- Zaznacz pole wyboru **Zaznacz wszystkie elementy**.
- Wybierz przycisk **Usuń** na pasku narzędzi.

Aby usunąć dane wiadomości prywatnych i dane żądań dotyczących prywatności:

- Nie ma łatwego sposobu na zbiorcze usunięcie żadnego z tych typów danych
  z poziomu Joomla. Najszybszą metodą jest wyszukanie nazwy użytkownika
  (adresu e-mail) w bazie danych za pomocą phpMyAdmin i usunięcie tam
  rekordów. Oto przykładowy zrzut ekranu:

![prywatność — usuwanie za pomocą phpMyAdmin](../../../en/images/privacy/privacy-workflow/06-privacy-workflow-delete-with-phpmyadmin.png)

## Dodatkowe zasoby

-  [Przewodnik dewelopera dotyczący zestawu narzędzi prywatności](https://docs.joomla.org/Special:MyLanguage/J3.x:Integrate_Extensions_with_the_Privacy_Component)

*Przetłumaczone przez openai.com*

