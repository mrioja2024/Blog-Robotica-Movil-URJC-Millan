
# Práctica: Monte Carlo Laser Localization

## Objetivo

El objetivo de esta práctica es conseguir que un robot se localice de forma autónoma en un entorno conocido utilizando un sensor láser, la odometría y el algoritmo de Monte Carlo adaptativo (AMCL).

## Implementación

El algoritmo se basa en un filtro de partículas, donde cada partícula representa una posible posición y orientación del robot y tiene asociado un peso.

Inicialmente se generan 1000 partículas distribuidas aleatoriamente por las zonas libres del mapa.

### Modelo probabilístico de movimiento

Utilizo `HAL.getOdom()` para calcular el desplazamiento y el giro del robot entre dos actualizaciones.

Este movimiento se aplica a todas las partículas teniendo en cuenta su orientación. Además, añado ruido gaussiano para representar la incertidumbre de la odometría.

### Modelo probabilístico de observación

Para cada partícula simulo los rayos del láser utilizando el mapa conocido y comparo las distancias teóricas con las mediciones reales del sensor.

Las partículas con menor error reciben un peso mayor, ya que tienen más probabilidades de representar la posición real del robot.

Para reducir el coste computacional utilizo 18 de las 180 mediciones disponibles.

### Algoritmo de la ruleta

Para generar las nuevas poblaciones utilizo el algoritmo de la ruleta.

Las partículas con mayor peso tienen más probabilidades de ser seleccionadas, lo que permite que la población se concentre progresivamente alrededor de la posición del robot.

También introduzco un 5 % de partículas aleatorias para mantener la diversidad de la población.

### Población adaptativa

El número de partículas cambia dependiendo de la calidad de la localización.

Estado Número de partículas 
Mal localizado  1000 
Localización intermedia  500 
Bien localizado  200 

Si el error del modelo sensorial es demasiado elevado durante varias actualizaciones consecutivas, se reinicia la población en posiciones aleatorias.

## Problemas encontrados

Durante el desarrollo tuve problemas con la conversión de las coordenadas del mapa, lo que provocaba que algunas partículas apareciesen en zonas ocupadas.

Para solucionarlo, intercambié las filas y columnas de la matriz del mapa y corregí el desfase angular del láser de 90 grados.

Tras realizar estos cambios, las partículas consiguieron concentrarse alrededor de la posición real del robot.

## Resultado final

El robot consigue localizarse y mantener una estimación de su posición y orientación mientras se desplaza por la casa.

Una vez localizado, el número de partículas disminuye de 1000 a 200, reduciendo así el coste computacional del algoritmo.

## Vídeo demostrativo

En el siguiente vídeo se puede observar la concentración de las partículas, la adaptación de la población y el seguimiento de la posición del robot durante su movimiento.


[Grabación de pantalla desde 2026-12-27 10-31-58.webm](https://github.com/user-attachments/assets/190d3589-10c3-44b4-8222-488832608e7a)

## Conclusión

Con esta práctica he podido comprobar cómo un filtro de partículas permite estimar la posición de un robot combinando la información del láser con la odometría.

El uso de una población adaptativa permite reducir el coste computacional cuando el robot está bien localizado, manteniendo la posibilidad de recuperar la localización cuando aumenta la incertidumbre.
