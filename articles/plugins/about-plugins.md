<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=plugins&filename=about-plugins.md",
    "title": "Informacje o wtyczkach",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Wtyczki to rozszerzenia Joomla!, które wykonują działania *w tle* w
odpowiedzi na wyzwalacz. Istnieje około 160 wtyczek podstawowych w ponad 20 grupach.
Deweloperzy zewnętrzni udostępniają wiele kolejnych. Poniższy obraz przedstawia
początek listy wtyczek z długością listy ustawioną na 5 dla wygody
wykonywania zrzutu ekranu.

![Lista wtyczek](../../../pl/images/plugins/about-plugins/01-plugins-list.png)

## Typy wtyczek

W folderze plugins witryny zobaczysz typy. Na przykład zobaczysz folder
**content**, który zawiera wtyczki modyfikujące treść, oraz folder **user**,
który zawiera wtyczki związane z użytkownikami. Listę można filtrować według typu
lub elementu, takiego jak *contact*, który może obejmować kilka typów.

## Parametry wtyczek

Wtyczki mogą mieć niewiele parametrów lub wiele parametrów. Na przykład wtyczka
*Content - Email Cloaking* oferuje wybór dwóch metod ukrywania adresów e-mail, podczas gdy wtyczka *Editors -
TinyMCE* ma długą listę opcjonalnych parametrów. Wszystkie wtyczki mają
odpowiednie wartości domyślne. Często wystarczy *Włączyć* lub *Wyłączyć*
konkretną wtyczkę, gdy zachodzi taka potrzeba.

## Wykonywanie wtyczek

Wykonywanie wtyczki jest wyzwalane przez *zdarzenie*. Na przykład kod, który
przygotowuje artykuł do wyświetlenia, ma zdarzenia o nazwach `onContentAfterTitle`,
`onContentBeforeDisplay` i `onContentAfterDisplay`. Służą one do umieszczania
dowolnych pól zdefiniowanych przez użytkownika w wybranych miejscach.

## Poszczególne wtyczki

Bardzo niewiele poszczególnych wtyczek jest tutaj opisanych. Są one omówione
według typu na stronie pomocy każdej wtyczki.

*Przetłumaczone przez openai.com*