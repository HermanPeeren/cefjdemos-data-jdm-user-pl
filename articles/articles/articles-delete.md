<!--
{
    "source": "https://docs.joomla.org/J4.x:Deleting_an_Article",
    "title": "Artyku\u0142y: usuwanie",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

W Joomla usuwanie artykułu jest procesem dwuetapowym. W pierwszym etapie jest
on przenoszony do *Kosza*, skąd można go przywrócić. W drugim etapie jest
usuwany z Kosza, po czym artykuł zostaje usunięty trwale.

## Uwagi

Zastanów się, dlaczego chcesz usunąć artykuł:

- Czy nie jest już potrzebny? Jeśli tak, usunięcie jest najprawdopodobniej właściwym
  rozwiązaniem.
- Czy jest to artykuł, który może zostać ponownie wykorzystany w przyszłości? Może być bardzo
  frustrujące, gdy wiesz, że miałeś artykuł, który byłby dobrym punktem wyjścia dla
  innego, ale go usunąłeś — rozważ zamiast tego jego zarchiwizowanie.

## Przenoszenie artykułu do Kosza

- Wybierz **Treść -> Artykuły** z menu administratora.
- Zaznacz pole wyboru, aby wybrać artykuł, który chcesz usunąć. Artykuł 
  **musi** być wybrany, aby włączyć przycisk **Działania** na pasku narzędzi.
- Wybierz przycisk **Działania** na pasku narzędzi.
- Wybierz **Przenieś do kosza** z menu rozwijanego.

![Artykuł wybrany do przeniesienia do kosza](../../../pl/images/articles/articles-delete/01-articles-selected-to-trash.png)

Pojawi się komunikat z potwierdzeniem, a artykuł zniknie z bieżącej listy 
artykułów, ponieważ zwykle nie zawiera ona elementów znajdujących się w koszu.

## Filtrowanie w celu przywrócenia lub usunięcia

Na tym etapie procesu artykuł nie został jeszcze całkowicie usunięty. Jest to
przydatna funkcja na wypadek przypadkowego usunięcia artykułu.

Aby wyświetlić listę artykułów znajdujących się w koszu:

- Wybierz przycisk **Opcje filtrowania**, aby otworzyć listę filtrów.
- Wybierz **W koszu** z listy *-- Wybierz status --*.

![Widok artykułów w koszu](../../../pl/images/articles/articles-delete/02-articles-trash-list.png)

### Przywracanie

Jeśli zmienisz zdanie, możesz wybrać symbol **W koszu** w kolumnie
*Status*. Artykuł powróci do stanu *Opublikowany* i zniknie
z listy artykułów znajdujących się w koszu.

### Usuwanie

Zaznacz pole wyboru w lewej kolumnie danych artykułu. Spowoduje to włączenie
przycisków *Działania* i *Usuń* na pasku narzędzi. Przycisk *Działania* umożliwia
zastosowanie tej samej czynności do wszystkich wybranych artykułów. Jeśli masz całkowitą pewność: 

1.  Wybierz przycisk *Usuń* na pasku narzędzi. Pojawi się okno komunikatu:<br>
    <div class="alert alert-light">
    Czy na pewno chcesz usunąć? Potwierdzenie spowoduje trwałe usunięcie 
    wybranych elementów!</div>
2.  Wybierz **OK**, aby potwierdzić — artykuł zostanie usunięty z Kosza. 
    Artykuł zostanie usunięty z bazy danych. Zniknie na zawsze!
3.  Wybierz przycisk **Wyczyść** obok **Opcji filtrowania**, aby powrócić do 
    niefiltrowanej listy **Artykułów**.

## Wskazówki

- Pamiętaj, że usuwanie artykułu nie jest tym samym co archiwizowanie artykułu.
  Po usunięciu go z Kosza znika on na zawsze.
- Jeśli przypadkowo usuniesz artykuł, ale nie usuniesz go z
  Kosza, możesz zmienić jego status. Możesz ustawić go jako
  *Zarchiwizowany*, *Opublikowany* lub *Nieopublikowany*.
- Joomla nie pozwala zapisać więcej niż jednego artykułu z tym samym
  aliasem. Jeśli artykuł zostanie usunięty, ale pozostanie w Koszu, nadal istnieje. Jeśli
  spróbujesz zapisać artykuł i pojawi się błąd informujący, że alias
  już istnieje, artykuł może znajdować się w Koszu! Dlatego należy albo
  opróżnić Kosz, albo wprowadzić inny alias dla nowego
  artykułu.
- Joomla zachowuje poprzednie wersje artykułu, chyba że funkcja Wersje jest wyłączona. Jeśli
  usuwasz artykuł, ponieważ z jakiegoś powodu „zepsuł się”, spróbuj przywrócić
  jego poprzednią wersję.

*Przetłumaczone przez openai.com*