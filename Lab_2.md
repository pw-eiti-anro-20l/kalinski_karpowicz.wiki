# kalinski_karpowicz

## Lab2
Drugie laboratorium znajduje się na branchu master w folderze lab_2.
Aby odpalić launch wszystkich potrzebnych elementów należy użyć polecenia: roslaunch lab_2 lab_2.launch

## wymagane paczki:
pobieramy wszystko tak: rosdep install --from-paths src --ignore-src -r -y

## Parametry:
~dh_table_path(string) - ścieżka do tabeli DH

## Tematy subskrybowane:
/joint_states (sensor_msgs/JointState) - topic używany do wizualizacji i potencjalnie sterowania poszczególnymi złączami

## Tematy publikowane:
/joint_states (sensor_msgs/JointState) - topic używany do wizualizacji i potencjalnie sterowania poszczególnymi złączami

## Diagram 
![](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/master/src/lab_2/frames.svg)