<!--
{
    "source": "https://docs.joomla.org/J4.x:Login_and_Logout_Redirects",
    "title": "Przekierowania logowania i wylogowywania",
    "description": " ",
    "author": ""
}
-->

## Ustawienia domyślne

Logowanie i wylogowywanie mają opcje wyboru strony, do której nastąpi
przekierowanie po pomyślnym zakończeniu operacji. Istnieją ustawienia
domyślne, ale mogą one nie być odpowiednie dla Twojej witryny. Na przykład
formularz logowania domyślnie prowadzi do profilu użytkownika. Staje się to
uciążliwe, jeśli nie ma dobrego powodu, aby przy każdym logowaniu wyświetlać
stronę profilu.

Ten artykuł opisuje opcje przekierowania dostępne po pomyślnym
zalogowaniu lub wylogowaniu.

## Moduł logowania

Domyślne zachowanie modułu logowania polega na pozostaniu na tej samej stronie
po zalogowaniu i wylogowaniu. Jedynym problemem związanym z tym zachowaniem jest
to, że użytkownik wylogowujący się ze strony z ograniczonym dostępem zostanie
ponownie poproszony o zalogowanie.
Jeśli jest to kłopotliwe, prostym rozwiązaniem jest wybranie strony głównej jako
strony przekierowania w polu Strona przekierowania po wylogowaniu w ustawieniach modułu.

![formularz menu wylogowania ograniczony do dostępu zarejestrowanych użytkowników](../../../pl/images/users/login-and-logout-redirects/01-login-redirects-login-form.png)

Wskazówka: Możesz użyć dwóch modułów logowania. Jeden z dostępem **Gość** i tytułem
**Logowanie**. Drugi z dostępem **Zarejestrowany** i tytułem **Wylogowanie**.

## Element menu logowania

Typ elementu menu logowania może być używany do logowania i wylogowywania. Jeśli jest
używany do obu celów, powinien mieć tytuł taki jak Logowanie/Wylogowanie. Jeśli uznasz
to za niezręczne, możesz użyć osobnych elementów menu do logowania i wylogowywania.

Typ elementu menu logowania pozwala wybrać Typ przekierowania po zalogowaniu: według
elementu menu lub według wewnętrznego adresu URL. Domyślnie wybrana jest opcja Element
menu, ale nie jest ustawiona, a logowanie prowadzi do profilu użytkownika. Możesz wybrać
element menu lub podać adres URL strony. Możesz na przykład utworzyć stronę Status
systemu z własnoręcznie przygotowanym komunikatem dnia.

![formularz menu wylogowania ograniczony do dostępu zarejestrowanych użytkowników](../../../pl/images/users/login-and-logout-redirects/02-login-redirects-login-menu-options.png)

Domyślne zachowanie po wylogowaniu polega na przekierowaniu do strony głównej witryny. Możesz
przekierować użytkownika gdzie indziej, na przykład do komunikatu Pożegnanie połączonego z elementem menu lub
wewnętrznym adresem URL.

## Element menu wylogowania

Element menu wylogowania jest prosty. Domyślnie po wylogowaniu użytkownik pozostaje na tej samej stronie.
Jeśli okaże się to niewygodne, wybierz stronę główną witryny.

![formularz menu wylogowania ograniczony do dostępu zarejestrowanych użytkowników](../../../pl/images/users/login-and-logout-redirects/03-login-redirects-logout-menu-options.png)

*Przetłumaczone przez openai.com*