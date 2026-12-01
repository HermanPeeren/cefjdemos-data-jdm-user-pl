<!--
{
    "source": "https://docs.joomla.org/Multiple_Domains_and_Web_Sites_in_a_single_Joomla!_installation",
    "title": "Wiele domen i witryn internetowych w ramach jednej instalacji Joomla!",
    "description": " ",
    "author": ""
}
-->

**Uwaga:** Ten artykuł został ostatnio zaktualizowany w 2012 roku!

Chociaż dobrą praktyką jest zapewnienie każdej witrynie własnej domeny,
instalacji Joomla! i bazy danych, mogą wystąpić szczególne okoliczności,
w których rozwiązanie obejmujące wiele witryn w ramach jednej instalacji
Joomla! jest uzasadnione.

## Przykładowa aplikacja

Mała firma „Johnson Candies” ma dwie odrębne, ale powiązane marki:
*Red Candy* i *Yellow Candy*. Potrzebują jednej witryny opartej na Joomla!,
w której widoczne będą oba rodzaje cukierków, a każdy z nich będzie miał
własną stronę główną w witrynie Joomla!, odpowiadającą domenom
`www.redjohnsoncandy.com` i `www.yellowjohnsoncandy.com`.

Ponadto każda marka i witryna **wymaga własnego projektu**: żółtego
szablonu dla jednej i czerwonego szablonu dla drugiej.

## Korzyści

Dzięki uwzględnieniu obu marek w ramach jednej instalacji Joomla! firma
Johnson Candies może zaoszczędzić czas potrzebny na edycję (tylko jedno
logowanie), współdzielić artykuły i dane między obiema markami (lub
witrynami) oraz korzystać z jednej funkcji, takiej jak formularz
kontaktowy, dla obu marek.

## Procedura wdrażania

### Przygotowanie domen

Użyj jednej domeny dla swojego konta hostingowego, tak jak zwykle.
Utwórz wymagane domeny dodatkowe w panelu sterowania swojego konta
hostingowego. Na potrzeby tego samouczka użyjemy domeny
`www.redjohnsoncandy.com` w dodatku do bazowej nazwy domeny
`www.yellowjohnsoncandy.com`.

### Instalacja i konfiguracja Joomla!

Zainstaluj i skonfiguruj Joomla! w standardowy sposób. Następnie utwórz
artykuły, menu i moduły dla każdej witryny.

### Tworzenie szablonów

Następnie utwórz i zainstaluj niezbędne szablony — po jednym dla każdej
witryny, którą chcesz mieć. W powyższym przykładzie utworzysz szablon dla
*red candy* o nazwie *Red Template* oraz szablon dla *yellow candy*
o nazwie *Yellow Template*. Po zainstalowaniu szablonów przypisz je do
odpowiednich pozycji menu, korzystając z menedżera szablonów Joomla!
w obszarze administracyjnym Joomla!.

### Dodawanie przekierowania

#### Opcja nr 1: Utworzenie przekierowania .htaccess (Apache)

**Uwaga:** *Najpierw włącz adresy URL SEF w Joomla!*

Jedną z możliwości jest użycie pliku .htaccess (Apache) do przekierowania
żądań dotyczących danej domeny na konkretną stronę Joomla!.

Naszym celem jest przekierowanie wszystkich żądań dotyczących domeny
Red Candy na określoną stronę w witrynie Joomla!. W tym przykładzie
przekierowujemy wszystkie żądania do `www.redjohnsoncandy.com` na stronę
kategorii w układzie bloga. Wcześniej należałoby przypisać do tej pozycji
menu szablon „red cand  y”, aby stworzyć wrażenie oddzielnej witryny.
```
#The following rule works, but it changes which domain name displays.
RewriteCond %{HTTP_HOST} ^(www\.)?redjohnsoncandy\.com$
RewriteRule (.*) http://www.yellowjohnsoncandy.com/index.php?option=com_content&view=category&layout=blog&id=3&Itemid=12 [R=301,L]
```

