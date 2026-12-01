<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Pole kalendarza",
    "description": " ",
    "author": ""
}
-->

## Cel

Pole kalendarza udostępnia pole tekstowe do wprowadzania daty. Ikona obok
pola tekstowego otwiera wyskakujący selektor kalendarza, którego można użyć
do wybrania daty z kalendarza graficznego.

## Tworzenie pola

Typowe parametry pól opisano w osobnym artykule.

* **Tytuł** W artykule może znajdować się kilka pól daty, dlatego należy
zachować ostrożność podczas ustawiania tytułu, aby uniknąć niejednoznaczności
w wynikach.
* **Etykieta** Jest to element wyświetlany w wynikach. Jeśli pozostanie pusty,
zostanie ustawiony na podstawie zawartości pola Tytuł, ale można go zmienić.
* **Pokaż czas** Jeśli ustawiono *Tak*, czas zostanie dodany do pola daty,
selektora daty i daty w wynikach. **Uwaga**: Nawet jeśli nie określisz czasu
w dacie domyślnej, czas będzie wyświetlany, gdy opcja *Pokaż czas* jest aktywna.
* **Symbol zastępczy** Znajduje się na karcie Opcje. Można ustawić format daty,
taki jak *RRRR-MM-DD*, aby przypomnieć użytkownikom wymagany format, i/lub
wskazówkę dotyczącą przeznaczenia daty, taką jak *Data przyjazdu*.

![tworzenie pola kalendarza](../../../pl/images/fields/adding-custom-fields-calendar-field/01-fields-calendar-edit.png)

**Uwaga:** W tym przykładzie uwzględnienie typu pola w Tytule służy wyłącznie
do celów demonstracyjnych. We własnych tytułach pól należy go pominąć.

## Wprowadzanie danych

W użyciu pole kalendarza jest proste. Można wpisać datę w wymaganym formacie
lub wybrać datę za pomocą selektora daty. Podczas wpisywania dat należy
zachować ostrożność. Błąd w dacie jest korygowany podczas zapisywania do nowej
daty. Na przykład data 2024-14-02 zostanie skorygowana do 2025-02-02.

Na poniższym zrzucie ekranu pokazano datę nabycia:

![wprowadzanie danych pola kalendarza](../../../pl/images/fields/adding-custom-fields-calendar-field/02-fields-calendar-data-entry.png)

Pola pojawiają się w artykule tylko wtedy, gdy zostaną wypełnione w formularzu
wprowadzania danych artykułu.

## Wyświetlanie danych

Poniższy zrzut ekranu witryny pokazuje pole wyświetlone w artykule. Opcja
*Automatyczne wyświetlanie* odpowiada za położenie pola, a szablon odpowiada
za wygląd pola.

![wyświetlanie pola kalendarza w witrynie](../../../pl/images/fields/adding-custom-fields-calendar-field/03-fields-calendar-site.png)

Formaty dat są lokalizowane za pomocą ciągów językowych.

*Przetłumaczone przez openai.com*