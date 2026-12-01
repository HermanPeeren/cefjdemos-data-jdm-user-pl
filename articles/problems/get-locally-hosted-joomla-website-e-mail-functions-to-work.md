<!--
{
    "source": "https://docs.joomla.org/Get_locally_hosted_Joomla!_website_e-mail_functions_to_work",
    "title": "E-mail na lokalnym ho\u015bcie",
    "description": " ",
    "author": ""
}
-->

## Hosting lokalny

Większość dostawców usług internetowych blokuje port 25, więc nie można wysyłać
wiadomości e-mail z własnego serwera SMTP na komputerze. Ma to na celu blokowanie
spamerów. Jeśli nie zamierzasz rozsyłać spamu, możesz użyć serwera pocztowego
swojego dostawcy usług internetowych.

Aby korzystać z funkcji poczty e-mail za pośrednictwem serwera SMTP dostawcy usług internetowych,
nawet jeśli hostujesz własną witrynę Joomla na własnym komputerze, zaloguj się do witryny Joomla
jako superużytkownik i przejdź do karty **Serwer** na stronie **Konfiguracja globalna**. W sekcji **Poczta**
dane powinny wyglądać następująco:

    E-mail nadawcy: someone@example.com (zwykle Twój)
    Nazwa nadawcy: SomeName

    Program pocztowy: SMTP
    Host SMTP: smtp.charter.net (cokolwiek wskaże Ci dostawca usług internetowych jako serwer SMTP)
    Ścieżka Sendmail: /usr/sbin/sendmail
    Port SMTP: 25
    Zabezpieczenia SMTP: STARTTLS
    Uwierzytelnianie SMTP: Tak (lub Nie)
    Nazwa użytkownika SMTP: johndoe (nazwa użytkownika jednego z kont e-mail u dostawcy usług internetowych)
    Hasło SMTP: trr33459 (hasło do jednego z kont e-mail u dostawcy usług internetowych)
Wyślij wiadomość testową, aby sprawdzić, czy wszystko działa.

Nazwa użytkownika SMTP, hasło i host to te same pola, które wprowadza się podczas dodawania
konta w programie Outlook Express, Eudora lub dowolnym innym kliencie poczty e-mail używanym
na komputerze.

Możesz napotkać problemy z rozszerzeniami, które zmieniają adres *Od*
w wysyłanych wiadomościach e-mail. Na przykład rozszerzenie ProjectFork
czasami wysyła wiadomości e-mail tak, jakby pochodziły od osoby kontrolującej
projekt. Może to powodować problemy, ponieważ niektóre serwery SMTP dostawców usług internetowych
nie zezwalają na adres „od”, który nie odpowiada nazwie użytkownika (np.
Rogers w Kanadzie). Zostanie wyświetlony komunikat podobny do tego:
„PHPMAILER_FROM_FAILEDname@whatever.com”. Obejściem tego problemu jest upewnienie się,
że zawsze używasz prawidłowego adresu e-mail swojego dostawcy usług internetowych dla użytkowników.

*Przetłumaczone przez openai.com*