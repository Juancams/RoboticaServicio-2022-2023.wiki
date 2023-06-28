![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P1/portada.png?raw=true)

## Introducción
La intención de esta práctica es hacer que una aspiradora localizada limpie toda la casa utilizando el algoritmo BSA visto en clase.

## Sistema
Como bien he comentado, para resolver esta práctica vamos a hacer uso del algoritmo BSA. Este algoritmo consiste en realizar un barrido sistematico de toda nuestra casa. Para ello, hemos generado un grid, que utilizaremos para indicar las zonas visitadas y sus vecinos. El algoritmo tendrá el siguiente funcionamiento.

1. Avanzamos hasta encontrar obstaculo.
2. Giramos a la derecha si no hay obstaculo y volvemos al paso 1.
3. Giramos a la izquierda si no hay obstaculo y volvemos al paso 1.
4. Volvemos al punto de retorno mas cercano, si existe, y volvemos al paso 1.

### Puntos de retorno
Los puntos de retorno son aquellos vecinos que no hemos visitado. Cuando no se pueda realizar ninguna acción del que sea de avanzar y girar, tendremos que buscar el punto de retorno mas cercano y movernos a el. Para ello, tendremos usar dos metodos:

1. Puntos intermedios
2. Visibilidad.

### Mapa de visualización
Para poder depurar nuestro algoritmo, tenemos un mapa de visualización para ver por donde ha ido pasando nuestra aspiradora.

![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P1/mapa.png?raw=true)

### Mapa Grid
Para poder navegar y conocer el entorno, utilizaremos un mapa grid generado por nosotros. Este mapa grid intentaremos que se asemeje lo mejor posible a la realidad, y será el mapa que iremos actualizando con obstaculos, lugares visitados y vecinos.

![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P1/grid.png?raw=true)

## Hardware
Para realizar esta práctica, utilizaremos el robot kobuki. Este robot está provisto de bumpers y un laser.

![](https://github.com/Juancams/RoboticaServicio-2021-2022/blob/main/P1/kobuki.png?raw=true)

## Software
Como bien he mencionado anteriormente, estamos utilizando el algoritmo BSA para esta práctica. La forma en la que lo he programado es la siguiente.

El robot empezará en una posición del grid en concreto. Por cada iteración, comprobará si en la dirección a la que apunta (UP / DOWN / LEFT / RIGHT). Si delante de el, el grid está vacio, avanzará. Si no lo está, comprobará primero su derecha y después su izquierda. En caso de que tenga que girar a alguna de estás direcciones, el robot modificará internamente su dirección. Cuando el robot avance a la siguiente casilla, el grid se refrescará, guardando tanto como la nueva posición visitado como actualizando sus nuevos vecinos.

Para el caso de que no pueda realizar ninguna de estas acciones, tendremos que volver al punto de retorno mas cercano. Para ello, yo simplemente he implementado el algoritmo para visitar puntos con visibilidad. Cuando sepa cual es el punto de retorno más cercano, calculará cual es la siguiente casilla para estar un poco más cerca de el. Si a mitad, encuentra un lugar nuevo libre, volverá a empezar de nuevo el algoritmo. Si no, en algún momento llegará al punto de retorno más cercano y empezará de nuevo el barrido.

## Conclusiones
Los problemas que me he encontrado al realizar está práctica son dos:

1. El usar solo el método de visibilidad para volver al punto de retorno más cercano hace que no pueda limpiar bien la casa o que pueda llegar a quedarse atascado en algunos muntos.
2. La escala del grid se me quedó corta. Esto hace que el grid no se asemeje demasiado a la realidad, y piense que tenga un obsaculo más cerca de lo que en realidad lo tiene. Si en vez de haber hecho un grid de 27x27 hubiese sido de 30 o de 35, posiblemente se hubiese asemejado más.

## Solución final
En mi solución, he mostrado como lo anteriormente comentado es funcional. Primero podemos ver como realiza el barrido en forma de espiral para limpiar. Una vez no puede seguir realizandolo, se mueve al punto de retorno más cercano. Una vez llega a el, vuelve a empezar el barrido hasta que por desgracia se queda atascado. Esto es debido al problema comentado anteriormente de que el gris no estaba bien escalado.

[![Watch the video](https://img.youtube.com/vi/lbZOOexcbKM/0.jpg)](https://www.youtube.com/watch?v=lbZOOexcbKM)