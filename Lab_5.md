# Cel projektu 5:
Połączenie niemal całej dotychczasowej pracy w jeden projekt plus implementacja noda liczącego kinematykę odwrotną.

***
# Sposób uruchomienia vizualizacji:
`roslaunch lab_5 setup.launch`  -> uruchomienie środowiska wizualizacji i spawn robota
`roslaunch lab_5 nodes.launch`  -> uruchomienie programów
Po wykonaniu tych komend pojawią się 3 okna: Rviz, joint_state_publisher gui i rqt_service_caller. Za pomocą tego ostatniego można wywoływać różne serwisy, m.in: VisualizationControl, czy OintControl. Układ testowy pokazany jest na zrzucie ekranu poniżej:

![](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/master/lab_5/data/setup.png)

W przypadku testowania rysowania należy wybrać serwis: VisualizationControl i w polu _shape_ wpisać jedną z opcji: 'rectangle', '3d_rectangle', 'ellipse', '3d_ellipse'. Pole _n_cycles_ mówi o ilości obrysów danej figury. 

W przypadku gdy chcemy zadawać położenie bezpośrednio należy użyć serwisu _oint_control_srv_.
Polecam wtedy poruszać się w zakresie ruchów (x,y,z) (-0.4, -0.4, -0.4) do (0.4, 0.4, 0.4).

Za pomocą joint_state_publisher'a można również sprawdzić, że węzeł Oint interpoluje od aktualnej (ręcznie zmienionej) pozycji a nie od ostatniej, którą sam publikował (jak w lab_4).

Ograniczenia na ruch stawów zdefiniowane są w pliku _lab_3/config/joint_constraints.yaml_ i są ustawione na wartości maksymalne (-pi, +pi), więc aby sprawdzić poprawne wyświetlanie błędów należy ustawić jakieś złącze na obrót -3.14. Wtedy przy ruchach innych złączy pozycja końcówki (head_pose publikowane przez non_kdl_node z lab_3) się nie zmieni.

***
# Opis plików źródłowych:
* _scripts/ikin.py_  -> program rozwiązujący zadanie kinematyki odwrotnej dla robota opisanego tablicą DH z pliku lab_2/config/dh_table.csv
* _scripts/oint.py_  -> program identyczny jak oint.py z lab_4, tylko ulepszony o branie pod uwagę faktycznego położenia początkowego. Dzięki temu możemy pomiądzy zapytaniami serivce call zmieniać położenie ręczne i będzie to uwzględnione w interpolacji. Niestety znacząco spowalnia to pracę, szczególnie przy dużych częstotliwościach zapytań.
* _scripts/ocmd.py_  -> program do rysowania niektórych kształtów w przestrzeni. Dostępne kształty to: 'rectangle', '3d_rectangle', 'ellipse', '3d_ellipse'. Wizualizację uruchamia się robiąc zapytanie do serwera (service call) `VisualizationControl` podając dodatkowo liczbę cykli, które ma być zrealizowane.
* _srv/VisualizationControl.srv_  -> plik opisujący strukturę wiadomości serwisu VisualizationControl

***
# Struktura systemu:
![](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/master/lab_5/data/system_graph.svg)

***
# Testy:
Wykresy powstały przy rysowaniu figury 'rectangle':

![](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/master/lab_5/data/pos_x.png)

![](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/master/lab_5/data/pos_z.png)

Pokazałem tylko wykresy dla zmiennych x i z, dlatego że w czasie tego manewru zmienna y jest stała. Widać natomiast, że pozycja końcówki brana z węzła _non_kdl_dkin_ i z _oint_ jest identyczna. Świadczy to o poprawności działania całego systemu.