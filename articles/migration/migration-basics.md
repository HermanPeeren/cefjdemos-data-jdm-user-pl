<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=migration&filename=migration-basics.md",
    "title": "Podstawy migracji",
    "description": " ",
    "author": ""
}
-->

## Terminologia

W dokumentacji Joomla! używa się różnych terminów określających zmianę ze starszej
wersji na nowszą:

* **Migracja lub mini-migracja** to termin zwykle stosowany do zmiany ze
starszej na nowszą wersję *główną*, czasami z przejściem przez kilka pośrednich
wersji *głównych*.
* **Aktualizacja wersji** to termin zwykle stosowany do zmiany z jednej
najnowszej wersji na kolejną wersję w sekwencji wersji *pomniejszych*.
* **Aktualizacja** to termin zwykle używany w odniesieniu do procesu aktualizacji
z użyciem komponentu Joomla Update. Jest to słowo widoczne w interfejsie
administratora w Joomla! 3, 4 i 5. Od teraz w tym artykule będzie używany termin
*aktualizacja*.

Warto również wiedzieć, że Joomla stosuje standard wersjonowania semantycznego.
W skrócie, dla numeru wersji MAJOR.MINOR.PATCH, takiego jak 5.1.0:

* Wersja **MAJOR** dopuszcza przełamanie zgodności wstecznej.
* Wersja **MINOR** dopuszcza dodawanie funkcji w sposób zapewniający zgodność
wsteczną w ramach wersji głównej.
* Wersja **PATCH** dopuszcza poprawki błędów zachowujące zgodność wsteczną.

Mogą występować dodatkowe przyrostki, takie jak *alpha*, *beta* lub *rc*, ale
nie w stabilnych wydaniach przeznaczonych dla witryn produkcyjnych.

## Powody aktualizacji

Powodów do aktualizacji jest wiele i są one różnorodne:

* **Bezpieczeństwo** Chociaż Joomla! jest uznawana za bardzo bezpieczny system
CMS, sporadycznie wykrywane są luki, które są usuwane w wydaniach pomniejszych
lub poprawkowych.
* **Zmiany u dostawcy hostingu** Joomla korzysta z języka skryptowego *PHP* oraz
serwera baz danych, takiego jak *MySQL*, *MariaDB* lub *Postgres*. Technologie te
rozwijają się i dostawcy hostingu muszą za nimi nadążać. Dlatego po zmianie
usługi hostingowej może się okazać, że starsza wersja Joomla przestaje działać
lub nie działa prawidłowo.
* **Zmiany projektu** Możesz chcieć, aby witryna wyglądała lepiej, działała
lepiej na urządzeniach mobilnych i uzyskiwała wyższe wyniki w wyszukiwarkach.
Możesz też musieć spełnić prawne wymagania dotyczące *dostępności*.
* **Funkcjonalność** Możesz chcieć używać rozszerzenia Joomla, które zapewnia
funkcję niedostępną w podstawowych rozszerzeniach Joomla. Możliwości wyboru mogą
być ograniczone przez aktualnie używaną wersję główną.

## Kopia zapasowa przed aktualizacją

**To naprawdę ważne!** Nawet jeśli wykonano już kilka pośrednich aktualizacji,
podczas procesu aktualizacji może coś pójść nie tak. Może to spowodować
unieruchomienie witryny. Standardowa rada oferowana na forach to przywrócenie
ostatniej kopii zapasowej, ustalenie przyczyny niepowodzenia, naprawienie jej, a
następnie ponowna próba.

**Akeeba Backup** to bezpłatne narzędzie dostępne w katalogu rozszerzeń Joomla
(JED), do którego można uzyskać bezpośredni dostęp przez System / Instalowanie
rozszerzeń / Instaluj z Internetu. Pobranie i instalacja zajmują tylko minutę
lub dwie. Narzędzie analizuje system i konfiguruje profil za pomocą kreatora
konfiguracji. Następnie tworzy kopię zapasową, którą można pobrać i bezpiecznie
przechować.

## Samodzielna ocena

Przed wykonaniem aktualizacji wersji *głównej* lub *pomniejszej* należy ocenić
zgodność systemu i istniejących rozszerzeń innych firm z docelową wersją Joomla.
Dobrym pomysłem jest sporządzenie listy zainstalowanych rozszerzeń innych firm.
W Joomla 4 i 5 lista *System / Rozszerzenia / Zarządzaj* zawiera filtr
umożliwiający wybranie opcji **Rozszerzenia niebędące rdzeniem**. Opcja ta nie
jest dostępna w Joomla 3.

Możesz również użyć narzędzia **Forum Post Assistant**. Jest to narzędzie
przeznaczone do analizowania witryny i tworzenia raportu odpowiedniego do
opublikowania na forum Joomla, aby pomóc ekspertom forum w diagnozowaniu
problemów z witryną. Ma ono jednak prywatny interfejs użytkownika, który
informuje o wszystkich szczegółach witryny. Listy rozszerzeń (komponenty itd.)
wskazują, które z nich pochodzą od *firm trzecich*.

Problemy pojawiające się podczas aktualizacji są zwykle związane z tym, że
rozszerzenia innych firm nie są zgodne kodowo z docelową wersją Joomla. Należy
sprawdzić zgodność każdego rozszerzenia i **odinstalować** wszystkie, o których
wiadomo, że są niezgodne. Później może być możliwe zainstalowanie zgodnych wersji.

Należy ustawić jeden z domyślnych szablonów witryny jako **szablon domyślny**:

* Domyślne szablony Joomla! 1.5 to Rhuk_milkyway, JA Purity i Beez.
* Domyślne szablony Joomla! 2.5 to Atomic, Beez3 i Beez25.
* Domyślne szablony Joomla! 3 to Protostar i Beez3.
* Jedynym domyślnym szablonem Joomla! 4 jest Cassiopeia.

## Testowanie lokalne

Jeśli to tylko możliwe, najlepiej skonfigurować lokalne środowisko testowe na
laptopie lub domowym komputerze roboczym, aby przetestować procedurę aktualizacji.
Do utworzenia witryny testowej można użyć kopii zapasowej witryny internetowej.
Komputer domowy musi być w stanie uruchomić kopię działającej witryny oraz
posiadać odpowiednie wersje PHP i bazy danych, aby uruchomić zaktualizowaną
witrynę. Istnieje osobny artykuł opisujący konfigurowanie domowego środowiska
testowego.
<!--

## Dodatkowe informacje

Istnieje wiele artykułów opisujących konkretne scenariusze aktualizacji, które
nie zostały uwzględnione w tym podręczniku, ponieważ są nieaktualne lub powtarzalne.

* https://docs.joomla.org/Why_Migrate
* https://docs.joomla.org/Migration_Step_by_Step_Self_Assessment
* https://docs.joomla.org/J3.x:Updating_Joomla_(Install_Method
* https://docs.joomla.org/J3.x:Updating_Joomla_(Update_Method)
* https://docs.joomla.org/Planning_Migration_-_Joomla_1.5_to_4
* https://docs.joomla.org/Planning_for_Migration
* https://docs.joomla.org/Pre-Update_Check
* https://docs.joomla.org/Template_Considerations_During_Migration
* https://docs.joomla.org/J3.x:Update_fails_with_an_error_message
* https://docs.joomla.org/Converting_an_existing_website_to_a_Joomla!_website
* https://docs.joomla.org/Potential_backward_compatibility_issues_in_Joomla_4
->
*Przetłumaczone przez openai.com*