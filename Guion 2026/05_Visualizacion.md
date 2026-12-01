# 5. Visualización

**En este capítulo:** cómo elegir el objeto visual adecuado para cada pregunta, cómo construir una página de inicio con los indicadores principales y cómo crear una página de detalle a la que se llega con un clic. Después verás cómo el profesor construye una página de análisis de rutas con cuatro técnicas: tooltips, marcadores y botones, parámetros de campo y cálculos visuales. Y terminarás con un ejercicio final: una página de análisis de producto hecha por ti.

**Punto de partida:** `Mi_Modelo_Ventas.pbix`, tal como lo dejaste al final del capítulo 4. Si no lo terminaste, abre `C:\Curso-Power-BI-Basico-main\Proyecto Modelo de Ventas\Checkpoint_Cap4_DAX.pbix` y guárdalo con el nombre `Mi_Modelo_Ventas.pbix`.

Este capítulo es corto a propósito. Con un buen modelo y buenas medidas, construir un informe es rápido: arrastrar medidas y atributos a objetos visuales. Lo difícil ya está hecho.

---

## 5.1 De la pregunta al gráfico

![Qué gráfico para qué pregunta](infografias/18_que_grafico.svg)

Antes de elegir un objeto visual, formula la pregunta que tiene que responder. Casi todas encajan en uno de estos casos:

| Pregunta | Objeto visual | Ejemplo |
|---|---|---|
| ¿Cuánto? Una sola cifra | **Tarjeta** | Ventas de 2025 |
| ¿Quién vende más? Comparar categorías | **Gráfico de barras** (horizontal) | Ventas por familia, ordenadas |
| ¿Cómo evoluciona? A lo largo del tiempo | **Gráfico de líneas** | Ventas por mes frente al año anterior |
| ¿Cuál es el detalle? Ver cifras exactas | **Matriz** | Ventas, margen y presupuesto por cliente |
| ¿Qué quiero ver? Elegir el filtro | **Segmentación** | Ejercicio, mes, familia |

Tres consejos que mejoran casi cualquier informe:

- **Ordena las barras** de mayor a menor. Nadie busca las familias por orden alfabético.
- **Pocos colores.** Usa el color para destacar algo (lo que está por debajo del presupuesto), no para decorar.
- **Una página, una pregunta principal.** Si una página intenta responderlo todo, no responde nada.

---

## 5.2 La página de inicio

### Ejercicio 5.2.a · Los indicadores

1. Renombra la primera página como `Inicio` (doble clic en la pestaña de la parte inferior).
2. Inserta cuatro objetos visuales **Tarjeta**, uno con cada medida: `Ventas`, `% Margen`, `% GAP` y `% Var. Ventas`.
3. Colócalas en fila en la parte superior de la página.

### Ejercicio 5.2.b · Las segmentaciones

1. Inserta una **Segmentación** con `Ejercicio` y otra con `Mes nombre`.
2. En el formato de la segmentación de `Ejercicio`, elige el estilo **Mosaico**, para que los años se vean como botones.
3. Selecciona 2025 y los meses de enero a septiembre. Las cuatro tarjetas se recalculan.

### Ejercicio 5.2.c · Evolución mensual

1. Inserta un **Gráfico de líneas**.
2. **Eje X:** `Mes nombre`. **Eje Y:** `Ventas` y `Ventas AA`.
3. Comprueba que los meses salen en orden de calendario: lo configuraste en el capítulo 3 con **Ordenar por columna**.

### Ejercicio 5.2.d · Ranking de familias

1. Inserta un **Gráfico de barras agrupadas** (barras horizontales).
2. **Eje Y:** `Familia`. **Eje X:** `Ventas`.
3. Ordénalo de mayor a menor: en los tres puntos (**...**) del objeto visual > **Ordenar eje > Ventas** y **Orden descendente**.

### Ejercicio 5.2.e · Todo está conectado

