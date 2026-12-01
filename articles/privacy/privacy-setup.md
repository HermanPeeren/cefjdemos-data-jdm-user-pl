<!--
{
    "source": "https://docs.joomla.org/J4.x:Privacy_Setup",
    "title": "Konfiguracja prywatno\u015bci",
    "description": " ",
    "author": ""
}
-->

## Komponent prywatności

Komponent prywatności służy do zarządzania informacjami dotyczącymi prywatności, zbierania żądań udostępnienia informacji lub żądań usunięcia informacji. Opiera się na adresach e-mail, dlatego przede wszystkim dotyczy zarejestrowanych użytkowników, którzy muszą podać adres e-mail podczas rejestracji. Dotyczy również danych niezarejestrowanych użytkowników, których adresy e-mail zostały podane za pośrednictwem komponentu Kontaktów. Nie implementuje zgody na używanie plików cookie ani śledzenie wymagane przez RODO.

Gdy zbierane są dane osobowe, należy upewnić się, że:

- Użytkownik jest poinformowany, dlaczego prosisz o te informacje, w jasnym i łatwym do zrozumienia języku.
- Użytkownik wie, jakie dane na jego temat zbierasz.
- Użytkownik wie, do czego będziesz wykorzystywać te dane.
- Użytkownik aktywnie wyraził zgodę na wykorzystywanie danych.

Zazwyczaj informacje te są opisane w artykule dotyczącym polityki prywatności.

## Panel prywatności

Panel prywatności zawiera podsumowanie **żądań dotyczących prywatności** oraz **statusu prywatności** witryny. Aby uzyskać do niego dostęp:

- W menu administratora wybierz **Użytkownicy → Prywatność**.

![panel prywatności](../../../pl/images/privacy/privacy-setup/01-privacy-dashboard.png)

Domyślnie w panelu prywatności wyświetlane są dwa moduły:

### Żądania dotyczące prywatności

Ten moduł zawiera podsumowanie bieżących żądań udostępnienia informacji.

### Status prywatności

Ten moduł pokazuje status opcji, na które właściciele witryny powinni zwrócić uwagę:

- **Opublikowana polityka prywatności** ustaw artykuł dotyczący polityki prywatności we wtyczce **System - Zgoda na prywatność**.
- **Opublikowany element menu formularza żądania** ustaw element menu umożliwiający uwierzytelnionym użytkownikom przesyłanie żądań.
- **Nierozpatrzone pilne żądania** sprawdzaj potwierdzone żądania starsze niż okres określony w parametrach komponentu (domyślnie 14 dni) i powiadamiaj właściciela witryny o żądaniach wymagających pilnej uwagi.
- **Wysyłanie wiadomości e-mail włączone** witryna musi mieć możliwość wysyłania wiadomości e-mail w celu przetwarzania żądań dotyczących informacji.
- **Szyfrowanie bazy danych** ma znaczenie w przypadku korzystania ze zdalnej bazy danych.

## Wtyczka: System - Zgoda na prywatność

Jeśli ta wtyczka jest wyłączona, panel statusu prywatności na pulpicie wyświetli informację, że polityka prywatności jest **Niedostępna**, oraz udostępni łącze do formularza edycji wtyczki. Po włączeniu wtyczka prosi każdego nowego użytkownika rejestrującego się w witrynie o wyrażenie zgody na politykę prywatności. Wszyscy istniejący użytkownicy zostaną przekierowani do swojego profilu użytkownika, aby mogli wyrazić zgodę.

Aby skonfigurować zgody:

- W menu administratora wybierz **Pulpit główny **→** Wtyczki**.
- Znajdź wtyczkę **System - Zgoda na prywatność** (nie myl jej z wtyczką **Prywatność - Zgody**).
- Wybierz ją, aby otworzyć formularz wprowadzania danych wtyczki.

![wtyczka systemowa zgody na prywatność](../../../pl/images/privacy/privacy-setup/02-plugin-system-privacy-consent.png)

