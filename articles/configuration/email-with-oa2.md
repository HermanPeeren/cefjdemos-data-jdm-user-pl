<!--
{
    "source": "https://guide.joomla.org/user-guide/configuration/sending-email-using-oauth-2-0",
    "title": "Wysy\u0142anie wiadomo\u015bci e-mail przy u\u017cyciu OAuth 2.0",
    "description": " ",
    "author": ""
}
-->

Od wersji 6.2 Joomla obsługuje uwierzytelnianie OAuth 2.0 dla połączeń SMTP.

Zamiast przechowywać hasło konta SMTP, Joomla autoryzuje dostęp za pośrednictwem dostawcy poczty. Dostawca zwraca długoterminowy **token odświeżania**, którego Joomla może później użyć do żądania krótkoterminowych **tokenów dostępu** na potrzeby uwierzytelniania SMTP.

Podstawowy przebieg wygląda następująco:

    Joomla
      ↓
    Strona autoryzacji dostawcy OAuth
      ↓
    Użytkownik loguje się i udziela dostępu
      ↓
    Dostawca przekierowuje z powrotem do Joomla
      ↓
    Joomla otrzymuje kod autoryzacyjny
      ↓
    Joomla wymienia kod na tokeny
      ↓
    Token odświeżania zostaje zapisany
      ↓
    Tokeny dostępu są tworzone, gdy wymagane jest uwierzytelnianie SMTP

Hasło SMTP nie jest zatem używane do uwierzytelniania OAuth 2.0.

## Zanim rozpoczniesz

Konfiguracja składa się z kilku etapów.

1.  Utwórz lub zarejestruj aplikację OAuth u dostawcy poczty.
2.  Skonfiguruj dozwolony identyfikator URI przekierowania aplikacji.
3.  Skonfiguruj wymagane uprawnienia SMTP lub zakresy OAuth.
4.  Utwórz identyfikator klienta i klucz tajny klienta.
5.  Jeśli dostawca tego wymaga, opublikuj, wdroż lub aktywuj aplikację OAuth.
6.  Poczekaj, aż zmiany po stronie dostawcy zostaną rozpropagowane. W zależności od dostawcy i konfiguracji dzierżawy może to potrwać około godziny.
7.  Wprowadź ustawienia OAuth w Joomla.
8.  Zapisz konfigurację Joomla.
9.  Rozpocznij autoryzację OAuth z poziomu Joomla.
10.  Zaloguj się do konta SMTP i udziel żądanego uprawnienia.
11.  Sprawdź, czy Joomla otrzymała i zapisała token odświeżania.
12.  Wyślij testową wiadomość e-mail.

Nie zakładaj, że nowo utworzona lub zmodyfikowana aplikacja OAuth będzie od razu gotowa do użycia. Zmiany konfiguracji po stronie dostawcy mogą potrzebować czasu, aby stać się skuteczne.

## Ustawienia OAuth 2.0 w Joomla

Otwórz:

    System
    → Konfiguracja globalna
    → Serwer
    → Poczta

Wybierz:

    Program pocztowy: SMTP
    Uwierzytelnianie SMTP: OAuth 2.0

Joomla wyświetli pola konfiguracji OAuth 2.0.

### Adres nadawcy

Skonfigurowany **Adres nadawcy** powinien odpowiadać skrzynce pocztowej używanej jako nazwa użytkownika SMTP.

Przykład:

    Adres nadawcy:
    user@example.com
    
    Nazwa użytkownika SMTP:
    user@example.com

W standardowej konfiguracji SMTP OAuth 2.0 obie wartości powinny odnosić się do tej samej skrzynki pocztowej.

Użycie innego adresu nadawcy może wymagać dodatkowych uprawnień po stronie dostawcy, takich jak **Wysyłanie jako**, aliasy lub uprawnienia delegowanej skrzynki pocztowej, a w przeciwnym razie może spowodować odrzucenie wiadomości przez dostawcę.

### Nazwa użytkownika SMTP

