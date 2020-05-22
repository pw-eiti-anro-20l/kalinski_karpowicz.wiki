## Uruchomienie symulacji:
roslaunch lab_4 setup.launch

rosrun lab_4 jint.py

***

## Opis plików:
* _scripts/jint.py_ -> Node służący do interpolowania ścieżki końcówki roboczej robota. Zawiera klasę Interpolator, które dziedziczy z klasy KdlDkin z lab3. Jest serwerem, do którego można wysyłać zapytania (service call).
* _launch/setup.launch_ -> plik launch służący do uruchomienia zestawu nodów potrzebnych do wizualizacji ruchów robota.
* _scripts/oint.py_ -> Node służący do interpolacji ruchu punktu w przestrzeni kartezjańskiej. Zapytania o interpolację wykonuje się poprzez mechanizm Service. Wymagana struktura zapytania zdefiniowana jest w pliku _srv/OintControl.srv_
*  _srv/JintControl.srv_ -> plik, który definiuje zawartość wiadomości serwisu: `jint_control_srv`
* _srv/OintControl.srv_ -> plik, który definiuje zawartość wiadomości serwisu: `oint_control_srv`

***
## Struktura systemu:
Jest to struktura wspóla dla obu części.
![](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/master/lab_4/data/rosgraph.svg)

***

## Przebieg testów:
Na wykresach pokazany jest przebieg zmiennych położenia i orientacji. W celach wizualizacji każda zmienna zaczyna się od innej wartości i zmierza do zera.


