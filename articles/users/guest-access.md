<!--
{
    "source": "https://docs.joomla.org/J4.x:Guest_Access",
    "title": "Dost\u0119p go\u015bcia",
    "description": " ",
    "author": ""
}
-->

## Poziomy dostępu

Odwiedzający witrynę mogą wyświetlać elementy, takie jak artykuły, moduły i pozycje menu,
ponieważ te elementy mają domyślnie przypisany poziom dostępu Publiczny.
Ten poziom dostępu umożliwia również zalogowanym użytkownikom wyświetlanie tych samych
elementów zawartości. Istnieją jednak sytuacje, w których zalogowany użytkownik nie powinien
mieć możliwości wyświetlania danego elementu zawartości. Na przykład pozycja menu
Logowanie powinna być widoczna dla użytkowników, którzy nie są zalogowani, ale niewidoczna
dla użytkowników zalogowanych. Do tego służy poziom dostępu Gość. Zalogowani użytkownicy
powinni zamiast tego widzieć pozycję menu Wylogowanie. Takim elementom należy przypisać
poziom dostępu Zarejestrowany.

W niektórych przypadkach właściwe jest również ograniczenie dostępu do artykułu lub
modułu użytkownikom, którzy nie są zalogowani, albo użytkownikom zalogowanym.

## Dostęp gościa

Użycie poziomu dostępu Gość można zilustrować za pomocą pozycji menu Logowanie:

- W menu administratora wybierz **Menu → Menu główne → +**.
  Użyj dowolnego menu, które preferujesz dla nowych elementów.
- W formularzu **Menu: Nowy element** wprowadź odpowiedni tytuł w polu
  **Tytuł**, na przykład **Logowanie**.
- W polu **Typ pozycji menu** użyj przycisku **Wybierz**, aby otworzyć
  wyskakujące okno dialogowe Typ pozycji menu.
- Na liście **Typ pozycji menu** wybierz sekcję Użytkownicy, a następnie wybierz
  element **Formularz logowania**.
- Wróć do formularza **Menu: Nowy element** i ustaw pole **Dostęp** na
  **Gość**.
- Zapisz
- Opcjonalnie wybierz listę Kolejność i wybierz element, **po**
  którym ma pojawić się element Logowanie.

![formularz menu logowania ograniczony do dostępu gościa](../../../pl/images/users/guest-access/01-guest-access-menu-login.png)

- Wybierz Zapisz i zamknij.
- Wyświetl witrynę. Sprawdź, czy pozycja menu Logowanie działa. Sprawdź, czy
  znika po zalogowaniu.

## Dostęp zarejestrowanych

Użycie poziomu dostępu Zarejestrowany można zilustrować za pomocą pozycji menu
Wylogowanie:

- W menu administratora wybierz **Menu → Menu główne → +**.
  Użyj dowolnego menu, które preferujesz dla nowych elementów.
- W formularzu **Menu: Nowy element** wprowadź odpowiedni tytuł w polu
  **Tytuł**, na przykład **Wylogowanie**.
- W polu **Typ pozycji menu** użyj przycisku **Wybierz**, aby otworzyć
  wyskakujące okno dialogowe Typ pozycji menu.
- Na liście **Typ pozycji menu** wybierz sekcję Użytkownicy, a następnie wybierz
  element **Wylogowanie**.
- Wróć do formularza **Menu: Nowy element** i ustaw pole **Dostęp** na
  **Zarejestrowany**.
- Zapisz
- Opcjonalnie wybierz listę rozwijaną Kolejność i wybierz element, **po**
  którym ma pojawić się element Logowanie.

![formularz menu wylogowania ograniczony do dostępu zarejestrowanych](../../../pl/images/users/guest-access/02-guest-access-menu-logout.png)

- Wybierz Zapisz i zamknij.
- Wyświetl witrynę. Sprawdź, czy pozycja menu Wylogowanie działa. Sprawdź, czy
  znika po wylogowaniu.

*Przetłumaczone przez openai.com*