Nazwa użytkownika SMTP identyfikuje skrzynkę pocztową używaną przez Joomla do uwierzytelniania SMTP.

Zwykle jest to pełny adres e-mail:

    user@example.com

Konto autoryzowane podczas procesu OAuth powinno zazwyczaj być tym samym kontem.

### Identyfikator klienta OAuth2

Identyfikator klienta identyfikuje aplikację OAuth zarejestrowaną u dostawcy poczty.

Jest generowany przez dostawcę podczas tworzenia aplikacji OAuth lub klienta OAuth.

Przykład:

    aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee

Identyfikator klienta nie jest tajny.

### Klucz tajny klienta OAuth2

Klucz tajny klienta uwierzytelnia aplikację OAuth Joomla u dostawcy.

Jest tworzony przez dostawcę jednocześnie z aplikacją OAuth lub po jej utworzeniu.

Przykład:

    Klucz tajny klienta OAuth2:
    ••••••••••••••••

Klucz tajny klienta musi pozostać prywatny.

Nie należy go:

*   publikować
*   umieszczać w publicznym repozytorium
*   dołączać do dokumentacji
*   udostępniać między niezależnymi instalacjami Joomla, chyba że celowo używają tej samej aplikacji OAuth

### Zakres OAuth2

Zakres informuje dostawcę, o jakie uprawnienia wnioskuje Joomla.

Zakresy są zależne od dostawcy.

W przypadku uwierzytelniania SMTP zakres zwykle przyznaje uprawnienia do uzyskiwania dostępu do skrzynki użytkownika lub wysyłania za jej pośrednictwem wiadomości.

Można zażądać jednego lub większej liczby zakresów.

Jeśli wymaganych jest wiele zakresów, zwykle oddziela się je spacjami:

    scope1 scope2 scope3

Dokładna wartość zakresu zależy od dostawcy poczty.

### Adres URL autoryzacji OAuth2

Adres URL autoryzacji to punkt końcowy dostawcy, w którym użytkownik loguje się i przyznaje Joomla dostęp.

Joomla przekierowuje administratora do tego adresu URL po rozpoczęciu autoryzacji OAuth.

Następnie dostawca:

1.  uwierzytelnia użytkownika
2.  wyświetla żądane uprawnienia
3.  prosi o zgodę, jeśli jest wymagana
4.  przekierowuje przeglądarkę z powrotem do Joomla

Dokładny adres URL zależy od dostawcy.

### Adres URL tokenu OAuth2

Adres URL tokenu to punkt końcowy dostawcy używany przez Joomla do wymiany danych uwierzytelniających OAuth.

Jest używany do dwóch ważnych operacji.

Najpierw, po autoryzacji:

    kod autoryzacyjny
        ↓
    punkt końcowy tokenu
        ↓
    token dostępu + token odświeżania

Później:

    token odświeżania
        ↓
    punkt końcowy tokenu
        ↓
    nowy token dostępu

Administrator zwykle nigdy nie korzysta bezpośrednio z tego punktu końcowego.

## Identyfikator URI przekierowania OAuth

Dostawcy OAuth wymagają zarejestrowania adresu URL wywołania zwrotnego Joomla w aplikacji OAuth.

W przypadku Joomla adres URL wywołania zwrotnego to:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Zastąp:

    https://www.example.com

rzeczywistym adresem URL witryny Joomla.

Identyfikator URI przekierowania skonfigurowany u dostawcy musi odpowiadać identyfikatorowi URI wysyłanemu przez Joomla podczas autoryzacji.

W szczególności sprawdź:

*   protokół
*   nazwę hosta
*   ścieżkę
*   ciąg zapytania
*   ścieżkę administratora Joomla

Na przykład:

    https://example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

oraz:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

to różne identyfikatory URI przekierowania.

## Podsumowanie Microsoft 365

