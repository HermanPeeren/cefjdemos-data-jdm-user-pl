<!--
{
    "source": "https://docs.joomla.org/J5.x:Managing_Mail_Template_Layout",
    "title": "Szablony wiadomo\u015bci e-mail",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Szablony wiadomości e-mail służą do wysyłania systemowych wiadomości e-mail w **postaci zwykłego tekstu** lub **HTML**, albo w obu formatach, wybranych w formularzu *Szablony wiadomości e-mail: Opcje*. Jeśli wybrano tylko jedną metodę, alternatywa nie będzie dostępna w formularzu edycji wiadomości.

Poniższy zrzut ekranu przedstawia wybór spośród 26 standardowych szablonów wiadomości e-mail. Lista jest dostępna po wybraniu opcji **System -> Szablony wiadomości e-mail** w menu administratora,

![lista szablonów wiadomości e-mail](../../../pl/images/templates/mail-templates/01-mail-templates-list.png)

Wiadomości e-mail można dostosować, zmieniając układ, wygląd i treść, aby odpowiadały potrzebom witryny. Możesz na przykład użyć logo witryny i schematu kolorów w wiadomościach e-mail wysyłanych do klientów. Dostosowywanie wiadomości e-mail wysyłanych do administratorów jest mniej istotne.

Istnieją dwie metody dostosowywania: za pomocą opcji *Szablony wiadomości e-mail: Opcje* dla wszystkich szablonów wiadomości e-mail oraz za pomocą *Ustawień wiadomości e-mail dla poszczególnych szablonów*.

## Szablony wiadomości e-mail: Opcje

Wybierz przycisk **Opcje** na pasku narzędzi listy *Szablony wiadomości e-mail*, aby uzyskać dostęp do ogólnych ustawień szablonów wiadomości e-mail. Wybierz przycisk *Przełącz pomoc kontekstową*, aby sprawdzić, czy któreś z pól formularza zawiera dodatkową pomoc.

![opcje szablonów wiadomości e-mail](../../../pl/images/templates/mail-templates/02-mail-templates-options.png)

### Format wiadomości e-mail

Pamiętaj, że odbiorca może ustawić klienta poczty tak, aby używał prostego kodu HTML lub zwykłego tekstu w celu uniknięcia pobierania obrazów. Dlatego najlepiej ustawić *Format wiadomości e-mail* na *Zwykły tekst* lub *Oba*.

### Ustawienia wiadomości e-mail dla poszczególnych szablonów

Jeśli ustawiono **Tak**, formularze edycji poszczególnych szablonów wiadomości e-mail będą zawierały dodatkową kartę *Opcje*, która umożliwia zmianę ustawień wiadomości e-mail dla danego szablonu oraz opcjonalne wysyłanie kopii (UDW) na określony adres e-mail, pod warunkiem że znajdujące się tutaj pole **Wyślij kopię** również ustawiono na **Włączone**.

## Formularz edycji szablonu

Na liście szablonów wiadomości e-mail możesz wybrać dowolny szablon do edycji. Odnośnik Tytuł prowadzi do formularza edycji domyślnego szablonu w języku angielskim. Każda flaga jest odnośnikiem do tego samego szablonu w danym języku.

### Karta Wiadomość e-mail

![formularz edycji szablonu wiadomości e-mail](../../../pl/images/templates/mail-templates/03-mail-template-edit.png)

Zawartość pól Temat i Treść jest początkowo przechowywana w ciągach językowych. Ułatwia to *Przywrócenie domyślnego tematu* lub *Treści*. Jednak po edycji konkretnego szablonu wiadomości e-mail jego pola Temat i Treść są przechowywane w tabeli `#__mail_templates`.

Elementy w nawiasach klamrowych to znaczniki zastępcze, które są zastępowane rzeczywistymi wartościami podczas wysyłania wiadomości e-mail. W powyższym przykładzie `{SITENAME}` oznacza nazwę wybraną dla witryny. `{Method}` oznacza wybraną metodę transportu poczty: `PHP Mail`, `Sendmail` lub `SMTP`.

Dostępne znaczniki zastępcze różnią się w zależności od wiadomości e-mail. Możesz dodać własne znaczniki zastępcze, ale wymaga to niestandardowego dodatku, opisanego w [artykule w magazynie](https://magazine.joomla.org/all-issues/february-2025/joomla-5-email-templates-how-to-add-variables-via-plugin) z lutego 2025 roku.

### Karta Opcje

Ta karta jest dostępna tylko wtedy, gdy w *Szablony wiadomości e-mail: Opcje* ustawiono *Ustawienia wiadomości e-mail dla poszczególnych szablonów* na *Tak*. Poniższa ilustracja przedstawia zrzut ekranu z ustawieniem *Ustawienia wiadomości e-mail* na *Nie*. Po ustawieniu na *Tak* pojawi się więcej pól formularza, które zastąpią opcje wiadomości e-mail ustawione w konfiguracji globalnej, na karcie Serwer.

![formularz edycji szablonu wiadomości e-mail](../../../pl/images/templates/mail-templates/04-mail-template-edit-options.png)

Jeśli chcesz wysłać ukrytą kopię wychodzącej wiadomości e-mail na określony adres e-mail, możesz wprowadzić go w polu *Wyślij kopię na adres e-mail*.

## Nadpisywanie szablonów wiadomości e-mail

Aby utworzyć nadpisanie szablonu wiadomości e-mail w szablonie niestandardowym:

1. Przejdź do System -> Szablony witryny -> Otwórz swój szablon (np. Cassiopeia).
2. Na karcie Utwórz nadpisania wybierz joomla -> mail.
3. Joomla skopiuje plik `mailtemplate.php` do katalogu `/html/layouts/joomla/mail/` Twojego szablonu, gdzie możesz go odpowiednio zmodyfikować.

Po utworzeniu nadpisania możesz dostosować układ i style wiadomości e-mail bez wpływu na szablon bazowy.

## Lista szablonów wiadomości e-mail

| Tytuł | Rozszerzenie | Opis |
|-------|-----------|-------------|
| Dziennik działań użytkowników: wiadomość e-mail z powiadomieniem | Dziennik działań użytkowników | Wiadomość e-mail wysyłana administratorom o nowych wpisach w dzienniku działań użytkowników. |
| Konfiguracja globalna: wiadomość testowa | Konfiguracja | Wysyłana po kliknięciu przycisku „Wyślij wiadomość testową” w konfiguracji globalnej. Jest wysyłana na adres nadawcy określony w ustawieniach poczty. |
| Kontakty: wiadomość z formularza kontaktowego | Kontakty | Wiadomość e-mail z „Formularza kontaktowego”. |
| Kontakty: kopia wiadomości z formularza kontaktowego | Kontakty | Wysyłana osobie przesyłającej wiadomość z formularzem kontaktowym, jeśli opcja „Wyślij kopię do osoby przesyłającej” jest włączona i zaznaczona. |
| Wiadomości: nowa wiadomość | Wiadomości | Wiadomość e-mail zawierająca wiadomość utworzoną w komponencie wiadomości. |
| Prywatność: żądanie eksportu danych (administrator) | Prywatność | Wiadomość e-mail informująca użytkownika, że administrator utworzył żądanie eksportu danych z tej witryny. |
| Prywatność: żądanie usunięcia danych (administrator) | Prywatność | Wiadomość e-mail informująca użytkownika, że administrator utworzył żądanie usunięcia danych z tej witryny. |
| Prywatność: żądanie eksportu danych | Prywatność | Wiadomość e-mail służąca do potwierdzenia, że dane użytkownika powinny zostać wyeksportowane z witryny. |
| Prywatność: żądanie usunięcia danych | Prywatność | Wiadomość e-mail służąca do potwierdzenia, że dane użytkownika powinny zostać usunięte z witryny. |
| Prywatność: eksport danych użytkownika | Prywatność | Wiadomość e-mail z eksportem danych użytkownika. |
| Użytkownicy: wiadomość e-mail do wielu użytkowników | Użytkownicy | Wiadomość e-mail „Wiadomość e-mail do wielu użytkowników”. |
| Użytkownicy: resetowanie hasła | Użytkownicy | Wysyłana użytkownikowi za pomocą odnośnika „Nie pamiętasz hasła?”, np. w formularzu logowania. |
| Użytkownicy: powiadomienie administratora o nowym koncie | Użytkownicy | Powiadomienie dla administratora o utworzeniu nowego, aktywowanego konta. |
| Użytkownicy: prośba do administratora o weryfikację nowego konta | Użytkownicy | Powiadomienie dla administratorów z prośbą o zweryfikowanie nowego, zweryfikowanego konta. |
| Użytkownicy: konto aktywowane przez administratora | Użytkownicy | Powiadomienie wysyłane użytkownikowi o aktywowaniu nowego konta przez administratora. |
| Użytkownicy: nowe konto z aktywacją przez administratora | Użytkownicy | Powiadomienie o nowym koncie dla użytkownika, które będzie musiało zostać aktywowane przez administratora. |
| Użytkownicy: nowe konto z aktywacją przez administratora (z hasłem) | Użytkownicy | Powiadomienie o nowym koncie dla użytkownika, które będzie musiało zostać aktywowane przez administratora. Wiadomość zawiera hasło w postaci jawnej. |
| Użytkownicy: nowe konto bez aktywacji | Użytkownicy | Powiadomienie o nowym koncie dla użytkownika. Konto jest już aktywowane. |
| Użytkownicy: nowe konto bez aktywacji (z hasłem) | Użytkownicy | Powiadomienie o nowym koncie dla użytkownika. Konto jest już aktywowane. Wiadomość zawiera hasło w postaci jawnej. |
| Użytkownicy: nowe konto z samodzielną aktywacją | Użytkownicy | Powiadomienie o nowym koncie dla użytkownika, który będzie musiał je samodzielnie aktywować. |
| Użytkownicy: nowe konto z samodzielną aktywacją (z hasłem) | Użytkownicy | Powiadomienie o nowym koncie dla użytkownika, który będzie musiał je samodzielnie aktywować. Wiadomość zawiera hasło w postaci jawnej. |
| Użytkownicy: przypomnienie nazwy użytkownika | Użytkownicy | Wysyłana użytkownikowi za pomocą odnośnika „Nie pamiętasz nazwy użytkownika?”, np. w formularzu logowania. |
| Kod wysłany e-mailem | Uwierzytelnianie wieloskładnikowe — kod uwierzytelniania e-mailem | Wysyłana użytkownikom ze strony uwierzytelniania wieloskładnikowego podczas korzystania z opcji „Kod uwierzytelniania e-mailem”. |
| Zadanie — zgoda na prywatność: odnowienie zgody | Zadanie — zgody na prywatność | Przypomnienie o odnowieniu zgody na prywatność dla tej witryny. |
| Joomla: powiadomienie o aktualizacji | Zadanie — powiadomienie o aktualizacji Joomla! | Wysyłana administratorom witryny, gdy wtyczka zadania „Powiadomienie o aktualizacji Joomla!” wykryje aktualizację. |
| Użytkownicy: nowy użytkownik | Użytkownik — Joomla! | Wysyłana nowemu użytkownikowi po utworzeniu konta na zapleczu. |

*Przetłumaczone przez openai.com*


