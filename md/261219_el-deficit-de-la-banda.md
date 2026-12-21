19 de diciembre de 2026

# El déficit de la banda

[![El hilo tenso: una figura solitaria de espaldas ante un hilo tenso del que cuelgan nudos, en una llanura brumosa, al estilo de Caspar David Friedrich](../img/261219_el-deficit-de-la-banda.jpg)](../img/261219_el-deficit-de-la-banda.jpg)

Una gráfica que dice si una serie de ciclos gana más o menos de lo que acostumbra. Trabaja sobre los ciclos de La Banda del Rango y cuenta victorias, no precios.

## Qué es

El método toma los ciclos de La Banda del Rango y mide cómo se reparten sus victorias. Un **token** es la unidad en que se compra y se vende un activo digital. La **banda** son dos bordes calculados sobre el propio precio del token: se mira una **ventana** de quince horas, que son novecientas velas de un minuto; se toma el **máximo** y el **mínimo** de la ventana; el **eje** es el promedio de los dos; y cada borde queda a una distancia del eje igual al 22 % del **rango**, que es la distancia entre el máximo y el mínimo.

Un **ciclo** es una compra con su venta: empieza cuando el precio cruza hacia arriba el borde de arriba y termina cuando baja y toca el borde de abajo. Un ciclo es una **victoria** cuando termina con resultado positivo, ya restada la **fricción**, que es lo que cuesta entrar y salir; si el resultado es negativo, es una derrota.

La **serie** son todos los ciclos de un token, en el orden en que ocurrieron. La **referencia** es el porcentaje de victorias de toda la serie.

El **déficit** es la distancia entre el porcentaje de victorias de un tramo de la serie y la referencia. Se mide en **puntos porcentuales**: un punto porcentual es la diferencia entre dos porcentajes, así que pasar del 30 % al 33 % son tres puntos. En la gráfica esa distancia se lee como porcentaje: las dos curvas van en por ciento de victorias y lo que se apartan de la raya es el déficit.

## Las dos curvas

La primera curva es la **ventana de 30**. Para cada ciclo se toman los treinta ciclos que terminan en él, se cuenta cuántos ganaron y se dibuja ese porcentaje: si la ventana gana el 33 % y la referencia es 30,6 %, la curva va 2,4 puntos por encima de la raya. Cada ciclo dentro de la ventana vale 3,33 puntos, porque cien dividido entre treinta da 3,33, y una victoria más o una menos mueve la curva esa cantidad.

La segunda curva es la **acumulada**. Para cada ciclo se cuentan las victorias desde el primero hasta ese y se dibuja el porcentaje de victorias de todo lo corrido, en la misma escala que la primera. Empieza a dibujarse en el ciclo 30: al principio la serie tiene pocos ciclos, un solo resultado mueve el porcentaje decenas de puntos, y ese arranque rompe la escala.

## La gráfica del déficit

La gráfica lleva una sola escala, en por ciento de victorias, y se ajusta siempre a los datos del token: a la izquierda, ese porcentaje, y las dos curvas dentro de él. Una raya horizontal marca la referencia, y lo que cada curva se aparta de ella es el déficit. El nombre del token va en el título, junto a los parámetros de la banda. El eje de ciclos empieza en el 30. El suelo y el techo salen de lo que dibuja la gráfica, la referencia y las dos curvas, con un poco de aire a los dos lados, así que el pico y el valle se ven enteros sin tocar el borde. El recorrido no baja de seis puntos: una serie casi plana no se estira hasta parecer un sismograma. Una escala fija no sirve a dos tokens, y la de la casa, de 20 a 60, aplastaba contra el suelo al que se mueve entre 20 y 33 (21-dic-2026).

## El tamaño de los cierres

El Registro lleva una gemela de esta gráfica: **El tamaño de los cierres**. Mira los mismos ciclos con las mismas dos curvas, pero en vez de contar victorias mide cuánto gana o pierde cada uno: cada ciclo vale su **cierre**, el resultado en por ciento, ya restada la fricción, que enseñan las cajitas del registro. La **ventana de 30** es el promedio de los últimos treinta cierres; la **acumulada**, el promedio desde el primero hasta ese; y la **referencia**, que es la raya, el promedio de toda la serie. Si una serie cierra en 1,2 % y sus últimos treinta ciclos en 2,5 %, la ventana va 1,3 puntos por encima de la raya. Su escala se ajusta siempre a los datos del token, con el mismo aire a los dos lados y el mismo recorrido mínimo: los cierres van de negativos a positivos y cada token tiene los suyos.

## Cómo se usa

1. Se eligen los ciclos de La Banda del Rango de un token: ventana de quince horas, bordes al 22 % del rango, compra al cruzar arriba y venta al cruzar abajo.
2. Se marca cada ciclo como victoria o derrota, según su resultado después de la fricción.
3. Se cuenta la referencia: victorias de la serie entre ciclos de la serie.
4. Se calcula la ventana de 30 en cada ciclo, desde el trigésimo: el porcentaje de victorias de esos treinta ciclos.
5. Se calcula la acumulada en cada ciclo, en porcentaje de victorias.
6. Se dibujan las dos curvas en la misma escala de por ciento de victorias, con la raya de la referencia, el token en el título y el eje de ciclos desde el 30.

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

## La norma

Todo token del Registro lleva las dos gráficas, y en las dos se lee igual: las mismas dos curvas, la ventana de 30 y la acumulada, y una raya horizontal que marca la referencia. En **El déficit de la banda** las curvas van en por ciento de victorias; en **El tamaño de los cierres**, en el promedio de los cierres, con la raya en su referencia. Cada una lleva una sola escala, y las dos se ajustan siempre a los datos del token (21-dic-2026): no hay escala fija, no se recorta ninguna punta, el suelo y el techo dejan un poco de aire arriba y abajo, y el recorrido mínimo impide que una serie casi plana se amplíe hasta parecer un sismograma. Ninguna se pide ni se configura: las dos entran solas cuando la serie llega a treinta ciclos.

© 2026 Osmancito
