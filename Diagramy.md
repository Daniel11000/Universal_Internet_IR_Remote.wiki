# Diagramy

<br>

Diagramy przedstawiające strukturę projektu

<br>

## Schemat Połączeń
W skład części sprzętowej wchodzą mikrokontroler ESP-32S, moduł nadajnika 
podczerwieni Iduino ST1087 oraz moduł odbiornika podczerwieni Iduino ST1089.
<br>
<img width="934" alt="Strona_1_(2)" src="https://github.com/Daniel11000/Projekt_Dyplomowy_Inzynierski/assets/116223576/781d726a-fcc3-4e4c-816c-133a8d937168">
<br>
Jak widać schemat połączeń nie jest skomplikowany. Zastanawiać może jedynie czemu 
piny TX2 i RX2 są połączone. 
<br>
Jest tak dlatego, że funkcja odbierająca sygnały IR korzysta z wbudowanych metod biblioteki _IRremote_ takich jak _decode_, które dekoduje 
otrzymany sygnał IR. Następnie dane te wypisywane są na port szeregowy - Serial. Niestety 
biblioteka ta nie przewiduje możliwości wpisania zdekodowanych danych do zmiennej. 
Dlatego dane te są przesyłane na drugi port szeregowy - Serial2 (port TX2), oraz od razu 
odczytywane z niego  (z portu RX2), dlatego TX2 jest połączony z RX2 (co było widoczne 
wyżej na schemacie połączeń). Dane odczytane z Serial2 są zapisywane do zmiennych 
podanych w argumentach funkcji.

<br> 

<br>

## Schemat połączeń między modułami projektu
Koncepcja całego projektu polega na komunikacji pomiędzy aplikacją, a fizycznym 
urządzeniem. Użytkownik ma do dyspozycji część aplikacji służącą do interakcji z nim. 
Aplikacja ta łączy się z urządzeniem fizycznym (ESP wraz z modułami dodatkowymi) oraz z 
bazą danych. Te zależności przedstawia poniższy diagram.
<br>
<img width="2149" alt="Strona_2" src="https://github.com/Daniel11000/Projekt_Dyplomowy_Inzynierski/assets/116223576/168d3d5e-7cba-4a71-9be9-a2c5031224c9">

<br>

<br>

## Struktura Aplikacji internetowej
Poniższy diagram przedstawia strukturę całej aplikacji internetowej. Widać na nim relacje 
pomiędzy poszczególnymi podstronami. Strzałki pokazują z której podstrony można przejść 
do której (do strony głównej – index.php można przejść będąc na każdej podstronie 
przeznaczonej dla użytkownika, lecz w celu poprawy czytelności na diagramie nie ma 
strzałek skierowanych w stronę strony głównej wychodzących od każdego niebieskiego 
prostokąta). Przerywana strzałka idąca od get_data_from_Device.php do remote_edt.php
oznacza, że użytkownik zostanie przekierowany automatycznie.
Na diagramie można zobaczyć różne figury oraz różne kolory. Niebieskie prostokąty 
oznaczają podstrony dostępne dla użytkownika. Pomarańczowe prostokąty oznaczają 
podstrony służące do komunikacji z ESP. Jasno niebieskie kółka oznaczają tabelę 
action_table z bazy danych (która pełni rolę pośrednika pomiędzy podstronami dla 
użytkownika, a podstronami dla ESP). 
17
W lewym górnym rogu diagramu można zauważyć connect.php oraz connectPDO.php. Są 
to pliki zawierające zmienne z adresem hosta, nazwą użytkownika bazy danych, hasłem do 
bazy danych oraz nazwą bazy danych. Dane te są „wyjęte” do osobnych plików, aby podczas 
zmiany np. hostingu nie trzeba było edytować wszystkich 10 podstron, tylko te 2 pliki, do 
których tamte podstrony się odwołują.
<br>
<img width="1668" alt="Strona_3" src="https://github.com/Daniel11000/Projekt_Dyplomowy_Inzynierski/assets/116223576/d585458b-5bd5-46d1-84d0-5195988104e6">
<br>



<br>

<br>


## Diagram przedstawiający sekwencje w ESP
Poniższy diagram przedstawia sekwencje kroków, które są wykonywane przez ESP.
<br>
<br>
![ESP_Action_Diagram_whiteBG](https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/96008a15-2493-4560-a55e-b76fd6b898b8)
<br>
<br>

<br>
<br>

## Diagramy przedstawiające pełnione funkcje przez różne części aplikacji
Poniższe diagramy przedstawiają związki między różnymi komponentami w systemie podczas realizowania najważniejszych funkcji.
<br>
<br>
### Tworzenie nowego pilota
Poniższy diagram przedstawia związki między różnymi komponentami w systemie gdy użytkownik tworzy nowy pilot.
![Component_Diagram__Create_new_remote](https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/15c4ea19-a0d0-4277-b61b-43b8956230de)
<br>
<br>
### Dodawnie nowego przycisku
Poniższy diagram przedstawia związki między różnymi komponentami w systemie gdy użytkownik dodaje nowy przycisk do pilota.
![Component_Diagram__Add_button_to_remote_](https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/bcc15456-85f6-4d81-9ffc-b45116fdbdc5)
<br>
<br>
### Wysyłanie sygnału IR do urządzenia
Poniższy diagram przedstawia związki między różnymi komponentami w systemie gdy użytkownik wysyła sygnał do urządzenia końcowego.
![Component_Diagram__Send_IR_Code](https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/aa7722bd-f447-4d52-b7f6-e17d9f4b9e97)

<br>
<br>













