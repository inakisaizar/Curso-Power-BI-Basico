# 5. Visualización

**En este capítulo:** cómo elegir el objeto visual adecuado para cada pregunta, cómo construir una página de inicio con los indicadores principales, cómo crear una página de detalle a la que se llega con un clic, cómo cambiar lo que se ve con marcadores y botones, cómo dejar que el usuario elija el campo de un gráfico con un parámetro de campo, cómo enseñar más información al pasar el ratón con un tooltip y cómo hacer cálculos dentro de un objeto visual con los cálculos visuales.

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

## 5.4 Marcadores y botones

Un **marcador** guarda cómo está una página en un momento dado: qué objetos visuales se ven y cuáles están ocultos. Un **botón** aplica ese marcador con un clic. Juntos sirven para que una misma zona de la página muestre cosas distintas, por ejemplo un gráfico o una tabla, sin llenar la página de objetos visuales.

### Ejercicio 5.4.a · Preparar los dos objetos visuales

1. En `Inicio`, inserta una **Matriz** con `Mes nombre` en **Filas** y `Ventas`, `Ventas AA` y `% Var. Ventas` en **Valores**.
2. Dale el mismo tamaño que el gráfico de líneas del ejercicio 5.2.c y colócala exactamente encima.
3. Abre en la cinta **Ver** los paneles **Selección** y **Marcadores**.
4. En el panel **Selección** aparecen todos los objetos visuales de la página. Haz doble clic en el nombre del gráfico de líneas y llámalo `Gráfico evolución`. Llama a la matriz nueva `Tabla evolución`. Así sabrás cuál es cuál.

### Ejercicio 5.4.b · Crear los marcadores

1. En el panel **Selección**, oculta `Tabla evolución` con el icono del ojo. Se ve solo el gráfico.
2. En el panel **Marcadores**, pulsa **Agregar**. Haz doble clic en el marcador creado y llámalo `Ver gráfico`.
3. Ahora invierte los ojos: oculta `Gráfico evolución` y muestra `Tabla evolución`.
4. **Agregar** otra vez y llama al nuevo marcador `Ver tabla`.
5. En cada marcador, abre los tres puntos (**...**) y **desmarca Datos**. Deja marcados **Mostrar** y **Página actual**.

> **Por qué desmarcar Datos.** Con **Datos** marcado, el marcador también guarda los filtros y segmentaciones del momento en que lo creaste. Al pulsar el botón, el usuario perdería el año y los meses que hubiera elegido. Con **Datos** desmarcado, el marcador solo cambia lo que se ve.

> Si más adelante cambias la página, déjala como la quieres y pulsa **...** > **Actualizar** en el marcador. Si no lo haces, el marcador sigue aplicando el estado antiguo.

### Ejercicio 5.4.c · Los botones

1. **Insertar > Botones > En blanco**.
2. En el formato del botón, activa **Acción**. En **Tipo** elige **Marcador** y en **Marcador** elige `Ver gráfico`.
3. En **Estilo > Texto**, escribe `Gráfico`.
4. Repite con otro botón: marcador `Ver tabla` y texto `Tabla`.
5. Coloca los dos botones sobre el gráfico, en la esquina superior derecha.
6. Prueba los botones con **Ctrl + clic**. Cambia antes el año en la segmentación y comprueba que el filtro se mantiene al pasar del gráfico a la tabla.

> **Atajo:** **Insertar > Botones > Navegador > Navegador de marcadores** crea de una vez un botón por cada marcador del informe. Si tienes marcadores en varias páginas, agrupa los de cada página (selecciónalos con Ctrl > **...** > **Agrupar**) y elige el grupo en el formato del navegador.

---

## 5.5 Parámetro de campo

El ranking del ejercicio 5.2.d muestra las ventas por familia. Si alguien quiere verlas por cliente, por provincia o por ruta, no hace falta un gráfico para cada cosa. Un **parámetro de campo** es una pequeña tabla con una lista de campos: el usuario elige uno en una segmentación y el gráfico cambia de campo.

### Ejercicio 5.5.a · Crear el parámetro de campo

1. En la cinta **Modelado**, elige **Nuevo parámetro > Campos**.
2. En **Nombre**, escribe `Ver por`.
3. En la lista de campos de la derecha, marca por este orden: `Familia` (de `DimProducto`), `Cliente` (de `DimCliente`), `Provincia` (de `DimCliente`) y `Ruta` (de `DimRuta`). El orden en que los marcas es el orden en que saldrán en la segmentación.
4. Deja marcada la casilla **Agregar segmentación a esta página** y pulsa **Crear**.