Haz clic en la barra de CERVEBEL. Las tarjetas y el gráfico de líneas se filtran: ahora muestran solo esa familia. Vuelve a hacer clic para quitar el filtro.

Es el mismo mecanismo de siempre: tu clic filtra `DimProducto`, el filtro cae a los hechos y todas las medidas se recalculan. El informe no sabe nada de familias ni de clientes; lo sabe el modelo.

> Si quieres que un objeto visual no se filtre al hacer clic en otro, selecciona el que filtra y usa **Formato > Editar interacciones**.

---

## 5.3 Obtener detalles: una página por cliente

Una página de inicio responde «¿cómo vamos?». Cuando algo llama la atención, la siguiente pregunta es «¿y este cliente, qué le pasa?». La función **Obtener detalles** permite saltar desde cualquier gráfico a una página con el detalle del elemento en el que has hecho clic.

### Ejercicio 5.3.a · Crear la página de detalle

1. Añade una página nueva con el **+** de la parte inferior y llámala `Detalle cliente`.
2. Con la página vacía seleccionada, en el panel **Visualizaciones**, busca la zona **Obtener detalles** y arrastra a ella el campo `Cliente` de `DimCliente`.
3. Power BI añade automáticamente un botón para volver, en la esquina superior izquierda.
4. Construye la página:
   - Una **Tarjeta** con `Cliente`, para ver de un vistazo de quién es la página.
   - Tarjetas con `Ventas`, `% Margen` y `% Var. Ventas`.
   - Un **Gráfico de líneas** con `Ventas` y `Ventas AA` por `Mes nombre`.
   - Una **Matriz** con `Familia` en filas y `Ventas`, `Margen` y `% Margen` en valores.

### Ejercicio 5.3.b · Usarla

1. Vuelve a `Inicio` y añade una **Matriz** con `Cliente` en filas y `Ventas`, `Presupuesto` y `% GAP` en valores. Ordénala por `Ventas`.
2. Haz clic derecho sobre un cliente > **Obtener detalles > Detalle cliente**.
3. Llegas a la página de detalle filtrada por ese cliente. Fíjate en que también se mantienen los filtros de ejercicio y mes que tenías en `Inicio`.
4. Para volver, pulsa el botón de la esquina con **Ctrl** pulsada (en Power BI Desktop, los botones se activan con Ctrl + clic).

Guarda `Mi_Modelo_Ventas.pbix`.

---

## La página Análisis de rutas

En los apartados 5.4 a 5.7, el profesor construye en directo una página nueva: **Análisis de rutas**. Cada apartado le añade una técnica: un tooltip, marcadores y botones, un parámetro de campo y cálculos visuales.

**Tú no tienes que hacer nada todavía: mira y pregunta.** Cada apartado explica la técnica y recoge los pasos que se siguen en clase, para que puedas consultarlos después. Los necesitarás en el 5.8, donde construirás tú solo una página de análisis de producto con estas mismas técnicas.

Así queda la página al terminar el 5.7 (orientativo). A la izquierda y arriba, el **esqueleto** que viene al duplicar `Análisis de clientes`: botonera, segmentaciones y tarjetas de cabecera.

```
+------------------------------------------------------------------+
| [Última actualización]                           [Última venta]  |
+-------------+----------------------------------------------------+
| Home        | Ventas | % Margen | Nº clientes     [Ver cifra]    |
| Clientes    +----------------------------------------------------|
| > Rutas     | Rutas (barras, con tooltip)  | Ranking de rutas    |
| Producto    |                              | % total y acum.     |
|             +----------------------------------------------------|
| [Ejercicio] | [Evolución] [Detalle]                              |
| [Familia]   | Evolución mensual  /  Matriz Ruta x Mes            |
| [Ruta]      |                                                    |
+-------------+----------------------------------------------------+
```

---

## 5.4 Tooltips: más información al pasar el ratón

