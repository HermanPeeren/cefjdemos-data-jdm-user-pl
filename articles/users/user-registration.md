<!--
{
    "source": "https://docs.joomla.org/J4.x:User_Registration",
    "title": "Rejestracja u\u017cytkownik\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Zasady rejestracji

W witrynie Joomla zarejestrowani użytkownicy mogą się logować, aby wyświetlać treści
lub wykonywać działania na treściach, do których niezarejestrowani użytkownicy nie mają
dostępu. Logowanie do witryny i logowanie do panelu administracyjnego są traktowane
oddzielnie, chociaż istnieje ustawienie konfiguracji globalnej, które pozwala je połączyć.
W niektórych witrynach administrator tworzy niewielką liczbę użytkowników. Inne witryny
mają tak wielu użytkowników, że muszą oni samodzielnie rejestrować się i aktywować
swoje konta. Sposób rejestracji użytkowników w witrynie konfiguruje się w formularzu
*Użytkownicy: Opcje*.

## Zezwalanie na samodzielną rejestrację

Samodzielna rejestracja użytkowników jest domyślnie niedozwolona. Każdy nowy
użytkownik musi zostać utworzony przez menedżera lub administratora. Samodzielną rejestrację
można zezwolić, wprowadzając kilka prostych zmian w formularzu *Użytkownicy: Opcje*.

- Wybierz **Użytkownicy → Zarządzaj** z menu administratora.
- Wybierz przycisk *Opcje* na pasku narzędzi.
- Ustaw **Zezwalaj na rejestrację użytkowników** na **Tak**.
- **Grupa rejestracji nowych użytkowników** powinna mieć wartość **- Zarejestrowani -**,
  chyba że istnieje dobry powód, aby wybrać inną wartość.
- **Aktywacja konta nowego użytkownika** powinna mieć wartość **Samodzielna** lub
  **Administrator**.
  - Samodzielna: użytkownik otrzyma wiadomość e-mail z odnośnikiem aktywacyjnym. Konto
    zostanie aktywowane po kliknięciu przez użytkownika odnośnika aktywacyjnego.
  - Administrator: użytkownik otrzyma wiadomość e-mail z odnośnikiem aktywacyjnym.
    Po kliknięciu tego odnośnika administrator witryny zostanie powiadomiony pocztą
    elektroniczną. Następnie administrator witryny musi aktywować konto użytkownika.

![Karta opcji konfiguracji użytkowników](../../../pl/images/users/user-registration/01-users-configuration-user-options.png)

- **Zapisz i zamknij**
- Dodaj moduł *Logowanie*. Lub
- Dodaj pozycję menu *Użytkownicy: Formularz logowania* oraz pozycję menu *Użytkownicy: Wylogowanie*.

## Zabranianie samodzielnej rejestracji

- Ustaw **Zezwalaj na rejestrację użytkowników** na **Nie**.

## Dodawanie nowego użytkownika

Jeśli samodzielna rejestracja jest niedozwolona, każdy nowy użytkownik musi zostać
utworzony przez administratora. Postępuj w następujący sposób:

- Wybierz ikonę **Użytkownicy +** w panelu Witryna na pulpicie strony głównej. Lub
- Wybierz **Użytkownicy **→** Zarządzaj +** z menu administratora.
- Wypełnij formularz **Szczegóły nowego użytkownika**. Większość pól ma
  odpowiednie wartości domyślne.

![Strona wprowadzania danych nowego użytkownika](../../../pl/images/users/user-registration/02-users-new-user.png)

- Wybierz kartę **Przypisane grupy użytkowników** i zaznacz pole przy
  żądanej grupie użytkowników. Grupa Zarejestrowani jest zaznaczona domyślnie.
- **Zapisz i zamknij**.
- Na liście użytkowników sprawdź, czy konto nowego użytkownika jest włączone (zielony
  znacznik wyboru w kolumnach Włączone).

## Blokowanie użytkownika

Najlepszym sposobem postępowania z problematycznym użytkownikiem jest wyłączenie
konta użytkownika zamiast jego usuwania. Środek ten może służyć do zawieszenia użytkownika
i można go cofnąć, jeśli użytkownik obieca poprawę. Usunięcie konta zerwałoby wszelkie
powiązania z treściami utworzonymi przez użytkownika, takimi jak autorstwo artykułów,
i mogłoby umożliwić użytkownikowi ponowną rejestrację przy użyciu tego samego adresu e-mail.

Aby zablokować użytkownika:

- Wybierz **Użytkownicy → Zarządzaj** z menu administratora.
- Znajdź użytkownika na liście *Użytkownicy*. W razie potrzeby użyj filtra tekstowego.
- Wybierz ikonę Włączone, wyświetlaną jako zielony znacznik wyboru obok nazwy użytkownika.
  Po umieszczeniu wskaźnika myszy pojawi się etykieta **Zablokuj**.

![Strona wprowadzania danych nowego użytkownika](../../../pl/images/users/user-registration/03-users-hover-block.png)

- Wybierz ikonę *Włączone*. Strona zostanie ponownie załadowana, a ikona Włączone
  będzie wyświetlana jako szary krzyżyk.

## Odblokowywanie użytkownika

Prosto:

- Przełącz ikonę *Włączone* z powrotem na zielony znacznik wyboru.

*Przetłumaczone przez openai.com*