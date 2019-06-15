# Slow-control dla układów FPGA
Aplikacja ma posłużyć do zbierania statystyk z układów FPGA oraz umożliwić wpisywanie danych do pamięci tych układów.
## *Architektura*
![Architektura rozwiązania](https://raw.githubusercontent.com/andrewPompa/fpga-slow-control/master/docs/architektura.jpg)
### Aplikacja webowa
Zawiera projekt logiczny systemu(?) przechowywany w niewielkiej bazie danych (lub pliku konfiguracyjnym). Na jej podstawie aplikacja weryfikować będzie poprawność żądań odczytu/zapisu (adres, ilość słów i przesłane dane binarne). 

Użytkownik może pobierać dane na żądanie (np. ilość wysłanych danych przez jeden z układów) lub cyklicznie (np. temperaturę procesora układu co 1 sekundę) i wyświetlać wykres tej wartości w dziedzinie czasu. 

Użytkownik może wpisywać dane do rejestrów pamięci z poziomu GUI.
### Aplikacja konsolowa
Posłuży do pisania/pobierania z pamięci. Nie będzie posiadać logicznego obrazu i podziału systemu, traktując wszystkie adresy jakby należały do jednego bloku.

Ma działać w dwóch trybach:

`-v` **verbose** Dla użytkownika połączonego bezpośrednio z głównym układem (UART, Ethernet przez ssh) i wywoływał program z linii poleceń systemu. Program będzie mówił o błędach, opisywał możliwe akcje do wykonania oraz zwracał i pobierał dane w postaci szesnastkowych ciągów tekstowych (np. 0x4120000)

**silent** Domyślny tryb, przeznaczony do komunikacji aplikacja-aplikacja. 

Program będzie pobierał i zwracał bajty zakodowane w bezpieczny ciąg znaków base64 (dane przekazywane są jako ciąg tekstowy, argument programu, stąd może wystąpić problem z ich odpowiednią interpretacją jeżeli nie zostaną odpowiednio zakodowane). Informacja o problemach z wykonaniem programu przekazywana będzie za pomocą kodów błędu.