![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P3/portada.png?raw=true)

## Introduccion
La intención de esta práctica es conseguir que un coche sea capaz de aparcarse de forma autónoma utilizando la información de los sensores de los que está provisto.

## Sistema
Para resolver este problema, haremos uso de una máquina de estados secuencial, la cual replicará la forma en que los humanos suelen aparcar de forma más optima (pocos movimientos).

El funcionamiento principal de nuestro sistema, y que es tal y como las personas aparcamos, es el siguiente:

1. Localizar aparcamiento.
2. Situarnos en paralelo al coche siguiente al aparcamiento.
3. Meter la parte trasera de nuestro coche, echando hacia atras y maniobrando primero hacia la izquierda (metiendo culo) y después hacia la izquierda (centrando culo).
4. Cuando ya está lo suficientemente dentro, colocaremos la parte delantera de nuestro coche, poniendo nuestro vehículo de forma paralela a la calle.
5. Centramos coche en el aparcamiento.

![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P3/estados.png?raw=true)

## Hardware
Como actuadores tendremos las ruedas del coche. Podremos mover nuestro coche con velocidad lineal y angular.

Como sensores tendremos 3 laser, situados en la parte frontal, trasera y lateral izquierda de nuestro vehiculo.

![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P3/coche.png?raw=true)

## Software
### Laser
El laser lateral izquierdo se utilizará principalmente para no rozar ningun coche y a su vez poder localizar un aparcamiento.

Los laser frontal y trasero se utilizarán para evitar choques delanteros y traseros a la hora de aparcar, al igual que para centrarse en medio del aparcamiento.

![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P3/sensores.png?raw=true)

### Movimiento
Tal y como hemos indicado anteriormente, lo único que habrá que hacer en nuestro coche es moverlo de forma lineal y angular, en función del estado en el que se encuentre. Sabiendo que la posición inicial ha sido estar paralelo al coche, solo hace falta una medición te tiempos para saber cuanto estar realizando cada acción y podremos colocar el coche adecuadamente para este particular caso.

## Solución final
Siguiendo los pasos con los que he descrito en mi máquina de estados, y que tal y como he dicho, es la forma como actuamos los humanos en la vida real, esta es la solución final para mi aparcamiento de coche de forma autónoma.

[![Watch the video](https://img.youtube.com/vi/KI0-pArPDNw/0.jpg)](https://www.youtube.com/watch?v=KI0-pArPDNw)