Power BI crea una tabla nueva, `Ver por`, y una segmentación con los cuatro campos.

> Si en tu versión de Power BI Desktop no aparece **Nuevo parámetro > Campos**, revisa **Archivo > Opciones y configuración > Opciones > Características en versión preliminar** y activa **Parámetros de campo**.

### Ejercicio 5.5.b · Usarlo en el gráfico

1. Copia el gráfico de barras del ranking de familias (**Ctrl + C**, **Ctrl + V**) y coloca la copia al lado.
2. En la copia, quita `Familia` del **Eje Y** y arrastra en su lugar el campo `Ver por` de la tabla `Ver por`.
3. Ordena el gráfico por `Ventas`, de mayor a menor.
4. En la segmentación, elige `Cliente`, después `Ruta`. El gráfico cambia de campo.
5. En el formato de la segmentación, en **Configuración de la segmentación > Selección**, activa **Selección única**, para que el usuario elija un solo campo cada vez.

### Ejercicio 5.5.c · Cambiar los nombres que se ven

Selecciona la tabla `Ver por` en el panel **Datos**. En la barra de fórmulas verás algo parecido a esto:

```
Ver por = {
    ("Familia", NAMEOF('DimProducto'[Familia]), 0),
    ("Cliente", NAMEOF('DimCliente'[Cliente]), 1),
    ("Provincia", NAMEOF('DimCliente'[Provincia]), 2),
    ("Ruta", NAMEOF('DimRuta'[Ruta]), 3)
}
```

Cada línea es una opción de la segmentación: el texto que se ve, el campo al que apunta y el orden. Cambia `"Cliente"` por `"Clientes"` y pulsa **Intro**: la segmentación muestra el nombre nuevo. Así puedes poner nombres más claros sin tocar el modelo.

> Un parámetro de campo también puede contener **medidas**. Por ejemplo, uno con `Ventas`, `Margen` y `Presupuesto` deja elegir qué cifra muestra el gráfico. Se crea igual, marcando medidas en lugar de columnas.

Guarda `Mi_Modelo_Ventas.pbix`.

---

## 5.6 Tooltips: más información al pasar el ratón

Al pasar el ratón por una barra, Power BI muestra un pequeño cuadro con el valor: es el **tooltip** (en Power BI Desktop, *información sobre herramientas*). Por defecto solo enseña el campo y la cifra. Se puede sustituir por una **página de tooltip**: una página pequeña, diseñada por ti, que aparece filtrada por el elemento que tiene el ratón encima.

### Ejercicio 5.6.a · Crear la página de tooltip

1. Añade una página nueva y llámala `Tooltip familia`.
2. Con la página seleccionada (haz clic en una zona vacía del lienzo), abre el panel **Formato** de la página:
   - En **Información de la página**, activa **Permitir el uso como información sobre herramientas**.
   - En **Configuración del lienzo**, elige el tipo **Información sobre herramientas**. La página se queda en un tamaño pequeño, de unos 320 × 240 píxeles.
3. Construye la página, sin llenarla demasiado:
   - Tarjetas con `Ventas`, `% Margen` y `% Var. Ventas`.
   - Un **Gráfico de barras** pequeño con `Cliente` en el **Eje Y** y `Ventas` en el **Eje X**.
4. Deja solo los 5 mejores clientes. En el panel **Filtros**, despliega el filtro de `Cliente` en ese gráfico:
   - **Tipo de filtro:** **N superior**.
   - **Mostrar elementos:** **Superior**, **5**.
   - **Por valor:** arrastra `Ventas`.
   - Pulsa **Aplicar filtro**.
5. Oculta la página: clic derecho en la pestaña > **Ocultar página**. El usuario no necesita verla como página normal.

### Ejercicio 5.6.b · Asignarla a un gráfico

1. Vuelve a `Inicio` y selecciona el gráfico de barras del ranking de familias.
2. En **Formato > General > Información sobre herramientas**, elige el tipo **Página de informe** y, en **Página**, `Tooltip familia`.
3. Pasa el ratón por la barra de CERVEBEL. Aparece tu página, filtrada por esa familia: sus ventas, su margen, su variación y sus 5 mejores clientes.

Funciona por el mismo mecanismo de siempre: la barra que tiene el ratón encima filtra la página de tooltip, igual que un clic filtra el resto de la página.

> Fíjate en que el tooltip también respeta las segmentaciones de `Inicio`. Si eliges 2025, el tooltip muestra 2025.

---