Al pasar el ratón por una barra, Power BI muestra un pequeño cuadro con el valor: es el **tooltip** (en Power BI Desktop, *información sobre herramientas*). Por defecto solo enseña el campo y la cifra. Se puede sustituir por una **página de tooltip**: una página pequeña, diseñada por ti, que aparece filtrada por el elemento que tiene el ratón encima.

### 5.4.a · Preparar la página de rutas

1. Duplica la página `Análisis de clientes`: clic derecho en su pestaña > **Duplicar página**. Llama a la copia `Análisis de rutas`.
2. Borra todo menos el **esqueleto**: la botonera, las segmentaciones y las tarjetas de la cabecera. Así la página nueva tiene los mismos filtros y la misma navegación en el mismo sitio que las demás, sin rehacer nada. Fíjate en que la botonera ya incluye la página nueva.
3. En la segmentación de `Cliente`, cambia el campo por `Ruta`: en esta página tiene más sentido filtrar por ruta.
4. Inserta tres tarjetas en fila: `Ventas`, `% Margen` y `Nº clientes`.
5. Debajo, inserta un **Gráfico de barras agrupadas** con `Ruta` en el **Eje Y** y `Ventas` en el **Eje X**, ordenado de mayor a menor. Ponle el título `Rutas`.

### 5.4.b · Crear la página de tooltip

1. Añade una página nueva y llámala `Tooltip ruta`.
2. Con la página seleccionada (haz clic en una zona vacía del lienzo), abre el panel **Formato** de la página:
   - En **Información de la página**, activa **Permitir el uso como información sobre herramientas**.
   - En **Configuración del lienzo**, elige el tipo **Información sobre herramientas**. La página se queda en un tamaño pequeño, de unos 320 × 240 píxeles.
3. Construye la página, sin llenarla demasiado:
   - Tarjetas con `Ventas`, `% Margen` y `Nº clientes`.
   - Un **Gráfico de barras** pequeño con `Cliente` en el **Eje Y** y `Ventas` en el **Eje X**.
4. Deja solo los 5 mejores clientes. En el panel **Filtros**, despliega el filtro de `Cliente` en ese gráfico:
   - **Tipo de filtro:** **N superior**.
   - **Mostrar elementos:** **Superior**, **5**.
   - **Por valor:** arrastra `Ventas`.
   - Pulsa **Aplicar filtro**.
5. Oculta la página: clic derecho en la pestaña > **Ocultar página**. El usuario no necesita verla como página normal.

### 5.4.c · Asignarla al gráfico de rutas

1. Vuelve a `Análisis de rutas` y selecciona el gráfico `Rutas`.
2. En **Formato > General > Información sobre herramientas**, elige el tipo **Página de informe** y, en **Página**, `Tooltip ruta`.
3. Pasa el ratón por la primera ruta. Aparece tu página, filtrada por esa ruta: sus ventas, su margen, cuántos clientes tiene y cuáles son los 5 mejores.

Funciona por el mismo mecanismo de siempre: la barra que tiene el ratón encima filtra la página de tooltip, igual que un clic filtra el resto de la página.

> Fíjate en que el tooltip también respeta las segmentaciones. Si eliges 2025, el tooltip muestra 2025.

---

## 5.5 Marcadores y botones

Un **marcador** guarda cómo está una página en un momento dado: qué objetos visuales se ven y cuáles están ocultos. Un **botón** aplica ese marcador con un clic. Juntos sirven para que una misma zona de la página muestre cosas distintas sin llenarla de objetos visuales. En la parte inferior de `Análisis de rutas` vas a poder elegir entre ver la evolución mensual o el detalle por ruta y mes.

### 5.5.a · Preparar los dos objetos visuales

