<!--
{
    "source": "https://docs.joomla.org/Monitoring_Server_Health",
    "title": "Monitorowanie stanu serwera",
    "description": " ",
    "author": ""
}
-->

Nawet jeśli masz fantastycznie zoptymalizowaną witrynę, jeśli serwer,
na którym jest hostowana, nie działa prawidłowo, nie będzie się dobrze
ładować u odwiedzających. Dlatego zaleca się, nawet w przypadku
korzystania z hostingu współdzielonego, używanie jednego z wielu
systemów umożliwiających śledzenie czasu dostępności i czasu odpowiedzi,
a najlepiej także wysyłających alerty w przypadku problemów.
[Pingdom](https://www.pingdom.com/) oferuje bezpłatny okres próbny,
który umożliwia monitorowanie jednej witryny — idealnie nadaje się do
śledzenia jej działania.

## Monitorowanie stanu serwera w Google Analytics

W Google Analytics możesz również wyświetlać czas odpowiedzi serwera i
śledzić go w czasie. W tym przypadku możemy zaobserwować znaczne
wydłużenia czasu odpowiedzi (co oznaczałoby wolniejsze ładowanie witryn
na serwerze), a także znaczące ulepszenia, które skutkowałyby krótszym
czasem ładowania. Jeśli spojrzysz na wykres w ujęciu czasowym, powinno
być możliwe powiązanie niektórych wzrostów i spadków z wydarzeniami,
które miały miejsce — na przykład w tym przypadku z przejściem do
szybszego środowiska hostingowego, atakiem typu Denial of Service,
dużym obciążeniem spowodowanym udostępnianiem witryny hostowanej na
serwerze przez celebrytę oraz zmniejszeniem obciążenia po przeniesieniu
klientów intensywnie korzystających z zasobów na ich własne serwery
hostingowe.

![Czasy ładowania stron w Sitespeed](../../../en/images/performance/monitoring-server-health/01-monitoring-site-speed.png)

Możliwe jest również wyświetlenie tych danych z nakładką mapy —
pokazuje ona, w których krajach występują problemy z czasem ładowania
stron.

![Czasy ładowania stron w Sitespeed](../../../en/images/performance/monitoring-server-health/02-monitoring-site-speed-by-country.png)

Tego rodzaju informacje mogą pomóc w identyfikowaniu rozwijających się
problemów, jednak jeśli zarządzasz własnymi serwerami, powinieneś
zaangażować administratora serwera, który może zarządzać tym za pomocą
specjalnie stworzonego systemu, takiego jak pakiet open source
[Nagios](https://www.nagios.org/).

## Panel wydajności witryny

Podobnie jak w przypadku innych danych, dostępny jest również gotowy
panel wydajności witryny, który możesz dodać do swojego konta Analytics,
aby uzyskać wszystkie najważniejsze informacje. Do tych paneli możesz
także dodawać widżety i dostosowywać je tak, aby były wyświetlane w
preferowanym przez Ciebie formacie. Nie są one ustalone na stałe.

![Panel wydajności witryny](../../../en/images/performance/monitoring-server-health/03-performance-dashboard.png)

*Przetłumaczone przez openai.com*

