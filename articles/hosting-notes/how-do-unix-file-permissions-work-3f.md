<!--
{
    "source": "https://docs.joomla.org/How_do_UNIX_file_permissions_work%3F",
    "title": "Uprawnienia do plik\u00f3w UNIX",
    "description": " ",
    "author": ""
}
-->

Uprawnienia do plików w systemach Unix/Linux mogą być mylące. Podstawowe uprawnienia UNIX
występują w trzech odmianach;

    Uprawnienia właściciela : Kontrolują Twój dostęp do plików.
    Uprawnienia grupy      : Kontrolują dostęp Twój oraz wszystkich osób w Twojej grupie.
    Uprawnienia innych     : Kontrolują dostęp wszystkich pozostałych osób.

W systemie Unix podczas konfigurowania uprawnień serwer pozwala zdefiniować
różne uprawnienia dla każdej z tych trzech kategorii użytkowników. W środowisku
serwera WWW uprawnienia służą do kontrolowania, do których katalogów i plików
mogą uzyskiwać dostęp właściciele poszczególnych witryn.

## Jak wyglądają uprawnienia systemu Unix?

Podczas wyświetlania plików za pomocą wiersza poleceń i polecenia Unix `ls -l`
zobaczysz wiersze podobne do poniższego, po jednym dla każdego pliku i katalogu:
```
drwxr-xr-x@  7 username  usergroup    224 13 Feb 10:48 includes
-rw-r--r--@  1 username  usergroup   1060 13 Apr 21:00 index.php
```

Wyjaśnienie:
* Pierwszy znak w wierszu to d oznaczające katalog lub - oznaczające plik, lub ...
* Kolejne 9 znaków to 3 grupy po 3 znaki oznaczające odczyt (r), zapis (w) i
wykonywanie (x) albo symbol minusa (-), oznaczający brak dostępu, odpowiednio dla
Właściciela, Grupy i Innych.
* Symbol @ jest jednym z wielu możliwych atrybutów rozszerzonych,
* Liczba przed nazwą użytkownika oznacza głębokość katalogu.
* Dwie nazwy to nazwa użytkownika właściciela i grupa użytkownika,
* Następująca po nich liczba całkowita to rozmiar pliku w bajtach.
* Następująca data zawiera godzinę dla nowszych elementów lub rok dla starszych elementów.
* Na końcu znajduje się nazwa pliku lub katalogu.

W programie FTP kolejność może być inna, a informacji może być więcej lub mniej.

### Właściciel (użytkownik) odnosi się do nazwy użytkownika

Właścicielem (użytkownikiem) jesteś zazwyczaj Ty; te uprawnienia będą egzekwowane
w odniesieniu do nazwy Twojego konta hostingowego.

### Grupa odnosi się do grupy użytkowników

Uprawnienia grupy będą egzekwowane wobec innych osób należących do
tej samej grupy co Ty; w środowisku hostingowym bardzo rzadko zdarza się,
aby inne osoby należały do tej samej grupy co Ty. Chroni to Twoje pliki i
katalogi przed udostępnieniem ich komukolwiek innemu, kto może również mieć
konto hostingowe na tym samym serwerze co Ty.

### Inni dotyczą wszystkich pozostałych

Uprawnienia Other będą egzekwowane wobec każdej innej osoby na
serwerze, która nie jest Tobą ani nie należy do Twojej grupy. Tak więc w
środowisku serwera WWW, pamiętając, że zwykle nikt inny nie należy do
Twojej grupy, oznacza to wszystkie inne osoby uzyskujące dostęp do
serwera poza Tobą. Każdy z trzech zestawów uprawnień jest definiowany w
następujący sposób;

    r = Uprawnienia odczytu
    w = Uprawnienia zapisu
    x = Uprawnienia wykonywania

    Właściciel Grupa Inni
    r w x r w x r w x

Jak wielu z Was już wie, uprawnienia są zwykle wyrażane jako wartość
numeryczna, na przykład 755 lub 644. Jak ma się to do tego, co
omówiliśmy powyżej? Każdemu znakowi uprawnień przypisana jest wartość
numeryczna, przypisywana w każdym zestawie trzech, więc musimy używać
tylko trzech wartości i ponownie wykorzystywać je dla każdego zestawu.

    Właściciel Grupa Inni
    r w x r w x r w x
    4 2 1 4 2 1 4 2 1