## 5.7 Cálculos visuales

Un **cálculo visual** es una fórmula DAX que vive dentro de un objeto visual, no en el modelo. Calcula sobre lo que el objeto visual ya muestra: la fila anterior, el total, el acumulado. Para este tipo de cálculos es mucho más sencillo que una medida.

| Medida | Cálculo visual |
|---|---|
| Se guarda en el modelo y se puede usar en cualquier objeto visual | Solo existe en el objeto visual donde la creas |
| Calcula a partir de los filtros del modelo | Calcula a partir de las filas y columnas del objeto visual |
| La ven otros informes y la IA | No la ve nadie más |

Regla práctica: si el cálculo tiene sentido de negocio y lo vas a usar en más sitios, **medida**. Si es una forma de presentar lo que ya se ve en un gráfico (porcentaje del total, acumulado, media móvil), **cálculo visual**.

### Ejercicio 5.7.a · Porcentaje del total y acumulado

1. Crea una página nueva, `Familias`, con una **Tabla** que tenga `Familia` y `Ventas`. Ordénala por `Ventas`, de mayor a menor.
2. Con la tabla seleccionada, pulsa **Nuevo cálculo visual** en la cinta **Inicio**. Se abre el modo de edición de cálculos visuales, con la tabla en grande y una barra de fórmulas.
3. Escribe y pulsa **Intro**:

   ```
   % del total = DIVIDE ( [Ventas], COLLAPSEALL ( [Ventas], ROWS ) )
   ```

   `COLLAPSEALL` sube hasta el total de las filas: cada familia se divide entre el total de la tabla.
4. Crea un segundo cálculo visual:

   ```
   % acumulado = DIVIDE ( RUNNINGSUM ( [Ventas] ), COLLAPSEALL ( [Ventas], ROWS ) )
   ```

   `RUNNINGSUM` va sumando fila a fila, en el orden de la tabla.
5. Da a los dos cálculos formato de porcentaje con un decimal y vuelve al informe con **Atrás** (arriba a la izquierda).

Resultado: un análisis de Pareto. Lee la columna `% acumulado`: ¿cuántas familias hacen falta para llegar al 80 % de las ventas?

> Compáralo con el ejercicio 4.3.b, donde calculaste el peso de cada familia con una medida, `CALCULATE` y `ALL`. El resultado es el mismo, pero el cálculo visual es más corto y no añade nada al modelo. Además, sirve para cualquier dimensión: cambia `Familia` por `Provincia` en la tabla y los porcentajes siguen siendo correctos, sin necesidad de `ALL ( DimCliente )`.

### Ejercicio 5.7.b · Media móvil en un gráfico

1. Selecciona el gráfico de líneas `Gráfico evolución` de `Inicio` y pulsa **Nuevo cálculo visual**.
2. Escribe:

   ```
   Media móvil 3 meses = MOVINGAVERAGE ( [Ventas], 3 )
   ```

3. Vuelve al informe. El gráfico tiene una línea más: la media de cada mes con los dos anteriores, que suaviza los altibajos y deja ver la tendencia.

> No hace falta escribir las fórmulas de memoria. En el modo de edición, el botón **fx** ofrece plantillas: total acumulado, media móvil, porcentaje del elemento primario, comparación con el anterior, etc.

Guarda `Mi_Modelo_Ventas.pbix`.

---

## 5.8 Repaso

| Quiero... | Cómo |
|---|---|
| Mostrar una cifra clave | **Tarjeta** |
| Comparar categorías | **Gráfico de barras**, ordenado de mayor a menor |
| Ver una evolución | **Gráfico de líneas** con el mes en el eje X |
| Dejar elegir al usuario | **Segmentación** |
| Que un gráfico no filtre a otro | **Formato > Editar interacciones** |
| Saltar al detalle de un elemento | **Obtener detalles** |
| Alternar lo que se ve en una zona de la página | **Marcadores** (con **Datos** desmarcado) y **botones** con acción Marcador |
| Que el usuario elija el campo de un gráfico | **Modelado > Nuevo parámetro > Campos** |
| Enseñar más detalle al pasar el ratón | **Página de tooltip**, asignada en **Formato > General > Información sobre herramientas** |
| Porcentaje del total, acumulado o media móvil en un objeto visual | **Nuevo cálculo visual** |

**Lo que te llevas de este capítulo:** el informe es la parte visible, pero se apoya en todo lo anterior. Con un modelo bien hecho, cada objeto visual que añades funciona a la primera, y cada clic filtra todo el informe de forma coherente.
