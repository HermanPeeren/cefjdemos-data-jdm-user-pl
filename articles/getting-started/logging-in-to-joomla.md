<!--
{
    "source": "https://docs.joomla.org/J4.x:Logging_in_to_Joomla",
    "title": "Logowanie do Joomla",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Jedną z największych zalet Joomla! jest elastyczność, która pozwala
wykonywać zadania za pośrednictwem pulpitu administratora (często
nazywanego zapleczem) oraz, jeśli ta funkcja jest włączona, wykonywać
zadania bezpośrednio z poziomu frontendowej (publicznie dostępnej)
części witryny.

Dostęp z poziomu frontendu to łatwy i skuteczny sposób umożliwienia
autorom treści szybkiego dodawania lub edytowania artykułów bez
konieczności przechodzenia do pulpitu administratora.

Logowanie do Joomla jest skonfigurowane tak, aby kontrolować, co
użytkownicy mogą wyświetlać i robić (lub czego nie mogą), za pomocą
komponentu Użytkownicy Joomla oraz zaawansowanych poziomów kontroli
dostępu (ACL). Oznacza to, że witryna Joomla może mieć użytkowników,
którzy korzystają tylko z zaplecza, niektórych korzystających tylko z
frontendu oraz innych korzystających z obu tych części.

Poniżej opisano logowanie i wylogowywanie zarówno z zaplecza, jak i z
frontendu witryny Joomla.

**Uwaga:** Administrator Joomla mógł wyłączyć dostęp z poziomu
frontendu, wymagając wykonywania wszystkich zadań za pomocą pulpitu
administratora na zapleczu.

### Logowanie administratora

Przejdź do strony logowania administratora. Jest to adres internetowy
witryny z dopisanym elementem /administrator, na przykład
my-joomla-website.com/administrator, który otwiera stronę logowania
administratora Joomla:

![Formularz logowania administratora](../../../pl/images/getting-started/logging-in-to-joomla/01-logging-in-to-joomla-administrator-login-form.png)

1.  Wprowadź swoją **Nazwę użytkownika**
2.  Wprowadź swoje **Hasło**

Wybierz przycisk **Zaloguj**, aby przejść do pulpitu głównego Joomla!.

**Uwaga:**

1.  Joomla udostępnia opcję skonfigurowania i używania uwierzytelniania internetowego.
    Nie mieści się ona w zakresie tego samouczka.
2.  Jeśli w witrynie zainstalowano kilka języków, przed zalogowaniem
    będzie można wybrać język z rozwijanej listy.

### Wylogowywanie administratora

Aby się wylogować, wybierz **Menu użytkownika**, a następnie
**Wyloguj**.

![Odnośnik wylogowania administratora](../../../pl/images/getting-started/logging-in-to-joomla/02-logging-in-to-joomla-logout-link.png)

### Logowanie do witryny

Jeśli dostęp z poziomu frontendu jest włączony, do witryny zostanie
dodany formularz logowania. Joomla umożliwia zrobienie tego na kilka
sposobów. Standardowa instalacja zawiera formularz logowania na pasku
bocznym witryny, ale może się okazać, że odnośnik został dodany do menu
witryny lub do stopki. W niektórych przypadkach może być dostępny
odnośnik *Utwórz stronę*. Układ witryny określa, gdzie znajduje się
formularz logowania.

W tym przykładzie użyto formularza logowania znajdującego się na
prawym pasku bocznym.

![Moduł formularza logowania do witryny](../../../pl/images/getting-started/logging-in-to-joomla/03-logging-in-to-joomla-site-login-form.png)

W **Formularzu logowania**

1.  Wprowadź swoją **Nazwę użytkownika**
2.  Wprowadź swoje **Hasło**

Wybierz przycisk **Zaloguj**.

Podczas logowania z poziomu frontendu witryny możesz pozostać na tej
samej stronie, z której się logujesz, albo zostać przeniesiony na
stronę swojego profilu. Zauważysz również, że formularz logowania będzie
zawierał przycisk **Wyloguj**.

### Wylogowywanie z witryny

![Moduł formularza wylogowania z witryny](../../../pl/images/getting-started/logging-in-to-joomla/04-logging-in-to-joomla-site-logout-form.png)

Aby się wylogować, przejdź do formularza logowania i wybierz przycisk
**Wyloguj**.

## Wskazówki

- Niektórzy administratorzy witryn Joomla instalują rozszerzenia, które ukrywają
  dostęp do zaplecza lub ograniczają dostęp do pulpitu administratora. Może być
  konieczne wykonanie dodatkowych czynności lub odwiedzenie alternatywnego adresu
  URL logowania.
- Jeśli wprowadzasz zmiany za pomocą logowania z poziomu frontendu,
  oszczędź czas, logując się na stronie, którą chcesz edytować.

*Przetłumaczone przez openai.com*