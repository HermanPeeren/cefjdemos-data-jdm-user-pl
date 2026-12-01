<!--
{
    "source": "https://docs.joomla.org/Verifying_permissions",
    "title": "Uprawnienia do plik\u00f3w: Linux",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Poniższe informacje dotyczą serwerów opartych na systemie Linux. Jeśli Twój
serwer internetowy działa w oparciu o system Microsoft Windows (IIS), zobacz
[Uprawnienia: Windows](jdocmanual?article=user/test-installations/permissions-windows).

W zależności od konfiguracji zabezpieczeń serwera internetowego zalecane
uprawnienia domyślne to:

- 755 dla katalogów
- 644 dla plików
- 444 dla pliku `configuration.php` (gdy zmiana konfiguracji globalnej
  zostanie zapisana, Joomla najpierw zmienia uprawnienia na 644, zapisuje zmianę,
  a następnie ponownie zmienia uprawnienia na 444)

<div class="alert alert-warning">
Ostrzeżenie!

Nigdy nie używaj 777, chyba że wiesz, co robisz! Nie używaj rozszerzeń, które
wymagają uprawnień 777!
</div>

## Jak sprawdzić uprawnienia

Dostępnych jest wiele metod wyświetlania i zmieniania uprawnień plików lub
folderów witryny. Przeglądarka plików w panelu sterowania hostingu lub typowy
program [File Transfer Protocol (FTP)](https://en.wikipedia.org/wiki/File_Transfer_Protocol)
powinny udostępniać metodę wyświetlania i zmiany uprawnień plików i folderów.
Wiersz poleceń jest dobrym rozwiązaniem dla osób, które mają dostęp do terminala
i znają polecenia systemowe.

W zależności od używanego narzędzia powinien pojawić się widok podobny do tego
na poniższym obrazie, przedstawiającym część głównego systemu plików Joomla
w cPanelu:

![weryfikowanie uprawnień w cPanelu](../../../en/images/test-installations/permissions-linux/01-verifying-permissions-cpanel.png)

Uprawnienia znajdują się skrajnie po prawej stronie i są poprzedzone zerem,
wskazującym, że są to liczby ósemkowe. Powinien być dostępny formularz do zmiany
uprawnień jednego lub większej liczby wybranych elementów:

![zmienianie uprawnień w cPanelu](../../../en/images/test-installations/permissions-linux/02-verifying-permissions-cpanel-change.png)

W oknie terminala uprawnienia plików i folderów są wyświetlane jako grupy liter,
a nie liczb (początkowe `d` wskazuje, że element jest katalogiem):

```sh
drwxr-xr-x   20 ceford  staff     640 14 Oct 22:23 components
-r--r--r--    1 ceford  staff    3485 27 Oct 06:56 configuration.php
drwxr-xr-x    2 ceford  staff      64 20 Oct 14:21 files
-rw-r--r--    1 ceford  staff    6899 30 Sep 09:27 htaccess.txt
drwxr-xr-x   15 ceford  staff     480 24 Oct 12:19 images
```

## Liczby uprawnień

W widoku uprawnień w postaci 777 każda cyfra ósemkowa odpowiada trzem literom
dla trzech różnych grup użytkowników:

- Pierwsza cyfra = właściciel (właściciel elementu — `ceford` na powyższej liście wiersza poleceń)
- Druga cyfra = grupa (grupa mająca dostęp — `staff` na powyższej liście)
- Trzecia cyfra = inni (wszyscy pozostali użytkownicy tego komputera)

## Znaczenie liczb

Każda cyfra ósemkowa jest sumą przyznanych uprawnień:
```sh
     r = Read    = 4
     w = Write   = 2
     x = Execute = 1
```

Dodaj liczby dla każdego uprawnienia wymaganego przez daną grupę użytkowników:

| „Ósemkowe” \# | (r) odczyt | (w) zapis | e(x) wykonanie | Użytkownik, grupa lub inni |
|------------|--------|---------|-----------|-------------------------|
| 0          | nie    | nie      | nie        | `---` 0+0+0 = 0         |
| 1          | nie    | nie      | tak       | `--x` 0+0+1 = 1         |
| 2          | nie    | tak     | nie        | `-w-` 0+2+0 = 2         |
| 3          | nie    | tak     | tak       | `-wx` 0+2+1 = 3         |
| 4          | tak    | nie      | nie        | `r--` 4+0+0 = 4         |
| 5          | tak    | nie      | tak       | `r-x` 4+0+1 = 5         |
| 6          | tak    | tak     | nie        | `rw-` 4+2+0 = 6         |
| 7          | tak    | tak     | tak       | `rwx` 4+2+1 = 7         |

## Przykłady

- 755 to rwx (właściciel), r-x (grupa) i r-x (inni), czyli innymi słowy
  wszyscy mogą odczytywać i wykonywać (uruchamiać), ale tylko właściciel
  (Ty) może wprowadzać zmiany w pliku. Po połączeniu wygląda to tak:
  `-rwxr-xr-x`. Jest to normalne ustawienie dla folderów.
- 644 to rw-, r--, r--, czyli WSZYSCY mogą odczytywać plik, ale tylko właściciel
  może zapisywać w pliku, lub `-rw-r--r--`. Jest to normalne ustawienie dla plików.
- 777 lub `-rwxrwxrwx` oznacza, że WSZYSCY mogą odczytywać, zapisywać i wykonywać DOWOLNY plik
  <div class="alert alert-warning">
  Jest to coś, na co **NIGDY** nie chcesz zezwalać na swoim serwerze/witrynie,
  chyba że masz absolutną pewność, że wiesz, co robisz.
  </div>

Uprawnienia są używane zarówno dla katalogów, jak i plików, dlatego możesz
zobaczyć `drwxr-xr-x`, gdzie `d` oznacza katalog.

Aby uzyskać pełne wyjaśnienie, przeczytaj artykuł Wikipedii na temat
[uprawnień systemu plików](https://en.wikipedia.org/wiki/Filesystem_permissions)

*Przetłumaczone przez openai.com*