W typowej konfiguracji Microsoft 365 z jedną dzierżawą użyj:

    Host SMTP:
    smtp.office365.com
    
    Port SMTP:
    587
    
    Zabezpieczenia SMTP:
    STARTTLS
    
    Uwierzytelnianie SMTP:
    OAuth 2.0
    
    Adres e-mail nadawcy:
    user@example.com
    
    Nazwa użytkownika SMTP:
    user@example.com
    
    Identyfikator klienta OAuth2:
    <Application (client) ID>
    
    Wpis tajny klienta OAuth2:
    <Client Secret Value>
    
    Zakres OAuth2:
    https://outlook.office.com/SMTP.Send offline_access
    
    Adres URL autoryzacji OAuth2:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize
    
    Adres URL tokenu OAuth2:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Zarejestruj ten identyfikator URI przekierowania w Microsoft Entra:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Upewnij się również, że dla skrzynki pocztowej włączono opcję **Authenticated SMTP**.

Po zmianie aplikacji, uprawnień lub ustawień Exchange odczekaj około godziny, aby zmiany zostały zastosowane.

### Omówienie Microsoft 365

Konfiguracja Microsoft obejmuje:

1.  Zarejestrowanie aplikacji w Microsoft Entra.
2.  Skonfigurowanie identyfikatora URI przekierowania Joomla.
3.  Skonfigurowanie delegowanych uprawnień SMTP.
4.  Utworzenie wpisu tajnego klienta.
5.  Upewnienie się, że dla skrzynki pocztowej włączono SMTP AUTH.
6.  W razie potrzeby odczekanie na zastosowanie zmian konfiguracji.
7.  Wprowadzenie ustawień aplikacji w Joomla.
8.  Autoryzowanie skrzynki pocztowej za pośrednictwem Joomla.

Zmiany dotyczące rejestracji aplikacji, uprawnień, zgody lub ustawień Exchange mogą nie zacząć obowiązywać natychmiast. W niektórych środowiskach propagacja zmian może potrwać około godziny.

### 1. Rejestracja aplikacji

Otwórz centrum administracyjne Microsoft Entra.

Przejdź do:

    Tożsamość
    → Aplikacje
    → Rejestracje aplikacji
    → Nowa rejestracja

Wprowadź nazwę, na przykład:

    Joomla SMTP OAuth

W przypadku instalacji Joomla używanej z jedną organizacją Microsoft 365 zwykle odpowiednia będzie rejestracja jednego dzierżawcy:

    Tylko konta w tym katalogu organizacyjnym

Po rejestracji zanotuj:

    Identyfikator aplikacji (klienta)
    Identyfikator katalogu (dzierżawcy)

Obie wartości są dostępne na stronie Przegląd aplikacji.

### 2. Konfigurowanie identyfikatora URI przekierowania

Otwórz:

    Rejestracje aplikacji
    → Joomla SMTP OAuth
    → Uwierzytelnianie

Dodaj platformę:

    Sieć Web

Zarejestruj adres URL wywołania zwrotnego Joomla:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Użyj rzeczywistego adresu URL witryny Joomla.

### 3. Konfigurowanie uprawnień SMTP

Joomla wymaga delegowanego dostępu SMTP.

Uprawnienie SMTP to:

    https://outlook.office.com/SMTP.Send

Joomla wymaga również tokenu odświeżania, aby uwierzytelnianie SMTP nadal działało bez konieczności ponownego logowania się administratora.

Dlatego zakres Joomla powinien zawierać:

    offline_access

Końcowy zakres to:

    https://outlook.office.com/SMTP.Send offline_access

W zależności od zasad Microsoft Entra obowiązujących w organizacji może być wymagana zgoda administratora.

### 4. Tworzenie wpisu tajnego klienta

Przejdź do:

    Rejestracje aplikacji
    → Joomla SMTP OAuth
    → Certyfikaty i wpisy tajne
    → Wpisy tajne klienta
    → Nowy wpis tajny klienta

Utwórz wpis tajny.

Microsoft wyświetla wartości takie jak:

    Identyfikator wpisu tajnego
    Wartość

