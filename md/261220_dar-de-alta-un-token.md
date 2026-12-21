20 de diciembre de 2026

# Dar de alta un token

[![La pieza nueva: una rueda de latón recién labrada en el hueco de un mecanismo de madera, sobre el banco de un taller, al estilo de Alberto Durero](../img/261220_dar-de-alta-un-token.jpg)](../img/261220_dar-de-alta-un-token.jpg)

El procedimiento para sumar un token al Observatorio: su línea en la lista, su banda, su ventana y su serie horneada.

## Qué es

Un **token** es la unidad en que se compra y se vende un activo digital. El **Observatorio** es la sala del sitio que mira el mercado; sus páginas son el Monitor, Registros y Exec. **Dar de alta** un token es sumarlo al Observatorio para que el Monitor y el registro lo enseñen junto a los demás, sin abrir una página nueva.

Todo lo que cambia de un token a otro vive en una sola lista: `mercado/fondos/monitor-sox/tokens.mjs`. Las páginas leen esa lista. De ahí salen el menú de tokens, el título de la página, su descripción, la ventana, la banda y el programa que dibuja las gráficas. Por eso dar de alta un token es agregar una entrada a la lista y nada más.

## La entrada de la lista

Una entrada lleva nueve datos:

- **nombre**: la palabra que va en el menú, como «EDEN».
- **titulo**: el título de la pestaña de su página, como «Monitor EDEN».
- **modulo**: el programa que dibuja sus gráficas. Hay dos: `./monitor-sox.mjs` para la pareja SOXL y SOXS, y `./monitor-token.mjs` para un token solo.
- **fichas**: las fichas que se enseñan, que son los nombres con que se compra y se vende, como SOXL o EDEN.
- **simbolos**: los pares de Binance de donde salen sus velas, como `EDENUSDT`; el primero es el que manda.
- **ventana**: las velas de un minuto que se miran. Novecientas son quince horas; mil doscientas, veinte.
- **banda**: cómo se calculan los dos bordes del ciclo. `fijo` es el tanto por ciento del eje, que es el método del SOX; `rango` es k × el rango de la ventana, que es el método del estudio del 19 de diciembre de 2026.
- **k**: el número que multiplica el rango en la banda de rango, y el que usa el Monitor para dibujar su banda.
- **descripcion**: una línea que dice qué mira ese token; va en la descripción de la página.

El de EDEN, que es el caso de un token solo:

```
EDEN: {
  nombre: 'EDEN', titulo: 'Monitor EDEN', modulo: './monitor-token.mjs',
  fichas: ['EDEN'], simbolos: ['EDENUSDT'],
  ventana: 1200, banda: { modo: 'rango', valor: 0.4 }, k: 0.4,
  descripcion: 'EDEN contra su banda de 20 horas: el ciclo, su precio real y la fricción.',
},
```

El orden del menú está en `ORDEN`, al final de la lista. Los tokens salen en ese orden y el primero es el que abre la página cuando no se elige ninguno.

## La banda y la ventana

La ventana y la k no se adivinan: salen de estudiar los ciclos del token sobre una serie larga de velas de un minuto. El estudio del 19 de diciembre de 2026 dejó el SOX con quince horas y k 0,22 y el EDEN con veinte horas y k 0,40; SOXL y SOXS entraron el 21 de diciembre con la ventana y la k del SOX. Las cuatro están en la lista. La **fricción**, que es lo que cuesta entrar y salir, es la misma para todos, 0,4, y no se cambia por token: vive en el motor.

La banda fija del SOX es el método de las novecientas velas y el cuatro por ciento, congelado el 11 de diciembre de 2026. Lo comparten el Monitor, el Executor y el Vigía, así que no se toca desde la página: un token nuevo lleva su propia banda y no cambia la del SOX.

## El registro

El Monitor baja las velas en el momento en que se abre la página, porque necesita el precio de ahora: son 90.000 velas de un minuto, unos veinte segundos en una conexión rápida y más en un teléfono. El registro no las necesita: enseña la serie entera de ciclos, que cambia poco, y por eso la lee de un archivo horneado, `mercado/fondos/monitor-sox/registro-<token>.json`, como el registro del SOX lee el suyo.

Ese archivo lo escribe `.github/registro-tokens.mjs`, que recorre la lista y hornea la serie de cada token cuyo módulo es el de un token solo. Lo corre el flujo de la tabla de cruces, dos veces al día, y lo guarda en el repositorio junto con la tabla. Un token nuevo queda horneado en la pasada siguiente, sin tocar el programa.

## Cómo se usa

1. Se estudia el token y se deciden su ventana y su k.
2. Se agrega su entrada a `tokens.mjs`, con los nueve datos.
3. Se agrega su nombre a `ORDEN`, en el puesto donde va en el menú.
4. Se corre `.github/registro-tokens.mjs` para hornear su serie, y se guarda el archivo.
5. Se abren el Monitor y el registro en el sitio publicado y se comprueba que el token sale en el menú, que se dibujan sus dos gráficas del registro, el déficit de la banda y el tamaño de los cierres, y que sus cifras tienen número.
6. Se mira el registro en una pantalla angosta: la curva tiene que caber en el ancho de la pantalla, sin que la página se vaya de lado.

## Lo que se comprueba

- El menú de tokens de las dos páginas sale de la lista, así que un token nuevo aparece solo; si no aparece, falta en `ORDEN`.
- Las pruebas de estructura y navegación pasan: `node --test pruebas/estructura-sitio.mjs pruebas/navegacion-compacta.mjs pruebas/monitor-integrado.mjs`.
- El registro dice «sin dato» y lo explica cuando el archivo horneado no está; nunca deja un hueco vacío.
- La curva del registro lleva la regla de ancho completo en el estilo de la página. Sin ella el lienzo mide 1200 píxeles y en el teléfono se sale de la pantalla.
- El token nuevo no cambia el método del SOX: su banda fija, su ventana y su fricción siguen como están, porque el Executor y el Vigía los comparten.

© 2026 Osmancito
