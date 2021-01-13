Actions:
* clients:
  * /move_base MoveBaseAction

***

Services:
* proxies:
  * /gazebo/delete_model DeleteModel
  * /find_object_srv Find_object

***
Parameters:
* /object_to_pickup
* /world_name

***

Skrypt realizujący główne zadanie. Robot udaje się po przedmioty i wraca z nimi do punktu początkowego. Przedmioty, które ma podnieść przekazywane są w formie listy ich nazw jako parametr