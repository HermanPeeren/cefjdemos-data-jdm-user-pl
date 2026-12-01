<!--
{
    "source": "https://docs.joomla.org/How_do_Windows_file_permissions_work%3F",
    "title": "Uprawnienia plik\u00f3w systemu Windows",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Dla osób, które tworzą lub dostarczają swoje witryny Joomla!
ze środowiska Windows, uzyskanie odpowiednich informacji dotyczących
uprawnień bywa czasami trudne. Niestety faktem jest, że większość
usług internetowych jest oferowana w systemie Unix, a Unix jest w tym
środowisku dość dobrze udokumentowany. Mamy nadzieję, że poniższe
informacje pomogą wyjaśnić wszelkie niejasności i dostarczą również
pewnych wskazówek.

### Przegląd serwerów WWW systemu Windows

Najpierw omówmy różnice między serwerami. Ogólnie rzecz biorąc, większość
użytkowników systemu Windows wydaje się korzystać z Apache (Win32) lub
Microsoft IIS. Te dwa serwery WWW działają zupełnie inaczej i korzystają
z nieco odmiennych modeli udostępniania. Apache (Win32) zazwyczaj działa
na komputerze hosta jako użytkownik, w którego kontekście został
zainstalowany, podczas gdy IIS instaluje się dla określonego użytkownika,
ale działa w kontekście nowo utworzonego użytkownika *IUSR_*.

### Domyślne uprawnienia

Domyślnie system Unix zwykle zapewnia pełny dostęp do plików i katalogów
wyłącznie użytkownikowi *właścicielowi*. W przeciwieństwie do tego
system Windows domyślnie przypisuje również grupie *Everyone* pełne
uprawnienia. Pierwszą rzeczą, jaką zrobi każdy dobry administrator
systemu Windows, będzie usunięcie uprawnień grupy *Everyone* w celu
zwiększenia bezpieczeństwa. W przypadku lokalnych testów na komputerze
nie jest to prawdopodobnie konieczne, ale wyjaśnia, dlaczego jeśli grupa
*Everyone* nie zostanie usunięta i uruchomisz skrypt sprawdzający
uprawnienia lub sprawdzanie przed instalacją Joomla!, ogólnie będziesz
mieć pełne uprawnienia *odczytu, zapisu i wykonywania*, ponieważ
dziedziczysz uprawnienia grupy *Everyone*.

### Microsoft Internet Information Server (IIS)

IIS występuje w dwóch głównych odmianach: PWS (Personal WebServer) oraz IIS
(Internet Information Server). Zasadniczo jest to ta sama aplikacja. PWS
jest jedynie okrojoną wersją IIS przeznaczoną dla środowisk komputerów
stacjonarnych, podczas gdy IIS jest przeznaczony dla środowisk
serwerowych. PWS ogranicza użytkownika do jednej głównej witryny, dlatego
instalacje aplikacji będą zazwyczaj znajdować się w podkatalogach
głównej witryny. IIS natomiast zapewnia funkcjonalność umożliwiającą
uruchamianie hostów wirtualnych z tych katalogów, oferując możliwość
obsługi wielu witryn.

Ze względu na różne ograniczenia funkcjonalne PWS nie ma
*Kreatora uprawnień*, ponieważ uznano, że nie jest potrzebny. Z serwera
PWS będzie korzystać tylko jeden użytkownik. Z serwera IIS będzie
natomiast korzystać wielu użytkowników, dlatego potrzebne jest różne
przypisywanie uprawnień.

Po usunięciu konta *Everyone* system Windows IIS pozostawia konto
*IUSR_* z najwyższymi uprawnieniami do katalogów serwera WWW. Sprawdzenie
uprawnień powinno teraz dać inne wyniki. Tylko konto *IUSR_* ma pełne
uprawnienia, a inni użytkownicy powinni otrzymać uprawnienia
*tylko do odczytu* lub nie mieć żadnych uprawnień. Uprawnienia zależą
od tego, którym innym użytkownikom ręcznie przypisano określone
uprawnienia do katalogów IIS.

### Przypisywanie uprawnień

Przypisywanie uprawnień w systemie Windows jest dość proste, ale czasami
może być nieco mylące. Kliknij prawym przyciskiem myszy odpowiedni
folder lub plik. Wybranie opcji *Właściwości* lub *Udostępnianie
i zabezpieczenia* otworzy panel zarządzania zabezpieczeniami systemu
Windows. Wybranie (pojedyncze kliknięcie) dowolnej nazwy użytkownika
wymienionej na liście spowoduje wyświetlenie uprawnień tego użytkownika
w dolnej połowie panelu. Niektóre uprawnienia mogą być *wyszarzone*.
Są one niedostępne, ponieważ bieżący użytkownik (na którego konto jesteś
zalogowany) nie ma wystarczających uprawnień, aby je zmienić, albo
zostały odziedziczone z katalogu nadrzędnego i skonfigurowane tak, aby
korzystać z uprawnień katalogu wyższego poziomu (jest to zazwyczaj
mechanizm domyślny).

Jak widać, system Windows korzysta z następującego schematu
uprawnień/praw:

| # | Uprawnienia | Prawa |
|:-----:|:----------|:---------|
| 1 | Pełna kontrola | Zezwala na: 1, 2, 3, 4, 5, 6, 7 |
| 2 | Modyfikowanie | Zezwala na: 2, 3, 4, 5, 6 |
| 3 | Odczyt i wykonywanie | Zezwala na: 3, 4 |
| 4 | Wyświetlanie zawartości folderu | Zezwala na: 4 (ale nie umożliwia uruchamiania programów) |
| 5 | Odczyt | Zezwala na: 5 (implikuje: 4) |
| 6 | Zapis | Zezwala na: 6 (implikuje: 4) |
| 7 | Uprawnienia specjalne | Zezwala na: kombinacje |

### Właściwości uprawnień plików systemu Windows

Uprawnienia plików systemu Windows można uznać za mające **podobne**
właściwości jak uprawnienia plików (trybów) systemu UNIX lub Linux, są one
po prostu reprezentowane w inny sposób. Na przykład, jeśli jesteś przede
wszystkim użytkownikiem systemu Unix/Linux, prawdopodobnie przywykłeś do
reprezentowania uprawnień jako 644/666 755/777, zamiast opisywania ich
w sposób przedstawiony powyżej. Jeśli więc zaleca się ustawienie wartości 644,
oznacza to:

* Właściciel tego pliku może go odczytywać i zapisywać.
* Grupa właściciela może odczytywać plik.
* Wszyscy pozostali mogą odczytywać plik.

**Uwaga:** Uprawnienia systemów Windows i Unix (listy kontroli dostępu)
nie są dokładnie równoważne, ponieważ Windows nie korzysta z mechanizmu
*grup* w taki sam sposób. Jednak na potrzeby tego omówienia oraz
środowiska hostingu można je traktować jako równoważne. W systemie Windows
***Grupy*** nie są jednak używane, a ***Wszyscy*** powinni zostać usunięci.
W tym miejscu Windows i Unix nie są już całkowicie równoważne, ale można
*dopasować* lub *powiązać* odpowiadające sobie znaczenia.

Ten zarys nie ma na celu przedstawienia szczegółowego przewodnika po
uprawnieniach charakterystycznych dla systemu Windows lub NTFS, lecz raczej
wyjaśnienie, w jaki sposób powszechnie używane numerowane uprawnienia
w stylu UNIX/Linux odpowiadają uprawnieniom na komputerze z systemem plików
NTFS. Pliki umieszczone w folderze głównym www lub public_html albo w dowolnym
innym katalogu, na który wskazuje witryna (www.domain.com.au lub localhost)
na dysku twardym, powinny należeć do konta użytkownika, ale tylko wtedy,
gdy ten użytkownik nie jest uznawany za użytkownika uprzywilejowanego, takiego
jak *Administrator* w systemie Windows lub *root* w systemie UNIX/Linux.
Konta te zapewniają zdecydowanie zbyt szeroki dostęp i nigdy nie powinny być
używane na co dzień.

### Najlepsze praktyki

Powszechnie stosowane praktyki bezpieczeństwa zalecają, aby wszystkie
**pliki** miały następujące uprawnienia.

* **Właściciel:** Odczyt i zapis
* **Grupa:** Tylko odczyt
* **Inni:** Tylko odczyt

Wszystkie **katalogi/foldery** powinny mieć następujące uprawnienia:

* **Właściciel:** Odczyt, zapis i wykonywanie
* **Grupa:** Odczyt i wykonywanie
* **Inni:** Odczyt i wykonywanie

Można argumentować, że nie jest to koniecznie *optymalny* poziom
bezpieczeństwa, jednak należy znaleźć równowagę między bezpieczeństwem,
funkcjonalnością i łatwością utrzymania. Windows, w przeciwieństwie do
Uniksa, nie przechowuje pojedynczej listy ACL dla uprawnienia *Wykonywanie*,
lecz zapewnia połączone uprawnienie *Odczyt i wykonywanie*, które nie oznacza
uprawnienia *Zapisu*. Lista ACL *Odczyt i wykonywanie* oznacza jednak także
*Wyświetlanie zawartości folderu*. Dlatego jeśli masz w katalogu tylko
uprawnienia *Odczytu i zapisu*, ale nie masz uprawnienia *Wykonywania*, nie
będziesz w stanie zobaczyć zawartości katalogu i możesz również napotkać
problemy podczas próby uruchomienia pliku za pośrednictwem przeglądarki
internetowej. Aby w pełni powiązać uprawnienia systemu UNIX/Linux
z uprawnieniami systemu Windows, wymagana jest pewna znajomość uprawnień
UNIX/Linux. Poniższa tabela powinna pomóc;

| Tryb Unix | ACL systemu Windows | Uwagi |
|:-----:|:----------|:---------|
| 7 | Modyfikowanie | Odczyt, zapis i wykonywanie; powinieneś być właścicielem tego pliku |
| 6 | Odczyt i zapis |  |
| 5 | Odczyt i wykonywanie | używane w przypadku większości aplikacji |
| 4 | Tylko odczyt | bezpieczeństwo oparte na niejasności nie jest dobrą praktyką |
| 3 | Zapis i wykonywanie | niedostępne w systemie Windows, chyba że użyto „Uprawnień specjalnych”; rzadko stosowane |
| 2 | Tylko zapis | niedostępne w systemie Windows, chyba że użyto „Uprawnień specjalnych”; rzadko stosowane |
| 1 | Tylko wykonywanie | niedostępne w systemie Windows, chyba że użyto „Uprawnień specjalnych”; rzadko stosowane |

W porównaniu z trybami systemu Unix, gdy widzisz wartość taką jak 644,
dzielisz ją na trzy elementy:

**6**  :  **4**  :  **4**

Pierwsza liczba oznacza uprawnienia ***Właściciela***, druga oznacza
uprawnienia ***Grupy***, a trzecia uprawnienia ***Innych***. Odpowiednikiem
w systemie Windows byłoby:

* **Właściciel** (6) : **Odczyt i zapis**
* **Grupa** (4) : **Tylko odczyt**
* **Inni** (4) : **Tylko odczyt**

Mamy nadzieję, że ten przykład pozwoli lepiej zrozumieć, jak powiązać
tryby/uprawnienia systemu Unix z uprawnieniami/listami ACL systemu Windows.
Ten dokument nie obejmuje bardziej złożonych zagadnień, takich jak
uprawnienia *efektywne*, *dziedziczone* ani *specjalne*. Pomimo łatwości
obsługi systemu Windows mechanizmy uprawnień i list ACL firmy Microsoft
są w rzeczywistości dość złożone i rozbudowane, ale ten dokument może służyć
jako szybki punkt odniesienia i pomóc rozwiać część nieporozumień związanych
z tłumaczeniem uprawnień systemów Unix i Windows.

*Przetłumaczone przez openai.com*