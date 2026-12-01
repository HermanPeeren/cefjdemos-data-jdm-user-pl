<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Witryny wieloj\u0119zyczne",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Jeśli masz wielojęzyczną witrynę, możesz wyświetlać etykiety i opisy pól
oraz grup pól w języku użytkownika. Aby to zrobić:

1.  Zdefiniuj tytuł i opis grupy pól jako stałe językowe.
2.  Zdefiniuj etykietę i opis pola jako stałe językowe.
3.  Skonfiguruj te stałe językowe jako nadpisania dla każdego ze swoich języków.

W poniższym przykładzie utworzono grupę pól Kontakt oraz pole dotyczące
osobistych preferencji kontaktu. Grupa pól nosi nazwę Favourites, a przykładowe
pole nosi nazwę Car. Oczywiście można dodać więcej pól dotyczących innych
ulubionych rzeczy, takich jak jedzenie lub filmy.

Aby postępować zgodnie z tym przykładem, zakłada się, że skonfigurowano witrynę
wielojęzyczną zgodnie z opisem w samouczku [Witryny wielojęzyczne](jdocmanual?article=user/languages/setup-a-multilingual-site).

## Stałe językowe

Stałe językowe to symbole zastępcze, które są zastępowane wartościami
językowymi podczas renderowania strony. Stałe i ich wartości są przechowywane
w plikach językowych, takich jak JPATH_SITE/languages/en-GB/com_contact.ini i
JPATH_SITE/administrator/languages/en-GB/com_contact.ini, odpowiednio dla
części frontendowej i backendowej. Zgodnie z konwencją większość stałych
językowych zaczyna się od nazwy rozszerzenia zapisanej wielkimi literami, na
przykład COM_CONTACT_...

Nadpisania językowe to zdefiniowane przez użytkownika zamienniki istniejących
stałych i wartości językowych albo całkowicie nowe stałe i wartości, tak jak w
tym przykładzie. Wszystkie są przechowywane w pojedynczych plikach: jednym dla
stron witryny i drugim dla stron panelu administracyjnego:
```
SITE_ROOT/language/overrides/en-GB.override.ini
SITE_ROOT/administrator/language/overrides/en-GB.override.ini
```

Ważne jest, aby nowe, zdefiniowane przez użytkownika stałe językowe były
unikatowe, aby uniknąć nadpisywania istniejących stałych. Na przykład:

COM_CONTACT_CUSTOM_FIELDGROUP_FAVOURITES="Favourites"
COM_CONTACT_CUSTOM_FIELDGROUP_FAVOURITES_DESCRIPTION="Favourite car, film, etc."
COM_CONTACT_CUSTOM_FIELD_FAVOURITE_CAR="Favourite Car"
COM_CONTACT_CUSTOM_FIELD_FAVOURITE_CAR_DESCRIPTION="Sometimes used as a security question"

Jeśli składnia pliku językowego będzie nieprawidłowa, plik nie zostanie
załadowany, a wszystkie zawarte w nim stałe mogą pojawić się na stronach
wynikowych. Należy również pamiętać, że plik jest sortowany alfabetycznie.

## Definiowanie nadpisań

Ważne jest utworzenie nadpisań dla języka angielskiego (GB). Joomla ładuje
najpierw pliki tłumaczeń en-GB, a następnie zastępuje ich wartości wartościami
z wybranego pliku językowego. Gwarantuje to, że użytkownicy nie zobaczą nigdy
stałej tekstowej. Jeśli brakuje przetłumaczonej wartości, w wyniku pojawi się
tekst angielski. Wygląda to nietypowo, ale jest lepsze niż wyświetlenie dość
długiej stałej, która zwykle zaburza układ.

Z menu panelu administracyjnego:

