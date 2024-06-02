# Realizacja Projektu

<br>

Projekt składa się z dwóch głównych części. Pierwszą z nich jest część sprzętowa, a 
drugą część internetowa. 
Część sprzętowa składa się z płytki ESP-32 oraz z dwóch modułów dodatkowych: 
nadajnika podczerwieni oraz odbiornika podczerwieni. 
W skład części internetowej wchodzą baza danych oraz aplikacja internetowa. Aplikacja ta 
składa się z 10 różnych podstron. Sześć z nich jest widoczne dla użytkownika, natomiast 
cztery służą do komunikacji z ESP. 
Jeśli chodzi o część sprzętową, to wystarczy tylko podłączyć ją do zasilania. Nie trzeba nic 
naciskać, czy przełączać. Wszystkim steruje się za pomocą aplikacji internetowej. 
Jeśli chodzi o działanie aplikacji internetowej, to jej koncepcja polega na tworzeniu 
pilotów (które zapisywane są jako osobne tabele w bazie danych), a w tych pilotach można 
dodawać przyciski (które są krotkami w tabeli danego pilota). 
W bazie danych znajduje się jeszcze jedna tabela, która nie jest wyświetlana wraz z 
pilotami. Nazywa się ona _**action_table**_ i służy ona jako pośrednik między podstronami 
służącymi do komunikacji z ESP, a podstronami przeznaczonymi dla użytkownika. 

<br>
<br>

## Aplikacja internetowa
Aplikacja internetowa składa się z dwóch części. Pierwsza część służy do interakcji z 
użytkownikiem, druga natomiast do wymiany informacji z ESP i jest niedostępna dla 
użytkownika. Diagram przedstawiający relacje pomiędzy podstronami aplikacji internetowej znajduje się w rozdziale "_**Struktura Aplikacji internetowej**_" w zakładce "**Diagramy**". 
Kod aplikacji internetowej znajduje się w repozytorium „_**Aplikacja_Internetowa**_”, a następnie w katalogu „_**public_html**_”.

<br>
<br>

### Przegląd zastosowanych rozwiązań 
Aplikacja internetowa została zrealizowana w formie strony internetowej napisanej w php. 
Za jej część estetyczną odpowiadają kaskadowe arkusze stylów – CSS. Zawarte są w nich 
zarówno wygląd poszczególnych klas elementów, oraz to jak mają się one zachować po 
najechaniu na nie myszką. Dodano także plik CSS zawierający ikonki fontello w formie 
czcionki wektorowej. Użyte  zostały one między innymi na przyciskach nawigacyjnych na  
czarnym pasku. Użyto także jednego skryptu, który pełni funkcję wyłącznie estetyczną. Gdy 
przewija się długą stronę w prawym dolnym rogu pojawia się ikonka ze strzałką w górę, a po 
jej naciśnięciu strona przewija się płynnie na samą górę. Za to właśnie odpowiada ten skrypt – 
za płynne przewijanie strony.

<br>
<br>

### Komunikacja między podstronami użytkownika, a podstronami do komunikacji z ESP
Aplikacja składa się z 10 podstron, sześć jest dla części przeznaczonej do interakcji z 
użytkownikiem, a cztery dla części przeznaczonej do komunikacji z ESP.  
W komunikacji między stronami użytkownika, a stronami do komunikacji z ESP 
pośredniczy tabela **action_table** z bazy danych. Po wydaniu przez użytkownika polecenia, 
strona odpowiednio modyfikuje dane w tej tabeli. ESP (które cały czas monitoruje strony 
wypisujące dane z tej tabeli) po wykryciu odpowiednich danych wykonuje określoną 
czynność, a po jej wykonaniu wysyła dane do odpowiedniej strony odpowiedzialnej za 
odebranie tych danych. Strona ta następnie modyfikuje dane w tabeli **action_table**, co 
odczytuje strona użytkownika.

<br>
<br>

### Komunikacja w obrębie podstron użytkownika
Przekazywanie danych między stronami przeznaczonymi dla użytkownika wygląda 
zupełnie inaczej. Dane przekazywane są jako zmienne w adresie strony. Na przykład po 
wybraniu na stronie głównej pilota o nazwie **„test”** użytkownik przechodzi do strony za 
pomocą której można nadać sygnały IR wybranego przycisku z tego pilota.
<br>
<p align="center">
<img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/4294e1bb-bed9-4b87-86c8-244bb0d0837a" />
</p>