1. En la parte inferior de `Análisis de rutas`, inserta un **Gráfico de líneas** con `Mes nombre` en el **Eje X** y `Ventas` y `Ventas AA` en el **Eje Y**. Ponle el título `Evolución mensual`.
2. Inserta una **Matriz** con `Ruta` en **Filas**, `Mes nombre` en **Columnas** y `Ventas` en **Valores**. Ponle el título `Detalle por ruta y mes`.
3. Da a la matriz el mismo tamaño que el gráfico de líneas y colócala exactamente encima.
4. Abre en la cinta **Ver** los paneles **Selección** y **Marcadores**.
5. En el panel **Selección** aparecen todos los objetos visuales de la página. Haz doble clic en el nombre del gráfico de líneas y llámalo `Evolución`. Llama a la matriz `Detalle`. Así sabrás cuál es cuál.

### 5.5.b · Crear los marcadores

1. En el panel **Selección**, oculta `Detalle` con el icono del ojo. Se ve solo el gráfico.
2. En el panel **Marcadores**, pulsa **Agregar**. Haz doble clic en el marcador creado y llámalo `Rutas - Evolución`.
3. Ahora invierte los ojos: oculta `Evolución` y muestra `Detalle`.
4. **Agregar** otra vez y llama al nuevo marcador `Rutas - Detalle`.
5. En cada marcador, abre los tres puntos (**...**) y **desmarca Datos**. Deja marcados **Mostrar** y **Página actual**.

> **Por qué desmarcar Datos.** Con **Datos** marcado, el marcador también guarda los filtros y segmentaciones del momento en que lo creaste. Al pulsar el botón, el usuario perdería el año y los meses que hubiera elegido. Con **Datos** desmarcado, el marcador solo cambia lo que se ve.

> Si más adelante cambias la página, déjala como la quieres y pulsa **...** > **Actualizar** en el marcador. Si no lo haces, el marcador sigue aplicando el estado antiguo.

### 5.5.c · Los botones

1. **Insertar > Botones > En blanco**.
2. En el formato del botón, activa **Acción**. En **Tipo** elige **Marcador** y en **Marcador** elige `Rutas - Evolución`.
3. En **Estilo > Texto**, escribe `Evolución`.
4. Repite con otro botón: marcador `Rutas - Detalle` y texto `Detalle`.
5. Coloca los dos botones encima de la zona que cambian.
6. Prueba los botones con **Ctrl + clic**. Cambia antes el año en la segmentación y comprueba que el filtro se mantiene al pasar de una vista a otra.

> **Atajo:** **Insertar > Botones > Navegador > Navegador de marcadores** crea de una vez un botón por cada marcador del informe. Si tienes marcadores en varias páginas, agrupa los de cada página (selecciónalos con Ctrl > **...** > **Agrupar**) y elige el grupo en el formato del navegador.

---

## 5.6 Parámetro de campo

El gráfico `Rutas` ordena las rutas por ventas. Pero una ruta puede vender mucho con poco margen, o tener pocos clientes muy grandes. Para verlo no hace falta un gráfico para cada cifra. Un **parámetro de campo** es una pequeña tabla con una lista de campos o medidas: el usuario elige uno en una segmentación y el gráfico cambia.

### 5.6.a · Crear el parámetro de campo

1. En la cinta **Modelado**, elige **Nuevo parámetro > Campos**.
2. En **Nombre**, escribe `Ver cifra`.
3. En la lista de la derecha, abre `_Medidas` y marca por este orden: `Ventas`, `Margen` y `Nº clientes`. El orden en que los marcas es el orden en que saldrán en la segmentación.
4. Deja marcada la casilla **Agregar segmentación a esta página** y pulsa **Crear**.

Power BI crea una tabla nueva, `Ver cifra`, y una segmentación con las tres medidas. Colócala a la derecha de las tarjetas.

> Si en tu versión de Power BI Desktop no aparece **Nuevo parámetro > Campos**, revisa **Archivo > Opciones y configuración > Opciones > Características en versión preliminar** y activa **Parámetros de campo**.

### 5.6.b · Usarlo en el gráfico de rutas

1. Selecciona el gráfico `Rutas`. Quita `Ventas` del **Eje X** y arrastra en su lugar el campo `Ver cifra` de la tabla `Ver cifra`.
2. Ordena el gráfico por `Ver cifra`, de mayor a menor.
3. En la segmentación, elige `Margen` y después `Nº clientes`. El gráfico cambia de cifra y las rutas se reordenan.
4. En el formato de la segmentación, en **Configuración de la segmentación > Selección**, activa **Selección única**, para que el usuario elija una sola cifra cada vez.

¿La ruta que más vende es también la que más margen deja? ¿Y la que tiene más clientes?

### 5.6.c · Cambiar los nombres que se ven

Selecciona la tabla `Ver cifra` en el panel **Datos**. En la barra de fórmulas verás algo parecido a esto:

```
Ver cifra = {
    ("Ventas", NAMEOF('_Medidas'[Ventas]), 0),
    ("Margen", NAMEOF('_Medidas'[Margen]), 1),
    ("Nº clientes", NAMEOF('_Medidas'[Nº clientes]), 2)
}
```

Cada línea es una opción de la segmentación: el texto que se ve, la medida a la que apunta y el orden. Cambia `"Nº clientes"` por `"Clientes"` y pulsa **Intro**: la segmentación muestra el nombre nuevo. Así puedes poner nombres más claros sin tocar el modelo.

> Un parámetro de campo también puede contener **columnas**. Por ejemplo, uno con `Familia`, `Cliente`, `Provincia` y `Ruta` deja elegir por qué se agrupa un gráfico. Se crea igual, marcando columnas en lugar de medidas.

---

## 5.7 Cálculos visuales

Un **cálculo visual** es una fórmula DAX que vive dentro de un objeto visual, no en el modelo. Calcula sobre lo que el objeto visual ya muestra: la fila anterior, el total, el acumulado. Para este tipo de cálculos es mucho más sencillo que una medida.

| Medida | Cálculo visual |
|---|---|
| Se guarda en el modelo y se puede usar en cualquier objeto visual | Solo existe en el objeto visual donde la creas |
| Calcula a partir de los filtros del modelo | Calcula a partir de las filas y columnas del objeto visual |
| La ven otros informes y la IA | No la ve nadie más |

Regla práctica: si el cálculo tiene sentido de negocio y lo vas a usar en más sitios, **medida**. Si es una forma de presentar lo que ya se ve en un gráfico (porcentaje del total, acumulado, media móvil), **cálculo visual**.

### 5.7.a · Peso de cada ruta y acumulado

1. En `Análisis de rutas`, a la derecha del gráfico `Rutas`, inserta una **Tabla** con `Ruta` y `Ventas`. Ordénala por `Ventas`, de mayor a menor, y ponle el título `Ranking de rutas`.
2. Con la tabla seleccionada, pulsa **Nuevo cálculo visual** en la cinta **Inicio**. Se abre el modo de edición de cálculos visuales, con la tabla en grande y una barra de fórmulas.
3. Escribe y pulsa **Intro**:

   ```
   % del total = DIVIDE ( [Ventas], COLLAPSEALL ( [Ventas], ROWS ) )
   ```

   `COLLAPSEALL` sube hasta el total de las filas: cada ruta se divide entre el total de la tabla.
4. Crea un segundo cálculo visual:

   ```
   % acumulado = DIVIDE ( RUNNINGSUM ( [Ventas] ), COLLAPSEALL ( [Ventas], ROWS ) )
   ```

   `RUNNINGSUM` va sumando fila a fila, en el orden de la tabla.
5. Da a los dos cálculos formato de porcentaje con un decimal y vuelve al informe con **Atrás** (arriba a la izquierda).

Resultado: un análisis de Pareto. Lee la columna `% acumulado`: ¿cuántas rutas hacen falta para llegar al 80 % de las ventas?

> Compáralo con el ejercicio 4.3.b. Añade a esta tabla la medida `% sobre total` que creaste allí: da 100 % en todas las rutas, porque `ALL ( DimProducto )` quita el filtro de producto, pero no el de ruta. Tendrías que crear otra medida con `ALL ( DimRuta )`. El cálculo visual, en cambio, funciona con cualquier campo que pongas en las filas. Quita `% sobre total` de la tabla cuando lo hayas visto.

### 5.7.b · Media móvil en el gráfico de evolución

1. Pulsa el botón `Evolución` para ver el gráfico de líneas, selecciónalo y pulsa **Nuevo cálculo visual**.
2. Escribe:

   ```
   Media móvil 3 meses = MOVINGAVERAGE ( [Ventas], 3 )
   ```

3. Vuelve al informe. El gráfico tiene una línea más: la media de cada mes con los dos anteriores, que suaviza los altibajos y deja ver la tendencia.
4. Has cambiado la página después de crear los marcadores: pulsa **...** > **Actualizar** en `Rutas - Evolución` (con el gráfico visible) para que el marcador quede al día.

> No hace falta escribir las fórmulas de memoria. En el modo de edición, el botón **fx** ofrece plantillas: total acumulado, media móvil, porcentaje del elemento primario, comparación con el anterior, etc.

---

## 5.8 Ejercicio final · Tu página de Análisis de producto

Ahora te toca a ti. Con lo que has visto en la página de rutas, vas a construir solo una página completa en tu `Mi_Modelo_Ventas.pbix`. No hay clics paso a paso: el enunciado te dice qué tiene que conseguir cada parte y te da pistas que te remiten a los apartados donde se explica. Cuando termines, la página debe responder a una pregunta: **¿qué productos y familias nos hacen ganar dinero, y cuáles solo nos hacen vender?**

Así debe quedar. Los círculos naranjas indican el paso del enunciado que construye cada parte:

![Así debe quedar la página Análisis de producto](infografias/19_analisis_producto.svg)

### Paso 1 · La página y los filtros

1. Crea la página `Análisis de producto` partiendo del **esqueleto** de `Análisis de clientes`: la botonera, las segmentaciones y las tarjetas de la cabecera tienen que quedar exactamente en el mismo sitio que en las demás páginas (en gris en la imagen). Pista: 5.4.a.
2. Comprueba que la botonera lleva a la página nueva y que, desde ella, puedes volver a las demás.
3. Deja las segmentaciones como vienen. Si eliges 2025 en `Análisis de clientes`, ¿se mantiene al llegar a esta página? Si no, revisa **Ver > Sincronizar segmentaciones**.

### Paso 2 · Los indicadores

1. Crea una fila de cuatro tarjetas: `Ventas`, `% Margen`, `Cantidad` y el número de productos distintos vendidos.
2. Esta última medida no existe todavía: créala tú y llámala `Nº productos`. Pista: es la misma idea que `Nº clientes` (4.2.a), pero con otra columna.

**Comprueba:** con los mismos filtros, `Ventas` y `% Margen` dan exactamente lo mismo que en `Inicio`.

### Paso 3 · ¿Qué familias pesan más?

1. Debajo de las tarjetas, representa las ventas por familia con un objeto visual en el que **cada familia sea un rectángulo de tamaño proporcional a sus ventas**. No es un gráfico de barras: búscalo en el panel Visualizaciones.
2. Haz clic en la familia más grande. Todo lo demás de la página tiene que filtrarse. Vuelve a hacer clic para quitar el filtro.

### Paso 4 · Top 10 de productos, con cifra a elegir

1. A la derecha, crea un gráfico de barras con los productos ordenados de mayor a menor.
2. Debe mostrar **solo los 10 primeros**. Pista: se hizo con los clientes en la página de tooltip de rutas (5.4.b).
3. El usuario debe poder elegir si el ranking se hace por `Ventas`, por `Margen` o por `Nº clientes`. Para eso crea un parámetro de campo llamado `Ver cifra` con esas tres medidas (5.6), y haz que su segmentación solo deje elegir una opción cada vez.

**Comprueba:** con `Margen`, el orden de los productos cambia. ¿El primero por ventas es también el primero por margen?

> **Reto:** crea un segundo parámetro de campo, `Ver por`, con las columnas `Familia` y `Producto`, y úsalo en el mapa de árbol del paso 3.

### Paso 5 · Un tooltip para cada producto

1. Crea una página de tooltip llamada `Tooltip producto`. Debe enseñar el `% Margen` y el `Nº clientes` del producto, y un pequeño gráfico de su evolución mensual de `Ventas` frente a `Ventas AA`.
2. Asígnala al gráfico del top 10.
3. No debe verse como una página más del informe.

**Comprueba:** al pasar el ratón por el primer producto del top 10, el tooltip muestra solo ese producto y respeta el año elegido.

### Paso 6 · Dos vistas en el mismo hueco: mapa de productos y detalle

En la parte inferior vas a colocar dos objetos visuales, uno encima del otro, y el usuario elegirá cuál ver.

1. **Mapa de productos:** un gráfico en el que **cada punto sea un producto**, con las ventas en horizontal, el `% Margen` en vertical y el tamaño del punto según la `Cantidad`. Asígnale también el tooltip del paso 5.
2. **Detalle:** una matriz con `Familia` y, debajo, `Producto` en las filas, y `Ventas`, `Margen` y `% Margen` en los valores.
   - Añade a la matriz un **cálculo visual** que muestre qué porcentaje supone cada producto **dentro de su familia** (no sobre el total). Pista: entre las plantillas del botón **fx** hay una que habla del «elemento primario».
   - Aplica formato condicional al `% Margen` para que los márgenes bajos destaquen en rojo (4.4.c).
3. Crea dos marcadores y dos botones, `Mapa de productos` y `Detalle`, que alternen las dos vistas.
   - Elegir otro año en la segmentación y cambiar de vista **no puede** quitar el año elegido.
   - Los botones deben ir encima de la zona que cambian.

**Comprueba:** en el mapa de productos, los puntos de abajo a la derecha son productos que venden mucho con poco margen. En el detalle, el porcentaje dentro de cada familia suma 100 %.

### Paso 7 · Responde con tu página

Sin crear nada más, usando solo la página, responde:

1. En 2025, ¿qué familia vende más? ¿Es también la que más margen deja?
2. ¿Qué producto del top 10 por ventas tiene el `% Margen` más bajo?
3. Busca un producto que venda poco pero con mucho margen. ¿Dónde lo has encontrado, en el mapa o en el detalle?
4. Elige una familia en el mapa de árbol: ¿cuántos productos distintos ha vendido?

Guarda `Mi_Modelo_Ventas.pbix`.

> **Reto extra:** que desde el top 10 se pueda saltar, con clic derecho, a una página `Detalle producto` con toda la información de un solo producto. Pista: 5.3.

---

## 5.9 Repaso

| Quiero... | Cómo |
|---|---|
| Mostrar una cifra clave | **Tarjeta** |
| Comparar categorías | **Gráfico de barras**, ordenado de mayor a menor |
| Ver una evolución | **Gráfico de líneas** con el mes en el eje X |
| Dejar elegir al usuario | **Segmentación** |
| Que un gráfico no filtre a otro | **Formato > Editar interacciones** |
| Saltar al detalle de un elemento | **Obtener detalles** |
| Enseñar más detalle al pasar el ratón | **Página de tooltip**, asignada en **Formato > General > Información sobre herramientas** |
| Alternar lo que se ve en una zona de la página | **Marcadores** (con **Datos** desmarcado) y **botones** con acción Marcador |
| Que el usuario elija la cifra o el campo de un gráfico | **Parámetro de campo**: **Modelado > Nuevo parámetro > Campos** |
| Porcentaje del total, acumulado o media móvil en un objeto visual | **Nuevo cálculo visual** |

**Lo que te llevas de este capítulo:** el informe es la parte visible, pero se apoya en todo lo anterior. Con un modelo bien hecho, cada objeto visual que añades funciona a la primera, y cada clic filtra todo el informe de forma coherente.