To działa — ale od razu widać wadę tego rozwiązania. Chociaż użytkownik
pomyślnie przegląda witrynę Red Candy, nadal będzie widzieć nazwę domeny
Yellow Candy. Niestety, jeśli używasz jednocześnie pliku .htaccess
i parkowania domeny (technicznie rzecz biorąc, przekierowania), jest to
konieczne, aby uniknąć utworzenia PĘTLI.

#### Opcja nr 2: Utworzenie przekierowania za pomocą nagłówka PHP

To rozwiązanie pozwala zachować dla odwiedzającego wrażenie korzystania
z oddzielnych domen/witryn. Zamiast używać pliku .htaccess (Apache) do
przekierowania, używamy jednego z szablonów witryny.

W tym przykładzie domeną bazową jest `www.redjohnsoncandy.com`. Utworzyłeś
szablon dla tego obszaru o nazwie *Red Template*. Sztuczka polega na
otwarciu pliku index.php szablonu „Red Template” i dodaniu poniższego kodu
**jako absolutnie pierwszych wierszy** głównego pliku index.php instalacji.

```php
<?php
$domain = $_SERVER["HTTP_HOST"];
$uri = $_SERVER["REQUEST_URI"];
$url = $domain . $uri;

if (($url == "redjohnsoncandy.com/") ||
   ($url == "www.redjohnsoncandy.com/")) {
   header("Status: 301 Moved Permanently");
   header("Location: http://www.redjohnsoncandy.com/index.php?option=com_content&view=category&layout=blog&id=3&Itemid=12");
}
?>
```

Oto zaleta tego rozwiązania: odwiedzający zostanie teraz przekierowany na
odpowiednią stronę *Red Site*, do której przypisano szablon *Red Template*,
**wyłącznie** w przypadku, gdy trafił na domenę „red site”. W przeciwnym
razie warunkowa reguła PHP zostanie pominięta i załaduje się witryna
Yellow Site.

Należy pamiętać, aby uwzględnić również URI (adres URL następujący po
samej domenie), dzięki czemu można wykonywać przekierowania w ramach tej
samej domeny. Gdy URI jest niewidoczne w adresie URL, zmienna przyjmuje
wartość „/”. Dlatego należy porównać czysty adres URL ze znakiem „/” na
końcu. W ten sposób będzie można wykonywać przekierowania 301 w ramach
tej samej domeny. W przeciwnym razie utworzysz nieskończoną pętlę procesu
przekierowywania.

#### Opcja nr 3: Utworzenie przekierowania za pomocą nagłówka PHP dla wielu domen z przekierowaniami poszczególnych domen do niestandardowych szablonów

Rozwiązanie dla jednej przestrzeni internetowej z różnymi domenami i jedną
instalacją Joomla!, które — w zależności od domeny, na którą trafi
użytkownik — przekierowuje go do innej strony domyślnej. Wklej poniższy
kod PHP **jako absolutnie pierwszą rzecz** w głównym pliku index.php
instalacji. Aby przypisać inną domenę, po prostu skopiuj/wklej funkcję
„if” i edytuj ją, używając wartości drugiej domeny w ten sam sposób.
Ponadto, aby skonfigurować widoki szablonów, trzeba będzie przypisać różne
aliasy elementów/odnośników modułów oraz skonfigurować widoki szablonów
w menedżerze szablonów Joomla!. Ustawienie aliasu jest wymagane podczas
korzystania z ustawień SEF.
```php
<?php
$domain = $_SERVER["SERVER_NAME"];
$requri = $_SERVER['REQUEST_URI'];
if (($domain == "www.example.de" && $requri == "/" ||
   $domain == "example.de"))  {
   header("Status: 301 Moved Permanently");
   header("Location: http://www.example.de/index.php?option=com_content&view=article&id=6");
}
?>
```

*Przetłumaczone przez openai.com*