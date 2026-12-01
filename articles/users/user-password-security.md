<!--
{
    "source": "https://docs.joomla.org/J5.x:Enhancing_Password_Security_with_Symbolic_Characters",
    "title": "Bezpiecze\u0144stwo hase\u0142 u\u017cytkownik\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Na karcie *Opcje haseł* formularza *Użytkownicy: Opcje* minimalne wartości dla 
*Cyfr*, *Symboli*, *Wielkich liter* i *Małych liter* są domyślnie ustawione na 0.
W celu zwiększenia bezpieczeństwa wartości te należy ustawić na 1. Nowe lub zmienione hasła 
będą wtedy musiały zawierać po jednym znaku każdego z tych typów.

## Symbole

*Open Worldwide Application Security Project* (OWASP) zaleca, aby podczas ustawiania wymagań dotyczących haseł rozpoznawane i akceptowane były wszystkie 
znaki specjalne dostępne na standardowej klawiaturze amerykańskiej. 

```
 !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~
 ```

Nie jest to oczywiste, ale ta lista obejmuje znak spacji.

[OWASP: Znaki specjalne w hasłach](https://owasp.org/www-community/password-special-characters)

Przed wersją 5.2 tych symboli można było używać w hasłach, ale niektóre z nich
nie były rozpoznawane jako symbole na potrzeby sprawdzania poprawności haseł: 
```
@[]£^+±~<>/'",.
```

*Przetłumaczone przez openai.com*