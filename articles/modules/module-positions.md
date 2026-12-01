<!--
{
    "source": "https://docs.joomla.org/J4.x:Module_Positions",
    "title": "Pozycje modu\u0142\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Pozycje modułów szablonu są definiowane w pliku templateDetails.xml i
używane w pliku index.php szablonu. Do jednej pozycji można przypisać
kilka modułów, dlatego zwykle nie ma potrzeby tworzenia większej liczby
pozycji. Jeśli chcesz mieć więcej pozycji, musisz utworzyć własny szablon,
czego nie omówiono tutaj.

## Podgląd pozycji modułów

Istnieje opcja szablonu, która pozwala wyświetlać lokalizacje modułów w
szablonach witryny i administratora, w tym pozycje, do których nie
przypisano żadnych modułów. Aby włączyć tę funkcję:

- Z menu administratora wybierz **System **→** Szablony witryny**.
- Wybierz przycisk `Opcje` z paska narzędzi.
- W formularzu Szablon: Opcje ustaw opcję **Podgląd pozycji modułów** na
  **Włączone**.
- Zapisz i zamknij

Aby wyświetlić pozycje modułów, należy dodać do adresu URL ?tp=1 lub &tp=1.

- Jeśli adres URL nie zawiera znaku zapytania, dodaj ?tp=1.
- Jeśli adres URL zawiera już znak zapytania, dodaj &tp=1.

### Pozycje szablonu administratora Atum

![pozycje szablonu administratora Atum](../../../pl/images/modules/module-positions/01-template-positions-templates-page.png)

### Pozycje szablonu witryny Cassiopeia

![pozycje szablonu witryny Cassiopeia](../../../pl/images/modules/module-positions/02-template-positions-site-page.png)

Pomocny może być również ten diagram pozycji modułów:

![diagram pozycji szablonu Cassiopeia](../../../en/images/modules/module-positions/03-cassiopeia-template-positions.png)

## Witryny produkcyjne

Pamiętaj, aby w witrynach produkcyjnych zmienić opcję **Podgląd pozycji modułów** na **Wyłączone**.

*Przetłumaczone przez openai.com*