![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P2/portada.png?raw=true)

## Introducción
La intención de esta práctica es hacer que un dron, el cual se encuentra en una lancha, vuele a una zona conocida y la explore en busca de personas que han sufrido un accidente maritimo. El objetivo es que localice a esas personas, situandolas en el mapa. Al final, indicará la cantidad de personas encontradas

## Sistema
Para resolver este problema, haré uso de una máquina de estados, en la que el dron tendrá varias tareas y acabará cuando haya completado todas.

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

En este caso, yo he tomado la via del filtro de color. Si detecto un cuerpo grande (no solo un trozo como por ejemplo brazo, pierna, etc...) en mi imagen, he encontrado una persona.

### Movimiento
El movimiento del robot, en mi caso, se resolvera con control por posición. De esta forma, le podría indicar a nuestro dron diferentes puntos de busqueda.

Otra forma de resolver el problema es realizando una espiral desde el centro del accidente. En este caso, habría que utilizar un sistema de control por velocidad o mixed.

### Algoritmo de busqueda
Tal y como he comentado anteriormente, utilizo un filtro de color para detectar personas. Para recorrer la zona, estimo una zona de busqueda, el cual es mas o menos un cuadrado formado a partir del punto central donde se ha comunicado que hay personas. Empezando desde una esquina, empiezo a hacer un barrido por todo ese cuadrado.

Una vez encontrada a la persona, me guardo el lugar desde el que la he visto y esas son las coordenadas que nos guardaremos. Si vuelvo a pasar por esa zona, o detecto a una persona bastante cercana, la desechamos porque se supondrá que es la misma persona.

## Conclusiones
El utilizar un filtro de color puede llegar a dar cierto error. Para que no falle, podemos intentar realizar un barrido mucho mas preciso, que es pasando mas veces por los sitios, pero esto llevaria a aumentar el tiempo de busqueda (se nos ahogan las personas :( ).

El desechar personas si están muy cercas, es un parametro muy dificil de ajustar, ya que se puede dar el caso de que las personas estén bastante cerca unas de otras y puede dar error en algunos casos. De todas formas, ajustandolo bien, siempre encontrará a todas las personas, y como mucho, puede llegar a repetirlas.

## Solución final
En la solución que aporto, con el parametro de distancia entre personas que he establecido repite a la última. Esto es debido a que la primera vez que la ve, se encuentra con medio cuerpo, y la segunda vez que la ve, se encuentra con el otro medio, y la posición desde la que el robot la ve es ha variado bastante.

[![Watch the video](https://img.youtube.com/vi/jkwzOXD3BPU/0.jpg)](https://www.youtube.com/watch?v=jkwzOXD3BPU)