**<p align="center"> Przekazywanie zmiennych w linku </p>**

<br>
Powyższy rysunek przedstawia jak wygląda adres, w którym przekazano dane. Najpierw jest adres strony, następnie po znaku „ / ” jest plik, który zawiera treść strony (zaznaczony na zielono), następnie po znaku zapytania „ ? ” podawane są zmienne. Na obrazku w czerwonej ramce jest przekazana jedna zmienna o nazwie „table” o wartości „test”.
<br>
Zmienne przesłane w linku są odbierane przez stronę (w tym przypadku stronę remote.php) za pomocą superglobalnej zmiennej $_GET .
<br>
<br>
<p align="center">
  <img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/3bc97061-5d7c-4ede-a914-f3246f5522d1" />
</p>

**<p align="center"> Fragment kodu php odbierający dane za pomocą $_GET </p>**
<br>
Powyższy rysunek przedstawia fragment kodu php, który odbiera dane przesłane w linku. Funkcja warunkowa **if** sprawdza czy występuje przekazanie zmiennej. Jeśli występuje, to do zmiennej **table_name** wpisywana jest wartość występująca po „_table_” i znaku równości „ = ”.
<br>
W linku do strony można przekazać jednocześnie wiele zmiennych. Oddziela się je wtedy znakiem „ **&** ”.   Wygląda to wtedy w następujący sposób: 
<br>
**<p align="center"> ADRES_STRONY_NA_HOSTINGU/strona.php?imie=NAME&nazwisko=SURNAME </p>**
<br>
Odbiór takich danych przez stronę do której są one przekazywane także wygląda bardzo podobnie. Dla powyższego przykładu wyglądał by on tak jak na poniższym obrazku.
<br>
<br>
<p align="center">
<img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/da14ffe7-01f6-427b-a3eb-970874fdef70" />
</p>

**<p align="center"> Przykładowy fragment kodu php odbierający dane z przytoczonego przykładu </p>**

<br>
<br>

## Baza Danych
Ważną częścią całego projektu jest baza danych. Oprócz tego, że przechowywane są w niej 
dane, to pośredniczy ona w wymianie danych między częścią aplikacji internetowej 
przeznaczonej dla użytkownika, a częścią przeznaczoną do komunikacji z ESP. 
Zapytanie tworzące strukturę tabel można znaleźć w repozytorium w katalogu 
„_**Baza_Danych**_”. 

<br>
<br>

### Tabele przechowujące dane
Podstawową funkcją całego projektu jest zapisywanie sygnałów IR z przycisków pilota 
oraz wysyłanie ich. Zapisany sygnał danego przycisku w pilocie zawierający wszystkie dane 
niezbędne do odtworzenia tego sygnału przez urządzenie w aplikacji nazwany jest również 
przyciskiem. Takie zapisane przyciski grupowane są w zbiory nazwane w aplikacji pilotami 
(zupełnie tak jak w rzeczywistości – gdzie pilot zawiera przyciski wysyłające określone 
sygnały). 
W bazie danych tabela reprezentuje pilota, natomiast przyciski w pilocie są 
poszczególnymi krotkami w tej tabeli. Im więcej pilotów utworzy użytkownik, tym więcej 
tabeli będzie w bazie danych, natomiast im więcej przycisków użytkownik zapisze w danym 
pilocie, tym więcej rekordów zawierać będzie dana tabela. 
Poniższe rysunki to widoki strony panelu **phpMyAdmin** z hostingu strony. 
<br>
<br>
<p align="center">
  <img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/4fbce901-c387-4090-9ea8-f2d785f0c006" />
</p>

**<p align="center"> Struktura tabeli z danymi </p>**

<br>
<br>
<p align="center">
<img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/ccc5a9b4-488d-4bd1-95d6-11ae312d99b6" />
</p>

**<p align="center"> Klucze tabeli z danymi </p>**

<br>

