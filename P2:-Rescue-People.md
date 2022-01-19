![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P2/portada.png?raw=true)

## Introducción
La intención de esta práctica es hacer que un dron, el cual se encuentra en una lancha, vuele a una zona conicida y la explore en busca de personas que han sufrido un accidente maritimo. El objetivo es que localice a esas personas, situandolas en el mapa.

## Sistema
Para resolver este problema, haré uso de una máquina de estados secuencial, en la que el dron tendrá varias tareas y acabará cuando haya completado todas.

El funcionamiento principal del dron es realizar un despegue, moverse a la zona que se nos ha indicado quee stá la gente, explorar esa zona indicando donde se encuentras las personas y por último regresar al bote para informar.

![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P2/estados.png?raw=true)

## Hardware
Como actuadores, el dron está dispuesto de 4 helices que nos darán la posibilidad de movernos en varias direcciones, ya sea velocidad lineal en su eje x, eje y o para ascender y descender desde su eje z.

Como sensores disponemos de una cámara, con la cual podrá reconocer a las personas, y un GPS, para así poder moverse a la zona del accidente, bote o saber en que lugar se encuentran las personas.

![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P2/dron.png?raw=true)

## Software
### Open CV
Utilizaremos open CV para reconocer a las personas, y existen dos formas de resolver este problema

1. Mediante un filtro de color.
2. Mediante un sistema de detección de caras.

### Movimiento
El movimiento del robot, en mi caso, se resolvera con control por posición. De esta forma, le podría indicar a nuestro dron diferentes puntos de busqueda.

Otra forma de resolver el problema es realizando una espiral desde el centro del accidente. En este caso, habría que utilizar un sistema de control por velocidad o mixed.

### Algoritmo de busqueda
Tal y como he comentado anteriormente, se me han ocurrido dos formas de resolver este problema:

1. Puntos de busqueda
2. Sistema de detección de caras.

Utilizando esta primera forma, conociendo el centro (X,Y), formo una zona de busqueda en torno a esos puntos, como por ejemplo (X-10,X+10)(Y-10,Y+10). Visualmente, el resultado sería el siguiente:

![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P2/zona.png?raw=true)

Ahora, para realizar la busqueda, iremos recorriendo puntos dentro de esa zona que hemos formado, dandole valores a X e Y. Un ejemplo del recorrido que realizaría nuestro dron es el siguiente:

![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P2/busqueda.png?raw=true)

## Conclusiones
Detalles a tener en cuenta, son que el dron puede ver a una persona desde varios sitios. Una solución a este problema sería que el dron vaya guardandose los lugares donde ha visto gente y asi no repetir. De todas formas, puede ser que haya gente muy junta, por lo que el hecho de que pueda ver varias veces no puede llegar a ser un problema tan grave.

## Solución final
Como ya he comentado anteriormente, la solución que yo presento es un algoritmo de busqueda mediante opec CV que utiliza varios puntos dentro de una zona.

[![Watch the video](https://img.youtube.com/vi/QfTngXre808/0.jpg)](https://www.youtube.com/watch?v=QfTngXre808)