<!--
{
    "source": "https://docs.joomla.org/WebAuthn_Passwordless_Login",
    "title": "Logowanie za pomoc\u0105 klucza dost\u0119pu",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Logowanie za pomocą klucza dostępu, wcześniej znane jako Web Authentication lub
w skrócie WebAuthn, umożliwia użytkownikowi bezpieczne logowanie się do witryny
bez używania hasła, choć nazwa użytkownika jest nadal wymagana. Wykorzystuje
silną kryptografię, która jest wyjątkowo odporna na najczęstsze problemy
związane z hasłami:

* ktoś je odgadł (atak siłowy)
* ktoś je przechwycił (atak typu man-in-the-middle)
* ktoś nakłonił Cię do jego ujawnienia (atak phishingowy)
* ktoś je złamał po uzyskaniu kopii danych z Twojej bazy danych
(ataki typu SQL injection)
* ktoś je ukradł.

Logowanie za pomocą klucza dostępu jest nie tylko bardzo bezpieczne, ale także
bardzo przyjazne dla użytkownika! Nie musisz już pamiętać długich haseł ani
używać menedżera haseł. Wszystko, czego potrzebujesz, to *uwierzytelniacz*,
czasami nazywany także *kluczem dostępu*.

Uwierzytelniacz może występować w wielu formach, fizycznych lub wirtualnych.
Może to być osobny klucz sprzętowy łączący się z urządzeniem przez USB,
Bluetooth lub NFC. Może to być samo urządzenie, które odblokowuje wbudowany
uwierzytelniacz za pomocą kodu PIN, czytnika linii papilarnych, skanowania
twarzy lub podobnej kontroli biometrycznej.

Ta funkcja już działa na urządzeniach z systemem Android oraz iOS/iPadOS,
a my pracujemy również nad jej uruchomieniem w systemie Windows. Kluczem
dostępu może być nawet Twój telefon — obecnie jest to możliwe w przypadku
telefonów z systemem Android, ale ta funkcja pojawi się również na
urządzeniach z systemem iOS/iPadOS.

Logowanie za pomocą klucza dostępu działa wyłącznie przez HTTPS i tylko wtedy,
gdy witryna korzysta z ważnego, zaufanego certyfikatu. Nie martw się, nie
musisz wydawać dodatkowych pieniędzy; bezpłatne usługi, takie jak Let's Encrypt,
są zazwyczaj zintegrowane z panelami administracyjnymi hostingu i doskonale
współpracują z logowaniem za pomocą klucza dostępu.

Logowanie za pomocą klucza dostępu wykorzystuje kryptografię klucza publicznego,
czyli tę samą sprawdzoną technologię, która chroni witryny za pomocą HTTPS,
zapewnia bezpieczeństwo danych bankowych itd. Klucz prywatny nigdy nie opuszcza
uwierzytelniacza. Witryna przechowuje wyłącznie klucz publiczny. Nawet jeśli
padniesz ofiarą wycieku danych, napastnik pozostanie z praktycznie bezużytecznym
kluczem publicznym; jego złamanie zajęłoby od tysięcy do milionów lat pracy
procesora, w przeciwieństwie do kilku minut lub godzin potrzebnych do złamania
skrótu stałego hasła, które możesz zapamiętać.

Logowanie za pomocą klucza dostępu to przyszłość uwierzytelniania. Łatwe,
bezpieczne i pozbawione problemów. Wszystko, czym nie są stałe hasła.

Poniższe zdjęcie przedstawia urządzenie sprzętowe podłączone do portu USB
laptopa. W lutym 2022 roku kosztowało ono 15 funtów.

![zdjęcie urządzenia sprzętowego](../../../en/images/users/passkey-login/01-hardware-device.jpg)

Logowanie za pomocą klucza dostępu korzysta z wtyczki systemowej, która jest
domyślnie włączona. Przycisk **Zaloguj się za pomocą klucza dostępu** będzie
dostępny na domyślnych ekranach logowania Joomla 4 i nowszych, jak pokazano
na ekranie logowania administratora:

![bezpieczny formularz logowania administratora](../../../pl/images/users/passkey-login/02-login-form.png)

## Konfiguracja użytkownika

Użytkownik musi najpierw zarejestrować się przy użyciu standardowej nazwy
użytkownika i hasła. Po zalogowaniu przejdź do formularza profilu użytkownika.
W przypadku administratora:

- Wybierz **Menu użytkownika → Edytuj konto → Logowanie za pomocą klucza dostępu**, aby wyświetlić formularz, w którym początkowo nie ma zarejestrowanych uwierzytelniaczy.
- Wybierz **Dodaj nowy klucz dostępu**

Dokładny wygląd kolejnego etapu zależy od używanej przeglądarki. Zazwyczaj
zobaczysz alert, komunikat lub okno z prośbą o wybranie typu uwierzytelniacza
albo — jeśli używasz uwierzytelniacza sprzętowego podłączonego do urządzenia —
przypomnienie o naciśnięciu przycisku na uwierzytelniaczu sprzętowym. Ze względów
bezpieczeństwa i praktycznych na aktywowanie uwierzytelniacza przewidziano
stosunkowo krótki czas: 60 sekund.

![bezpieczny monit dotyczący sprzętowego uwierzytelniacza podczas logowania administratora](../../../en/images/users/passkey-login/03-hardware-prompt.png)

Po odblokowaniu uwierzytelniacza — przez naciśnięcie przycisku, zeskanowanie
odcisku palca lub twarzy, wprowadzenie kodu PIN albo kombinację powyższych
czynności, zależnie od uwierzytelniacza — komunikat znika, uwierzytelniacz
zostaje zarejestrowany, a ekran wygląda następująco:

![bezpieczny ekran logowania administratora z zarejestrowanym uwierzytelniaczem](../../../pl/images/users/passkey-login/04-registered-authenticator.png)

Należy pamiętać, że można rejestrować lub usuwać uwierzytelniacze wyłącznie
na własnym koncie użytkownika. Ze względów bezpieczeństwa nawet Superużytkownik
nie może rejestrować, edytować ani dodawać uwierzytelniaczy na kontach innych
użytkowników.

### Uwierzytelnianie

Możesz używać dowolnego uwierzytelniacza FIDO U2F lub FIDO2. FIDO U2F to starszy
standard obsługujący bardziej ograniczony i mniej bezpieczny wybór metod
kryptograficznych. FIDO2 to nowszy standard obsługujący znacznie
bezpieczniejsze metody kryptograficzne, w tym kryptografię krzywych eliptycznych —
metodę kryptograficzną, która jest uważana za odporną nawet na obliczenia
kwantowe (jeśli i kiedy staną się one praktyczną rzeczywistością). Ponadto
uwierzytelniające urządzenia FIDO2 można skonfigurować tak, aby zapewniały
dodatkową ochronę, taką jak kod PIN lub kontrola biometryczna (np. skan
odcisku palca), co oznacza, że nawet jeśli utracisz fizyczne posiadanie
samego uwierzytelniającego urządzenia, osoba, która je znajdzie, nie będzie
mogła zalogować się do Twoich witryn.

Jeśli chcesz kupić sprzętowe urządzenie uwierzytelniające, możesz wyszukać
„FIDO2” w ulubionym sklepie internetowym, takim jak Amazon. Dostępny jest
szeroki wybór.

Jako uwierzytelniającego urządzenia możesz również używać programowego klucza
FIDO, takiego jak Krypton.

Wiele urządzeń ma wbudowane uwierzytelnianie zgodne ze standardem FIDO2:

- Systemy Windows 10 i 11 mają funkcję Windows Hello z kodem PIN, skanerem odcisku palca,
  kamerą do rozpoznawania twarzy lub kombinacją klucza sprzętowego i kodu PIN.
- System macOS ma funkcję TouchID we wszystkich laptopach z układem T2 lub opartych na
  układach Apple Silicon, korzystających z wbudowanego czujnika TouchID, a także we
  wszystkich komputerach stacjonarnych opartych na układach Apple Silicon, używających
  nowej klawiatury Apple Aluminium ze skanerem odcisku palca.
- Systemy iOS / iPadOS mają funkcję TouchID we wszystkich urządzeniach ze skanerem odcisku
  palca oraz FaceID we wszystkich nowszych urządzeniach z kamerą na podczerwień
  wykorzystującą projekcję punktów FaceID.
- Niektóre urządzenia z systemem Android mają skaner odcisku palca lub kamerę do
  rozpoznawania twarzy. Mogą one również działać jako uwierzytelniające urządzenia FIDO2
  w systemie Android 9 lub nowszym, przy użyciu co najmniej przeglądarki Google Chrome.
- Dostępne mogą być również inne urządzenia. Na przykład telefony z systemem Android korzystające z
  [caBLE](https://groups.google.com/a/fidoalliance.org/g/fido-dev/c/go6GoFW27Dw/m/9flCLR5pBQAJ?pli=1)

### Przeglądarki zgodne z logowaniem za pomocą klucza dostępu

W praktyce, jeśli system operacyjny i przeglądarka zostały wydane
po połowie 2020 roku, nie powinno być żadnych problemów. Jedynie niektóre
bardzo rzadko używane przeglądarki nadal nie obsługują logowania za pomocą klucza dostępu.

## Uwierzytelnianie

Aby się zalogować, musisz wprowadzić swoją nazwę użytkownika w polu Nazwa użytkownika
formularza logowania. Nie musisz wprowadzać hasła, ale jeśli przeglądarka zrobi to
za Ciebie, pozostaw je. Hasło NIE jest wysyłane do serwera, gdy formularz zostanie
przesłany za pomocą przycisku uwierzytelniania internetowego.

Wynika z tego, że możesz logować się zarówno za pomocą nazwy użytkownika i hasła, jak i
nazwy użytkownika oraz klucza dostępu.

## Jak wyłączyć dodatek

Jeśli nie chcesz zezwalać na logowanie za pomocą klucza dostępu, przejdź do listy dodatków i
znajdź dodatek **System - Passkey (Passwordless) Login** w grupie System, a następnie
go wyłącz. Nie ma żadnych parametrów do ustawienia.

## Wymagania serwera

Aby logowanie za pomocą klucza dostępu działało, muszą być spełnione następujące warunki wstępne:

- HTTPS z ważnym, podpisanym certyfikatem. Większość usług hostingowych umożliwia korzystanie z bezpłatnych
  certyfikatów wydawanych przez Let's Encrypt. Działają one doskonale
  z logowaniem za pomocą klucza dostępu.
- Rozszerzenie OpenSSL dla PHP musi być zainstalowane i włączone.
- Rozszerzenie GMP dla PHP lub rozszerzenie BCmath dla PHP musi być zainstalowane
  i włączone (wystarczy dowolne z nich).
- Biblioteka Sodium powinna być najlepiej włączona; umożliwia ona korzystanie z
  kryptografii krzywych eliptycznych na zgodnych uwierzytelniających urządzeniach FIDO2, co —
  jak wspomnieliśmy — jest najbezpieczniejszą metodą kryptograficzną.

## Często zadawane pytania i rozwiązywanie problemów

### Nie widzę przycisku *Zaloguj się za pomocą klucza dostępu*

Nie uzyskujesz dostępu do swojej witryny za pośrednictwem HTTPS. Logowanie za pomocą klucza dostępu jest dostępne
tylko dla witryn HTTPS z ważnym certyfikatem. Jest to środek ostrożności
związany ze standardem logowania za pomocą klucza dostępu. Dodatek faktycznie sprawdza, czy witryna
jest otwierana za pośrednictwem HTTPS, korzystając z klasy Uri systemu Joomla. W rzadkich przypadkach, gdy
serwer nieprawidłowo informuje o protokole, przycisk może nie być widoczny, mimo że
witryna (według deklaracji) korzysta z HTTPS. To samo dotyczy sytuacji, gdy edytowano plik
configuration.php i ustawiono opcjonalny parametr konfiguracji \$live_site
z prefiksem protokołu http:// zamiast https://.

Należy również pamiętać, że moduły i komponenty logowania innych firm, implementujące
własny formularz logowania, mogą jeszcze nie wyświetlać tych przycisków. Dodaliśmy
nową infrastrukturę do ich obsługi, podobnie jak musieliśmy to zrobić w
Joomla! 3.2, aby obsługiwać uwierzytelnianie dwuskładnikowe.

### Nadal muszę podać nazwę użytkownika. Czy logowanie za pomocą Passkey nie miało wyeliminować nazw użytkowników?

Niezupełnie. Obecna specyfikacja logowania za pomocą Passkey nie zapewnia
zarządzania tożsamością. Przeglądarki internetowe wymagają, abyśmy podczas
logowania wysłali im listę akceptowanych kluczy publicznych logowania za pomocą
Passkey. Oznacza to, że potrzebujemy Twojej nazwy użytkownika, aby je pobrać.

To powiedziawszy, korzystanie z logowania za pomocą Passkey ostatecznie
wyjaśnia, że nazw użytkowników *nie należy uznawać za dane poufne*. Są one
uznawane za informacje publiczne, które można swobodnie przekazywać
atakującemu, podobnie jak klucze publiczne przechowywane w bazie danych witryny.
Jedyny sekret jest przechowywany w samym uwierzytelniaczu i nigdy go nie opuszcza!

### Zarejestrowałem uwierzytelniacz, ale podczas próby logowania pojawia się informacja, że tego nie zrobiłem. Czy to błąd?

Tak, ale nie w samym dodatku logowania za pomocą Passkey.

Jeden lub więcej dodatków w witrynie generuje komunikaty PHP typu Notice,
Warning lub Error, przez co odpowiedź wysyłana przez serwer zostaje
uszkodzona. W rezultacie JavaScript na stronie nie może przeanalizować
odpowiedzi serwera i nie wie, czy użytkownik zarejestrował jakiekolwiek
uwierzytelniające.

Przejdź do zaplecza witryny, wybierz System, Konfiguracja globalna i ustaw
Raportowanie błędów na Brak. W większości przypadków problemów z
nieprawidłowo działającymi dodatkami systemowymi i dodatkami firm trzecich
to wystarczy. W przeciwnym razie sprawdź wynik żądania za pomocą narzędzi
deweloperskich przeglądarki, aby zobaczyć, co powoduje uszkodzenie żądania.

### W Safari nie pojawia się monit o użycie mojego uwierzytelniającego

Ten problem nie powinien już występować w systemach iOS 13, iPadOS 13 oraz
macOS Catalina ani w żadnych późniejszych wersjach.

Jest to błąd przeglądarki Safari występujący w starszych wersjach Safari.
Starsze wersje Safari obsługiwały logowanie za pomocą Passkey jedynie jako
funkcję eksperymentalną, która nie była jeszcze w pełni ukończona.

### Nie mogę używać czujnika biometrycznego (TouchID, odcisku palca, Windows Hello)

Niektóre starsze przeglądarki oparte na Chromium (z wyjątkiem właściwej
przeglądarki Google Chrome) nie obsługiwały w pełni wbudowanych
uwierzytelniaczy. Podczas próby użycia takiego uwierzytelniacza ulegały
awarii lub zawieszały się. Problemy te naprawiono w tych przeglądarkach
około połowy 2020 roku.

Jeśli używasz systemu Windows, pamiętaj, że Twoje urządzenie MUSI mieć
układ Trusted Platform Module (TPM), który musi być włączony w systemie BIOS.
Samo posiadanie czujnika biometrycznego zgodnego z Windows Hello nie wystarczy.
Jest to środek ostrożności wynikający z samego standardu logowania za pomocą
Passkey: informacje uwierzytelniającego muszą być przetwarzane przy użyciu
bezpiecznego, odpornego na manipulacje sprzętu, aby zapobiec przejęciu klucza
(np. złośliwe oprogramowanie uruchomione na komputerze nie może wykraść
klucza używanego do uwierzytelniania).

Na koniec pamiętaj, że obsługa Windows Hello jest nadal opracowywana i
zostanie wydana wraz z Joomla 4.2.

### Jeśli mogę używać uwierzytelniającego programowego, po co miałbym korzystać z tokena sprzętowego?

Podstawą logowania za pomocą Passkey jest absolutna poufność klucza prywatnego.
Jest on znany wyłącznie uwierzytelniającemu i przekazanie go światu zewnętrznemu
powinno być niemożliwe.

W przypadku uwierzytelniającego sprzętowego — niezależnie od tego, czy jest to
odrębne urządzenie sprzętowe, czy moduł TPM / Secure Enclave wbudowany w
urządzenie — wynika to z samej natury tego sprzętu.

Uwierzytelniający programowy generuje tajny klucz i przechowuje go w
systemie plików. Nadal jest jednak zwykłą aplikacją programową działającą
wewnątrz zwykłego systemu operacyjnego — telefonu lub komputera. W rezultacie
jest podatny na kilka klas ataków, które mogą służyć do potajemnej kradzieży
informacji (problemy z bezpieczeństwem samego oprogramowania, złośliwe
oprogramowanie wykorzystujące luki klasy Spectre we współczesnych procesorach
itp.).

Uwierzytelniający programowy jest więc znacznie wygodniejszy i bezpieczniejszy
niż zwykłe hasło, ale uwierzytelniający sprzętowy zapewnia najwyższy poziom
bezpieczeństwa. Wybierz uwierzytelniający odpowiednio do swojego budżetu i
potrzeb w zakresie bezpieczeństwa.

Biorąc pod uwagę, że cena klucza FIDO (zgodnego z logowaniem za pomocą Passkey)
wynosi na Amazonie mniej niż 20 €, możesz używać uwierzytelniającego
sprzętowego w większości praktycznych zastosowań.

### Dlaczego dane uwierzytelniające są szyfrowane w bazie danych? Czy to nie przesada?

Jedyną rzeczą przechowywaną w bazie danych jest klucz publiczny zwracany przez
uwierzytelniacz podczas przeprowadzania ceremonii atestacji (to formalna
nazwa rejestrowania uwierzytelniacza zgodnie ze specyfikacją logowania za
pomocą klucza dostępu). Ponieważ jest to klucz publiczny, nie trzeba go
chronić przed odczytem. Nawet gdyby nieupoważniony użytkownik był w stanie
odczytać te informacje, nie mógłby podszyć się pod uwierzytelniacz, np.
klonując go.

Gdyby jednak złośliwy użytkownik miał dostęp do zapisu wyłącznie do tabeli
`#__webauthn_credentials` w bazie danych, bez dostępu do odczytu systemu plików
i bez dostępu do zapisu w jakiejkolwiek innej tabeli, mógłby teoretycznie
**dodać** własny uwierzytelniacz, a tym samym podszyć się pod zaatakowanego
użytkownika w systemie. Jest to bardzo teoretyczny atak, ponieważ atakujący
musiałby również znać uchwyt użytkownika, na którego konto przeprowadza atak,
a jego ustalenie bez pewnej wiedzy wewnętrznej na temat samej witryny jest
trudniejsze. Poza tym uzyskanie dostępu do zapisu wyłącznie do tej tabeli,
a nie do całej bazy danych (w którym to przypadku można byłoby utworzyć
nowego superużytkownika), jest skrajnie mało prawdopodobne. Mimo to szyfrujemy
dane uwierzytelniające, aby uniemożliwić powodzenie nawet tego całkowicie
teoretycznego ataku.

Doskonale zdajemy sobie sprawę, że jeśli użytkownik ma dostęp do odczytu
systemu plików serwera, ma również dostęp do klucza szyfrowania i informacji
o połączeniu z bazą danych — wszystkie te dane są przechowywane w pliku
configuration.php. Jednak w takim przypadku doszło już do włamania:
atakujący może odczytać plik configuration.php, a więc wie, jak połączyć się
z bazą danych. W takiej sytuacji może zrobić z witryną wszystko, co zechce,
w tym usunąć wszystkich istniejących superużytkowników i utworzyć własne
konto superużytkownika. Dlatego nie ma powodu próbować rozwiązywać tego
problemu — witryna zostałaby całkowicie przejęta (zhakowana). Jedynym
ratunkiem mogą być regularne, przetestowane kopie zapasowe przechowywane
poza serwerem.

### Skonfigurowałem uwierzytelnianie dwuskładnikowe, ale jestem zalogowany bez podawania tajnego klucza. Czy to nie jest niebezpieczne?

Nie, jest to zamierzone i zgodne z założeniami.

Kiedy dodaliśmy uwierzytelnianie dwuskładnikowe (TFA) w Joomla! 3.2, można
było zalogować się do witryny wyłącznie za pomocą nazwy użytkownika i hasła.
Hasła mogą zostać skradzione lub odgadnięte. Dlatego TFA było jedynym
sposobem zapewnienia pewnego poziomu bezpieczeństwa w przypadku celów
o wysokim ryzyku i wysokiej wartości. Było to w 2013 roku.

Logowanie za pomocą klucza dostępu jest zupełnie innym rozwiązaniem
uwierzytelniającym, które nie ma żadnego z problemów związanych ze stałymi
hasłami. Wykorzystuje silną kryptografię i bezpieczny sprzęt, aby praktycznie
uniemożliwić złamanie kryptograficznych kluczy uwierzytelniających. Jest
również odporne na phishing, tzn. nie można dać się nakłonić do użycia go
w fałszywej witrynie, ponieważ dane uwierzytelniające logowania za pomocą
klucza dostępu są powiązane z dokładną nazwą domeny, dla której zostały
wydane (tak, jeśli używasz wielu domen dla swojej witryny lub przenosisz ją
do innej domeny, musisz ponownie zarejestrować wszystkie swoje
uwierzytelniacze logowania za pomocą klucza dostępu — dobrze rozumiesz!).
W rezultacie uwierzytelnianie za pomocą klucza dostępu jest niezwykle
bezpieczne i zastępuje powody, dla których konieczne było TFA. Oznacza to,
że jeśli pomyślnie uwierzytelnisz się za pomocą logowania kluczem dostępu,
tajny klucz TFA nie musi być — i dlatego nie jest — w ogóle sprawdzany.

W idealnym świecie można byłoby logować się do witryny wyłącznie za pomocą
klucza dostępu. Jest to funkcja, nad którą pracujemy, i możesz nie chcieć
jej włączać; w końcu jeśli zmieni się nazwa domeny lub utracisz dostęp do
wszystkich swoich uwierzytelniaczy logowania za pomocą klucza dostępu albo
je zresetujesz, utracisz dostęp do witryny. Dlatego nadal należy włączyć TFA
na swoim koncie użytkownika, ponieważ logowanie za pomocą hasła może nadal
być używane jako metoda awaryjna logowania do witryny i musi być chronione
przed znanymi atakami na stałe hasła.

### Czy TFA nie jest wystarczające? Dlaczego potrzebujemy logowania za pomocą klucza dostępu?

Samo TFA jest wystarczające w większości przypadków, ale ma dwa problemy.

Po pierwsze, zapewnia dość niewygodne doświadczenie użytkownika. Musisz podać
swój stale zmieniający się tajny klucz wraz z nazwą użytkownika i hasłem. Większość osób
korzysta z TOTP (sześciocyfrowego kodu PIN, który zmienia się co 30 sekund), co spowalnia
logowanie i często frustruje użytkowników. Korzystanie z klucza YubiKey jest znacznie
szybsze, ale także droższe i bardziej skomplikowane w zakresie wdrażania, gdy
w witrynie jest więcej niż kilku użytkowników. Klucz YubiKey ma również
przewidywany okres użytkowania wynoszący około 2 lat codziennego korzystania
przy generowaniu haseł jednorazowych (wyczerpuje się pamięć jednokrotnego zapisu,
której używa do śledzenia wydanych podpisów).

Po drugie, jeśli korzystasz z TOTP, nadal jesteś narażony na problemy z bezpieczeństwem,
takie jak keyloggery, phishing oraz możliwość kradzieży tajnego klucza używanego do
generowania TOTP. Co więcej, przy milionie możliwych kombinacji i trzydziestu sekundach
na ich wypróbowanie można sobie wyobrazić, że atakujący może mieć szczęście, ponieważ
Joomla nie blokuje konta ani w żaden inny sposób nie stosuje ograniczania liczby prób
w przypadku nieudanych prób logowania. Chociaż można byłoby wdrożyć takie zabezpieczenia,
sama implementacja mogłaby zostać wykorzystana do utworzenia sytuacji odmowy usługi,
która zablokuje prawidłowemu użytkownikowi dostęp do jego witryny, podczas gdy atakujący
będzie zajęty infiltrowaniem jej. Jest to przypadek, w którym lekarstwo jest gorsze
od choroby.

Logowanie za pomocą klucza dostępu znacznie poprawia doświadczenie użytkownika. Główne
przeglądarki przyjęły logowanie za pomocą klucza dostępu i oferują przekonujące doświadczenie
użytkownika, prowadząc użytkowników do pomyślnego korzystania z uwierzytelniaczy. Logowanie
za pomocą klucza dostępu jest wygodniejsze nawet w porównaniu z korzystaniem z funkcji
automatycznego wypełniania menedżera haseł. W najnowszych wersjach mobilnych systemów
operacyjnych nawet to doświadczenie, które wcześniej było nieco mylące, szybko staje się
łatwiejsze niż kiedykolwiek wcześniej logowanie za pomocą haseł i TFA.

Tam, gdzie logowanie za pomocą klucza dostępu naprawdę wyróżnia się, jest bezpieczeństwo.
Dzięki wykorzystaniu bezpiecznego sprzętu i silnej walidacji nazwy domeny witryny jest ono
praktycznie odporne na keyloggery, phishing i przejęcie klucza. Ma nawet wbudowaną ochronę
przed klonowaniem klucza. Owszem, nadal możesz zgubić sprzęt — ale uwierzytelnicze FIDO2,
niezależnie od tego, czy są urządzeniami zewnętrznymi, czy wbudowanymi, można zablokować
za pomocą kodu PIN lub danych biometrycznych. Ogólnie rzecz biorąc, korzystanie z logowania
za pomocą klucza dostępu z uwierzytelniaczami FIDO2 jest bardziej odporne na kradzież
i utratę niż klucze do domu lub samochodu.

## Uwagi dla deweloperów

### Dodatkowe przyciski logowania

Moduł wtyczki i com_users korzystają teraz ze zdarzenia onUserLoginButtons,
zdefiniowanego i wywoływanego w
`Joomla\CMS\Helper\AuthenticationHelper::getLoginButtons`, w celu pobierania
definicji wszelkich dodatkowych przycisków, które należy umieścić za
standardowym przyciskiem logowania.

Wszyscy deweloperzy implementujący moduł logowania lub, bardziej ogólnie, formularz
logowania powinni również korzystać z publicznej statycznej metody
`Joomla\CMS\Helper\AuthenticationHelper::getLoginButtons` w celu pobrania wspomnianych
definicji i wyrenderowania tych przycisków, aby ich oprogramowanie było w pełni
kompatybilne z Joomla 4.

Deweloperzy chcący zaimplementować niestandardowe przyciski powinni sprawdzić, jak
wtyczka systemowa logowania za pomocą klucza dostępu implementuje tę funkcjonalność.
Takie przyciski mogą służyć do implementowania usług jednokrotnego logowania
dostarczanych przez podmioty zewnętrzne lub nawet do logowania za pomocą usług tożsamości
podmiotów zewnętrznych, takich jak te oferowane przez popularne media społecznościowe
(Facebook, Google, Twitter, GitHub itd.).

Ta zmiana nie wpływa negatywnie na kompatybilność wsteczną. Moduły logowania i formularze
logowania podmiotów zewnętrznych będą nadal działać normalnie, nawet jeśli nie zaimplementują
funkcji dodatkowych przycisków logowania, z zauważalnym pominięciem integracji zapewnianych
przez tę funkcję, takich jak samo uwierzytelnianie internetowe. Oznacza to, że nie przestaną
działać (co byłoby przełamaniem kompatybilności wstecznej), ale nie będą oferować pełnego
zakresu funkcji.

### Zezwalanie na com_ajax na stronie logowania zaplecza

Strona logowania administratora umieszcza com_ajax na białej liście w
AdministratorApplication, dzięki czemu może ono służyć do obsługi żądań użytkowników
gościnnych.

Ta zmiana nie powoduje problemów z kompatybilnością wsteczną, o ile deweloperzy stosują
rozsądne praktyki i nie zakładają, że wywołanie przez com_ajax w zapleczu jest dowodem,
że użytkownik jest zalogowany do zaplecza. Byłaby to zła praktyka z punktu widzenia
bezpieczeństwa. Rozsądną praktyką jest użycie obiektu User Joomla w celu wykrycia,
czy użytkownik jest gościem, a jeśli nie, sprawdzenie, czy ma on uprawnienie wymagane
do wykonania działania żądanego za pośrednictwem com_ajax. Oznacza to, że jeśli ta zmiana
spowodowała uszkodzenie twojego kodu, twój kod już wcześniej był niepoprawny i tak czy
inaczej wymagał przerobienia.

## Dalsze informacje

Początkowa dokumentacja tej funkcji znajduje się w żądaniu ściągnięcia pod adresem
[PR #28094](https://github.com/joomla/joomla-cms/pull/28094)

*Przetłumaczone przez openai.com*