Joomla wymaga rzeczywistej:

    Wartości

Nie wprowadzaj identyfikatora wpisu tajnego.

Zapisz wpis tajny natychmiast, ponieważ Microsoft może wyświetlić jego wartość tylko raz.

### 5. Włączanie SMTP AUTH

Sama autoryzacja OAuth nie jest wystarczająca, jeśli SMTP AUTH jest wyłączone dla skrzynki pocztowej.

W centrum administracyjnym Microsoft 365 sprawdź danego użytkownika.

Przejdź w przybliżeniu do:

    Użytkownicy
    → Aktywni użytkownicy
    → Użytkownik
    → Poczta
    → Zarządzanie aplikacjami poczty e-mail

Upewnij się, że opcja:

    Authenticated SMTP

jest włączona.

Zasady Exchange Online obowiązujące w całej organizacji lub ustawienia zabezpieczeń Microsoft mogą również wyłączać SMTP AUTH.

Jeśli przepływ OAuth zakończy się powodzeniem, ale SMTP nadal nie działa, to ustawienie powinno być jednym z pierwszych elementów do sprawdzenia.

Zastosowanie zmian w ustawieniach Exchange lub skrzynki pocztowej może potrwać pewien czas.

### 6. Skonfiguruj Joomla

Użyj:

    Host SMTP:
    smtp.office365.com
    
    Port SMTP:
    587
    
    Zabezpieczenia SMTP:
    STARTTLS
    
    Uwierzytelnianie SMTP:
    OAuth 2.0
    
    Adres e-mail nadawcy:
    user@example.com
    
    Nazwa użytkownika SMTP:
    user@example.com

**Adres e-mail nadawcy** i **Nazwa użytkownika SMTP** powinny być zwykle identyczne.

Użycie innego adresu nadawcy może wymagać dodatkowych uprawnień Microsoft 365, takich jak **Wyślij jako**.

#### Identyfikator klienta OAuth2 Microsoft 365

Użyj:

    Identyfikator aplikacji (klienta)

z aplikacji Entra.

#### Wartość Client Secret OAuth2 Microsoft 365

Użyj **wartości** Client Secret.

#### Zakres OAuth2 Microsoft 365

https://outlook.office.com/SMTP.Send offline_access

#### Adres URL autoryzacji OAuth2 Microsoft 365

Dla aplikacji obsługującej jedną dzierżawę:

    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize

Zastąp `TENANT_ID` identyfikatorem katalogu (dzierżawy).

#### Adres URL tokenu OAuth2 Microsoft 365

https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Użyj tego samego identyfikatora dzierżawy.

### 7. Autoryzuj konto

Zapisz konfigurację Joomla.

Rozpocznij autoryzację OAuth.

Joomla przekieruje przeglądarkę do firmy Microsoft.

Zaloguj się za pomocą konta skonfigurowanego jako:

    Nazwa użytkownika SMTP

Zaakceptuj żądane uprawnienia.

Firma Microsoft przekieruje przeglądarkę z powrotem do Joomla.

Joomla wymieni następnie kod autoryzacji na tokeny OAuth i zapisze token odświeżania.

Później Joomla może uzyskiwać nowe tokeny dostępu bez konieczności interaktywnego logowania.

## Podsumowanie Google Gmail i Google Workspace

W przypadku Gmail lub Google Workspace użyj:

    Host SMTP:
    smtp.gmail.com
    
    Port SMTP:
    587
    
    Zabezpieczenia SMTP:
    STARTTLS
    
    Uwierzytelnianie SMTP:
    OAuth 2.0
    
    Adres e-mail nadawcy:
    user@example.com
    
    Nazwa użytkownika SMTP:
    user@example.com
    
    Identyfikator klienta OAuth2:
    <Google OAuth Client ID>
    
    Client Secret OAuth2:
    <Google OAuth Client Secret>
    
    Zakres OAuth2:
    https://mail.google.com/
    
    Adres URL autoryzacji OAuth2:
    https://accounts.google.com/o/oauth2/v2/auth
    
    Adres URL tokenu OAuth2:
    https://oauth2.googleapis.com/token