Pierwszy rysunek przedstawia strukturę tabeli. Kluczem głównym jest pole **button_id**. Jest ono unikatowe dla każdej krotki oraz jest automatycznie inkrementowane, dzięki czemu dodając przycisk do pilota (krotkę do tabeli) użytkownik nie musi go wpisywać, tylko wypełnia się samo. Wszystkie pola w tabeli mają zaznaczoną opcję **NOT NULL**, co oznacza, że żadne pole nie może być puste.
Kluczami są także pola _**button_name**_ oraz **_button_column_** i _**button_row**_. Są one kluczami unikalnymi. Oznacza to, że nie mogą się powtórzyć dwie lub więcej krotki z taką samą wartością. Klucz _buton_name_ jest jednopolowy – czyli składa się z jednego pola – oznacza to, 
że nie może być dwóch lub więcej krotek mających taką samą wartość tego pola. Klucz _button_name_ i _button_column_ jest kluczem dwupolowym. Składa się on z tych dwóch pól. Oznacza to, że nie może być dwóch lub więcej krotek mających takie same zarówno pole _button_name_ jak i pole _button_column_.


<br>
<br>

### Tabela specjalna
W bazie danych jest jedna unikalna tabela. Nazwa tej tabeli to **action_table**. Zawiera ona tylko jedną krotkę. Ma ona również inną strukturę. Tabela ta pośredniczy w wymianie danych między podstronami służącymi do interakcji z użytkownikiem, a podstronami przeznaczonymi do komunikacji z ESP.
Posiada ona tylko jedną krotkę, ponieważ nie potrzeba więcej. Zapisywane jest w niej co ESP i aplikacja internetowa mają robić, oraz dane do przekazania gdy jest taka potrzeba.
Poniższe rysunki to widoki strony panelu **phpMyAdmin** z hostingu strony.
<br>
<br>
<p align="center">
  <img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/d2ae9de1-e274-4ada-8905-ee4100c61bc9" />
</p>

**<p align="center"> Struktura specjalnej tabeli action_table </p>**

<br>

W założeniu tabela ta miała posiadać tylko 1 rekord, więc nie zostały w jej strukturę wpisane żadne klucze. Tabela ta dopuszcza także, aby pola były puste. Jest to wykorzystane, gdy nie są ani nadawane, ani odczytywane sygnały IR (tabela jest w stanie podstawowym). Wówczas jej zawartość wygląda tak jak na poniższym rysunku.
<br>
<br>
<p align="center">
  <img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/ef516cbc-ed11-41c6-b782-879485353a88" />
</p>

**<p align="center"> Tabela action_table w stanie podstawowym </p>**

<br>
<br>

## Łączność mikrokontrolera z aplikacją internetową
Poniżej opisane zostało w jaki sposób ESP komunikuje się z aplikacją internetową.

<br>

### Schemat łączności między modułami projektu
Koncepcja całego projektu polega na komunikacji pomiędzy aplikacją, a fizycznym urządzeniem. Użytkownik ma do dyspozycji część aplikacji służącą do interakcji z nim. Aplikacja ta łączy się z urządzeniem fizycznym (ESP wraz z modułami dodatkowymi) oraz z bazą danych. Te zależności przedstawia "_**Schemat połączeń między modułami projektu**_" na stronie z diagramami.

<br>
<br>

### Komunikacja między płytką ESP, a modułami aplikacji przeznaczonymi do komunikacji z nią
Komunikacja między płytką ESP, a częścią aplikacji przeznaczonej do komunikacji z nią odbywa się w następujący sposób. Są 4 podstrony komunikujące się z ESP. Dwie służą do komunikacji, gdy użytkownik chce wysłać sygnał IR, a dwie gdy użytkownik chce odebrać sygnał IR.
<br>
<br>
Gdy użytkownik wysyła sygnały IR, to z ESP komunikują się 2 podstrony: **ESP_conn_send_ir_codes.php** – która odpowiada za przesłanie do urządzenia danych o wysyłanym przycisku oraz **ESP_conn_resp_from_snd_ir_data.php**, która odbiera od urządzenia informacje o tym, że sygnał IR został wysłany. 
Strona odpowiedzialna za przesłanie danych do urządzenia po prostu wyświetla te dane z tabeli _**action_table**_. ESP, które cały czas monitoruje stan tej podstrony wykryje, że pojawiły się na niej dane (normalnie nic się na niej nie wyświetla). 
ESP po wysłaniu sygnału IR wysyła dane do strony odbierającej informacje za pomocą funkcji **POST(data)** z biblioteki _**HTTPClient**_. Gdzie zmienna data jest stringiem (typem tekstowym) zawierającym dane zapisane w taki sam sposób w jaki wysyła się zmienne za pomocą adresu lecz metoda ta nie polega na tym samym co przekazywanie poprzez link, np. nie widać przekazanych zmiennych w pasku przeglądarki – po prostu dane są zapisane w identyczny sposób. Tak wygląda linijka kodu przypisująca wartości do zmiennej data:
<br>
`String data = "snd_resp=Success";`
<br>
<br>
Podstrona **ESP_conn_resp_from_snd_ir_data.php** odbiera dane za pomocą super globalnej zmiennej **$_POST** . Poniżej fragment kodu odbierający potwierdzenie wysłania:
<br>
<br>
<p align="center">
<img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/975126bd-db25-4a49-976a-ea12fa104d22" />
</p>

