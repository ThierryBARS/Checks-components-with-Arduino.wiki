Welcome to the Check-a-74LS393-with-Arduino wiki!

L'arduino fournira les impulsions a compter sur la broche Digital IO 13 et comptera ces impulsions dans un variable.
Dans le meme temps, a chaque impulsion, elle lira les 8 bits du compteur et les comparera à la variable logiciel.
Si différent elle enverra un message sur la ligne série (il faudra donc ouvrir le moniteur de l'IDE Arduino)