- Ustaw **Status** na **Włączona**.
- Opcjonalnie: wybierz lub utwórz artykuł, do którego będzie prowadzić formularz rejestracji. Możesz też ustawić typ prywatności na Element menu i wybrać lub utworzyć element menu.
- Wybierz kartę **Wygaśnięcie** i **Przełącz pomoc w tekście**, aby wyświetlić objaśnienie każdego pola. Włącz i dostosuj parametry, **jeśli** chcesz, aby zgody wygasały po wybranej liczbie dni.

### Uwagi dotyczące zgody na prywatność w witrynach wielojęzycznych:

**Skrócona polityka prywatności i komunikat przekierowania** Jeśli używasz domyślnego tekstu, zostanie on wyświetlony w języku użytkownika. Nie ma możliwości przetłumaczenia własnego tekstu. Jeśli chcesz dostosować tekst i wyświetlać go w wielu językach, pozostaw to pole puste i użyj funkcji nadpisywania języka Joomla, aby dostosować ciągi językowe `PLG_SYSTEM_PRIVACYCONSENT_NOTE_FIELD_DEFAULT` oraz `PLG_SYSTEM_PRIVACYCONSENT_REDIRECT_MESSAGE_DEFAULT` dla każdego zainstalowanego języka.

**Artykuł dotyczący prywatności** i **Element menu dotyczący prywatności** Jeśli powiążesz ten artykuł lub element menu z odpowiednikami w innych językach, polityka prywatności zostanie wyświetlona w odpowiednim języku użytkownika.

## Wtyczka: Użytkownik - Regulamin

Po włączeniu ta wtyczka prosi każdego nowego użytkownika rejestrującego się w witrynie o wyrażenie zgody na regulamin korzystania z witryny. Wszyscy istniejący użytkownicy zostaną przekierowani do swojego profilu użytkownika, aby mogli wyrazić zgodę.

Ta wtyczka nie jest domyślnie włączona. Aby ją włączyć:

- W menu administratora wybierz **Pulpit główny → Wtyczki**.
- Znajdź wtyczkę **Użytkownik - Regulamin**.
- Wybierz ją, aby otworzyć formularz wprowadzania danych wtyczki.
- Ustaw **Status** na **Włączona**.
- Opcjonalnie: wybierz lub utwórz artykuł, do którego będzie prowadzić formularz rejestracji.

### Użytkownik — uwagi dotyczące warunków korzystania dla witryn wielojęzycznych

**Krótka informacja o warunkach korzystania** Jeśli używasz domyślnego tekstu, będzie on
wyświetlany w języku użytkownika. Nie można przetłumaczyć
niestandardowego tekstu. Jeśli chcesz dostosować tekst i wyświetlać go
w wielu językach, pozostaw to pole puste i użyj funkcji nadpisywania
języka Joomla, aby dostosować
ciągi językowe `PLG_USER_TERMS_NOTE_FIELD_DEFAULT` dla każdego zainstalowanego
języka.

**Artykuł dotyczący warunków korzystania** Jeśli powiążesz ten artykuł
z odpowiednikami w innych językach, polityka prywatności będzie
wyświetlana w języku właściwym dla użytkownika.

## Widok zgody podczas rejestracji użytkownika

Oba dodatki pojawiają się na formularzu rejestracji użytkownika, jak na
poniższym zrzucie ekranu:

![widok zgód dotyczących prywatności w witrynie](../../../en/images/privacy/privacy-setup/03-privacy-consents-site.png)

## Pozycja menu: Żądanie informacji dotyczących prywatności

Zarejestrowani użytkownicy mogą zażądać podsumowania informacji lub ich
usunięcia za pośrednictwem pozycji menu. Skonfiguruj ją w następujący
sposób:

- Wybierz **Menu **→** Menu dolne** z menu administratora (użyj
  dowolnego menu, które jest najwygodniejsze).