Skoro mamy już wartość reprezentującą każde uprawnienie, możemy wyrażać
je w postaci numerycznej. Wartości są po prostu dodawane w odpowiednich
zestawach po 3, co daje w rezultacie trzy liczby informujące nas, jakie
uprawnienia są ustawione. Jeśli powiedziano nam, że plik ma uprawnienia
777, oznaczałoby to, że zachodzi poniższa sytuacja.

    Właściciel Grupa Inni
    r w x r w x r w x
    4 2 1 4 2 1 4 2 1

Zatem...

      4+2+1 4+2+1 4+2+1
    =   7     7     7

Właściciel pliku miałby pełne uprawnienia odczytu, zapisu i wykonywania,
grupa również miałaby pełne uprawnienia odczytu, zapisu i wykonywania, a
pozostali użytkownicy także mogliby odczytywać, zapisywać i wykonywać
plik. Standardowe, domyślne uprawnienia przypisywane plikom i katalogom
przez serwer to zwykle;

    Pliki = 644
    Katalogi = 755

Te uprawnienia pozwalałyby w przypadku plików na;

    644 = rw- r-- r--
    Właściciel ma uprawnienia odczytu i zapisu
    Grupa ma tylko uprawnienia odczytu
    Inni mają tylko uprawnienia odczytu

a w przypadku katalogów;

    755 = rwx r-x r-x
    Właściciel ma uprawnienia odczytu, zapisu i wykonywania
    Grupa ma tylko uprawnienia odczytu i wykonywania
    Inni mają tylko uprawnienia odczytu i wykonywania

Teraz sprawa może się nieco skomplikować, gdy zaczniemy mówić o
współdzielonych serwerach WWW. Oprogramowanie serwera WWW będzie działać
z własną nazwą użytkownika i nazwą grupy. Większość serwerów jest
skonfigurowana tak, aby używać jako nazwy użytkownika i grupy albo
„apache” i „apache”, albo „nobody” i „nobody”. Na tym polega problem.
Twój serwer WWW działa jako własny użytkownik, a ten użytkownik nie jest
Tobą ani nie należy do Twojej grupy, więc dwa pierwsze zestawy
uprawnień nie mają do niego zastosowania. Zastosowanie mają tylko
uprawnienia użytkowników pozostałych (other). Jeśli więc skonfigurujesz
zestaw uprawnień podobny do 640 dla plików swojej witryny, serwer WWW
nie będzie mógł uruchomić plików witryny.

    640 = rw- r-- ---
    Właściciel ma uprawnienia odczytu i zapisu
    Grupa ma tylko uprawnienia odczytu
    Inni nie mają żadnych uprawnień

Serwer WWW nie ma przypisanych żadnych uprawnień i nie może wykonywać,
zapisywać ani, co ważniejsze, nawet odczytywać pliku, aby dostarczyć jego
zawartość do przeglądarki odwiedzającego witrynę. Jeśli katalogowi
przypisano by uprawnienia 750, miałoby to taki sam skutek, ponieważ
serwer WWW nie ma nawet uprawnień do odczytu plików w katalogu, nawet
jeśli pliki znajdujące się w tym katalogu miałyby odpowiednie
uprawnienia.

    750 = rw- r-x ---
    Właściciel ma uprawnienia odczytu i zapisu
    Grupa ma uprawnienia odczytu i wykonywania
    Inni nie mają żadnych uprawnień

Katalogi mają dodatkową cechę: jeśli w zestawie uprawnień użytkowników
pozostałych nie ustawiono uprawnienia wykonywania, to nawet jeśli
ustawiono uprawnienia odczytu i zapisu, program uruchomiony jako inny
użytkownik lub grupa nadal nie będzie mógł uzyskać dostępu do plików
znajdujących się w katalogu. Ustawienie wykonywania pozwala programowi
„wykonywać” polecenia w katalogu, więc jeśli nie jest ono ustawione,
program (w naszym przypadku serwer WWW) nie może wykonać polecenia
„odczytu”, a tym samym nie może dostarczyć pliku do przeglądarki
internetowej użytkownika.

## Jak to się ma do Joomla?

Dobre pytanie — cóż, przede wszystkim będzie to istotne podczas procesu
instalacji przez Web Installer. Jeśli pamiętasz, jak uruchamiałeś
Web Installer Joomla!, szukaliśmy określonych katalogów, które miały być
oznaczone jako zapisywalne. Widzimy dość wiele postów stwierdzających,
że podczas instalacji wystąpiły problemy z uprawnieniami, lub pytających,
jakie uprawnienia są zalecane. Niektórzy uważają nawet, że komunikat
proszący o uprawnienia „Writable” jest zbyt ogólny.

