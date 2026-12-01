<!--
{
    "source": "https://docs.joomla.org/J4.x:FatalError",
    "title": "B\u0142\u0105d krytyczny",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Od czasu do czasu Joomla może wyświetlić stronę błędu zamiast strony,
której się spodziewasz. Istnieją dwa rodzaje stron błędów:

- Strona błędu systemowego ma czerwone tło. Jest wywoływana, jeśli
  przed wyrenderowaniem szablonu witryny lub administratora wystąpi
  poważny błąd.
- Strona błędu szablonu wygląda jak zwykły szablon witryny lub
  administratora, ale obszar treści zostaje zastąpiony komunikatem o
  błędzie. Jest wywoływana, gdy błąd wystąpi w kodzie treści.

### Strona błędu systemowego

![Strona krytycznego błędu systemowego](../../../pl/images/problems/fatal-error/01-fatal-error.png)

### Strona błędu szablonu

![Strona błędu szablonu](../../../pl/images/problems/fatal-error/02-template-error.png)

## Jak rozwiązać problem

Istnieje wiele możliwych przyczyn występowania błędów krytycznych. Oto
tylko kilka z nich:

- Zmiana po stronie hosta, na przykład zaktualizowana wersja PHP, która
  nie jest zgodna z Joomla lub jednym z rozszerzeń.
- Problem z miejscem na dysku, użyciem pamięci lub przekroczeniem limitu
  czasu wykonywania skryptu.
- Nowo zainstalowane lub włączone rozszerzenie, które nie jest zgodne z
  Joomla. Wadliwy plugin może uniemożliwić logowanie administratora!

### Włącz debugowanie

Jeśli interfejs administratora **nadal** działa:
- Przejdź do **Pulpit główny → Panel systemu → Konfiguracja globalna**. 
- Na karcie System ustaw opcję *Debugowanie systemu* na *Tak*. 
- Na karcie Serwer ustaw opcję *Raportowanie błędów* na *Maksymalne*. 
- Następnie wybierz *Zapisz i zamknij*.

Jeśli interfejs administratora **nie** działa, edytuj plik
*configuration.php* w folderze głównym swojej witryny Joomla.

1.  Zmień uprawnienia z *444* lub *-r--r--r--* (nikt nie ma
    uprawnień do zapisu w pliku) na *644* lub *-rw-r--r--* (tylko
    właściciel ma uprawnienia do zapisu).
2.  Edytuj plik za pomocą edytora tekstu i ustaw `$debug` na `true`, a
    `$error_reporting` na `'maximum'`.
3.  *Zapisz* plik.

Po wprowadzeniu zmian ponownie załaduj stronę, która powodowała błąd. Teraz
powinien zostać wyświetlony ślad stosu. Przykład:

![Strona błędu szablonu](../../../en/images/problems/fatal-error/03-template-error-stack-trace.png)

Pierwszy element śladu stosu wskazuje miejsce, w którym wywołano błąd.
Czasami to wystarczy, aby zidentyfikować wadliwe rozszerzenie.
Czasami wadliwe rozszerzenie znajduje się niżej w śladzie stosu. Może to
niewiele dla Ciebie znaczyć, ale ślad stosu jest nieoceniony dla ekspertów,
którzy odpowiadają na pytania na forach Joomla.

Jeśli uda Ci się zidentyfikować wadliwe rozszerzenie, wyłącz je. Możesz to
zrobić za pomocą interfejsu administratora, jeśli działa. W przeciwnym
razie użyj phpMyAdmin, aby znaleźć rozszerzenie w tabeli bazy danych
`#__extensions` i ustaw jego wartość `enabled` na `0`. Nie powinno być
konieczne wyłączanie żadnych podstawowych rozszerzeń Joomla.

## Asystent postów na forum

Aby pomóc w rozwiązaniu problemów, pobierz
[Asystenta postów na forum (FPA)](https://forumpostassistant.github.io/docs/) i
umieść go w folderze głównym swojej witryny Joomla. Odnośnik do niego znajduje się
również w pobliżu górnej części każdej strony forum Joomla. FPA to samodzielny
skrypt PHP, który analizuje instalację Joomla i informuje, co może być
nieprawidłowe. Ponownie, może to niewiele dla Ciebie znaczyć, ale eksperci,
którzy odpowiadają na pytania na forum, mogą poprosić o jego udostępnienie.

## Czyszczenie

Po rozwiązaniu problemu:

1.  Przejdź do **Pulpit główny → Panel systemu → Konfiguracja globalna**
2.  Wybierz kartę System i ustaw opcję *Debugowanie systemu* na *Nie*.
3.  Wybierz kartę Serwer i ustaw opcję *Raportowanie błędów* na *Domyślne systemu*.
4.  Wybierz *Zapisz i zamknij*.
5.  Usuń Asystenta postów na forum.

Uprawnienia pliku `configuration.php` są ustawiane jako tylko do odczytu
(444 lub *r--r--r--*) podczas zapisywania formularza konfiguracji globalnej.
Nie ma potrzeby robić tego ręcznie.

*Przetłumaczone przez openai.com*