Zarejestruj ten identyfikator URI przekierowania dla klienta Google OAuth:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Klient OAuth musi używać typu aplikacji:

    Aplikacja internetowa

W zależności od grupy odbiorców, stanu publikacji, konfiguracji użytkowników testowych i żądanych zakresów aplikacja OAuth może wymagać opublikowania lub udostępnienia jej użytkownikowi SMTP w inny sposób.

Po zmianie konfiguracji aplikacji OAuth odczekaj do około godziny na rozpropagowanie zmian.

### Przegląd Google

Konfiguracja Google obejmuje:

1.  Utworzenie lub wybranie projektu Google Cloud.
2.  Skonfigurowanie Google Auth Platform / zgody OAuth.
3.  Skonfigurowanie wymaganego zakresu Gmail.
4.  Utworzenie klienta OAuth typu Web.
5.  Skonfigurowanie identyfikatora URI przekierowania Joomla.
6.  Opublikowanie aplikacji OAuth lub udostępnienie jej wybranym użytkownikom.
7.  W razie potrzeby odczekanie na rozpropagowanie zmian konfiguracji.
8.  Wprowadzenie informacji o kliencie OAuth w Joomla.
9.  Autoryzowanie konta Gmail lub Google Workspace.

Zmiany konfiguracji Google OAuth, konfiguracji zgody, zakresów, konfiguracji użytkowników testowych lub publikowania aplikacji mogą nie zacząć obowiązywać natychmiast. W niektórych przypadkach odczekaj do około godziny, zanim uznasz, że konfiguracja jest nieprawidłowa.

### 1. Utwórz lub wybierz projekt Google Cloud

Otwórz Google Cloud Console.

Utwórz nowy projekt lub wybierz istniejący projekt przeznaczony dla instalacji Joomla.

Konfiguracja OAuth i dane logowania należą do tego projektu.

### 2. Skonfiguruj Google Auth Platform

Otwórz:

    Google Auth Platform

Skonfiguruj następujące elementy aplikacji:

    Branding
    Odbiorcy
    Dostęp do danych

Skonfiguruj co najmniej:

*   nazwę aplikacji
*   adres e-mail pomocy technicznej
*   kontakt dewelopera
*   docelowych odbiorców

W przypadku organizacji Google Workspace aplikacja przeznaczona wyłącznie dla użytkowników wewnątrz organizacji może zwykle korzystać z odbiorców wewnętrznych.

W przypadku aplikacji zewnętrznych skonfiguruj odpowiedni stan publikacji i użytkowników testowych.

### 3. Skonfiguruj zakres Gmail

Aby uzyskać dostęp OAuth do SMTP Gmail, użyj:

    https://mail.google.com/

Zapewnia to dostęp OAuth wymagany do uwierzytelniania SMTP Gmail.

Zakres ten jest uznawany przez Google za poufny lub ograniczony, dlatego w przypadku aplikacji publicznych mogą obowiązywać dodatkowe wymagania dotyczące weryfikacji Google.

W przypadku prywatnego użytku organizacyjnego, szczególnie z Google Workspace, wymagania mogą być inne.

### 4. Utwórz klienta OAuth

Otwórz:

    Google Auth Platform
    → Klienci

Utwórz nowego klienta OAuth.

Wybierz:

    Aplikacja internetowa

Joomla jest aplikacją internetową po stronie serwera i wymaga klienta OAuth typu Web.

### 5. Skonfiguruj URI przekierowania

W kliencie OAuth dodaj autoryzowany URI przekierowania:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Użyj dokładnego adresu URL Joomla.

Należy zarejestrować kompletny adres URL wywołania zwrotnego.

Samo zarejestrowanie:

    https://www.example.com

nie jest wystarczające.

### 6. Opublikuj lub włącz aplikację

