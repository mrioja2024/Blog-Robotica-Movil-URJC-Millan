# Práctica Global Navigation
## 1.Objetivo de la practica
El objetivo de esta práctica es desarrollar un sistema de navegación autónoma para un vehículo utilizando el algoritmo Gradient Path Planning (GPP).
El vehículo debe ser capaz de obtener su posición mediante GPS, recibir un destino seleccionado por el usuario y calcular una trayectoria que le permita llegar hasta él evitando los obstáculos del mapa.
## 2.Implementacion del algoritmo
### 2.1. Obtencion del mapa y coordenadas
En primer lugar, se obtiene el mapa de la ciudad mediante WebGUI.getMap(), representado por una matriz de 400 × 400 píxeles.
El mapa utiliza dos valores:
    255: zonas transitables.
    0: obstáculos y edificios.
La posición del vehículo se obtiene mediante HAL.getPose3d() y el destino mediante WebGUI.getTargetPose().
Para trabajar con la matriz se utilizan las funciones worldToGrid() y gridToWorld(), que permiten convertir entre coordenadas reales y coordenadas del mapa.
### 2.2. Propagación de costes mediante Wave Front
Para implementar el GPP se utiliza el algoritmo Wave Front, basado en una búsqueda en anchura (BFS).
El procedimiento consiste en asignar coste cero a la posición del destino y propagar los costes a las casillas vecinas transitables.
Cada casilla recibe el coste de la anterior más uno:
La propagación se realiza en cuatro direcciones: arriba, abajo, izquierda y derecha.
De esta forma, se obtiene un campo que indica el número mínimo de movimientos necesarios para alcanzar el destino, evitando los obstáculos.
### 2.3.Generación de la trayectoria
Una vez calculado el campo de costes, se genera la trayectoria comenzando desde la posición del vehículo.
En cada paso se selecciona la casilla vecina con menor coste hasta alcanzar el destino.
Para evitar que el vehículo circule demasiado cerca de los edificios, se utiliza un mapa de seguridad que amplía las zonas consideradas como obstáculos.
El programa intenta utilizar un margen de dos casillas y, si no encuentra una ruta válida, prueba con un margen de una casilla.
### 2.4.Control del vehículo
El seguimiento de la trayectoria se realiza mediante un controlador proporcional de orientación.
Se selecciona un punto adelantado de la trayectoria y se calcula el ángulo que debe adoptar el vehículo para dirigirse hacia él.
La velocidad lineal V se adapta dependiendo del error de orientación, permitiendo circular más rápido en las rectas y reduciendo la velocidad en las curvas.
El control se realiza utilizando las funciones HAL.setV() y HAL.setW().
Además, se comprueba que los puntos objetivo sean alcanzables sin atravesar obstáculos. Si el vehículo se desvía demasiado de la trayectoria, el programa intenta calcular una nueva ruta desde su posición actual.
## 3.Visualización
Mediante WebGUI.showPath() se representa la trayectoria calculada sobre el mapa.
También se utiliza WebGUI.showNumpy() para visualizar el campo de costes.
La representación se realiza progresivamente desde el destino, mostrando la expansión de los costes hasta alcanzar el nivel correspondiente a la posición inicial del vehículo.
## 4.Conclusiones
Esta práctica ha permitido comprender el funcionamiento del algoritmo GPP y su aplicación a la navegación autónoma.
La utilización de Wave Front permite obtener un campo de costes que facilita la planificación de trayectorias evitando obstáculos.
Una de las principales dificultades ha sido conseguir que el vehículo siguiera correctamente las rutas, especialmente en las curvas y en las zonas próximas a edificios. Para mejorar su comportamiento se han incorporado márgenes de seguridad y mecanismos de recuperación de trayectoria.

[Grabación de pantalla desde 2026-12-24 19-45-14.webm](https://github.com/user-attachments/assets/f981d9c8-4c00-4533-b657-9eff8407120a)
