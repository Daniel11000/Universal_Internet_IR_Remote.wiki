# Universal_Internet_IR_Remote wiki!

### Temat Projektu: **_Internetowy interfejs dla urządzeń sterowanych pilotem na poczerwień_**

<br>

### Topic of the project: **_The Internet Interface for IR Remote Controlled Devices_**

<br>
<br>

## Cel Projektu
Celem niniejszej pracy jest opracowanie urządzenia umożliwiającego zdalne 
kontrolowanie urządzeń sterowanych za pomocą podczerwieni. Urządzenie ma być sterowane 
w pełni zdalnie z dowolnego miejsca na ziemi z dostępem do Internetu. Urządzenie to 
pozwoli na sterowanie przez Internet urządzeniami, które nie są wyposażone w takie 
możliwości, dzięki czemu sprawi, że nie będzie konieczna wymiana starszych urządzeń na 
nowe, lub dopłacanie do lepiej wyposażonych modeli, gdy użytkownik będzie chciał zdalnie 
zarządzać nimi za pomocą np. smartfona lub na odległość.

<br>

## Ogólny opis pojektu
Projekt ten składa się z 2 części:

Część na ESP32
Część Internetowa

Część na ESP32 znajduje się w katalogu "Kod_ESP32"


Część na Internetowa znajduje się w 2 katalogach:

Aplikacja Internetowa znajduje się w katalogu "Aplikacja_Internetowa"
Baza Danych znajduje się w katalogu "Baza_Danych"


W katalogu "Aplikacja_Internetowa" znajduje się katalog "public_html" oraz plik "konfiguracja_hostingu.txt".
Pliki z katalogu "public_html" są niemal gotowe do wgrania do hostingu. Jedyne co należy zmienić, to w plikach "connect.php" praz "connectPDO.php" należy wpisać użytkownika, hasło oraz nazwę Bazy Danych (w obu takie same).
Natomiast w pliku "konfiguracja_hostingu.txt" opisana jest konfiguracja hostinhu oraz jak wgrać do niego pliki.


W katalogu "Baza_Danych" znajduje się plik "Baza_Danych.sql". Plik ten należy wgrać na hosting do zakładki Import w phpMyAdmin Plik ten ma zakomentowaną część. Można ją odkomentować oraz pozmieniać według potrzeb. Wtedy dane będą dostępne odrazu, bez konieczności tworzenia z osobna każdego pilota orz przycisku ręcznie. Należy pamiętać, aby nie zmieniać tabeli "action_table"!


W katalogu "Kod_ESP32" znajduje się kod na ESP32. Plik ten jest prawie gotowy do wgrania do urządzenia.
Należy w nim zmienić 6 zmiennych na początku kodu (pod komentarzem "// Linki"):

Są to zmienne URL_getData , URL_sendData , URL_getIR_Codes , URL_getIR_Codes_RESP - w których należy wpisać adres strony w miejsce napisu "TU_WPISZ_ADRES_SWOJEJ_STRONY" (we wszystkich będzie on taki sam, ponieważ po tym napisie jest odwołanie do różnych podstron).
Kolejnymi zmiennymi, które należy zmienić są ssid oraz password - są to nazwa sieci WiFi oraz hasło do sieci WiFi.
Kod do ESP wykorzystuje 4 biblioteki :

IRremote.hpp
Arduino.h
WiFi.h
HTTPClient.h
Trzy z nich są wbudowane w IDE (czyli ArduinoIDE), należy doinstalować tylko jedną z nich - bibliotekę "IRremote" by shirriff, z3t0, ArminJo
(ja korzystałem z wersji 4.2.0).
Link do GitHub'a tej biblioteki: https://github.com/Arduino-IRremote/Arduino-IRremote


