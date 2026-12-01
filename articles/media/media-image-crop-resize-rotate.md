<!--
{
    "source": "https://docs.joomla.org/J4.x:Media:_Image_Crop_Resize_Rotate",
    "title": "Przycinanie, zmiana rozmiaru i obracanie obrazu",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Po przesłaniu obrazu możesz zauważyć, że występuje z nim problem. Typowe problemy obejmują:

- Obraz jest zdecydowanie za duży.
- Interesujący fragment obrazu zajmuje niewielki obszar.
- Obraz jest obrócony o 90 stopni.

Są to problemy, które może obsłużyć komponent Media.

Jako przykład poniższy obraz przedstawia grupę zwierząt, która jest nieco
za duża do zamierzonego zastosowania. Można ją przyciąć lub zmienić jej rozmiar.

![Obraz zwierząt](../../../pl/images/media/media-image-crop-resize-rotate/01-media-crop-serengeti.png)

## Przycinanie

Narzędzie przycinania umożliwia przeciągnięcie w celu zdefiniowania obszaru przycięcia. Jest to nieco
trudne. Najpierw ustaw współczynnik proporcji lub None, zależnie od potrzeb. Następnie kliknij i przeciągnij
rogi albo górną, dolną lub dowolną boczną krawędź pola wyboru, które jest
obrysowane na niebiesko. Możesz przeciągnąć wnętrze pola wyboru, aby przenieść je i
wyśrodkować główny obiekt. Możesz także ręcznie dostosować przesunięcia osi X i Y
oraz szerokość i wysokość.

Przyjrzyj się uważnie zrzutowi ekranu, a zobaczysz obrys pola wyboru
obszaru, który ma zostać uwzględniony w proponowanym przycięciu.

Selektor jakości wskazuje, jak duża kompresja powinna zostać zastosowana.
Przy zbyt dużej kompresji rozmiar obrazu w bajtach będzie zbyt mały. Przy zbyt małej
kompresji jakość wyświetlania obrazu będzie słaba. **Ostrzeżenie o błędzie:** Obecnie
element sterujący jakością nie działa. W rezultacie zmodyfikowany obraz może być większy,
niż jest to konieczne, czasami znacznie większy niż oryginał!

Po zakończeniu wybierz przycisk *Save* na pasku narzędzi.

Nowo przycięty obraz zostanie zapisany. **Nie ma funkcji cofania!** W widoku
przycinania pole przycięcia i wartości w polach przycinania będą nieprawidłowe (kolejny błąd?)
ale przycięcie zostało wykonane, więc przejdź dalej.

## Zmiana rozmiaru

Aby zmienić rozmiar obrazu, wybierz odpowiednią szerokość. Wysokość zmieni się tak,
aby zachować współczynnik proporcji oryginalnego obrazu.

## Obracanie

Jeśli obraz jest obrócony o 90 stopni, wybierz kartę Rotate i
odpowiedni kąt.

*Przetłumaczone przez openai.com*