**<p align="center"> Fragment kodu odbierający potwierdzenie wysłania sygnału IR </p>**
<br>
<br>
<p align="center">
<img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/425d93c8-ff0c-442c-9796-dfe82fd65cf9" />
</p>

**<p align="center"> Zawartość podstrony _ESP_conn_send_ir_codes.php_ gdy użytkownik wysyła dane IR </p>**
<br>
Gdy użytkownik chce odczytać dane IR, to z ESP komunikują się 2 podstrony: **ESP_conn_scan_ir.php** - która odpowiada za przesłanie do urządzenia danych o tym, że urządzenie ma zacząć odczytywać sygnały IR oraz **ESP_conn_post_ir_data.php**. która odbiera zebrane przez urządzenie dane.
Podstrona przesyłająca dane do urządzenia po prostu wyświetla dane z tabeli _**action_table**_. ESP, które cały czas monitoruje stan tej podstrony wykryje, że uległy one zmianie.
<br>
<br>
<p align="center">
<img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/d1c1089b-59be-4f02-b15b-a1b611a9287f" />
</p>

**<p align="center"> Zawartość podstrony _ESP_conn_scan_ir.php_ w stanie podstawowym </p>**
<br>
<br>
<p align="center">
<img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/d9d5331c-fe80-4722-a24b-55b7b9fe8301" />
</p>

**<p align="center"> Zawartość podstrony _ESP_conn_scan_ir.php_ gdy użytkownik chce odczytać dane IR danego przycisku </p>**
<br>
<br>
<p align="center">
<img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/42bc7775-9392-4132-a670-a6955dd9be2f" />
</p>

**<p align="center"> Zawartość podstrony _ESP_conn_scan_ir.php_ po odczytaniu danych IR danego przycisku </p>**
<br>
ESP po odebraniu sygnału IR wysyła dane za pomocą funkcji POST(data). Tak wygląda linijka kodu przypisująca wartości do zmiennej data:
<br>
`String data = "protocol=" + String(ir_protocol) + "&address=" + String(ir_address) + "&command=" + String(ir_command) + "&rep_nob=" + String(ir_rep_nob);`
<br>
<br>
Podstrona **ESP_conn_post_ir_data.php** odbiera dane za pomocą superglobalnej zmiennej **$_POST** . Poniżej fragment kodu odbierający odczytane dane:
<br>
<br>
<p align="center">
<img src="https://github.com/Daniel11000/Universal_Internet_IR_Remote/assets/116223576/aa53c702-f045-4cbf-a132-4e27d8c02752" />
</p>

**<p align="center"> Fragment kodu odbierający odczytane dane IR </p>**
<br>


<br>
<br>

## Funkcjonalności Mikrokontrolera
Ten podrozdział skupia się na kodzie źródłowym ESP. Przedstawione zostaną najważniejsze funkcje oraz w jaki sposób działają. 
Jako środowisko programistyczne wybrano Arduino IDE. Środowisko to wspiera bardzo dużą liczbę bibliotek, jest proste w użytkowaniu oraz świetnie współpracuje z ESP.
<br>
Kod źródłowy do mikrokontrolera znajduje się w repozytorium w katalogu _**Kod_ESP32**_.
Biblioteki wykorzystane w projekcie to :
* 	IRremote.hpp
* 	Arduino.h
* 	WiFi.h
* 	HTTPClient.h
Trzy z nich są wbudowane w IDE. Doinstalować należy tylko jedną z nich - bibliotekę _"**IRremote**" by shirriff, z3t0, ArminJo_.

<br>
<br>

