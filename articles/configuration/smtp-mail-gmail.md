<!--
{
    "source": "https://docs.joomla.org/How_to_debug_SMTP_mail_in_Joomla_4",
    "title": "Poczta SMTP i Gmail",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Na stronie konfiguracji globalnej, w panelu Serwer, znajduje się opcja wyboru
agenta dostarczania poczty. Domyślne ustawienie to *PHP Mail*. Jeśli to nie
działa, może zostać zalecone użycie SMTP. Mechanizm ten działa tak samo jak
aplikacja pocztowa. Należy poprawnie skonfigurować kilka ustawień. W skrócie:

Przejdź do **Konfiguracja globalna** i wybierz kartę **Serwer**. Znajdź panel
*Poczta* w pobliżu dolnej części formularza.

- **Mailer** ustaw na SMTP. Pojawi się kilka dodatkowych pól
- **Host SMTP** Domyślnie jest to localhost, ale najprawdopodobniej nie będzie
  działać. Należy ustawić hosta obsługującego pocztę wychodzącą, na przykład
  konto Gmail.
- **Port SMTP** Wartość domyślna to 25. Sprawdź, czy jest to wartość oczekiwana przez hosta SMTP.
- **Bezpieczeństwo SMTP** Wartość domyślna to *Brak*, ale prawdopodobnie potrzebujesz STARTTLS.
- **Uwierzytelnianie SMTP** Może nie być wymagane, jeśli korzystasz z sieci
  domowej, która nie wymaga uwierzytelniania poczty wychodzącej. W przeciwnym razie:
- **Nazwa użytkownika SMTP** i **Hasło SMTP** wprowadź dane używane do uzyskiwania dostępu
  do konta pocztowego przez internet.
- Wybierz przycisk **Wyślij wiadomość testową**.

## Korzystanie z Gmaila

Jeśli masz działające konto Gmail, możesz używać Gmaila jako serwera pocztowego,
ustawiając go w konfiguracji globalnej.

Na karcie serwera ustaw następujące wartości:

- Mailer: SMTP
- Host SMTP: smtp.gmail.com
- Port SMTP 465
- Bezpieczeństwo SMTP: SSL/TLS
- Uwierzytelnianie SMTP: Tak
- Ustaw kolejne dwa wiersze, podając swoje dane. Musisz użyć hasła
  aplikacji (ASP), opisanego poniżej.
- Nazwa użytkownika SMTP: nazwa użytkownika Gmail
- Hasło SMTP: hasło aplikacji (ASP) wygenerowane przez Ciebie,
  opisane poniżej.

Działają również następujące kombinacje:

- Port SMTP 587
- Bezpieczeństwo SMTP: STARTTLS
- Port SMTP 25
- Bezpieczeństwo SMTP: STARTTLS

Moduł SSL nie musi być włączony w Apache.

Rozszerzenie OpenSSL musi być włączone w PHP. Szczegóły można znaleźć na
[stronie instalacji php.net](https://www.php.net/manual/en/openssl.installation.php).

Jeśli korzystasz z WAMP w systemie Windows, moduł openssl nie jest domyślnie
włączony i trzeba go włączyć. W tym celu:

1.  Otwórz plik php.ini i usuń komentarz z wiersza `extension=php_openssl.dll`,
    usuwając średnik ; z początku wiersza.
2.  Zapisz plik php.ini i uruchom ponownie usługę Apache.

Pamiętaj, że jeśli korzystasz z weryfikacji dwuetapowej w Gmailu, musisz dodać nowe
hasło w sekcji Ustawienia - Konta - Zmień ustawienia kont - Inne
ustawienia konta Google - Bezpieczeństwo - Weryfikacja dwuetapowa - Zarządzaj
hasłami aplikacji.

Gdy nowe hasło aplikacji (ASP) jest wyświetlane w grupach po cztery znaki
oddzielonych spacjami, upewnij się, że **NIE wprowadzasz spacji** do hasła SMTP
w ustawieniach serwera pocztowego w Joomla.

- Hasła aplikacji (ASP): Zobacz stronę pomocy Google zatytułowaną
  [Logowanie za pomocą haseł aplikacji](https://support.google.com/accounts/answer/185833).
- Weryfikacja dwuetapowa: Zobacz stronę pomocy Google zatytułowaną
  [Włączanie weryfikacji dwuetapowej](https://support.google.com/accounts/answer/185839).

## Debugowanie

Jeśli wiadomość nie jest wysyłana lub nigdy nie dociera:

- Wybierz **Wtyczki** z **Kokpitu głównego → panelu Witryna**.
- Znajdź i włącz wtyczkę **System - Debugowanie**, a następnie ją skonfiguruj:
- Ustaw **Dozwolone grupy** na *Super użytkownicy*, aby ograniczyć dane debugowania
  do własnej sesji logowania zarówno na zapleczu, jak i we frontendzie. Jeśli nie chcesz
  logować się we frontendzie jako superużytkownik, utwórz unikatową grupę użytkowników na potrzeby
  testów i wybierz tę grupę użytkowników z listy dozwolonych grup użytkowników.
- **Zapisz i zamknij**

- Wybierz **Konfiguracja globalna** z **Kokpitu głównego → panelu Witryna**.
- Na karcie *System* ustaw opcję **Debugowanie systemu** na *Tak*.
- Na karcie *Serwer* ustaw **Raportowanie błędów** na *Maksymalne*.
- Na karcie *Rejestrowanie* zanotuj zawartość pola *Ścieżka do folderu dzienników*,
  zwykle *\[coś\]/administrator/logs*.
- Ustaw opcję **Rejestruj prawie wszystko** na *Tak*.
- W panelu *Rejestrowanie niestandardowe* ustaw wartość pola *Kategorie dzienników* na *mail*
  (bez cudzysłowów).
- Kliknij **Zapisz**, aby zapisać ustawienia debugowania.
- Na karcie **Serwer** wybierz przycisk *Wyślij wiadomość testową* u dołu
  strony.

Jeśli podczas testowania wystąpią problemy w kodzie, powinien zostać wyświetlony
*ślad stosu*, który pomoże Tobie lub innym zdiagnozować problem. Sprawdź także, czy w folderze
dzienników znajduje się plik o nazwie takiej jak *administrator/logs/everything.php*, i otwórz go
w edytorze tekstu. Może pomóc sprawdzenie, co zostało zarejestrowane podczas wysyłania wiadomości.

*Przetłumaczone przez openai.com*