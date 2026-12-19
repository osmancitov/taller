19 de diciembre de 2026

# El déficit de la banda

[![El hilo tenso: una figura solitaria de espaldas ante un hilo tenso del que cuelgan nudos, en una llanura brumosa, al estilo de Caspar David Friedrich](../img/261219_el-deficit-de-la-banda.jpg)](../img/261219_el-deficit-de-la-banda.jpg)

Una gráfica que dice si una serie de ciclos gana más o menos de lo que acostumbra. Trabaja sobre los ciclos de La Banda del Rango y cuenta victorias, no precios.

## Qué es

El método toma los ciclos de La Banda del Rango y mide cómo se reparten sus victorias. Un **token** es la unidad en que se compra y se vende un activo digital. La **banda** son dos bordes calculados sobre el propio precio del token: se mira una **ventana** de quince horas, que son novecientas velas de un minuto; se toma el **máximo** y el **mínimo** de la ventana; el **eje** es el promedio de los dos; y cada borde queda a una distancia del eje igual al 22 % del **rango**, que es la distancia entre el máximo y el mínimo.

Un **ciclo** es una compra con su venta: empieza cuando el precio cruza hacia arriba el borde de arriba y termina cuando baja y toca el borde de abajo. Un ciclo es una **victoria** cuando termina con resultado positivo, ya restada la **fricción**, que es lo que cuesta entrar y salir; si el resultado es negativo, es una derrota.

La **serie** son todos los ciclos de un token, en el orden en que ocurrieron. La **referencia** es el porcentaje de victorias de toda la serie.

El **déficit** es la distancia entre el porcentaje de victorias de un tramo de la serie y la referencia. Se mide en **puntos porcentuales**: un punto porcentual es la diferencia entre dos porcentajes, así que pasar del 30 % al 33 % son tres puntos.

## Las dos curvas

La primera curva es la **ventana de 30**. Para cada ciclo se toman los treinta ciclos que terminan en él, se cuenta cuántos ganaron y se compara su porcentaje con la referencia. El resultado se mide en puntos: si la ventana gana el 33 % y la referencia es 30,6 %, la curva marca +2,4. Cada ciclo dentro de la ventana vale 3,33 puntos, porque cien dividido entre treinta da 3,33, y una victoria más o una menos mueve la curva esa cantidad.

La segunda curva es la **acumulada**. Para cada ciclo se cuentan las victorias desde el primer ciclo hasta ese, y se dibuja el porcentaje de victorias, no la distancia a la referencia. Empieza a dibujarse en el ciclo 30: al principio la serie tiene pocos ciclos, un solo resultado mueve el porcentaje decenas de puntos, y ese arranque rompe la escala.

## La gráfica

La gráfica lleva dos ejes: a la izquierda, los puntos de la ventana de 30; a la derecha, el porcentaje de victorias de la acumulada. Una raya horizontal marca la referencia. El nombre del token va en el título, junto a los parámetros de la banda. El eje de ciclos empieza en el 30 y el eje vertical se ajusta a lo que ocupan las curvas, sin aire de más.

## Cómo se usa

1. Se eligen los ciclos de La Banda del Rango de un token: ventana de quince horas, bordes al 22 % del rango, compra al cruzar arriba y venta al cruzar abajo.
2. Se marca cada ciclo como victoria o derrota, según su resultado después de la fricción.
3. Se cuenta la referencia: victorias de la serie entre ciclos de la serie.
4. Se calcula la ventana de 30 en cada ciclo, desde el trigésimo, y se mide en puntos contra la referencia.
5. Se calcula la acumulada en cada ciclo, en porcentaje de victorias.
6. Se dibujan las dos curvas con los dos ejes, la raya de la referencia, el token en el título y los ejes recortados.

## El ejemplo

El ejemplo se hizo con SOXL:

```
SOXL
144 ciclos
44 victorias
referencia: 30,6 %

la ventana que más sube
cierra en el ciclo 62
43,3 % = +12,8 puntos

la que más baja
cierra en el ciclo 36
−10,6 puntos

la acumulada, del ciclo 30 al 144
entre 26,8 % y 35,5 %
cierra en la referencia
```

La ventana más alta se repite cerrando en los ciclos 65, 66 y 67. La acumulada se mueve cerca de la referencia: entre el ciclo 30 y el 144 no se aparta más de cinco puntos.

© 2026 Osmancito