Niestety, ponieważ Web Installer nie wie, jak skonfigurowany jest Twój
serwer, nie może podać bardziej szczegółowych informacji. Jednak gdy
zrozumiesz ustawienia uprawnień i poznasz nieco środowiska serwerów
WWW, przekonasz się, że termin *zapisywalny* jest w rzeczywistości bardzo
precyzyjny i stanowi więcej niż wystarczający opis tego, czego potrzebuje
Joomla!. Wracając do powyższych informacji, być może pamiętasz, że
uprawnienia do *zapisu* mogą być ustawione w trzech miejscach:

    Właściciel ma uprawnienia do zapisu
    Grupa ma uprawnienia do zapisu
    Inni mają uprawnienia do zapisu

Pamiętaj również, że serwer WWW zazwyczaj nie działa jako Twój użytkownik
ani w tej samej grupie. Gdy uruchamiasz Web Installer w przeglądarce,
to serwer WWW próbuje uzyskać dostęp do plików, dlatego zastosowanie mają
uprawnienia „Inni”. Jeśli uprawnienia „Inni” nie pozwalają serwerowi WWW
na odczytywanie, zapisywanie lub wykonywanie poleceń w katalogach Joomla!,
otrzymasz komunikat informujący, że katalogi nie są *zapisywalne*.

W takim przypadku konieczne będzie skonfigurowanie uprawnień „Inni” jako
„7” dla katalogów wymienionych w Web Installerze. Całkowite
uprawnienia mogą więc wyglądać na przykład tak: 757, a w najgorszym
przypadku konieczne może być ustawienie 777. Te bardzo otwarte
uprawnienia można po zakończeniu działania instalatora przywrócić do 755,
aby zwiększyć bezpieczeństwo katalogów i plików.

    757 = rwx r-x rwx
    Właściciel ma uprawnienia do odczytu, zapisu i wykonywania
    Grupa ma uprawnienia do odczytu i wykonywania
    Inni mają uprawnienia do odczytu, zapisu i wykonywania

Aby jeszcze bardziej skomplikować sytuację, wiele firm hostingowych
korzysta z oprogramowania o nazwie phpsuExec lub suExec. Narzędzia te
zmieniają sposób działania serwera WWW — serwer WWW zwykle nie działa
jako użytkownik o Twojej nazwie, ale w tym przypadku tak właśnie jest.
Użycie uprawnień *innych* może nie być teraz wymagane; może wystarczyć
skonfigurowanie katalogów jako *zapisywalnych* dla własnej nazwy
użytkownika i grupy. Pozwala to ustawić uprawnienia katalogów jako 755
lub 775 zamiast 757 lub 777.

    755 = rwx r-x r-x
    Właściciel ma uprawnienia do odczytu, zapisu i wykonywania
    Grupa ma uprawnienia do odczytu i wykonywania
    Inni mają uprawnienia do odczytu i wykonywania

    775 = rwx rwx r-x
    Właściciel ma uprawnienia do odczytu, zapisu i wykonywania
    Grupa ma uprawnienia do odczytu, zapisu i wykonywania
    Inni mają uprawnienia do odczytu i wykonywania

Dla nazwy użytkownika nadal trzeba ustawić uprawnienia do wykonywania,
a dla nazwy grupy uprawnienia do odczytu i wykonywania, aby serwer WWW
mógł wykonywać polecenie odczytu na plikach znajdujących się wewnątrz
katalogu. Ponownie, po zakończeniu działania Web Installer te
uprawnienia można obniżyć do 755. To podstawowe informacje dotyczące
katalogów. A co z plikami? Tutaj wszystko jest nieco prostsze. Większość
plików używanych przez Joomla! będzie działać bez problemu z domyślnymi
uprawnieniami 644.

    644 = rw- r-- r--
    Właściciel ma uprawnienia do odczytu i zapisu
    Grupa ma uprawnienia do odczytu
    Inni mają uprawnienia do odczytu

