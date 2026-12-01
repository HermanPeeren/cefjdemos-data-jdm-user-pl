<!--
{
    "source": "https://docs.joomla.org/J6.x:Access_Control",
    "title": "Artyku\u0142: Edycja \u2014 uprawnienia",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Joomla zapewnia zaawansowany system *Kontroli dostępu* oparty na 
*Poziomach dostępu* i *Grupach użytkowników*. Jest on opisany w artykule
[Kontrola dostępu](jdocmanal?article=user/users/access-control) w sekcji
*Użytkownicy* tego podręcznika. 

Poniższy opis dotyczy karty *Uprawnienia* formularza *Artykuł: Edycja*.
Jej ustawienia mogą wydawać się dziwne, jeśli nie znasz systemu kontroli
dostępu Joomla.

## Zrzut ekranu

![Karta uprawnień artykułu z wybranym autorem](../../../pl/images/articles/article-permissions/01-articles-edit-permissions-tab.png)

Może dziwić, że Autor nie wydaje się mieć uprawnień do edycji artykułu!

## Grupy użytkowników witryny i zaplecza

Jeśli nie znasz standardowych grup użytkowników Joomla, warto wiedzieć, że
*Autor*, *Redaktor* i *Wydawca* to grupy użytkowników witryny. Nie mogą one
logować się do zaplecza. Ich praca związana z tworzeniem, edytowaniem i
publikowaniem artykułów odbywa się za pomocą formularzy edycji artykułów w
witrynie. *Menedżer* i *Administrator* to grupy użytkowników mające dostęp
zarówno do witryny, jak i zaplecza, które mogą edytować artykuły za pomocą
formularzy edycji w zapleczu lub w witrynie.

## Dostęp autora do edycji

Dlaczego w formularzu Uprawnienia pozycja *Edycja* dla grupy Autor jest
wyświetlana jako **Niedozwolone (dziedziczone)**?

Wyjaśnienie jest proste. Jeśli zamkniesz formularz edycji i przejdziesz do
strony *Artykuły: Opcje* za pomocą przycisku *Opcje* na pasku narzędzi listy
*Artykuły*, karta *Uprawnienia* pokazuje, że członek grupy Autor ma
dodatkowe uprawnienia: *Tworzenie* i *Edycja własnych*. Są to uprawnienia,
które pozwalają autorowi tworzyć artykuły i edytować własne artykuły.

Uprawnienia w formularzu *Artykuł: Edycja* nie pozwalają więc członkowi grupy
Autor edytować artykułów utworzonych przez inną osobę.

*Przetłumaczone przez openai.com*