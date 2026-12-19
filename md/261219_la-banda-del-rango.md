19 de diciembre de 2026

# La Banda del Rango

[![Los dos bordes: una figura solitaria de espaldas, de pie en una llanura, entre dos bandas de niebla paralelas, al estilo de Ferdinand Hodler](../img/261219_la-banda-del-rango.jpg)](../img/261219_la-banda-del-rango.jpg)

Un método para decidir cuándo comprar y cuándo vender un token. No mira otros mercados ni noticias: todo sale de su propio precio.

## Qué es

El método trabaja con un solo token y una sola ficha: el gráfico de su precio, vela a vela, en velas de un minuto. Un **token** es la unidad en que se compra y se vende un activo digital. Una **vela** es la marca que deja el precio durante un minuto: el precio con que abre, el más alto, el más bajo y el precio con que cierra.

La **ventana** es el tramo que se mira: quince horas, que son novecientas velas de un minuto. De la ventana salen dos números: el **máximo**, el precio más alto del tramo, y el **mínimo**, el más bajo.

El **eje** es el promedio del máximo y del mínimo. No es el precio de ahora: es el centro de la ventana, y se mueve con ella, vela a vela.

El **rango** es la distancia entre el máximo y el mínimo.

## La banda

La **banda** son dos bordes, uno arriba del eje y otro abajo, a la misma distancia: el 22 % del rango por lado. Sumados, los dos bordes abarcan el 44 % del rango. Ese 22 % es el valor recomendado para esta moneda.

- Borde de arriba: eje + 0,22 × rango.
- Borde de abajo: eje − 0,22 × rango.

## El ciclo

Un **ciclo** es una compra con su venta. Empieza cuando el precio cruza el borde de arriba: ahí se compra. Termina cuando el precio baja y toca el borde de abajo: ahí se vende. Con la venta, el ciclo se cierra y puede empezar el siguiente. Cruzar un borde es pasar de un lado al otro.

Cada ciclo paga una **fricción** de 0,4: lo que cuesta entrar y salir, que son las comisiones y la diferencia entre el precio que se pide y el que se consigue. El 0,4 se resta al resultado de cada ciclo.

## Cómo se usa

1. Se elige un token y se miran sus velas de un minuto.
2. Se toman las últimas novecientas velas y se sacan el máximo, el mínimo, el eje y el rango.
3. Se calculan los dos bordes con el 22 % del rango.
4. Se compra cuando el precio cruza el borde de arriba.
5. Se vende cuando el precio toca el borde de abajo.
6. Al resultado de cada ciclo se le resta 0,4.

El eje y los bordes se recalculan con cada vela nueva, porque la ventana avanza.

© 2026 Osmancito
