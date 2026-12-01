<!--
{
    "source": "https://docs.joomla.org/J4.x:How_to_Show_a_Calendar_Month_List_of_Archived_Articles_Using_a_Module",
    "title": "Zarchiwizowane artyku\u0142y",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Archiwizowanie artykułów to jeden ze sposobów, w jaki Joomla! pomaga
zarządzać artykułami w witrynie, ponieważ pomaga zmniejszyć bałagan na
zapleczu. Ale do jakich zarchiwizowanych artykułów powinni mieć dostęp
odwiedzający witrynę?

Jednym ze sposobów jest wyświetlanie listy zarchiwizowanych artykułów
według miesięcy za pomocą jednego z podstawowych modułów Joomla!. W tym
przykładzie **Moduł zarchiwizowanych artykułów** zostanie ustawiony tak, aby
wyświetlał się na pasku bocznym witryny.

## Utwórz moduł *Artykuły - Zarchiwizowane*

Użyj jednej z następujących metod:
* Wybierz element **Moduły** na pulpicie głównym. Lub...
* Wybierz **Treść / Moduły witryny** z menu administratora.
* Wybierz element **Zarchiwizowane artykuły** z listy Moduły (witryna).

Spowoduje to utworzenie nowego modułu i otwarcie go w celu konfiguracji.

## Konfigurowanie modułu

W przypadku standardowego użycia modułu dostępnych jest tylko kilka ustawień:

- **Tytuł** Wprowadź nazwę modułu.
- **Liczba miesięcy** Ustaw liczbę miesięcy, które chcesz wyświetlać. Będą
  one widoczne jako odnośniki w części frontowej. Ustaw ją za pomocą strzałek
  w górę/w dół lub wprowadź liczbę bezpośrednio w polu.
- **Pokaż/ukryj tytuł** Wybierz, czy tytuł ma być wyświetlany, przełączając
  opcję na *Pokaż* lub *Ukryj*.
- **Pozycja** Ustaw pozycję, w której chcesz wyświetlać moduł w części
  frontowej. Pozycje są określane przez szablon. W tym przykładzie użyto
  pozycji *Prawy pasek boczny* szablonu Joomla! Cassiopeia.
- **Status** Domyślnie status modułu to **Opublikowany**. Inne opcje to
  **Nieopublikowany** i **Przeniesiony do kosza**.
- **Rozpocznij publikowanie** Możesz zaplanować rozpoczęcie publikowania
  modułu.
- **Zakończ publikowanie** Możesz zaplanować zakończenie publikowania
  modułu.
- **Dostęp** Jeśli chcesz kontrolować, kto może widzieć moduł w części
  frontowej, możesz wybrać poziom dostępu.
- **Kolejność** Służy do kontrolowania miejsca wyświetlania modułu w
  wybranej pozycji. Na przykład na pasku bocznym może znajdować się kilka
  modułów i możesz chcieć umieścić ten moduł na górze, na dole lub
  pomiędzy innymi modułami na pasku bocznym. Początkowo może to być nieco
  mylące, ponieważ pole pokazuje numer pozycji i nazwę modułu. Nazwa może
  należeć do modułu, który jest nieopublikowany. Należy pamiętać, że
  najniższy numer będzie znajdował się na górze, a najwyższy na dole.
- **Notatka** Pole notatki może być pomocne, jeśli na przykład używasz tego
  samego typu modułu w kilku miejscach.

### Karta Przypisanie do menu

Domyślnie moduł będzie opublikowany **Na wszystkich stronach**.

Alternatywnie możesz wybrać z listy rozwijanej **Na żadnych stronach**,
**Tylko na wybranych stronach** lub **Na wszystkich stronach z wyjątkiem
wybranych**. Dwie ostatnie opcje udostępniają drzewo menu z menu używanych
w witrynie, w którym możesz zaznaczać/odznaczać strony.

### Inne ustawienia

Karta **Zaawansowane** zawiera ustawienia związane z układem modułu podczas
jego wyświetlania.

Karta **Uprawnienia** umożliwia kontrolowanie, co grupy użytkowników mogą
robić z modułem.

## Publikowanie modułu

Gdy wszystko będzie gotowe, wybierz przycisk **Zapisz i zamknij**.

Moduł zostanie opublikowany na pasku bocznym witryny i wyświetli listę
odnośników określoną przez ustawioną w module liczbę miesięcy do
wyświetlenia.

![Przykład modułu zarchiwizowanych artykułów](../../../pl/images/modules/articles-archived-module/01-modules-archived-articles.png)

## Wskazówki

Im więcej masz zarchiwizowanych artykułów, tym większa będzie liczba
odnośników wyświetlanych przez moduł. Bardziej odpowiednie może być
ograniczenie liczby odnośników za pomocą kategorii lub użycie kilku
modułów zarchiwizowanych artykułów o odpowiednich nazwach.

*Przetłumaczone przez openai.com*