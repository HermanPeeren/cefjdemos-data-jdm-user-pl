<!--
{
    "source": "https://docs.joomla.org/J4.x:User_Password_Reset",
    "title": "Resetowanie has\u0142a u\u017cytkownika",
    "description": " ",
    "author": ""
}
-->

## Resetowanie przez użytkownika

Jeśli użytkownicy mają możliwość logowania się do witryny, a użytkownik nie
pamięta nazwy użytkownika ani hasła, najlepiej wymagać od niego samodzielnego
zresetowania danych uwierzytelniających za pomocą łączy w formularzu logowania:

![moduł logowania użytkownika witryny](../../../pl/images/users/user-password-reset/01-user-site-login-module.png)

W każdym przypadku wybranie łącza prowadzi do formularza umożliwiającego
wprowadzenie adresu e-mail powiązanego z kontem:

![formularz resetowania zapomnianego hasła w witrynie](../../../pl/images/users/user-password-reset/02-user-forgot-password-reset.png)

Cały proces jest realizowany przez użytkownika i nie wymaga żadnej interwencji
administratora. Oto formularz weryfikacji utraconego hasła:

![formularz potwierdzenia zapomnianego hasła w witrynie](../../../pl/images/users/user-password-reset/03-user-forgot-password-confirm.png)

Na koniec użytkownik musi wprowadzić nowe hasło:

![formularz resetowania zapomnianego hasła w witrynie](../../../pl/images/users/user-password-reset/04-user-forgot-password-complete.png)

## Resetowanie przez administratora

Jeśli dostępne jest tylko logowanie administratora, resetowanie hasła użytkownika
musi zostać wykonane przez superużytkownika lub administratora. Jeśli jest to
jedyny superużytkownik, który nie zna danych logowania, zobacz osobny
artykuł dotyczący odzyskiwania hasła administratora. W przeciwnym razie:

- Wybierz **Użytkownicy → Zarządzaj** z menu administratora lub wybierz
  *Użytkownicy* w panelu witryny na pulpicie głównym.
- Znajdź użytkownika, który potrzebuje zresetowania hasła.
- Wybierz połączoną **Nazwę**, aby otworzyć formularz *Użytkownik: Edycja*.
- Wprowadź nowe hasło w polach Hasło i Powtórz hasło.
- Ustaw pole **Wymagaj resetowania hasła** na *Tak*.
- **Zapisz i zamknij**

![formularz edycji użytkownika przez administratora](../../../pl/images/users/user-password-reset/05-users-edit-user-john-doe.png)

Następnie należy wysłać użytkownikowi wiadomość e-mail zawierającą nowe
tymczasowe hasło w postaci zwykłego tekstu. Po zalogowaniu użytkownik będzie
mógł zobaczyć stronę główną witryny, ale każda próba przejścia do innej strony
spowoduje wyświetlenie formularza nowego hasła.

*Przetłumaczone przez openai.com*