## Uruchomienie symulacji:
roslaunch lab_4 setup.launch

rosrun lab_4 jint.py

***

## Opis plików:
* _scripts/jint.py_ -> Node służący do interpolowania ścieżki końcówki roboczej robota. Zawiera klasę Interpolator, które dziedziczy z klasy KdlDkin z lab3. Jest serwerem, do którego można wysyłać zapytania (service call).
* _launch/setup.launch_ -> plik launch służący do uruchomienia zestawu nodów potrzebnych do wizualizacji ruchów robota.
*  srv/JintControl.srv_ -> plik, który definiuje zawartość wiadomości serwisu: `jint_control_srv`

***
## 