* Wybierz **System / Panel zarządzania / Nadpisania językowe**.
* Z listy *Wybierz język i klienta* wybierz **English (United Kingdom) - Site**.
* Wybierz przycisk **Nowy** na pasku narzędzi.
* W polu **Stała językowa** wpisz *COM_CONTACT_CUSTOM_FIELDGROUP_FAVOURITES*.
* W polu **Tekst** wpisz wartość *Favourites*.
* Zaznacz pole wyboru **Dla obu lokalizacji**. Spowoduje to utworzenie
  nadpisań zarówno dla stron witryny, jak i panelu administracyjnego.
* Z listy rozwijanej **Zapisz i zamknij** wybierz **Zapisz i nowy**.
* Powtórz te czynności dla każdej z pozostałych wymaganych stałych.
* Po zapisaniu ostatniego wpisu wybierz **Zamknij**.
* Powtórz te czynności dla każdego z zainstalowanych języków.

Poniższy zrzut ekranu przedstawia przykład tworzenia nadpisania dla niemieckiej
stałej językowej.

![Tworzenie nadpisania w języku niemieckim](../../../en/images/fields/adding-custom-fields-multilingual-sites/01-fields-overrides-creation-de.png)

## Definiowanie grupy pól

Z menu panelu administracyjnego:

* Wybierz pozycję menu **Komponenty / Kontakty / Grupy pól**.
* Wybierz przycisk **Nowy** na pasku narzędzi.
* W polu Tytuł wpisz stałą COM_CONTACT_CUSTOM_FIELDGROUP_FAVOURITES.
* W polu Opis wpisz stałą COM_CONTACT_CUSTOM_FIELDGROUP_FAVOURITES_DESCRIPTION.
* Wybierz **Zapisz i zamknij** na pasku narzędzi.

## Definiowanie pola

Aby wybrać ulubiony samochód, możesz udostępnić rozwijaną listę samochodów
zdefiniowaną przez siebie, rozwijaną listę samochodów pobieraną z tabeli bazy
danych albo listę przycisków radiowych z określonymi przez siebie etykietami.
W tym przypadku proste pole tekstowe pozwoli na wprowadzenie dowolnej marki i
modelu samochodu z całej historii przemysłu motoryzacyjnego.

Z menu panelu administracyjnego:

* Wybierz pozycję menu **Komponenty / Kontakty / Pola**.
* Wybierz przycisk **Nowy** na pasku narzędzi.
* W polu Tytuł wpisz stałą COM_CONTACT_CUSTOM_FIELD_FAVOURITE_CAR.
* W polu Typ wybierz **Tekst (text)**, jeśli nie jest jeszcze wybrany.
* W polu Opis wpisz stałą COM_CONTACT_CUSTOM_FIELD_FAVOURITE_CAR_DESCRIPTION.
* W polu **Grupa pól** (po prawej stronie) wybierz utworzoną grupę pól.
* Wybierz **Zapisz i zamknij** na pasku narzędzi.

## Edytowanie kontaktu

Przy wybranym języku angielskim przed zalogowaniem się administratora formularz wprowadzania danych kontaktu powinien zawierać kartę z angielską nazwą grupy pól oraz pola w tej grupie również z wartościami w języku angielskim.

![Wprowadzanie danych w języku angielskim](../../../en/images/fields/adding-custom-fields-multilingual-sites/02-fields-overrides-entry.png)

Przy wybranym języku niemieckim przed zalogowaniem się administratora powinny być widoczne niemieckie tłumaczenia stałych językowych:

![Wprowadzanie danych w języku niemieckim](../../../en/images/fields/adding-custom-fields-multilingual-sites/03-fields-overrides-entry-de.png)

Uwaga: tłumaczenie wykonane przez translate.google.co.uk!

## Wyświetlanie kontaktu

W języku angielskim:

![Wyświetlanie danych w języku angielskim](../../../en/images/fields/adding-custom-fields-multilingual-sites/04-fields-overrides-display.png)

Oraz w języku niemieckim:

![Wyświetlanie danych w języku niemieckim](../../../en/images/fields/adding-custom-fields-multilingual-sites/05-fields-overrides-display-de.png)

*Przetłumaczone przez openai.com*