W zależności od skonfigurowanej grupy odbiorców i typu konta Google aplikacja może wymagać opublikowania lub użytkownicy mogą wymagać jawnego dodania jako użytkownicy testowi.

Przed rozpoczęciem rozwiązywania problemów w Joomla sprawdź, czy konto używane do SMTP faktycznie ma uprawnienia do autoryzowania aplikacji OAuth.

Po zmianie:

*   grupy odbiorców
*   użytkowników testowych
*   żądanych zakresów
*   stanu publikacji
*   konfiguracji klienta OAuth

odczekaj pewien czas, aby zmiany zostały rozpropagowane.

W niektórych przypadkach może to potrwać około jednej godziny.

### 7. Skopiuj dane uwierzytelniające OAuth

Google udostępnia:

    Client ID
    Client Secret

Identyfikator klienta Google zwykle wygląda podobnie do:

    123456789012-example.apps.googleusercontent.com

Skopiuj obie wartości do Joomla.

Zachowaj wartość Client Secret w poufności.

### 8. Skonfiguruj Joomla

Użyj:

    Host SMTP:
    smtp.gmail.com
    
    Port SMTP:
    587
    
    Zabezpieczenia SMTP:
    STARTTLS
    
    Uwierzytelnianie SMTP:
    OAuth 2.0
    
    Adres e-mail nadawcy:
    user@example.com
    
    Nazwa użytkownika SMTP:
    user@example.com

**Adres e-mail nadawcy** i **Nazwa użytkownika SMTP** powinny być zazwyczaj identyczne.

Użycie innego adresu nadawcy może wymagać dodatkowej konfiguracji aliasu lub delegowania w Google Workspace albo Gmailu.

#### Identyfikator klienta Google OAuth2

Użyj identyfikatora klienta OAuth utworzonego w Google Cloud.

#### Client Secret Google OAuth2

Użyj klucza utworzonego dla klienta OAuth Google.

#### Zakres Google OAuth2

https://mail.google.com/

#### Adres URL autoryzacji Google OAuth2

https://accounts.google.com/o/oauth2/v2/auth

#### Adres URL tokenu Google OAuth2

https://oauth2.googleapis.com/token

### 9. Autoryzuj konto

Zapisz konfigurację Joomla.

Rozpocznij autoryzację OAuth.

Joomla przekieruje administratora do Google.

Zaloguj się przy użyciu konta Gmail lub Google Workspace skonfigurowanego jako:

    Nazwa użytkownika SMTP

Zatwierdź żądane uprawnienie Gmaila.

Google przekieruje użytkownika z powrotem do Joomla.

Joomla wymieni kod autoryzacyjny na tokeny OAuth i zapisze token odświeżania.

Token odświeżania jest następnie używany do żądania nowych krótkotrwałych tokenów dostępu za każdym razem, gdy wymagane jest uwierzytelnianie SMTP.

## Kontrola końcowa

Po zakończeniu konfiguracji sprawdź, czy:

*   Uwierzytelnianie SMTP jest ustawione na `OAuth 2.0`.
*   Adres e-mail nadawcy jest zgodny z nazwą użytkownika SMTP.
*   Nazwa użytkownika SMTP jest zgodna z autoryzowaną skrzynką pocztową.
*   Identyfikator klienta jest poprawny.
*   Client Secret jest poprawny.
*   Zakres jest zgodny z dostawcą.
*   Adres URL autoryzacji jest poprawny.
*   Adres URL tokenu jest poprawny.
*   Adres URL wywołania zwrotnego Joomla jest dokładnie zarejestrowany u dostawcy.
*   Aplikacja OAuth jest włączona lub opublikowana dla użytkownika, którego dotyczy konfiguracja.
*   Zmiany po stronie dostawcy miały wystarczająco dużo czasu na propagację.
*   Joomla pomyślnie ukończyła autoryzację OAuth.
*   Joomla otrzymała token odświeżania.
*   Wiadomość testową z Joomla można pomyślnie wysłać.

*Przetłumaczone przez openai.com*