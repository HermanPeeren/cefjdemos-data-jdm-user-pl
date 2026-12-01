<!--
{
    "source": "https://docs.joomla.org/How_do_you_password_protect_directories_using_htaccess%3F",
    "title": "Ochrona katalog\u00f3w has\u0142em",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Możesz chcieć zabezpieczyć katalog lub całą witrynę przed publicznym dostępem. Jednym
z powodów jest uniemożliwienie publicznego dostępu do witryny deweloperskiej. Dostęp
otrzymają tylko osoby znające nazwę użytkownika i hasło. Innym powodem jest
paranoja — na przykład ochrona folderu administratora, aby użytkownicy musieli
wprowadzić nazwę użytkownika i hasło, by uzyskać dostęp do formularza logowania
administratora Joomla.

Opisana tutaj metoda jest przeznaczona dla serwerów Apache korzystających z pliku *.htaccess*.

### Zastrzeżenie z Apache.org

Uwierzytelnianie podstawowe nie powinno być uznawane za bezpieczne przy
jakiejkolwiek szczególnie rygorystycznej definicji bezpieczeństwa. Chociaż hasło jest
przechowywane na serwerze w postaci zaszyfrowanej, może być przesyłane od klienta
do serwera w postaci jawnego tekstu przez sieć. Każdy, kto nasłuchuje za pomocą
dowolnego rodzaju sniffera pakietów, będzie mógł odczytać nazwę użytkownika i
hasło podczas ich przesyłania.

Nazwa użytkownika i hasło są przesyłane przy każdym żądaniu,
a nie tylko wtedy, gdy użytkownik wpisze je po raz pierwszy. Sniffer pakietów nie musi
więc nasłuchiwać w szczególnie strategicznym momencie, lecz wystarczy, że będzie
nasłuchiwał wystarczająco długo, aby przechwycić dowolne pojedyncze żądanie
przesyłane przez sieć.

Ponadto sama treść również jest przesyłana przez sieć
w postaci jawnej, więc jeśli witryna zawiera poufne informacje, ten sam sniffer
pakietów miałby dostęp do tych informacji, nawet gdyby nazwa użytkownika i hasło
nie zostały użyte do uzyskania bezpośredniego dostępu do witryny.

Nie używaj uwierzytelniania podstawowego do niczego, co wymaga rzeczywistego
bezpieczeństwa. Jest ono uciążliwe dla większości użytkowników, ponieważ bardzo niewiele
osób podejmie trud lub będzie posiadać niezbędne oprogramowanie albo sprzęt, aby poznać
hasła. Jednak jeśli ktoś chciałby uzyskać dostęp, jego zdobycie wymagałoby
bardzo niewielkiego wysiłku.

Uwierzytelnianie podstawowe przez połączenie SSL będzie jednak bezpieczne,
ponieważ wszystko, w tym nazwa użytkownika i hasło, będzie szyfrowane.

## Korzystanie z cPanel

Jeśli korzystasz z usługi hostingowej, powinieneś użyć jej metody ochrony katalogów.
Na przykład cPanel ma opcję o nazwie Directory Privacy. Po jej
wybraniu możesz przejść do dowolnego katalogu i ustawić dla niego nazwę. Następnie
będziesz mieć możliwość utworzenia nazwy użytkownika i hasła dla nazwanego
katalogu. Proste?

Jeśli teraz zajrzysz do chronionego katalogu, znajdziesz nowy plik .htaccess
zawierający konfigurację podobną do poniższej, chroniącą folder Joomla
api:

```
#----------------------------------------------------------------cp:ppd
# Section managed by cPanel: Password Protected Directories     -cp:ppd
# - Do not edit this section of the htaccess file!              -cp:ppd
#----------------------------------------------------------------cp:ppd
AuthType Basic
AuthName "API"
AuthUserFile "/home/username/.htpasswds/public_html/[jroot]/api/passwd"
Require valid-user
#----------------------------------------------------------------cp:ppd
# End section managed by cPanel: Password Protected Directories -cp:ppd
#----------------------------------------------------------------cp:ppd
```

Należy pamiętać, że ochrona katalogów cPanel może korzystać z tego samego
pliku .htaccess, który jest używany przez Joomla do innych celów.

Jeśli zajrzysz do wskazanego pliku passwd, zobaczysz podaną przez siebie nazwę użytkownika
oraz zaszyfrowaną wersję hasła.

Ochronę można usunąć, powtarzając ten proces i odznaczając pole wyboru
`Password protect this directory.`. Spowoduje to usunięcie sekcji uwierzytelniania
z pliku .htaccess. Nie spowoduje jednak usunięcia pliku .htaccess!

## Reguły .htaccess

Wszystkie wymagane kroki możesz wykonać ręcznie. To narzędzie może pomóc:

<a href="https://www.htaccessredirect.net/"
 rel="nofollow noreferrer noopener"><em>generator</em>
.htaccess</a>

Tworzy ono niezbędne pliki. Musisz określić nazwę użytkownika,
hasło i ścieżkę.

Wypełnij dwie sekcje: **Password Protect File** oraz **htpasswd Generator**,
a następnie wybierz przycisk `Generate Code`. Otrzymasz tekst pliku
.htaccess oraz tekst pliku .htpasswd w osobnych polach.
Przykłady:
```
//Password Protect file
<Files /admin>
AuthName "Prompt"
AuthType Basic
AuthUserFile /home/user/.htpasswd
Require valid-user
</Files>
```

```
John:$apr1$a3dbt6j7$KJQr137CY9QuN6tYl6M4Z1
```

*Przetłumaczone przez openai.com*