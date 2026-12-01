<!--
{
    "source": "https://jdocmanual.org/jdocmanual?article=user/templates/pagination-wrap",
    "title": "Zawijanie paginacji",
    "description": "Poznaj prost\u0105 metod\u0119 zawijania listy paginacji na w\u0105skich ekranach. ",
    "author": ""
}
-->

W Joomla listy artykułów, użytkowników i innych elementów mogą być bardzo długie, dlatego są wyświetlane partiami, domyślnie po 20 elementów. 

## Standardowy pasek paginacji

Aby nawigować między partiami, pod listą elementów znajduje się pasek paginacji, który umożliwia użytkownikowi wybranie następnej partii elementów, jak na poniższej ilustracji:

![standardowy pasek paginacji listy](../../../en/images/templates/pagination-wrap/01-pagination-wide-screen.png)

## Paginacja na wąskich ekranach

Pasek paginacji działa dobrze na szerokich ekranach. Jednak na wąskich ekranach pasek paginacji może być szerszy niż ekran. Powoduje to konieczność przewijania w prawo, aby znaleźć inne elementy na stronie, takie jak ikony menu hamburgerowego.

![pasek paginacji na wąskim ekranie](../../../en/images/templates/pagination-wrap/02-pagination-narrow-screen.png)

Na powyższej ilustracji wszystkie elementy w szarym obszarze po prawej stronie są początkowo *poza ekranem* i prawdopodobnie zostaną przeoczone. Użytkownik musi przewinąć stronę w prawo, aby je zobaczyć. W tym przypadku elementami znajdującymi się poza ekranem są ikona paska narzędzi w prawym górnym rogu oraz ikona menu w prawym dolnym rogu.

## Naprawa za pomocą nadpisania szablonu

Ta poprawka dodaje klasę *flex-wrap* w kodzie generującym pasek paginacji.

- W zapleczu przejdź do System > Szablony administratora > Szczegóły i pliki Atum
- Opcjonalnie wybierz html > layouts, aby zobaczyć, co się tam znajduje
- Wybierz kartę **Utwórz nadpisania**
- W polu Layouts wybierz **joomla**, a następnie **pagination**
- Na karcie Edytor wybierz html > layouts > joomla > pagination > **links.php**
- Znajdź wiersz 70 zawierający `<ul class="pagination ms-auto me-0">`
- Dodaj `flex-wrap` do listy klas: `<ul class="pagination ms-auto me-0 flex-wrap">`
- **Zapisz i zamknij**
- Opcjonalnie: Możesz usunąć /html/layouts/joomla/pagination/link.php oraz /html/layouts/joomla/pagination/links.php

Sprawdź rezultat zarówno na szerokich, jak i wąskich ekranach. Na wąskim ekranie ikona paska narzędzi i ikona menu są teraz wyświetlane w standardowej szerokości ekranu:

![zmodyfikowany pasek paginacji na wąskim ekranie](../../../en/images/templates/pagination-wrap/02-modified-pagination-narrow-screen.png)

W przypadku szablonu witryny postępuj zgodnie z tymi instrukcjami, ale utwórz nadpisanie w szablonie Cassiopeia.

*Przetłumaczone przez openai.com*