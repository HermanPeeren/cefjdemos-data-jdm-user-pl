<!--
{
    "source": "https://docs.joomla.org/How_do_you_recover_or_reset_your_admin_password%3F",
    "title": "Odzyskiwanie has\u0142a administratora",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Zwykle superużytkownik może dodawać, edytować i usuwać użytkowników oraz hasła
z listy użytkowników. W niektórych sytuacjach może to nie być możliwe. Na
przykład osoba, która znała hasło superużytkownika, nie jest już dostępna.
Możliwe też, że superużytkownik zapomniał używanego hasła.

W takich przypadkach dostępne są dwie metody umożliwiające administratorowi
witryny zalogowanie się jako superużytkownik.

## Metoda 1: Edycja pliku configuration.php

Jeśli masz dostęp do pliku `configuration.php` instalacji Joomla
na serwerze, możesz zresetować hasło superużytkownika lub utworzyć nowego
superużytkownika, jeśli możesz zalogować się jako menedżer lub administrator.

Musisz otworzyć plik `configuration.php` w edytorze tekstu. Najpierw zmień
jego uprawnienia na 644. Narzędzia do zarządzania witryną, takie jak cPanel
lub Plesk (istnieją także inne), zwykle umożliwiają wykonanie tej czynności
online. Jeśli nie, może być konieczne pobranie pliku za pomocą FTP, zmiana go
lokalnie i ponowne przesłanie.

Dodaj ten wiersz na końcu pliku, ale przed zamykającym nawiasem klamrowym:
```
    public $root_user='myname';
```

gdzie **myname** to nazwa użytkownika z dostępem do grupy *Menedżer* lub
*Administrator*, którego hasło znasz. Nazwa użytkownika należąca do grup
*Autor*, *Redaktor* lub *Wydawca* nie zadziała, ponieważ te grupy nie mają
dostępu do zaplecza.

Ten użytkownik będzie teraz tymczasowym superużytkownikiem.

Zaloguj się do zaplecza i zmień hasło superużytkownika, którego hasła nie
znasz, lub utwórz nowe konto superużytkownika. Jeśli utworzysz nowego
użytkownika, w zależności od sytuacji możesz zablokować lub usunąć starego
użytkownika.

Po zakończeniu pamiętaj, aby użyć odnośnika *Wybierz tutaj, aby spróbować
wykonać to automatycznie*, który pojawi się w polu alertu, w celu usunięcia
wiersza dodanego do pliku configuration.php. Jeśli użycie odnośnika nie
powiodło się, wróć i usuń dodany wiersz z pliku
configuration.php za pomocą edytora tekstu.

Jeśli nie masz żadnych użytkowników, którzy znają swoje hasła, może być
konieczne wprowadzenie zmiany w bazie danych.

## Metoda 2: Edycja bazy danych

Jeśli powyższe metody nie zadziałały, masz jeszcze dwie możliwości, z których
obie wymagają bezpośredniej pracy z bazą danych MySQL.

### Zmiana hasła w bazie danych

Najprostszą opcją jest zmiana hasła superużytkownika w bazie danych na znaną
wartość. Wymaga to dostępu do bazy danych MySQL za pomocą phpMyAdmin lub
innego klienta. Poniższe instrukcje pokazują, jak zmienić hasło na słowo
**secret**.

Ta metoda zadziała tylko wtedy, gdy wybrany użytkownik należy do grup
*Menedżer* lub *Administrator*.

**Pamiętaj, aby zmienić hasło superużytkownika po odzyskaniu dostępu!**

1.  Otwórz phpMyAdmin i wybierz bazę danych witryny Joomla!. Spowoduje to
    wyświetlenie tabel bazy danych po lewej stronie ekranu.
2.  Znajdź i wybierz tabelę *#__users*, gdzie *#_* to prefiks tabel dla
    Twojej witryny.
3.  W widoku *Przeglądaj* znajdź użytkownika, którego hasło chcesz zmienić,
    i wybierz ikonę edycji dla tego wiersza.
    - jeśli lista jest długa, wybierz przycisk SQL u góry i użyj tego zapytania:<br>
    `SELECT * FROM `xxxxx_users` WHERE `username` = 'username'`<br>
    gdzie należy zastąpić `xxxxx` prefiksem bazy danych, a w miejscu
    `username` podać nazwę użytkownika, którego szukasz.
4.  W formularzu edycji zmień hasło na<br>
    `d2064d358136996bd22421584a7cb33e:trd7TvKHx6dMeoMmBVxYmg0vuXEA4199`<br>
    i wybierz przycisk *Wykonaj* u dołu formularza. phpMyAdmin powinien
    wyświetlić komunikat *Affected rows: 1*. W tym momencie hasłem powinno
    być **secret**.
5.  Zaloguj się przy użyciu tego użytkownika i hasła, a następnie zmień hasło
    tego użytkownika na bezpieczną wartość. Sprawdź wszystkich użytkowników,
    aby upewnić się, że są uprawnieni. Jeśli witryna została zaatakowana,
    możesz rozważyć zmianę wszystkich haseł w witrynie.

### Dodawanie nowego superużytkownika

Jeśli zmiana hasła nie działa lub nie masz pewności, który użytkownik jest
członkiem grupy superużytkowników, możesz użyć tej metody, aby utworzyć
nowego superużytkownika.
1.  Otwórz phpMyAdmin i wybierz bazę danych witryny Joomla!.
2.  Wybierz przycisk *SQL* na pasku narzędzi, aby uruchomić zapytanie SQL na
    wybranej bazie danych. Spowoduje to wyświetlenie pola o nazwie „Uruchom
    zapytanie/zapytania SQL w bazie danych xxxxx”.
3.  Usuń cały tekst z tego pola i skopiuj do niego następujące zapytanie.
    Pamiętaj, aby zastąpić `xxxxx` własnym prefiksem bazy danych.
    ```
    INSERT INTO `xxxxx_users`
       (`name`, `username`, `password`, `params`, `registerDate`, `lastvisitDate`, `lastResetTime`)
    VALUES ('Administrator2', 'admin2',
        'd2064d358136996bd22421584a7cb33e:trd7TvKHx6dMeoMmBVxYmg0vuXEA4199', '', NOW(), NOW(), NOW());
    INSERT INTO `xxxxx_user_usergroup_map` (`user_id`,`group_id`)
    VALUES (LAST_INSERT_ID(),'8');
    ```

    Wybierz przycisk *Wykonaj*, aby uruchomić zapytanie i dodać nowego
    superużytkownika do tabeli.

W tym momencie powinno być możliwe zalogowanie się do zaplecza Joomla!
za pomocą nazwy użytkownika *admin2* i hasła *secret*.

Po zalogowaniu przejdź do listy użytkowników, zmień hasło na nową, bezpieczną
wartość i dodaj do konta prawidłowy adres e-mail.

Jeśli istnieje możliwość, że witryna została *zaatakowana*, koniecznie
sprawdź, czy wszyscy użytkownicy są uprawnieni, zwłaszcza członkowie grupy
superużytkowników.

## Alternatywne hasła tymczasowe

**Ostrzeżenie:** Wartości haseł przedstawione na tej stronie są powszechnie znane
i służą wyłącznie do odzyskiwania dostępu. Aby uniknąć włamania, pamiętaj o zmianie
hasła tymczasowego na bezpieczną wartość po zalogowaniu.

    password = "this is the MD5 and salted hashed password"
    ------------------------------------------------------
    admin  = 433903e0a9d6a712e00251e44d29bf87:UJ0b9J5fufL3FKfCc0TLsYJBh2PFULvT
    secret = d2064d358136996bd22421584a7cb33e:trd7TvKHx6dMeoMmBVxYmg0vuXEA4199
    OU812  = 5e3128b27a2c1f8eb53689f511c4ca9e:J584KAEv9d8VKwRGhb8ve7GdKoG7isMm

*Przetłumaczone przez openai.com*