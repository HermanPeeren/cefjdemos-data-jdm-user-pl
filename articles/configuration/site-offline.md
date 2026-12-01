<!--
{
    "source": "https://docs.joomla.org/J4.x:Site_Offline",
    "title": "Witryna offline",
    "description": " ",
    "author": ""
}
-->

## Tylko użytkownicy witryny

Czasami może być konieczne tymczasowe wyłączenie witryny Joomla! dla odwiedzających. Służy do tego proste ustawienie konfiguracyjne **Witryna offline**, które w razie potrzeby można zmienić z **Nie** na **Tak**. Po ustawieniu wartości *Tak* wszyscy odwiedzający witrynę zobaczą stronę z komunikatem o trybie offline i formularzem logowania. Domyślny formularz trybu offline można dostosować za pomocą obrazu:

![Ekran witryny offline](../../../pl/images/configuration/site-offline/01-site-offline.png)

Przełącznik Witryna offline nie dotyczy interfejsu administratora, a użytkownicy, którzy mogą logować się na zapleczu, nadal mogą logować się do części frontowej. Logowanie do części frontowej jest zabronione tylko użytkownikom z grup Registered, Author, Editor i Publisher.

## Włączanie i wyłączanie trybu offline

- Z menu administratora wybierz **Pulpit główny → Konfiguracja globalna**.
- Na karcie **Witryna** ustaw przełącznik **Witryna offline** na **Tak**.
- Następnie możesz wybrać jedną z opcji:
  - **Użyj niestandardowego komunikatu**, czyli tekstu znajdującego się w polu Komunikat niestandardowy. Lub...
  - **Domyślny komunikat języka witryny**, czyli **Ta witryna jest niedostępna z powodu konserwacji. Spróbuj ponownie później.** w języku angielskim lub jego odpowiednik w wybranym języku witryny. Ta opcja umożliwia również wybranie obrazu. Lub...
  - **Ukryj**, aby nie wyświetlać żadnego komunikatu.
- Z paska narzędzi wybierz **Zapisz i zamknij**.
- Wykonaj wymagane prace konserwacyjne.
- Wróć do formularza Konfiguracja globalna.
- Ustaw przełącznik Witryna offline na **Nie**.
- Z paska narzędzi wybierz **Zapisz i zamknij**.

## Wszyscy użytkownicy

Dostęp do witryny można ograniczyć, zabezpieczając katalog Joomla hasłem. Dostęp do witryny będą mieć tylko użytkownicy znający nazwę użytkownika i hasło dostępu do katalogu. Można utworzyć więcej niż jednego takiego użytkownika. W panelu sterowania hostingiem cPanel:

- Zaloguj się na swoje konto cPanel.
- W sekcji Files wybierz **Directory Privacy**.
- Jeśli katalog główny witryny znajduje się w podkatalogu public_html
  - wybierz katalog public_html
- Wybierz przycisk Edit dla katalogu zawierającego witrynę
  (public_html, jeśli witryna znajduje się w katalogu głównym witryny).
- Zaznacz pole wyboru **Password protect this directory.**
- Wprowadź nazwę chronionego katalogu: domyślna nazwa może być wystarczająca.
- Wybierz przycisk **Save**.
- Wyświetli się strona z komunikatem Success i odnośnikiem Go Back — wybierz go.
- Utwórz użytkownika mającego dostęp do chronionego katalogu.
- Wprowadź nazwę użytkownika.
- Wprowadź hasło i powtórz je (zapamiętaj je lub zapisz).
- Wybierz **Save**.

Teraz sprawdź, czy katalog wymaga hasła dostępu przez internet. Po odwiedzeniu witryny zostanie wyświetlony monit o podanie nazwy użytkownika i hasła dostępu do katalogu. Mogą one być zupełnie inne niż nazwa użytkownika i hasło Joomla.

Aby usunąć ochronę katalogu hasłem:

- Zaloguj się na swoje konto cPanel.
- W sekcji Files wybierz **Directory Privacy**.
- Jeśli katalog główny witryny znajduje się w podkatalogu public_html
  - wybierz katalog public_html
- Wybierz przycisk **Edit** dla katalogu zawierającego witrynę
  (public_html, jeśli witryna znajduje się w katalogu głównym witryny). Teraz zostanie wyświetlony symbol kłódki i wartość Yes w nagłówku Private.
- **Usuń zaznaczenie** pola wyboru **Password protect this directory.**
- Wybierz przycisk **Save**.

Aby sprawdzić, czy ochrona hasłem została usunięta, użyj innej przeglądarki do uzyskania dostępu do witryny lub zamknij i ponownie otwórz używaną przeglądarkę, a następnie ponownie przejdź do witryny.

*Przetłumaczone przez openai.com*

