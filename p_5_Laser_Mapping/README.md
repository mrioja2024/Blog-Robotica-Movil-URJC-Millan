# Práctica: Laser Mapping

## Objetivo

El objetivo de esta práctica es programar un robot equipado con un sensor láser y odometría para explorar de forma autónoma una nave industrial y construir un mapa de ocupación probabilístico del entorno.

## Implementación

He dividido el programa en dos partes principales: la exploración del entorno y la construcción del mapa.

### Exploración

El robot utiliza las mediciones del láser para conocer la distancia a los obstáculos que tiene delante, a su izquierda y a su derecha.

El comportamiento se basa en dos estados:

- **Avanzando:** el robot avanza mientras tenga espacio libre delante.
- **Girando:** cuando detecta un obstáculo, gira hasta encontrar una dirección despejada.

También utilizo un diccionario para almacenar las zonas visitadas y dar preferencia a aquellas por las que el robot ha pasado menos veces.

### Construcción del mapa

El mapa se representa mediante una matriz de 970 x 1500 celdas, inicializadas con una probabilidad de ocupación de 0.5.

Por cada rayo del láser se calcula su posición en el mapa utilizando la posición y orientación del robot obtenidas mediante `HAL.getOdom()`.

Las celdas atravesadas por el láser se consideran libres y las celdas donde se detecta un impacto se consideran ocupadas.

### Regla de Bayes y saturación

Para combinar las nuevas mediciones con las probabilidades anteriores utilizo la regla de Bayes

También aplico una saturación entre 0.05 y 0.95 para evitar que las probabilidades alcancen valores extremos y permitir que el mapa pueda corregirse con nuevas mediciones.

## Problemas encontrados

Durante el desarrollo tuve problemas con la interpretación de los ángulos del láser. El robot no detectaba correctamente los obstáculos frontales y las mediciones aparecían mal orientadas en el mapa.

Para solucionarlo, corregí el desfase angular de 90 grados restando `math.pi / 2` a los ángulos del sensor.

## Resultado final

El robot consigue explorar de forma autónoma la nave y generar un mapa en el que se distinguen las paredes, los pasillos y las estanterías.

Aunque existen pequeñas irregularidades, el mapa obtenido se aproxima bastante a la geometría del entorno original.

## Vídeo demostrativo

A continuación se muestra el funcionamiento del robot y la construcción progresiva del mapa. El vídeo está acelerado para mostrar el recorrido completo en un minuto.



https://github.com/user-attachments/assets/77513c1e-220a-455c-ba7b-20dea873bf9d


## Conclusión

Con esta práctica he podido comprobar cómo, utilizando las mediciones de un sensor láser y la odometría del robot, es posible construir un mapa probabilístico de un entorno desconocido.

La regla de Bayes permite mejorar el mapa mediante la combinación de sucesivas observaciones, mientras que la saturación evita una confianza excesiva en las mediciones anteriores.
