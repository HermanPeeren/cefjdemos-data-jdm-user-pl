<!--
{
    "source": "https://docs.joomla.org/Help4.x:Components_Privacy_Outline",
    "title": "Zarys prywatno\u015bci",
    "description": " ",
    "author": ""
}
-->

## Zawartość

Pakiet narzędzi prywatności Joomla składa się z następujących elementów:

- **Komponent administratora** Zarządza żądaniami użytkowników dotyczącymi prywatności informacji.
- **Moduł — Panel prywatności** Umieszcza panel prywatności na pulpicie strony głównej.
- **Moduł — Żądania prywatności** Umieszcza panel żądań prywatności na
  panelu prywatności.
- **Moduł — Status prywatności** Umieszcza panel statusu prywatności na
  panelu prywatności.
- **Pozycja menu — Utwórz żądanie** Wyświetla formularz do wyświetlania
  żądania informacji. Do utworzenia.
- **Plugin — System — Zgoda na prywatność** Dodaje pola zgody do formularzy
  zawierających dane osobowe, takich jak formularz rejestracji. Do włączenia.
- **Plugin — Użytkownik — Warunki** Żąda zgody użytkownika na
  warunki korzystania z witryny. Do włączenia.
- **Plugin — Treść — Potwierdzenie zgody** Dodaje wymagane pole wyboru do
  formularza, na przykład podstawowego formularza kontaktowego. Do włączenia.
- **Plugin — Prywatność — Różne** Dodatkowe pluginy, domyślnie włączone,
  bez istotnych parametrów do ustawienia.

Po zainstalowaniu pakiet narzędzi prywatności jest gotowy do użycia przez
administratora bez włączania pluginów ani tworzenia pozycji menu.

## Przebieg pracy

Oto typowa sekwencja zdarzeń:

- Wpływa żądanie informacji. Musi zawierać prawidłowy adres e-mail
  podmiotu danych. Podmiot danych nie musi być zarejestrowanym użytkownikiem.
  Na przykład podmiot danych może być kontaktem dodanym przez administratora.
- Jeśli wiadomość nie została przesłana przez podmiot danych za pośrednictwem
  formularza danych osobowych witryny:
  - Administrator przechodzi do
    **Użytkownicy → Prywatność → Żądania → Nowe**, aby utworzyć nowe
    żądanie informacji. Na podany adres e-mail zostaje wysłana wiadomość
    z zaproszeniem do potwierdzenia, że jest to autentyczne żądanie.
- Jeśli wiadomość została przesłana za pośrednictwem formularza danych osobowych
  witryny, do podmiotu danych automatycznie wysyłana jest wiadomość z prośbą
  o potwierdzenie.
- Podmiot danych wybiera odnośnik w wiadomości e-mail, aby otworzyć formularz
  potwierdzenia. Po przesłaniu formularza podmiot danych widzi wiadomość
  z potwierdzeniem.
- Administrator widzi, że na pasku tytułu znajdują się oczekujące wiadomości
  prywatne. Zostanie również wysłana systemowa wiadomość e-mail.
- Administrator przechodzi do **Użytkownicy → Prywatność → Żądania** i
  widzi, że status żądania zmienił się na **Potwierdzone**.
- W przypadku żądania eksportu danych dostępne są sąsiadujące przyciski Eksportuj
  i E-mail.
  - Administrator wybiera przycisk Eksportuj, aby wyświetlić dane, które mają
    zostać wyeksportowane. Są one w formacie XML, ale w przeglądarce Firefox
    są wyświetlane w czytelny sposób.
  - Administrator wybiera przycisk E-mail, aby wysłać wyeksportowane dane
    do podmiotu danych.
- W przypadku żądania usunięcia danych dostępny jest sąsiadujący przycisk Usuń.
  - Administrator wybiera przycisk Usuń, aby zanonimizować dane użytkownika.
    Użytkownik nie może już się zalogować.
- Wybierz adres e-mail podmiotu danych, aby otworzyć formularz Przegląd
  żądania informacji.
- Wybierz przycisk Zakończ na pasku narzędzi.
- Lista żądań informacji pokazuje status Zakończone, a przyciski działań
  znikają.

Należy pamiętać, że ten pakiet nie wyświetla formularza uprawnień dotyczących plików cookie.

*Przetłumaczone przez openai.com*