- Wprowadź odpowiedni **Tytuł**, na przykład: **Żądanie informacji dotyczących prywatności**.
- Użyj przycisku **Wybierz**, aby otworzyć okno dialogowe typu pozycji menu.
- W sekcji **Prywatność** wybierz pozycję **Utwórz żądanie**.
- Ustaw pole **Dostęp** na **Zarejestrowani**.
- **Zapisz i zamknij**.

Przejdź do widoku witryny i sprawdź, czy pozycja menu nie jest wyświetlana,
gdy użytkownik nie jest zalogowany, oraz czy jest wyświetlana po
zalogowaniu. Użyj łącza i wypróbuj opcję **Eksportuj**. Opcję **Usuń**
możesz później wypróbować przy użyciu konta testowego. Jeśli istnieje
oczekujące żądanie, zobaczysz komunikat o błędzie:

„Nie można utworzyć żądania dotyczącego Twoich informacji. Istnieje już
aktywne żądanie dotyczące informacji dla tego adresu e-mail i typu
żądania. Skontaktuj się z właścicielem witryny, aby uzyskać aktualne
informacje na temat tego żądania.”

## Pozycja menu: Potwierdzenie żądania dotyczącego prywatności

Ze względów SEF możesz utworzyć ukrytą pozycję menu, za pomocą której
użytkownik potwierdzi żądanie. Będzie ona zawarta w łączu wysłanym
pocztą e-mail.

- Wybierz **Menu **→** Ukryte menu** z menu administratora (utwórz
  ukryte menu bez przypisanej pozycji modułu lub zobacz poniżej).
- Wprowadź odpowiedni **Tytuł**, na przykład: **Potwierdzenie żądania dotyczącego prywatności**.
- Użyj przycisku **Wybierz**, aby otworzyć okno dialogowe typu pozycji menu.
- W sekcji **Prywatność** wybierz pozycję **Potwierdź żądanie**.
- Jeśli nie masz ukrytego menu, użyj menu głównego i na karcie Typ łącza
  ustaw opcję **Wyświetlaj w menu** na **Nie**.
- **Zapisz i zamknij**.

## Pozycje menu administratora

Zapoznaj się z innymi pozycjami menu komponentu Prywatność.

### Żądania dotyczące prywatności w panelu administratora

Ten ekran jest centralnym miejscem przetwarzania i zarządzania żądaniami
użytkowników dotyczącymi informacji. Wskazówki dotyczące przetwarzania
żądań znajdziesz w powiązanym artykule na temat procesu obsługi
prywatności.

![żądania informacji dotyczących prywatności](../../../pl/images/privacy/privacy-setup/04-privacy-information-requests.png)

### Możliwości rozszerzeń

Ten ekran gromadzi i wyświetla informacje o możliwościach związanych z
prywatnością zgłaszanych przez poszczególne rozszerzenia. Ma on pomagać
w przygotowaniu dokumentacji, takiej jak artykuł dotyczący polityki
prywatności lub artykuł dotyczący warunków korzystania.

![żądania informacji dotyczących prywatności](../../../pl/images/privacy/privacy-setup/05-privacy-extension-capabilities.png)

Zawartość strony pochodzi z ciągów językowych w jądrze, komponencie
prywatności oraz dodatkach, które implementują zdarzenie
onPrivacyCollectAdminCapabilities. Obejmuje ono:

- Uwierzytelnianie
- Captcha
- Instalator
- Prywatność
- System
- Użytkownik

Informacje będą wyświetlane w języku wybranym podczas logowania do
panelu administratora.

### Zgody

Ten ekran wyświetla listę zgód, zaczynając od najnowszych. Będzie ona
wyświetlana w języku używanym w formularzu zgody, zazwyczaj podczas
rejestracji. Możesz wyszukiwać konkretnego użytkownika według nazwy.
Pamiętaj, że zgoda na warunki korzystania z witryny nie jest tutaj
rejestrowana. Jest ona zapisywana wyłącznie w dzienniku działań
użytkowników.

![zgody dotyczące prywatności](../../../pl/images/privacy/privacy-setup/06-privacy-consents.png)

*Przetłumaczone przez openai.com*