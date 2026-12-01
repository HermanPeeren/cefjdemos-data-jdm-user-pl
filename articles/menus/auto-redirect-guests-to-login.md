<!--
{
    "source": "https://docs.joomla.org/Auto_redirect_guests_to_login",
    "title": "Automatyczne przekierowywanie go\u015bci do logowania",
    "description": " ",
    "author": ""
}
-->

## Oczekiwana funkcjonalność

Załóżmy, że masz kilka pozycji menu, które wymagają zalogowania użytkownika,
takich jak *Prześlij artykuł*. Chcesz, aby wszyscy użytkownicy mogli zobaczyć
ograniczoną pozycję menu, niezależnie od tego, czy są zalogowani. Oczekiwane
zachowanie jest następujące.

* Jeśli użytkownik jest zalogowany, przechodzi bezpośrednio do ograniczonej pozycji menu.
* Jeśli użytkownik nie jest zalogowany, wyświetlany jest formularz logowania, a po pomyślnym zalogowaniu użytkownik przechodzi do ograniczonej strony.
* Jeśli użytkownik nie jest zarejestrowany, ma możliwość zarejestrowania się lub przejścia do innej strony.

## Rozwiązanie

Oto jak można to zrobić w Joomla!.

1.  Utwórz nowe menu z listy **Menu**, nazwij je na przykład **Ukryte menu**.
2.  Dodaj pozycje menu, które będą dostępne wyłącznie dla zarejestrowanych użytkowników
    (na przykład *Prześlij artykuł*). Ustaw wymagane poziomy dostępu
    tych pozycji menu na **Zarejestrowani**.
3.  NIE twórz modułu dla *Ukrytego menu*. Nie będzie ono wyświetlane na żadnej stronie, więc moduł nie jest potrzebny.
4.  Utwórz swoje *właściwe* menu, nazwij je na przykład **Menu witryny**, oraz pozycję menu, która będzie wyświetlana wszystkim użytkownikom, na przykład *Prześlij artykuł*.
    - Pozycja menu będzie miała typ pozycji menu **Alias pozycji menu**, znajdujący się w sekcji **Odnośniki systemowe** typów pozycji menu.
    - Jej parametr *Pozycja menu* będzie wskazywał pozycję menu *Prześlij artykuł* w *Ukrytym menu**.
    - Poziom dostępu dla tej pozycji menu będzie ustawiony na **Publiczny**, ponieważ każdy musi mieć możliwość jej zobaczenia i użycia.
5.  Utwórz moduł dla *Menu witryny*, tak jak w przypadku każdego menu.
6.  Jeśli chcesz używać podmenu, upewnij się, że dodałeś pozycje podmenu do **Menu witryny**, a nie do **Ukrytego menu**.

Teraz, gdy gość (niezalogowany użytkownik) wybierze pozycję menu *Prześlij artykuł*,
zostanie przekierowany na stronę logowania. Jeśli logowanie powiedzie się pomyślnie,
użytkownik zostanie przekierowany na ograniczoną stronę **Prześlij artykuł**. Jeśli jest już zalogowany,
przekierowanie nastąpi natychmiast.

## Przykład

Dla następujących pozycji menu:

1.  Start
2.  Blog
3.  Wiki
4.  Katalog
5.  Ogłoszenia
6.  FAQ
7.  Sklep
8.  Kontakt

Wszystkie pozycje menu powinny być widoczne dla każdego w interfejsie witryny, ale
pozycje 3, 4, 5, 6 i 7 powinny być dostępne wyłącznie dla użytkowników **Zarejestrowanych**.

W tym przypadku pozycje menu od 3 do 7 znajdują się w *ukrytym* menu, a ich parametr
**Dostęp** jest ustawiony na **Zarejestrowani**. Pozycje od 3 do 7 mają pozycje menu typu
*Alias* w *właściwym* menu, a ich parametry **Dostęp** są ustawione na **Publiczny**.

*Przetłumaczone przez openai.com*