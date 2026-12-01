<!--
{
    "source": "https://docs.joomla.org/J4.x:Hosting_Setup",
    "title": "Hosting cPanel",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

## Hosting cPanel

Po zalogowaniu się do usługi hostingowej cPanel zobaczysz:

![panel sterowania hostingu cPanel](../../../en/images/hosting/cpanel-hosting/01-cpanel-hosting.png)

### Konfiguracja bazy danych

Panel Databases służy do utworzenia bazy danych i użytkownika bazy danych dla Joomla.

Wybierz element MySQL Databases i wprowadź nazwę bazy danych w formularzu. Pierwsza część formularza jest zdefiniowana wstępnie. Reszta zależy od Ciebie. Nazwa powinna być krótka i być może nieoczywista — na przykład *jblog*.

W tym samym formularzu przejdź do sekcji *Add New User*. Wprowadź nazwę użytkownika. Może to być dowolna nazwa. Zostanie użyta w pliku konfiguracyjnym Joomla, więc nie musisz jej zapamiętywać. Użyj generatora haseł, aby utworzyć trudne do zapamiętania hasło, i skopiuj je do edytora tekstu — będzie potrzebne podczas instalacji Joomla.

W tym samym formularzu przejdź do sekcji *Add User to Database*. Z list rozwijanych wybierz utworzonego użytkownika i utworzoną bazę danych, a następnie kliknij przycisk Add. Zostanie otwarty formularz Manage Privileges. Zaznacz pole wyboru *All Privileges*, a następnie kliknij przycisk *Make Changes*.

To wszystko — masz teraz bazę danych gotową do instalacji Joomla.

### Przesyłanie plików źródłowych Joomla

W pewnym momencie pobierzesz plik zip z kodem źródłowym Joomla na swój laptop lub komputer stacjonarny. Teraz musisz zdecydować, jak zorganizować swoją witrynę. Katalogiem głównym witryny jest folder *public_html*. Możesz umieścić w nim Joomla. Uniemożliwi Ci to jednak korzystanie z innej aplikacji w tej samej witrynie. Możesz na przykład mieć dwie całkowicie oddzielne instalacje Joomla: jedną produkcyjną (publicznie dostępną) i jedną testową (prywatną). Możesz więc utworzyć folder w *public_html*, na przykład o nazwie *j4*, i przesłać do niego Joomla. Możesz też utworzyć inny folder o nazwie *j4test* i umieścić w nim kolejną kopię Joomla. Poniższa ilustracja przedstawia taką konfigurację z dwiema witrynami Joomla.

![menedżer plików hostingu cPanel](../../../en/images/hosting/cpanel-hosting/02-cpanel-file-manager.png)

Po wybraniu struktury wybierz wybrany folder Joomla w File Manager i kliknij przycisk Upload. W formularzu przesyłania wybierz plik zip z kodem źródłowym Joomla na lokalnym komputerze, aby przesłać go do wybranego folderu. Po przesłaniu wróć do File Manager, wybierz plik *zip* i kliknij przycisk Extract. Po rozpakowaniu możesz wybrać i usunąć plik *zip*.

To wszystko! Możesz teraz zainstalować Joomla.

*Przetłumaczone przez openai.com*

