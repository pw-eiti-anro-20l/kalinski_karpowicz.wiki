## Uruchomienie symulacji:
### Część pierwsza:

`roslaunch lab_4 jint_setup.launch`

### Część druga:

`roslaunch lab_4 oint_setup.launch`

***

## Opis plików:
* _scripts/jint.py_ -> Node służący do interpolowania ścieżki końcówki roboczej robota. Jest serwerem, do którego można wysyłać zapytania (service call).
* _scripts/oint.py_ -> Node służący do interpolacji ruchu punktu w przestrzeni kartezjańskiej. Zapytania o interpolację wykonuje się poprzez mechanizm Service. Wymagana struktura zapytania zdefiniowana jest w pliku _srv/OintControl.srv_
*  _srv/JintControl.srv_ -> plik, który definiuje zawartość wiadomości serwisu: `jint_control_srv`
* _srv/OintControl.srv_ -> plik, który definiuje zawartość wiadomości serwisu: `oint_control_srv`
* _launch/jint_setup.launch_ -> plik który uruchamia środowisko do wizualizacji części pierwszej
* _launch/oint_setup.launch_ -> plik który uruchamia środowisko do wizualizacji części drugiej
***
## Struktura systemu:
Jest to struktura wspólna dla obu części, pomimo, że druga część nie używa pierwszej (struktury robota). Dla potrzeb wizualizacji stworzyłem oddzielne pliki launch.
![](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/master/lab_4/data/rosgraph.svg)

***

## Przebieg testów:
Na wykresach pokazany jest przebieg zmiennych położenia i orientacji. W celach wizualizacji każda zmienna zaczyna się od innej wartości i zmierza do zera.
## Część pierwsza:

![](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/master/lab_4/data/linear_oint.png)
![](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/master/lab_4/data/quadratic_oint.png)

## Część druga:
![](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/master/lab_4/data/linear_jint.png)
![](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/master/lab_4/data/quadratic_jint.png)