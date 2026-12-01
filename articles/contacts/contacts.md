<!--
{
    "source": "https://docs.joomla.org/contacts.md",
    "title": "Kontakty",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Kontakt to zbiór informacji osobistych dotyczących osoby. Możesz chcieć
udostępnić takie informacje w swojej witrynie internetowej do wyświetlania
publicznego lub prywatnego. Możesz na przykład chcieć wyświetlić kluczowych
członków swojej organizacji lub społeczności. Komponent Kontakt Joomla! jest
przeznaczony do tego celu. Umożliwia wyświetlanie osób i ich informacji
osobistych w witrynie internetowej, które nie muszą być zarejestrowanymi
użytkownikami. Możesz również zezwolić każdemu lub tylko zarejestrowanym
użytkownikom na wysyłanie wiadomości e-mail do tych osób.

Przykładem wykorzystania danych osobowych może być strona WikiPedia
dotycząca komisji parlamentarnych Zjednoczonego Królestwa. Znajdziesz tam listy
komisji z wyskakującymi informacjami o poszczególnych przewodniczących. Po
przejściu do dowolnej komisji zobaczysz listę członków z wybranymi informacjami
o każdej osobie. Aby zrobić coś podobnego w Joomla, należy utworzyć kategorie
i podkategorie dla każdej komisji. Na przykład:

```
House of Commons
- Business
- Culture
- ...
House of Lords
- Communications
- Constitution
- ...
```

Każdy członek komisji ma dodatkowe informacje, których nie ma w domyślnych
danych — przynależność polityczną, na przykład konserwatywną, laburzystowską
lub SNP, oraz okręg wyborczy, czyli obszar kraju, który reprezentuje. Te
elementy można gromadzić za pomocą pól dodatkowych.

Podczas gromadzenia i wyświetlania informacji osobistych należy zachować
ostrożność. Osoby mogą być bardzo wrażliwe na udostępnianie jakichkolwiek
informacji w Internecie.

## Dane kontaktów

Kontakty tworzy się za pośrednictwem strony listy kontaktów. Wybierz przycisk
`Nowy` na pasku narzędzi, aby dodać nowy wpis. Dostępny jest również plugin
**Użytkownik — Tworzenie kontaktu**, który automatycznie tworzy kontakt po
zarejestrowaniu nowego użytkownika.

W formularzu **Kontakty: Edycja* wprowadź wszystkie dostępne dane dotyczące
kontaktu.

![zrzut ekranu wprowadzania danych](../../../pl/images/contacts/contacts/01-contact-data-entry.png)

**Uwagi:**

Na zrzucie ekranu w polu **Stanowisko** wprowadzono wartość *Przewodniczący*,
co miało sens w kontekście listy kategorii członków komisji, ale nie ma sensu
w kontekście listy wyróżnionych kontaktów składającej się ze wszystkich
przewodniczących wszystkich komisji. Wartość ta musi być bardziej szczegółowa:
*Przewodniczący Komisji Kultury, Mediów i Sportu*.

Do pól **Pierwsze...**, **Drugie...** i **Trzecie pole sortowania** należy
dodać słowa dla każdego wpisu, aby umożliwić sortowanie według kolejności
zdefiniowanej przez użytkownika, na przykład według konwencjonalnego porządku:
nazwisko, imię. Zostało to opisane w dalszej części tego artykułu.

Karta **Informacje różne** zawiera pole edycji tekstu z krótką osobistą
informacją.

Karta **Dodatkowe** zawiera niestandardowe pola *Partia* i *Okręg wyborczy*.

Karta **Formularz** zawiera ustawienia formularza kontaktowego poczty
elektronicznej. Jeśli adres e-mail nie zostanie wprowadzony, to pole nie jest
wyświetlane.

## Wyświetlanie kontaktów

Komponent Kontakt udostępnia cztery pozycje menu do wyświetlania danych
kontaktów:

* Pojedynczy kontakt
* Wyróżnione kontakty
* Lista kontaktów w kategorii
* Lista wszystkich kontaktów w drzewie kategorii

Dobrym pomysłem jest wypróbowanie każdego typu menu, aby zobaczyć, jak wygląda
wynik. Oto kilka przykładów:

### Lista wszystkich kategorii w drzewie kategorii kontaktów

W tym przypadku drzewo kategorii składa się z kategorii nadrzędnej i dwóch
podkategorii:
```
House of Commons
- Business Committee
- Culture Committee
```

![wszystkie kategorie w drzewie kategorii](../../../en/images/contacts/contacts/02-contact-all-committees.png)

Drugi wiersz każdego wpisu pochodzi z opisu kategorii.

Jeśli wybierzesz jeden z odnośników komisji, strona komisji może wyglądać tak:

![kontakty w kategorii](../../../en/images/contacts/contacts/03-contact-culture-committee.png)

Układ nie jest całkiem zadowalający. Dobrze byłoby dołączyć miniaturę zdjęcia
każdej osoby oraz lepiej rozmieścić szczegóły. Można to zrobić za pomocą
nadpisania szablonu (później).

### Lista kontaktów w kategorii

Dla Komisji Gospodarki dostępna jest pozycja menu Lista kontaktów w kategorii.
Powoduje ona zastosowanie innego układu:

![lista kontaktów kategorii](../../../en/images/contacts/contacts/04-contact-category-list.png)

Lepiej, ale wciąż nie całkiem dobrze! Konieczne było zastosowanie nadpisania
stylu, aby zmniejszyć rozmiar obrazu. Ponownie wydaje się, że przydatne może
być nadpisanie szablonu.

### Wyróżnione kontakty

W tym przykładzie przewodniczący wszystkich komisji zostali oznaczeni jako
wyróżnieni.

![wyróżnione kontakty](../../../en/images/contacts/contacts/05-contact-featured.png)

## Kolejność sortowania

Kolejność, w jakiej wyświetlane są kontakty, można ustawić w opcjach komponentu
Kontakt lub w pozycji menu. To drugie ustawienie zastępuje pierwsze, jeśli
zostało skonfigurowane. Dostępne są następujące ustawienia:
* **Nazwa** Nazwa kontaktu. Może nie być odpowiednia do sortowania
    alfabetycznego.
* **Nazwa sortowania** Są to trzy pola *Sortowanie* w formularzu danych
    kontaktu, wspomniane wcześniej.
* **Kolejność** Jest to kolejność, w jakiej kontakty pojawiają się na liście
    kontaktów.
* **Kolejność wyróżnionych kontaktów** Wyróżnione kontakty pojawiają się przed
    innymi kontaktami, ale poza tym kontakty są wyświetlane w kolejności z listy.

*Przetłumaczone przez openai.com*