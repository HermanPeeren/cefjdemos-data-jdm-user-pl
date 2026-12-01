<!--
{
    "source": "https://docs.joomla.org/Changing_user_groups",
    "title": "Zmienianie grup u\u017cytkownika",
    "description": " ",
    "author": ""
}
-->

## Dziedziczenie grup

Listy grup używają wzorca dziedziczenia. Na przykład użytkownik w grupie Autor
dziedziczy wszystkie uprawnienia grupy Zarejestrowany i zyskuje dodatkowe
uprawnienia. Podobnie użytkownik w grupie Redaktor dziedziczy wszystkie
uprawnienia grupy Autor i zyskuje kolejne dodatkowe uprawnienia. Grupy zaplecza
dziedziczą najwyższy poziom uprawnień w części frontowej.

Z tego powodu należy wybrać tylko jedną grupę dla pojedynczego użytkownika —
grupę z największą liczbą uprawnień.

## Kroki

Możesz zmienić grupę użytkownika, wykonując następujące kroki. Aby móc zmieniać
grupy użytkowników, musisz zalogować się jako Administrator lub Super User.
Administrator nie może również nadać sobie ani innym uprawnień Super User.

1.  Na *Pulpicie głównym* wybierz element **Użytkownicy**. Lub...
2.  W elemencie menu *Użytkownicy* wybierz **Użytkownicy**, a następnie **Zarządzaj**.
3.  Znajdź wymaganego użytkownika na liście użytkowników. Możesz wyszukiwać według
    imienia i nazwiska, nazwy użytkownika, adresu e-mail lub prefiksu id:
4.  Wybierz nazwę użytkownika do edycji.
5.  Wybierz kartę *Przypisane grupy użytkowników*.
6.  Wybierz grupę, do której użytkownik ma należeć.
7.  Wybierz *Zapisz*.

## Lista kontroli dostępu (ACL) dla Joomla

Poniżej przedstawiono listę kontroli dostępu (ACL) dla Joomla. Wymieniono grupę
użytkowników, a poniższe punkty opisują uprawnienia związane z tą grupą.

### Grupy części frontowej

#### Gość

- Uprawnienia grupy Gość
- Wyświetlanie publicznej witryny i publicznych artykułów

#### Zarejestrowany

- Uprawnienia grupy Gość
- Wyświetlanie zarejestrowanych artykułów
- Brak dostępu do elementów ograniczonych do grupy Gość

#### Autor

- Uprawnienia grupy Zarejestrowany
- Tworzenie nowych artykułów
- Edytowanie należących do nich artykułów
- Wyświetlanie specjalnej zawartości

#### Redaktor

- Uprawnienia grupy Autor
- Edytowanie wszystkich artykułów, w tym nieopublikowanych

#### Wydawca

- Uprawnienia grupy Redaktor
- Publikowanie artykułów

### Grupy zaplecza

Grupy te umożliwiają zalogowanie się do panelu administracyjnego za pośrednictwem
adresu URL */administrator*.

#### Menedżer

- Uprawnienia grupy Wydawca
- Dostęp do zaplecza administracyjnego

#### Administrator

- Uprawnienia grupy Menedżer
- Tworzenie nowych użytkowników
- Instalowanie rozszerzeń

#### Super User

- Uprawnienia administratora
- Zmienianie szablonu witryny
- Zmienianie konfiguracji globalnej

*Przetłumaczone przez openai.com*