### Implementacja Części IR
Za odbieranie oraz wysyłanie sygnałów IR odpowiedzialny jest mikrokontroler. 
Do odczytywania oraz wysyłania kodów IR wykorzystano bibliotekę "_**IRremote**_". Link do github’a tej biblioteki znajduje się w _**README**_ w repozytorium. Postawiono na takie rozwiązanie ponieważ biblioteka ta jest ciągle rozwijana, wspiera bardzo dużo standardów kodowania sygnałów IR oraz posiada dobrą dokumentację.
Część odpowiedzialna za sygnały IR znajduje się w 2 funkcjach. Za nadawanie kodów IR odpowiada funkcja _**send_received_IR_code**_, natomiast za odbieranie kodów IR odpowiada funkcja _**receiveIRCode_ChangeValues**_.
<br>
<br>
Funkcja odbierająca sygnały IR przyjmuje za argumenty referencje do zmiennych, w których przechowywane będą dane o standardzie transmisji (_**ir_protocol**_), adresie (_**ir_address**_) komendzie (_**ir_command**_) oraz dodatkowe, wielofunkcyjne pole (_**ir_rep_nob**_), które w zależności od standardu może służyć jako liczba powtórzeń (np. w standardzie NEC), lub informuje o liczbie bitów – Number of Bits (np. w standardzie SONY). Funkcja ta korzysta z wbudowanych metod biblioteki _IRremote_ takich jak _decode_, które dekoduje otrzymany sygnał IR. Następnie dane te wypisywane są na port szeregowy - Serial. Niestety biblioteka ta nie przewiduje możliwości wpisania zdekodowanych danych do zmiennej. Dlatego dane te są przesyłane na drugi port szeregowy - Serial2 (port TX2), oraz od razu odczytywane z niego  (z portu RX2), dlatego TX2 jest połączony z RX2 (co było widoczne wyżej na schemacie połączeń). Dane odczytane z Serial2 są zapisywane do zmiennych podanych w argumentach funkcji.
<br>
<br>
Funkcja wysyłająca sygnały IR przyjmuje jako argumenty zmienne, do których wpisane zostały odebrane od aplikacji internetowej dane przycisku, którego kod użytkownik chce wysłać do urządzenia. Dane te to standard transmisji (_**ir_protocol_toSEND**_), adres (_**ir_address_toSEND**_), komenda (_**ir_command_toSEND**_) oraz wielofunkcyjne pole (_**ir_rep_nob_toSEND**_). Z racji, że zmienne te są typu tekstowego string, funkcja ta zamienia dane o adresie oraz  komendzie na szesnastkowe int’y, natomiast z pola wielofunkcyjnego na zwykłego (dziesiętnego) int’a. Po konwersji dane te są wypisywane na port szeregowy (nie jest to konieczne, ale po uruchomieniu monitora portu szeregowego na komputerze widać co odebrał mikrokontroler). Następnie wykorzystano metody do wysyłania z biblioteki _IRremote_. Z racji, że do wysyłania każdego standardu jest osobna metoda, to wartość zmiennej _**ir_protocol_toSEND**_ decyduje którą metodę do wysyłania wykorzysta funkcja.

<br>
<br>

### Działanie kodu
W tej części opisane zostaną najważniejsze funkcjonalności znajdujące pętli głównej programu.
<br>
<br>
Na początku urządzenie łączy się z siecią Wi-Fi. 
<br>
Gdy nawiąże połączenie z siecią zaczyna skanowanie strony wyświetlającej dane do wysłania – odpowiada za to funkcja _**recv_IR_data**_. Gdy wykryje, że strona **ESP_conn_send_ir_codes.php** wyświetliła dane do wysłania, wysyła te dane (funkcja _**send_received_IR_code**_), a następnie funkcja _**IR_resp**_ wysyła potwierdzenie wysłania danych do strony **ESP_conn_resp_from_snd_ir_data.php**.
Potem urządzenie zaczyna skanować stronę decydującą o tym czy zacząć odczytywać sygnały IR (funkcja _**recv_data**_). Jeśli wykryje, że na stronie **ESP_conn_scan_ir.php** zmieniła się wartość _ESP_action_ na „_ESP_recv_IR_” wywołana zostanie funkcja _**send_data**_. Funkcja ta wywołuje funkcję _**receiveIRcode_ChangeValues**_ – która odczytuje sygnały IR. Następnie wysyła ona te dane do strony **ESP_conn_post_ir_data.php**.
Następnie wszystkie czynności się powtarzają (z wyjątkiem nawiązywania połączenia, ponieważ gdy urządzenie jest połączone z siecią, to funkcja ta jest pomijana).