Jest to prawidłowe, jeśli nie potrzebujesz zapisywać plików z poziomu
serwera WWW. Jeśli jednak masz taką potrzebę, obowiązują te same zasady
co w przypadku katalogów. Jednym z plików, który możesz chcieć oznaczyć
jako „zapisywalny” dla serwera WWW, jest plik configuration.php. Jest to
plik konfiguracyjny Joomla!. Jeśli planujesz zmieniać konfigurację za
pośrednictwem interfejsu administracyjnego WWW, plik ten musi być
zapisywalny dla serwera WWW.

Jeśli podczas instalacji uprawnienia katalogów na Twoim serwerze musiały
zostać ustawione jako „zapisywalne dla innych”, ten plik prawdopodobnie
również będzie wymagał uprawnień 757 lub 777. Pozostawienie tego pliku
z uprawnieniami 757 lub 777 jest jednak niebezpieczne, ponieważ
umożliwiasz wszystkim dostęp do „zapisu”. Wiele exploitów stron WWW
wykorzystuje ten fakt, dlatego zasadniczo nie zaleca się pozostawiania
tego pliku z takimi uprawnieniami.

Jeśli na Twoim serwerze zainstalowano jedno z narzędzi SU i podczas
instalacji konieczne było ustawienie uprawnień katalogów na 755, to
prawdopodobnie w przypadku tego pliku wystarczy ustawić 755 lub 775,
aby umożliwić jego edycję za pośrednictwem interfejsu administracyjnego.
Uprawnienia te są ogólnie uznawane za bezpieczniejsze niż 757 lub 777.

Podsumowując, jakie uprawnienia należy ustawić podczas instalacji
Joomla!? Cóż, jak widać, to zależy!

Wiem, że nie jest to tak pomocne, jak mogłoby być, i z pewnością nie
stanowi ostatecznej odpowiedzi, ale zasadniczo po instalacji wszelkie
niebezpieczne ustawienia „7” można przywrócić do bezpieczniejszych
wartości. Na przykład:

    Pliki = 644
    Katalogi = 755

Te uprawnienia pozwalają w przypadku plików na:

    644 = rw- r-- r--
    Właściciel ma uprawnienia do odczytu i zapisu
    Grupa ma tylko uprawnienia do odczytu
    Inni mają tylko uprawnienia do odczytu

a w przypadku katalogów:

    755 = rwx r-x r-x
    Właściciel ma uprawnienia do odczytu, zapisu i wykonywania
    Grupa ma tylko uprawnienia do odczytu i wykonywania
    Inni mają tylko uprawnienia do odczytu i wykonywania

Jeśli masz dostęp do powłoki SSH, z wiersza poleceń możesz uruchomić
następujące polecenia, aby zresetować wszystkie pliki i katalogi do
domyślnych uprawnień serwera: 755 i 644. Przejdź do katalogu głównego („ / ”)
swojej instalacji Joomla!, a następnie uruchom:

    find . -type f -exec chmod 644 {} \;
    find . -type d -exec chmod 755 {} \;

Jeśli masz dostęp tylko przez FTP, może to być bardzo czasochłonne zadanie,
jednak jeśli podczas instalacji nie zmieniono większej liczby katalogów
niż wymagano, powinno wystarczyć zresetowanie około 10 katalogów
oraz pliku *configuration.php*.

Pamiętaj, że aby instalować rozszerzenia lub szablony po zakończeniu
właściwej instalacji Joomla!, może być konieczne ponowne zwiększenie domyślnych
uprawnień odpowiednich katalogów wyłącznie na czas instalacji. Po
zainstalowaniu dodatku można je ponownie zmniejszyć.

Jeśli zdecydujesz się używać *buforowania*, katalog pamięci podręcznej będzie musiał
być *zapisywalny* przez użytkownika serwera WWW, aby umożliwić mu zapisywanie
plików tymczasowych.

## Rekurencyjne naprawianie uprawnień

W oknie terminala, rozpoczynając od katalogu głównego witryny Joomla!, użyj
następujących poleceń, aby ustawić uprawnienia plików i folderów zgodnie z
domyślnymi ustawieniami Joomla!.

find . -type f -exec chmod 644 {} \;
find . -type d -exec chmod 755 {} \;

Uwaga: Polecenie find zakłada, że powinno rozpocząć działanie od bieżącego katalogu.
Dla bezpieczeństwa przejdź do katalogu public_html i określ ścieżkę jako pierwszy
argument. Niektóre powłoki, takie jak bash w systemie Apple OS X, wymagają
podania ścieżki w poleceniu find.

Po zmianie uprawnień przetestuj wszystkie rozszerzenia innych firm.

*Przetłumaczone przez openai.com*