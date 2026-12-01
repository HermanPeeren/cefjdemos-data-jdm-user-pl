<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Check-out_and_Check-in",
    "title": "Artyku\u0142: Odblokowanie",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Wiele witryn Joomla ma wielu użytkowników, którzy mają uprawnienia do edycji
artykułów. Aby zapobiec próbom edytowania tego samego artykułu przez dwóch
użytkowników jednocześnie, każdy artykuł ma pole bazy danych **checked_out**,
które wskazuje, czy jest on używany. Pole to jest ustawiane po otwarciu
artykułu do edycji i usuwane po zamknięciu formularza edycji za pomocą
przycisku *Zapisz i zamknij* lub *Zamknij*.

Czasami formularz edycji artykułu nie zostaje prawidłowo zamknięty, na przykład
w wyniku użycia przycisku Wstecz w przeglądarce lub wygaśnięcia sesji
użytkownika. W takim przypadku pole checked_out pozostaje ustawione. Jest to
oznaczane na listach artykułów małą ikoną kłódki. Ikona kłódki jest również
wyświetlana w miejscu, w którym po zalogowaniu do witryny frontendowej powinien
znajdować się odnośnik do edycji.

Aby przywrócić normalne działanie, zablokowane elementy należy odblokować.

## Odblokowywanie artykułu

Dostępnych jest kilka metod odblokowania artykułu.

- Jeśli jesteś ostatnią osobą, która edytowała artykuł, możesz edytować
  artykuł w zapleczu lub frontendzie bez konieczności jego odblokowania.
- Skontaktuj się z ostatnią osobą, która edytowała artykuł, aby sprawdzić, czy
  zakończyła pracę. Możesz umieścić kursor nad kłódką, a wyskakująca etykieta
  wyświetli nazwę użytkownika, który zablokował artykuł.
- Jeśli jesteś superużytkownikiem lub administratorem, możesz wybrać ikonę
  kłódki, aby odblokować ten element.
- Możesz również wybrać kilka artykułów i użyć pozycji *Odblokuj* z przycisku
  *Działania* na pasku narzędzi.
- Jeśli nie możesz samodzielnie odblokować elementu, poproś superużytkownika lub
  administratora o wykonanie tej czynności.

## Globalne odblokowanie

Jeśli jesteś superużytkownikiem lub administratorem, możesz użyć narzędzia
globalnego odblokowania, aby wybrać elementy do odblokowania.

Z tego narzędzia należy korzystać bardzo ostrożnie, szczególnie w środowiskach
wielu użytkowników. Odblokowuje ono wszystkie wcześniej zablokowane elementy,
niezależnie od tego, czy zostały zablokowane przez Ciebie, czy przez inną
osobę. Możliwym niepożądanym skutkiem ubocznym może być rozpoczęcie pracy nad
tym samym dokumentem przez wielu edytorów. W takim przypadku wersja osoby,
która jako ostatnia kliknie przycisk zapisywania, zostanie zapisana jako kopia
końcowa.

Należy również pamiętać, że wiele innych rozszerzeń ma pola **checked_out**.
Na przykład moduły i kategorie mogą zostać zablokowane do edycji i przypadkowo
pozostawione w tym stanie.

Z menu administratora:

- Wybierz **Panel główny → Globalne odblokowanie** lub
  **System → panel Konserwacja → Globalne odblokowanie**.
- Lista pokazuje liczbę zablokowanych elementów.

![Strona globalnego odblokowania](../../../pl/images/articles/article-check-in/01-global-checkin.png)

- Na liście tabel bazy danych zaznacz pole wyboru typu elementów, które mają
  zostać odblokowane.
- Wybierz *Odblokuj* z paska narzędzi.

Wszystkie zablokowane elementy w tej tabeli zostaną odblokowane.

## Tabele z polem checked_out

Możesz sprawdzić, które tabele mają kolumnę checked out, używając w
phpMyAdmin następującego zapytania:

    SELECT DISTINCT TABLE_NAME FROM INFORMATION_SCHEMA.COLUMNS WHERE COLUMN_NAME IN ('checked_out') AND TABLE_SCHEMA='j423sd';

Wynik powinien wyglądać następująco:

    TABLE_NAME
    bi2hb_banner_clients
    bi2hb_banners
    bi2hb_categories
    bi2hb_contact_details
    bi2hb_content
    bi2hb_extensions
    bi2hb_fields
    bi2hb_fields_groups
    bi2hb_finder_filters
    bi2hb_menu
    bi2hb_modules
    bi2hb_newsfeeds
    bi2hb_scheduler_tasks
    bi2hb_tags
    bi2hb_update_sites
    bi2hb_user_notes
    bi2hb_workflow_stages
    bi2hb_workflow_transitions
    bi2hb_workflows

*Przetłumaczone przez openai.com*