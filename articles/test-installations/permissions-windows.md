<!--
{
    "source": "https://docs.joomla.org/How_do_Windows_file_permissions_work?",
    "title": "Uprawnienia do plik\u00f3w: Windows",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Dla osób, które tworzą lub dostarczają swoje witryny Joomla! ze środowiska Windows, uzyskanie odpowiednich informacji dotyczących uprawnień bywa czasami trudne. Niestety faktem jest, że większość usług serwerów WWW działa w systemie Unix, a system Unix jest w tym środowisku dość dobrze udokumentowany. Mamy nadzieję, że poniższe informacje pomogą wyjaśnić niejasności i dostarczą również pewnych wskazówek. 

## Przegląd serwerów WWW systemu Windows

Najpierw omówmy różnice między serwerami. Ogólnie rzecz biorąc, większość użytkowników systemu Windows korzysta z Apache (Win32) lub Microsoft IIS. Te dwa serwery WWW działają zupełnie inaczej i wykorzystują nieco odmienne modele udostępniania. Apache (Win32) zazwyczaj działa na komputerze hosta jako użytkownik, pod którego kontem został zainstalowany, podczas gdy IIS jest instalowany dla określonego użytkownika, ale działa jako nowo utworzony użytkownik *IUSR_*. 

## Domyślne uprawnienia

Domyślnie system Unix zwykle przyznaje pełny dostęp do plików i katalogów wyłącznie użytkownikowi będącemu ich *właścicielem*. Natomiast system Windows domyślnie przypisuje grupie *Everyone* pełne uprawnienia. Pierwszą rzeczą, jaką zrobi każdy dobry administrator systemu Windows, będzie usunięcie uprawnień grupy *Everyone* w celu poprawy bezpieczeństwa. W przypadku lokalnych testów na komputerze prawdopodobnie nie jest to konieczne, ale wyjaśnia, dlaczego jeśli grupa *Everyone* nie zostanie usunięta i uruchomisz jakiś skrypt sprawdzający uprawnienia lub kontrolę Joomla! przed instalacją, będziesz mieć pełne uprawnienia *Odczyt, Zapis i Wykonanie*. Korzystasz z uprawnień grupy *Everyone*. 

## Microsoft Internet Information Server (IIS)

IIS występuje w dwóch głównych odmianach: PWS (Personal WebServer) oraz IIS (Internet Information Server). Zasadniczo jest to ta sama aplikacja. PWS jest jedynie ograniczoną wersją IIS przeznaczoną dla środowisk komputerów stacjonarnych, podczas gdy IIS jest przeznaczony dla środowisk serwerowych. PWS ogranicza użytkownika do jednej głównej witryny, dlatego instalacje aplikacji będą zazwyczaj znajdować się w podkatalogach głównej witryny. IIS natomiast zapewnia funkcjonalność uruchamiania hostów wirtualnych z tych katalogów, oferując możliwość obsługi wielu witryn.

Ze względu na różnice w ograniczeniach funkcjonalności PWS nie posiada *Kreatora uprawnień*, ponieważ uznano, że nie jest potrzebny. Z serwera PWS będzie korzystać tylko jeden użytkownik. Z serwera IIS będzie korzystać wielu użytkowników, dlatego wymagane są różne przypisania uprawnień.

Po usunięciu konta *Everyone* system Windows IIS pozostawia konto *IUSR_** z uprawnieniami najwyższego poziomu do katalogów serwera WWW. Sprawdzenie uprawnień powinno teraz dawać inne wyniki. Tylko konto *IUSR_** ma pełne uprawnienia, a inni użytkownicy powinni mieć uprawnienia *Tylko do odczytu* lub nie mieć ich wcale. Uprawnienia zależą od tego, którym innym użytkownikom ręcznie przypisano poszczególne uprawnienia do katalogów IIS. 

### Przypisywanie uprawnień

Przypisywanie uprawnień w systemie Windows jest stosunkowo proste, ale czasami może być nieco mylące. Kliknij prawym przyciskiem myszy odpowiedni folder lub plik. Wybranie opcji *Właściwości* lub *Udostępnianie i zabezpieczenia* otworzy panel zarządzania zabezpieczeniami systemu Windows. Wybranie (pojedyncze kliknięcie) dowolnej nazwy użytkownika na liście wyświetli uprawnienia tego użytkownika w dolnej połowie panelu. Niektóre uprawnienia mogą być *wyszarzone*. Są one niedostępne, ponieważ bieżący użytkownik (na którego konto jesteś zalogowany) nie ma wystarczających uprawnień, aby je zmienić, albo są dziedziczone z katalogu nadrzędnego i ustawione tak, aby korzystać z uprawnień katalogu wyższego poziomu. (Zwykle jest to mechanizm domyślny.) 

Jak widać, system Windows wykorzystuje następujący schemat uprawnień/praw: 

| # | Kontrola | Zezwala na #     |
| :---:        |:----   | :--- |
| 1.|  Pełna kontrola | Zezwala na: 1, 2, 3, 4, 5, 6, 7 |
| 2.| Modyfikowanie | Zezwala na: 2, 3, 4, 5, 6 |- |
| 3.| Odczyt i wykonanie | Zezwala na: 3, 4  |- | 
| 4.| Wyświetlanie zawartości folderu | Zezwala na: 4 (ale nie można uruchamiać programów)  |- |
| 5.| Odczyt | Zezwala na: 5 (implikuje: 4) |- |
| 6.| Zapis | Zezwala na: 6 (implikuje: 4) |- |
| 7.| Uprawnienia specjalne | Zezwala na: kombinacje |

### Właściwości uprawnień do plików w systemie Windows

Uprawnienia do plików w systemie Windows można uznać za podobne do uprawnień plików (trybów) w systemach UNIX lub Linux. Są one po prostu przedstawiane w inny sposób. Na przykład jeśli jesteś przede wszystkim użytkownikiem systemu Unix/Linux, prawdopodobnie przywykłeś do uprawnień przedstawianych jako 644/666 755/777, zamiast opisywania ich w sposób przedstawiony powyżej. Tak więc użycie wartości 644 oznacza: 

- Właściciel tego pliku może go odczytywać i zapisywać.
- Grupa właściciela może odczytywać plik.
- Wszyscy pozostali mogą odczytywać plik.

**Uwaga:** Uprawnienia systemów Windows i Unix (listy kontroli dostępu) nie są dokładnie równoważne; system Windows nie korzysta z mechanizmu *Grup* w taki sam sposób. Na potrzeby tego omówienia i w odniesieniu do środowiska hostingu internetowego można je uznać za równoważne. Jednak w systemie Windows *Grupy* nie są używane, a *Wszyscy* powinni zostać usunięci. W tym miejscu systemy Windows i Unix nie są całkowicie równoważne, ale można *dopasować* lub *skorelować* ich równoważne znaczenia. 

Niniejszy zarys nie ma na celu przedstawienia przewodnika po uprawnieniach charakterystycznych dla systemu Windows lub NTFS, lecz raczej wyjaśnienie, w jaki sposób powszechnie stosowane numerowane uprawnienia w stylu UNIX/Linux odpowiadają uprawnieniom na komputerze z systemem plików NTFS. Pliki umieszczone w głównym folderze `www` lub `public_html`, albo w dowolnym katalogu wskazywanym przez witrynę (`www.domain.com` lub `localhost`) na dysku twardym, powinny należeć do konta użytkownika, ale tylko wtedy, gdy ten użytkownik nie jest uznawany za uprzywilejowanego, takiego jak *Administrator* w systemie Windows lub *root* w systemie UNIX/Linux. Konta te zapewniają zdecydowanie zbyt szeroki dostęp i nigdy nie powinny być używane na co dzień. 

### Najlepsze praktyki

Powszechnie stosowane praktyki bezpieczeństwa sugerują, że wszystkie **pliki** powinny mieć następujące uprawnienia.

- **Właściciel** Odczyt i zapis
- **Grupa** Tylko odczyt
- **Inni** Tylko odczyt

Wszystkie **katalogi/foldery** powinny mieć następujące uprawnienia.

- **Właściciel** Odczyt, zapis i wykonywanie
- **Grupa** Odczyt i wykonywanie
- **Inni** Odczyt i wykonywanie

Można argumentować, że nie jest to koniecznie *optymalne* zabezpieczenie, ale należy znaleźć równowagę między bezpieczeństwem, funkcjonalnością i łatwością utrzymania. 

Windows, w przeciwieństwie do systemu Unix, nie utrzymuje pojedynczej listy ACL dla uprawnienia *Wykonywanie*, lecz po prostu udostępnia połączone uprawnienia *Odczyt i wykonywanie*, które nie obejmują uprawnienia *Zapis*. Lista ACL *Odczyt i wykonywanie* obejmuje jednak uprawnienie *Wyświetlanie zawartości katalogu*. Dlatego jeśli masz w katalogu tylko uprawnienia *Odczyt i zapis*, ale nie masz uprawnienia *Wykonywanie*, nie będziesz w stanie zobaczyć zawartości katalogu i możesz również napotkać problemy podczas próby uruchomienia pliku za pośrednictwem przeglądarki internetowej. Aby w pełni zrównać lub skorelować uprawnienia UNIX/Linux z uprawnieniami Windows, potrzebna jest podstawowa znajomość uprawnień UNIX/Linux. Poniższa tabela powinna w tym pomóc: 

| Tryb Unix   | ACL systemu Windows | Komentarze|
|:-----------:| :----   | :--- |
| 7 | Modyfikowanie| Odczyt, zapis i wykonywanie; powinieneś być właścicielem tego pliku | 
| 6 | Odczyt i zapis | | 
| 5 | Odczyt i wykonywanie| używane w większości aplikacji | 
| 4 | Tylko odczyt | bezpieczeństwo przez ukrywanie informacji nie jest dobrą praktyką | 
| 3 | Zapis i wykonywanie | niedostępne w systemie Windows, chyba że użyte zostaną *Specjalne* uprawnienia; rzadko stosowane | 
| 2 | Tylko zapis | niedostępne w systemie Windows, chyba że użyte zostaną *Specjalne* uprawnienia; rzadko stosowane | 
| 1 | Tylko wykonywanie | (niedostępne w systemie Windows, chyba że użyte zostaną *Specjalne* uprawnienia; rzadko stosowane) |

W porównaniu z trybami systemu Unix, gdy widzisz wartość taką jak 644, podziel ją na trzy elementy: 

Pierwsza liczba oznacza uprawnienia właściciela, druga — uprawnienia grupy, a trzecia — uprawnienia innych. Odpowiednikiem w systemie Windows byłoby: 

- **Właściciel** (6) Odczyt i zapis
- **Grupa** (4) Tylko odczyt
- **Inni** (4) Tylko odczyt

Mamy nadzieję, że ten przykład pozwoli lepiej zrozumieć, jak korelować tryby/uprawnienia systemu Unix z uprawnieniami/listami ACL systemu Windows. Ten dokument nie obejmuje bardziej złożonych zagadnień, takich jak uprawnienia *Efektywne*, *Dziedziczone* lub *Specjalne*. Pomimo łatwości obsługi systemu Windows mechanizmy uprawnień i ACL firmy Microsoft są w rzeczywistości dość złożone i bardzo rozbudowane, ale ten materiał może służyć jako szybka ściąga pomagająca zmniejszyć zamieszanie związane z tłumaczeniem uprawnień systemów Unix i Windows. 

*Przetłumaczone przez openai.com*