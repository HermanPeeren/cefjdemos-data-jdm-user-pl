<!--
{
    "source": "https://docs.joomla.org/J5.x:Improving_SEO_with_Strict_Routing_and_SEF_URLs",
    "title": "\u015acis\u0142e routowanie SEO",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Opcja ścisłego routowania, wprowadzona w Joomla 5.2, zwiększa wydajność platformy w zakresie SEO, umożliwiając stosowanie bardziej rygorystycznych reguł routowania za pomocą przełącznika we wtyczce *System - SEF*. Pomaga wyeliminować zduplikowaną treść poprzez wymuszanie bardziej spójnych adresów URL oraz przekierowywanie duplikatów do prawidłowego adresu URL za pomocą przekierowania 301.

![ustawienia wtyczki system sef](../../../pl/images/seo/strict-routing/01-seo-system-sef-plugin.png)

### Wymuszanie przyrostków

Obecnie Joomla umożliwia dostęp do adresów URL z przyrostkiem lub bez niego, gdy ta opcja jest włączona w ustawieniach *Konfiguracji globalnej*. 

Opcja **Wymuś przyrostek przez przekierowanie** we wtyczce *System - SEF* wymusza spójne stosowanie przyrostków. Po włączeniu przekierowuje żądania GET do adresu URL z przyrostkiem, jeśli go brakuje. Przekierowuje również adresy URL z parametrem formatu w zapytaniu do prostszego adresu URL, zastępując w razie potrzeby przyrostek parametrem formatu.

Oczekuje się, że ta funkcja stanie się domyślnym zachowaniem w Joomla 6.0. Wtedy opcja jej włączania lub wyłączania zostanie usunięta, a funkcjonalność zostanie zintegrowana z podstawowym systemem routowania. Na razie opcja ta pozwala użytkownikom testować to zachowanie w działających systemach i wyłączyć je, jeśli w okresie przejściowym z Joomla 5.1 do 6.0 wystąpią nieprzewidziane problemy.

## Jak uzyskać dostęp

Aby włączyć ścisłe routowanie na potrzeby SEO:

1. Wybierz element **Wtyczki** na *Pulpicie głównym*.
1. Znajdź i otwórz wtyczkę **System - SEF**.
2. Ustaw opcję **Ścisłe routowanie** na *Tak*, aby włączyć bardziej rygorystyczną obsługę adresów URL.
3. Ustaw opcję **Wymuś przyrostek przez przekierowanie** na Tak lub Nie, zależnie od preferencji dotyczących wymuszania przyrostków adresów URL.

Po włączeniu Joomla automatycznie przekieruje zduplikowane adresy URL do prawidłowego adresu za pomocą przekierowania 301, poprawiając SEO poprzez konsolidację treści pod jednym, kanonicznym adresem URL.

## Dodatkowe uwagi

Ta funkcja została zaprojektowana jako etap przygotowawczy do dalszych ulepszeń SEO i jest automatycznie włączana w nowych instalacjach Joomla 5.2. Stanowi podstawę przyszłych usprawnień systemu routowania Joomla. 
*Tłumaczenie: openai.com*

