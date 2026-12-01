<!--
{
    "source": "https://docs.joomla.org/J4.x:Switching_Templates",
    "title": "Prze\u0142\u0105czanie szablon\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Szablony witryny i administratora

Joomla 4 zawiera jeden szablon witryny — Cassiopeia — oraz jeden
szablon administratora — Atum. Dodatkowe szablony możesz uzyskać od
zewnętrznych dostawców szablonów, zarówno bezpłatne, jak i płatne, a także
możesz tworzyć własne szablony, najłatwiej jako szablony potomne.

Prawdopodobnie nie będziesz chcieć używać alternatywnego szablonu administratora,
dlatego ten artykuł obejmuje tylko alternatywne szablony witryny. Na potrzeby
ilustracji utworzono szablon potomny z zielonym motywem, zgodnie z opisem w
artykule o szablonach potomnych. Witryna użyta na potrzeby ilustracji ma również
zainstalowane przykładowe dane testowe.

## Domyślny styl szablonu

Jeden z szablonów musi być oznaczony jako domyślny. Jest on używany na wszystkich
stronach z wyjątkiem pojedynczych stron, które określają alternatywny szablon.
Aby ustawić domyślny szablon:

- W menu administratora wybierz **System → Panel szablonów → Style szablonów witryny**.
- Wybierz jeden z przycisków w kolumnie Domyślny.

![lista stylów szablonów witryny](../../../en/images/template-tips/switching-templates/01-switch-templates-styles-list.png)

Odwiedź witrynę, aby sprawdzić, czy wszystkie strony korzystają z
domyślnego szablonu.

## Używanie alternatywnego stylu

Joomla umożliwia wybranie stylu dla określonej strony w przypisaniu do jej
pozycji menu. Wyboru można dokonać w formularzu stylu szablonu lub w formularzu
edycji menu. Obie metody dają ten sam rezultat. Pierwsza metoda jest wygodniejsza
w przypadku wyboru grupy pozycji menu należących do tego samego menu.

### Metoda przypisywania menu do szablonu

Na liście Szablony: Style:

- Wybierz styl, który **nie** jest ustawiony jako domyślny. Żółta gwiazdka
  wskazuje domyślny styl.
- Wybierz kartę Przypisanie menu.
- Wybierz poszczególne pozycje menu lub przełącz wszystkie pozycje w menu.
- Zapisz

![strona edycji stylu szablonu, karta przypisywania menu](../../../en/images/template-tips/switching-templates/02-switch-templates-styles-edit-style-menu-assignment.png)

W tym przykładzie wybrano wszystkie pozycje menu w menu `Main Menu Testing`.
Wróć do witryny i wybierz dowolne pozycje menu, które powinny używać wybranego
szablonu.

### Metoda szczegółów menu

Ta metoda służy do ustawiania szablonu dla poszczególnych pozycji menu.

- W menu administratora wybierz **Menu → \[Nazwa menu\]**.
- Wybierz odnośnik pozycji menu w kolumnie Tytuł, aby otworzyć formularz edycji.
- W polu **Styl szablonu** wybierz żądany styl szablonu.
- Zapisz

![formularz edycji pozycji menu z wyborem stylu](../../../en/images/template-tips/switching-templates/03-switch-templates-styles-edit-menu-style.png)

Wróć do witryny i wybierz zmienioną pozycję menu, aby sprawdzić, czy jest
wyświetlana z wybranym stylem szablonu.

*Przetłumaczone przez openai.com*