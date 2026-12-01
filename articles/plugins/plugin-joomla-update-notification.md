<!--
{
    "source": "https://docs.joomla.org/J3.x:Plugin_Joomla_Update_Notification",
    "title": "Powiadomienie o aktualizacjach Joomla!",
    "description": " ",
    "author": ""
}
-->

## Ikona i zadanie

Istnieją dwie wtyczki o podobnych nazwach:

* **Szybka ikona — powiadomienie o aktualizacjach Joomla!**
* **Zadanie — powiadomienie o aktualizacjach Joomla!**

Pierwsza sprawdza dostępność aktualizacji Joomla! i powiadamia o nich podczas
odwiedzania strony głównej pulpitu nawigacyjnego.  Ma jeden parametr: grupę tej
wtyczki (ta wartość jest porównywana z wartością grupy używaną w modułach
szybkich ikon do wstawiania ikon).

Druga okresowo sprawdza dostępność nowych wersji Joomla!. Gdy taka wersja
zostanie znaleziona, uruchamia zadanie wysyłające wiadomość e-mail z
przypomnieniem o aktualizacji superużytkownikom. Wiadomość e-mail można
dostosować za pomocą opcji *System → Szablony wiadomości*.

Wiadomości e-mail wysyłane przez wtyczki systemowe powiadomień o aktualizacjach
Joomla! mają pomagać w utrzymywaniu oprogramowania w aktualnej wersji, co
zwiększa bezpieczeństwo witryny. Aktualizacje należy instalować jak najszybciej
po ich wydaniu.

## Stan wtyczki

Obie oddzielne wtyczki mogą być włączone lub wyłączone.

- Gdy **Szybka ikona ... jest wyłączona**, ikona *Sprawdzanie Joomla ...* na
  stronie głównej pulpitu nawigacyjnego pozostaje nieaktywna, choć można ją
  wybrać, aby przejść do strony aktualizacji Joomla.
- Gdy **Zadanie ... jest wyłączone:** zadanie wysyłające wiadomość e-mail nie
  zostanie uruchomione.

## Parametry zadania

W menu administratora przejdź do **System / Zaplanowane zadania** i wybierz
element **Powiadomienie o aktualizacji** z listy *Zaplanowane zadania*. Znajduje
się tam kilka kart parametrów i informacji, które można wyświetlić i w razie
potrzeby zmienić.

### Częstotliwość wiadomości e-mail z powiadomieniami

Częstotliwość wykonywania zadania jest domyślnie ustawiona na 24 godziny. Oznacza
to, że witryna Joomla będzie sprawdzać dostępność aktualizacji rdzenia oraz
wszystkich zainstalowanych rozszerzeń, wtyczek, modułów i szablonów w odstępach
24-godzinnych. Wartość 0 powodowałaby wysyłanie wiadomości e-mail z
powiadomieniem o aktualizacji za każdym razem, gdy witryna jest odwiedzana.
Wartość 0 służy wyłącznie do testów!

Pamiętaj, że zadanie jest uruchamiane przez aktywność w witrynie. Jeśli jesteś
jedynym użytkownikiem, zostanie ono uruchomione podczas następnej wizyty, jeśli
od poprzedniej minęło więcej niż 24 godziny.

### Adresy e-mail superużytkowników

Powiadomienie e-mail jest wysyłane wyłącznie do użytkowników z uprawnieniami
superużytkownika. To pole pozwala wybrać, którzy superużytkownicy będą
otrzymywać powiadomienia e-mail.

- Jeśli pole pozostanie puste, wiadomość e-mail z powiadomieniem o aktualizacji
  otrzymają wszyscy superużytkownicy witryny.
- Aby ograniczyć listę superużytkowników otrzymujących powiadomienie o
  aktualizacji, wprowadź tutaj adresy e-mail superużytkowników. Jeśli jest
  wielu superużytkowników, oddziel ich adresy e-mail przecinkami.

### Język wiadomości e-mail

Powiadomienie może zostać wysłane w dowolnym języku używanym w witrynie.

- **Automatycznie (domyślnie)** wysyła wiadomość e-mail z powiadomieniem o
  aktualizacji w domyślnym języku witryny.
- Wybranie języka innego niż Automatycznie (domyślnie) wymusza wysyłanie
  wiadomości e-mail z powiadomieniami o aktualizacjach w tym konkretnym języku.

## Wskazówki

- Aby wyłączyć wiadomości e-mail z powiadomieniami o aktualizacjach Joomla!,
  wystarczy wyłączyć wtyczkę.
- Tekst tematu i treść wiadomości e-mail można zmodyfikować za pomocą listy
**System / Szablony wiadomości e-mail**. Wybierz element **Joomla:
  Powiadomienie o aktualizacji**. W witrynie wielojęzycznej będzie on dostępny w
  aktualnie wybranym języku.
  - **Temat** Pamiętaj, że symbole zastępcze {SITENAME} – {URL} zostaną
  zastąpione podczas wysyłania wiadomości.
  - **Treść** Dostępne są tam również inne symbole zastępcze!

*Przetłumaczone przez openai.com*