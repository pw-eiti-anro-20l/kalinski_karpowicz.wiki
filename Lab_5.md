# Cel projektu 5:
Połączenie niemal całej dotychczasowej pracy w jeden projekt plus implementacja noda liczącego kinematykę odwrotną.

***
# Sposób uruchomienia vizualizacji:
roslaunch lab_5 setup.launch  -> uruchomienie całego systemu

rosrun lab_5 ocmd.py  -> uruchomienia programu do rysowania końcówką roboczą robota w przestrzeni

***
# Opis plików źródłowych:
* scripts/ikin.py  -> program rozwiązujący zadanie kinematyki odwrotnej dla robota opisanego tablicą DH z pliku lab_2/config/dh_table.csv
* scripts/oint.py  -> program identyczny jak oint.py z lab_4, tylko ulepszony o branie pod uwagę faktycznego położenia początkowego. Dzięki temu możemy pomiądzy zapytaniami serivce call zmieniać położenie ręczne i będzie to uwzględnione w interpolacji. Niestety znacząco spowalnia to pracę, szczególnie przy dużych częstotliwościach zapytań.
* scripts/ocmd.py  -> program do rysowania niektórych kształtów w przestrzeni. Dostępne kształty to: 'rectangle', '3d_rectangle', 'ellipse', '3d_ellipse'. Wizualizację uruchamia się robiąc zapytanie do serwera (service call) `VisualizationControl` podając dodatkowo liczbę cykli, które ma być zrealizowane.
* srv/VisualizationControl.srv  -> plik opisujący strukturę wiadomości serwisu VisualizationControl

***
# Struktura systemu:
