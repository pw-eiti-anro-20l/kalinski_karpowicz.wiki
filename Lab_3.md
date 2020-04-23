# Tytuł

Implementajcja dwóch modułów do liczenia kinematyki prostej: z użyciem KDL i bez.

# Pliki konfiguracyjne

_joint_constraints.yaml_ ustawiamy max i min kąta z jakim nasze złącza mogą się obracać

# Launch

* `roslaunch lab_3 full_setup.launch`  Włączenie wszystkiego na raz (rviz i oba nody dkin)
* `roslaunch lab_3 rviz.launch`  Włączenie rviza i załadowanie modelu robota z poprzedniego laboratorium.
* `roslaunch lab_3 nodes.launch`  Włączenie obu nodów: z KDL i bez. Wymaga, aby najpierw uruchomić rviz.launch

# Działanie systemu

![Identyczne działenie obu nodów](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/lab_3/lab_3/rqt_plot.png)

![schemat systemu](https://github.com/pw-eiti-anro-20l/kalinski_karpowicz/blob/lab_3/lab_3/rosgraph.svg)