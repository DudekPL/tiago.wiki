
Projekt realizowany na ubuntu 18.04 i ROS-melodic
***
Instalacja
1. Instalacja oprogramowania od pal-robotics zgodnie z [instrukcją](http://wiki.ros.org/Robots/TIAGo/Tutorials/Installation/TiagoSimulation)
2. W konsoli: `source <path_to: tiago_public_ws>/devel/setup.bash`
3. Stwórz nowy workspace
4. Skopiuj zawartość repozytorium do katalogu /src
5. W konsoli (będąc w katalogu głównym nowego workspacu): `catkin build`

***
Workflow:
1. Tworzenie mapy (mapping.launch)
2. Zapisanie aktywnej mapy (map_saver.py)
3. Tworzenie punktów, w których robot ma wyszukiwać obiektów (pointer.launch lub base_access.py; jeśli symulacja nie jest uruchomiona dodatkowo my_simulation.launch)
4. Obliczenie odległości między punktami i zapisanie ich w bazie (calc_distances.launch)
5. Realizacja zadania przywiezienia przedmiotów (pickup.launch)