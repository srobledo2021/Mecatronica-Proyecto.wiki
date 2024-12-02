Todos estos problemas, se exponen junto con la solución encontrada para cada uno de ellos, sin embargo se implementarán los cambios en futuras versiones.

## Problemas de diseño

### Longitud del cable de la ESP32

Problema:

Debido al diseño del Hardware, los cables salen del interior del tanque por la parte trasera y tienen que recorrer una distancia determinada para conectarse a los diversos actuadores. Sin embargo el cable que llega a la ESP32, a pesar de poder conectarse sin problema, es al girar el servo cuando el cable empieza a tensarse. No es lo suficientemente largo como se tenía en cuenta en un principio.

![image](https://github.com/user-attachments/assets/0a2b9dbc-447e-4401-aaee-25e74d3b1d09)

Esto también está relacionado en parte a un error de medida en la abertura mostrada en la siguiente foto:

![image](https://github.com/user-attachments/assets/121fd1ad-adf0-419a-a6f3-bdd915328264)

La idea inicial del diseño consistía en que el cable de la ESP32 se introdujera por ese hueco junto al del servo que sale del interior de la pieza, sin embargo, el extremo blanco de plástico del cable tiene una distancia mayor a la de la obertura del hueco. Es por ello por lo que se ha encontrado un hueco para pasar el cable en la parte superior, aprovechando el diseño de la pieza del kit. Sin este problema, el cable podría realizar más recorrido.

Solución:

Se pueden realizar diversos cambios en el diseño, el más evidente sería rediseñar la pieza y agrandar este hueco. Sin embargo, si se quiere que la torreta pueda girar sin problemas, los cables tendían que salir del centro del chasis, muy cerca del servo para permitir un mayor recorrido de giro.

### Sujeción de la ESP32 a la torreta

Problema:

Solución:


### Rotación de Servo

Problema:

[Datasheet del servo](http://www.ee.ic.ac.uk/pcheung/teaching/DE1_EE/stores/sg90_datasheet.pdf)

Solución:
