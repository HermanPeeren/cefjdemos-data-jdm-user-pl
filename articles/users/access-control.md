<!--
{
    "source": "https://docs.joomla.org/J4.x:Access_Control",
    "title": "Kontrola dost\u0119pu",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Joomla ma zaawansowany mechanizm kontrolowania tego, kto może wyświetlać
i modyfikować zawartość witryny Joomla. Część dotycząca **tego, kto**
jest konfigurowana w opcjach komponentu Użytkownicy za pomocą grup
użytkowników i poziomów dostępu. Część dotycząca **modyfikowania** jest
konfigurowana w uprawnieniach działań — w ustawieniach konfiguracji
globalnej, ustawieniach komponentu lub ustawieniach elementu. Na
przykład wartości domyślne ustawione w uprawnieniach globalnych mogą
zostać zastąpione w uprawnieniach artykułów (wszystkich artykułów), a
uprawnienia artykułów mogą zostać zastąpione w uprawnieniach
pojedynczego artykułu.

## Grupy użytkowników

Grupy użytkowników służą do dzielenia użytkowników witryny na grupy o
różnych zakresach odpowiedzialności. Na przykład członkowie grupy
użytkowników Autor mają uprawnienia do logowania się do witryny,
tworzenia artykułów i edytowania własnych artykułów. Nic więcej!
Członkowie grupy Super Users są odpowiedzialni za wszystkie aspekty
zarządzania witryną i jej działania. Joomla udostępnia dziewięć
domyślnych grup użytkowników, a w razie potrzeby można utworzyć więcej.

![Lista grup użytkowników](../../../pl/images/users/access-control/01-access-control-users-groups-list.png)

Domyślne grupy użytkowników są skonfigurowane z relacjami nadrzędny-
podrzędny, aby ograniczyć powielanie uprawnień. Przykłady dziedziczenia:

- Członek grupy Zarejestrowani nie ma uprawnienia do logowania do
  panelu administracyjnego. Nie mają go również grupy Redaktorzy ani
  Wydawcy.
- Członek grupy Autorzy ma uprawnienia do tworzenia i edytowania
  własnych elementów. Mają je również grupy Redaktorzy i Wydawcy, ale
  dysponują one dodatkowymi uprawnieniami.

W razie potrzeby można tworzyć nowe grupy użytkowników do specjalnych
celów. Można na przykład utworzyć grupę z uprawnieniem do logowania do
panelu administracyjnego, ale z dostępem ograniczonym do pojedynczego
komponentu. Przykład takiej niestandardowej grupy użytkowników znajduje
się pod koniec tego samouczka.

## Poziomy dostępu

Za każdym razem, gdy tworzysz obiekt, taki jak artykuł, moduł lub
pozycja menu, zobaczysz pole Dostęp, zwykle w prawej kolumnie formularza
wprowadzania danych. Jest to lista rozwijana oferująca wybór spośród
poziomów Publiczny, Gość, Zarejestrowani, Specjalny i Super Users.
Wartością domyślną jest Publiczny. Domyślne poziomy dostępu do
wyświetlania są przedstawione na poniższym zrzucie ekranu:

![Poziomy dostępu użytkowników do wyświetlania](../../../pl/images/users/access-control/02-access-control-users-access-levels.png)

Przykłady:

- Jeśli utworzysz moduł witryny i ustawisz Dostęp na Zarejestrowani,
  będzie on widoczny tylko dla użytkowników zalogowanych do witryny.
- Jeśli utworzysz pozycję menu witryny i ustawisz Dostęp na Super Users,
  będzie ona widoczna tylko dla zalogowanych użytkowników z grupy Super
  Users.

## Uprawnienia

Uprawnienia konfiguracji globalnej stanowią punkt wyjścia, z którego
ustawienia uprawnień w komponentach lub poszczególnych elementach mogą
dziedziczyć uprawnienia albo je zastępować. Zrzut ekranu:

![Uprawnienia konfiguracji globalnej](../../../pl/images/users/access-control/03-access-control-global-configuration-permissions.png)

Zrzut ekranu pokazuje, że członkowie grupy Publiczny nie mają
uprawnień do wykonywania żadnych działań. Jeśli kolejno wybierzesz
każdą grupę, zobaczysz, jak uprawnienia zmieniają się między grupami.
Zwróć uwagę, że grupy Kierownicy i Administratorzy mają zezwolenie na
logowanie do panelu administracyjnego, natomiast grupy Autorzy,
Redaktorzy i Wydawcy go nie mają. Te ostatnie pełnią w praktyce role
witryny, a nie role administratorów.

Wszystkie uprawnienia grup dziedziczą uprawnienia z grupy Publiczny. Nie
ma ona uprawnień do żadnych działań. Jednak domyślnie elementy w grupie
Publiczny mogą być wyświetlane, więc przypisanie elementowi uprawnienia
Publiczny pozwoli na jego wyświetlanie wszystkim odwiedzającym witrynę,
niezależnie od tego, czy są zalogowani.

### Uprawnienia artykułów

Działania dostępne w uprawnieniach artykułów różnią się od działań
dostępnych w uprawnieniach konfiguracji globalnej. Nie ma tu elementów
związanych z logowaniem, natomiast są elementy związane z obiegami
pracy. Jest to dość typowy schemat: komponent ma uprawnienia istotne dla
tego komponentu, a element komponentu (taki jak artykuł) ma uprawnienia
istotne dla tego konkretnego elementu.

![Uprawnienia treści](../../../pl/images/users/access-control/04-access-control-global-content-permissions.png)

### Uprawnienia pojedynczego artykułu

Uprawnienia pojedynczego artykułu obejmują tylko trzy elementy:
Usuwanie, Edycja i Edycja stanu:

![Uprawnienia pojedynczego artykułu](../../../pl/images/users/access-control/05-access-control-article-permissions.png)

## Przykład kontroli dostępu: użytkownik do specjalnego celu

Załóżmy, że chcesz utworzyć grupę użytkowników dla użytkowników, którzy
mają tylko jeden zakres odpowiedzialności — w tym przykładzie
administratora artykułów. Użytkownicy w tej grupie powinni mieć
uprawnienie do logowania do panelu administracyjnego, ale nie powinni
widzieć niczego poza elementami treści. Procedura:

### Utwórz nową grupę użytkowników

- Z menu administratora wybierz **Użytkownicy → Grupy**.
- Wybierz przycisk `Nowy` na pasku narzędzi.
- Wypełnij pole Tytuł grupy: Administrator artykułów
- Grupą nadrzędną musi być Publiczny — nie ma ona żadnych uprawnień.

![Formularz nowej grupy użytkowników](../../../pl/images/users/access-control/06-access-control-new-group.png)

### Przypisywanie do grupy specjalnej

- Wybierz **Użytkownicy → Poziomy dostępu** z menu Administratora.
- Wybierz element **Specjalne**.
- Zaznacz pole wyboru Administrator artykułów w formularzu **Użytkownicy: Edycja poziomu dostępu do widoku**.
- Zapisz i zamknij.

![Wybierz dostęp dla grupy](../../../pl/images/users/access-control/07-access-control-select-access-for-group.png)

### Uprawnienia konfiguracji globalnej

- Wybierz **Pulpit główny → Konfiguracja globalna** z menu
  Administratora.
- Wybierz kartę **Uprawnienia**.
- Wybierz grupę **Administrator artykułów**.
- Ustaw opcję **Logowanie administratora** na Dozwolone.
- Zapisz i zamknij

![Wybierz dostęp dla grupy](../../../pl/images/users/access-control/08-access-control-article-administrator-global-permissions.png)

### Uprawnienia opcji artykułów

- Wybierz **Treść → Artykuły** z menu Administratora.
- Wybierz przycisk `Opcje` na pasku narzędzi.
- Wybierz kartę **Uprawnienia**.
- Wybierz grupę **Administrator artykułów**.
- Ustaw wszystkie elementy z wyjątkiem dwóch pierwszych (Konfiguruj ACL i opcje oraz
  Konfiguruj tylko opcje) na Dozwolone.
- Zapisz i zamknij

![Wybierz dostęp dla grupy](../../../pl/images/users/access-control/09-access-control-article-administrator-content-permissions.png)

### Tworzenie lub edycja użytkownika

- Utwórz nowego użytkownika lub edytuj istniejącego użytkownika, który nie jest przypisany do żadnej grupy
- Wybierz **Administrator artykułów** na karcie **Przypisane grupy użytkowników**
  formularza edycji użytkownika.
- Zapisz i zamknij.
- Zaloguj się jako użytkownik należący wyłącznie do grupy Administrator artykułów. Menu
  powinno wyświetlać tylko elementy związane z artykułami:

![Wybierz dostęp dla grupy](../../../pl/images/users/access-control/10-access-control-article-administrator-home-dashboard.png)

*Przetłumaczone przez openai.com*