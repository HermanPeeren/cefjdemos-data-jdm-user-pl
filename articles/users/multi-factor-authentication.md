<!--
{
    "source": "https://docs.joomla.org/J4.x:Multi-factor_Authentication",
    "title": "Uwierzytelnianie wielosk\u0142adnikowe",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

System uwierzytelniania wieloskładnikowego Joomla! jest oparty na Akeeba
Loginguard, a znaczna część tej dokumentacji została opracowana za
zgodą Akeeba.

## Do czego służy?

Dodaje wiele opcjonalnych metod weryfikacji dwuetapowej podczas logowania
do Joomla!. Po zalogowaniu się za pomocą samej nazwy użytkownika i hasła
wyświetlany jest monit o podanie drugiego etapu weryfikacji, na przykład
kodu wygenerowanego przez Google Authenticator. Dopóki nie podasz
prawidłowej weryfikacji drugiego etapu, nie będziesz mieć dostępu do
żadnych stron witryny. Zawsze nastąpi przekierowanie na stronę
„wymuszonego logowania”. Działa to podobnie jak w przypadku Google,
gdy próbujesz zalogować się do GMaila.

Różni się to od oryginalnej metody uwierzytelniania dwuskładnikowego
Joomla!, która wymagała podania drugiego czynnika uwierzytelniania
(np. kodu wygenerowanego przez Google Authenticator) razem z nazwą
użytkownika i hasłem.

Zalety weryfikacji dwuetapowej:

- Jest mniej myląca dla użytkownika. Nie ma już potrzeby używania pola
  „Klucz tajny”, które wprowadza użytkowników w błąd.
- Może działać z metodami logowania innymi niż hasło, takimi jak logowanie
  społecznościowe (np. Facebook), bezpieczny token sprzętowy, SSO
  (pojedyncze logowanie) itp.
  Wyjaśnienie: weryfikację dwuetapową można skonfigurować tak, aby była
  wymagana po zalogowaniu użytkownika za pomocą metody logowania innej
  niż hasło. Nie implementuje ona metod logowania innych niż hasło.
- Zapewnia lepszą kontrolę dostępu. Możesz ustawić opcje użytkownika tak,
  aby wymagać uwierzytelniania wieloskładnikowego lub je wyłączyć dla
  danej grupy użytkowników.
- Umożliwia korzystanie z alternatywnych metod uwierzytelniania na jednym
  koncie. Na koncie można mieć kilka metod uwierzytelniania. Możesz na
  przykład skonfigurować aplikację Google Authenticator i klucz YubiKey.
- Obsługuje metody, które nie wymagają wprowadzania kodu. Przykładami są
  klucze sprzętowe FIDO2, weryfikacja biometryczna itp. Wymagają one
  komunikacji z przeglądarką i/lub systemem operacyjnym za pośrednictwem
  natywnych interfejsów API HTML5.
- Obsługuje metody wymagające interakcji użytkownika. Przykładowo mogą
  wysyłać kod za pomocą powiadomienia push, wiadomości SMS lub wiadomości
  e-mail. Metody te wymagają ustalenia, który użytkownik jest
  uwierzytelniany, zanim kod uwierzytelniający zostanie mu wysłany.
- Jest bezpłatne. W przeciwieństwie do usług innych firm zapewniających
  uwierzytelnianie wieloskładnikowe nie musisz płacić z góry opłaty
  konfiguracyjnej ani miesięcznej/rocznej opłaty za utrzymanie dla każdej
  witryny lub każdego użytkownika korzystającego z weryfikacji
  dwuetapowej. Oprogramowanie jest bezpłatne.

## Jak to działa

Logujesz się do witryny w zwykły sposób, na przykład podając nazwę
użytkownika i hasło. Należy pamiętać, że na tym etapie nie trzeba podawać
danych uwierzytelniających drugiego etapu.

System wykrywa, że jesteś teraz zalogowany, ale nie przeprowadzono
uwierzytelniania drugiego etapu. Zapisuje adres URL strony, którą miałeś
zobaczyć, i natychmiast przekierowuje Cię na stronę wymuszonego logowania.
Każda próba przejścia do innej strony spowoduje wyświetlenie strony
wymuszonego logowania.

Moduły w witrynie mogą zawierać poufne informacje. Aby zapewnić
poufność, moduły są wymuszenie dezaktywowane podczas renderowania.
Oznacza to, że żadna pozycja modułu nie zostanie wyrenderowana na stronie.
Pamiętaj o tym, jeśli zauważysz, że na stronie wymuszonego logowania
brakuje nagłówka lub innych kluczowych elementów projektu witryny.

Należy pamiętać, że wtyczki z drugiej strony NIE są wyłączane. Wynika to
zarówno z tego, że Joomla bardzo utrudnia usunięcie określonych wtyczek
po ich załadowaniu, jak i z tego, że większość wtyczek realizuje krytyczne
funkcje w witrynie.

Po przeprowadzeniu weryfikacji drugiego etapu w sesji użytkownika
ustawiana jest flaga wskazująca, że masz pełne uprawnienia do korzystania
z witryny. Ponadto nastąpi przekierowanie na adres URL zapisany
bezpośrednio po początkowym zalogowaniu.

## Uwierzytelnianie dwuskładnikowe a logowanie za pomocą WebAuthn

Logowanie za pomocą WebAuthn jest najbezpieczniejszą opcją. Podajesz tylko
nazwę użytkownika, która powinna być uznawana za publiczną, nieuprzywilejowaną
informację. Witryna tworzy wyzwanie kryptograficzne, które jest podpisywane
przez przeglądarkę przy użyciu bezpiecznego sprzętu — zewnętrznego tokena
bezpiecznego sprzętowo albo modułu Trusted Platform Module / Secure Enclave
urządzenia — a następnie zwracane do serwera. Serwer weryfikuje podpis. Ta
weryfikacja korzysta z kryptografii klucza publicznego, przy czym witryna
przechowuje wyłącznie klucz publiczny. Dzięki temu logowanie jest praktycznie
odporne na phishing i niezwykle bezpieczne. Jeśli korzystasz z tej metody, nie
potrzebujesz drugiego czynnika uwierzytelniania — ale jeśli naprawdę chcesz,
możesz również użyć do tego celu WebAuthn.

Pomijając użycie federacyjnych metod logowania (takich jak logowanie za pomocą
konta w mediach społecznościowych, usługi jednokrotnego logowania, serwera LDAP
itp.), konwencjonalne logowanie przy użyciu nazwy użytkownika i hasła jest
dalekie od bezpieczeństwa logowania za pomocą WebAuthn. Wprowadzenie nazwy
użytkownika i hasła może zostać przechwycone, skradzione lub odgadnięte. Z tego
powodu poleganie wyłącznie na nazwie użytkownika i haśle jest bardzo
problematyczne.

W przypadku uwierzytelniania wieloskładnikowego podajesz tylko nazwę
użytkownika i hasło. Udany atak phishingowy pozwoliłby uzyskać jedynie ten
pierwszy czynnik uwierzytelniania, ale nie drugi czynnik. Po pomyślnym
zalogowaniu wyświetlana jest strona blokująca. Nie możesz wykonać żadnej innej
czynności w witrynie, dopóki nie podasz drugiego czynnika. Ponieważ pole
drugiego czynnika jest wyświetlane na osobnej stronie, może mieć charakter
interaktywny (np. WebAuthn), asynchroniczny (np. otrzymanie jednorazowego
hasła za pośrednictwem poczty elektronicznej, wiadomości tekstowej lub
powiadomienia push) albo wymagać działania użytkownika (np. TOTP lub OTP
YubiKey). Jeszcze lepiej, użytkownik może mieć włączonych na swoim koncie
wiele metod drugiego czynnika, aby zapobiec przypadkowej utracie dostępu do
witryny. Na przykład możesz używać WebAuthn z zewnętrznym sprzętowym tokenem
zabezpieczającym jako głównego, najbezpieczniejszego drugiego czynnika. Możesz
również skonfigurować standardowy TOTP na wypadek utraty tokena lub
zapomnienia o zabraniu go ze sobą. Niektóre metody drugiego czynnika
umożliwiają korzystanie z wielu instancji; możesz na przykład mieć wiele
uwierzytelniaczy WebAuthn, aby korzystać z wbudowanego uwierzytelniacza na
komputerze z systemem Windows, iPhonie i tablecie z systemem Android bez
konieczności pamiętania o zabraniu sprzętowego tokena i przejściówek za każdym
razem, gdy odchodzisz od biurka.

Podsumujmy. Od najbardziej do najmniej bezpiecznej dostępne opcje to:

- WebAuthn jako główna metoda logowania z dodatkowym uwierzytelnianiem
  wieloskładnikowym.
- WebAuthn jako jedyna metoda logowania.
- Nazwa użytkownika i hasło jako główna metoda logowania z dodatkowym
  uwierzytelnianiem wieloskładnikowym.
- Tylko nazwa użytkownika i hasło jako jedyna metoda logowania.

## Wtyczki

Każdy z czynników uwierzytelniania wieloskładnikowego jest implementowany za
pomocą wtyczek. Można je włączać lub wyłączać zgodnie z potrzebami. Można
również dodawać nowe wtyczki, gdy pojawiają się nowe metody. Wtyczki
dostarczane z rdzeniem Joomla obejmują:

- **Kod weryfikacyjny**: sześciocyfrowe kody weryfikacyjne generowane przez
  aplikację uwierzytelniającą (Google Authenticator, Authy, LastPass
  Authenticator itp.), menedżera haseł (1Password, BitWarden, Keeper,
  KeePassXC, Strongbox itp.) lub, w niektórych przypadkach, ich przeglądarkę.
- **YubiKey**: umożliwia użytkownikom witryny korzystanie z uwierzytelniania
  wieloskładnikowego przy użyciu sprzętowego tokena zabezpieczającego YubiKey.
  Użytkownicy potrzebują własnego klucza YubiKey, dostępnego na stronie
  www.yubico.com.
- **Uwierzytelnianie internetowe**: obsługiwane przez wszystkie nowoczesne
  przeglądarki. Większość przeglądarek oferuje uwierzytelnianie właściwe dla
  urządzenia, chronione hasłem i/lub danymi biometrycznymi (czujnikiem odcisku
  palca, skanowaniem twarzy, ...).
- **Kod uwierzytelniający wysyłany pocztą elektroniczną**: używaj
  sześciocyfrowych kodów bezpieczeństwa o ograniczonym czasie ważności,
  wysyłanych pocztą elektroniczną. Domyślne ustawienie wynosi 2 minuty.
- **Stały kod**: jest przeznaczony do testowania i celów ilustracyjnych, a
  domyślnie jest wyłączony. Nie należy go włączać w witrynie produkcyjnej.

Należy pamiętać, że istnieje osobna wtyczka **System - Logowanie bez hasła za
pomocą WebAuthn**, obsługująca logowanie za pomocą przycisku Uwierzytelnianie
internetowe w formularzu logowania.

## Opcje użytkowników

Formularz Użytkownicy: Opcje zawiera formularz uwierzytelniania
wieloskładnikowego służący do skonfigurowania sposobu działania
uwierzytelniania wieloskładnikowego w Joomla. Wybierz przycisk Przełącz
pomoc kontekstową, aby uzyskać informacje o każdej opcji.

![formularz uwierzytelniania wieloskładnikowego w opcjach użytkowników](../../../pl/images/users/multi-factor-authentication/01-users-configuration-mfa.png)

## Profil użytkownika

Formularz Administrator / Użytkownicy: Edytuj profil zawiera osobne karty
Logowanie WebAuthn i Uwierzytelnianie wieloskładnikowe, ale ta druga jest
widoczna tylko dla właściciela konta. Nawet superużytkownicy nie widzą tej
karty w przypadku innych użytkowników.

Formularz Witryna / Edytuj swój profil zawiera karty formularza zaplecza
ułożone jedna nad drugą, co może być mylące, ponieważ Uwierzytelnianie
internetowe pojawia się dwukrotnie: najpierw w przypadku logowania bez
hasła, a następnie w przypadku uwierzytelniania wieloskładnikowego. Poniższa
ilustracja przedstawia część formularza dotyczącą uwierzytelniania
wieloskładnikowego po utworzeniu metody. Spowoduje to automatyczne ustawienie
funkcji na Włączona i wyświetlenie opcji utworzenia kodów zapasowych.

![widok formularza uwierzytelniania wieloskładnikowego użytkownika w witrynie](../../../pl/images/users/multi-factor-authentication/02-multi-factor-authentication-site-profile.png)

Jak wspomniano powyżej, możesz wypróbować każdą z nich, wybierając przycisk
+ Dodaj ..., ale jeśli zdecydujesz się nie kontynuować, wybierz Anuluj w
kolejnym formularzu.

*Przetłumaczone przez openai.com*