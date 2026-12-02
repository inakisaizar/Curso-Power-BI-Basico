# 6. Publicar, compartir, Excel y el papel de la IA

**En este capítulo:** cómo se publica un informe en Power BI Service, qué hace falta para compartirlo y mantenerlo actualizado, cómo conseguir que cada persona vea solo sus datos con la seguridad por filas, todas las formas de trabajar con Power BI y Excel juntos, y cómo la inteligencia artificial puede consultar el modelo que has construido.

---

## 6.1 Publicar y compartir

Hasta ahora todo ha ocurrido en Power BI Desktop, en tu ordenador. Para que otras personas vean el informe, se publica en **Power BI Service** (app.powerbi.com), la parte en la nube que viste en el capítulo 1.

### Cómo se publica

1. En Power BI Desktop, **Inicio > Publicar**.
2. Inicia sesión con tu cuenta de trabajo y elige un **área de trabajo**: una carpeta compartida en la nube donde un equipo guarda sus informes y modelos.
3. Power BI sube dos cosas por separado: el **modelo semántico** (las tablas, las relaciones y las medidas) y el **informe** (las páginas y los objetos visuales).

Que se publiquen por separado no es un detalle técnico: en Service se pueden crear otros informes nuevos sobre el mismo modelo, y la IA trabaja sobre el modelo, no sobre el informe.

### Qué licencia hace falta

| Quiero... | Licencia |
|---|---|
| Crear informes en Power BI Desktop | Ninguna: Desktop es gratuito |
| Publicar en mi área de trabajo personal | Cuenta gratuita de Power BI |
| Compartir informes con otras personas | **Pro** (quien publica y quien consulta), o una capacidad Premium o Fabric en la empresa |

### Cómo se mantiene actualizado

En Service se puede programar una **actualización automática**: cada mañana, por ejemplo, Power BI vuelve a leer los orígenes y recalcula el modelo. Pero Service está en la nube y no ve los archivos de tu ordenador. Para leer orígenes locales (un Excel en `C:\`, una base de datos de la oficina) hace falta instalar una **puerta de enlace** (*gateway*), un pequeño programa que hace de puente entre tus datos y la nube. Si los archivos están en SharePoint o OneDrive, no hace falta.

### Compartir en Microsoft Teams

Muchas empresas ya trabajan en Teams. En lugar de mandar un enlace y pedir que la gente entre en Power BI, el informe puede vivir donde el equipo ya conversa: como una **pestaña de un canal**.

1. En Teams, abre el canal del equipo (por ejemplo, «Comercial») y pulsa **+** (**Agregar una pestaña**) en la parte superior.
2. Elige la aplicación **Power BI**.
3. Selecciona el informe publicado y pulsa **Guardar**.
4. El informe aparece como una pestaña más del canal, con su nombre y la fecha de la última actualización. Se usa igual que en Service: segmentaciones, filtros, obtener detalles, marcadores…

Otras dos formas rápidas:

- **Pegar el enlace** del informe en un chat o una conversación del canal: Teams lo convierte en una tarjeta con vista previa.
- Desde el informe en Service, el botón **Chatear en Teams** comparte el informe, o el objeto visual que elijas, en un chat o un canal.

> **Importante:** poner el informe en una pestaña **no da permiso** para verlo. Cada persona necesita acceso al informe en Power BI (estar en el área de trabajo o que se lo hayan compartido) y la licencia correspondiente (6.1). Si no lo tiene, en la pestaña verá un mensaje de que el contenido no está disponible. Y la seguridad por filas (6.2) se sigue aplicando: en la misma pestaña, cada comercial ve solo su ruta.

En clase lo verás como demostración.

---

## 6.2 Seguridad por filas (RLS)

Cuando compartes un informe, no siempre todos deben ver todo. El comercial de una ruta debería ver solo las ventas de su ruta; la dirección, todas. Hacer un informe para cada comercial sería inmanejable. La **seguridad por filas** (*Row-Level Security*, **RLS**) resuelve esto en el modelo: un solo informe, y cada persona ve solo las filas que le corresponden.

Se basa en **roles**. Un rol es un filtro fijo sobre una tabla del modelo. Como el filtro está en una dimensión, cae a los hechos por las relaciones, igual que un clic en un gráfico. La diferencia es que el usuario no lo puede quitar.

### Ejercicio 6.2.a · Crear un rol

1. Antes de empezar, mira en una matriz con `Ruta` cómo se llaman exactamente las rutas. El filtro tiene que escribirse igual.
2. En la cinta **Modelado**, pulsa **Administrar roles**.
3. Pulsa **Nuevo** y llama al rol `Ruta Igor`.
4. En **Seleccionar tablas**, elige `DimRuta`.
5. Pulsa **Cambiar al editor DAX** y escribe:

   ```
   [Ruta] = "RUTA IGOR"
   ```

   Es una condición que se evalúa fila a fila: el rol solo deja pasar las filas de `DimRuta` en las que la condición se cumple.
6. Pulsa **Guardar**.
7. Crea de la misma forma un segundo rol para otra ruta.

> También puedes crear el filtro sin escribir DAX, eligiendo la columna, la condición y el valor en el editor por defecto. El resultado es el mismo.

### Ejercicio 6.2.b · Probarlo en Power BI Desktop

1. **Modelado > Ver como**, marca `Ruta Igor` y pulsa **Aceptar**.
2. Aparece una franja amarilla avisando de que estás viendo el informe como ese rol. Revisa `Inicio`:
   - Las tarjetas muestran solo las ventas de esa ruta.
   - El ranking de familias y la matriz de clientes, también.
   - En una matriz con `Ruta`, solo aparece esa ruta.
3. Pulsa **Dejar de ver** en la franja amarilla para volver a verlo todo.

> Observa que no has tocado ni una sola medida ni un solo objeto visual. Como con todo en Power BI, el filtro entra por la dimensión y el modelo hace el resto.

### En Power BI Service

Los roles se crean en Desktop, pero las personas se asignan en Service, una vez publicado el informe:

1. En el área de trabajo, abre los tres puntos (**...**) del **modelo semántico** > **Seguridad**.
2. Elige el rol y añade las cuentas de correo de las personas (o un grupo).
3. Guarda.

Desde Service también puedes usar **Probar como rol** para comprobar lo que ve cada uno.

> **Importante:** la RLS solo se aplica a quienes tienen permiso de **lectura** (rol **Visor** en el área de trabajo, o a quien se comparte el informe o una aplicación). Los **administradores**, **miembros** y **colaboradores** del área de trabajo lo ven todo.

> Con muchas rutas, un rol para cada una se hace pesado. Existe la **RLS dinámica**: un solo rol que filtra según quién ha iniciado sesión, con la función `USERPRINCIPALNAME()` y una tabla que relaciona cada correo con su ruta. Queda fuera de este curso, pero conviene saber que existe.

---

## 6.3 Power BI y Excel

Power BI y Excel no compiten: se complementan. En casi todas las empresas los datos acaban, tarde o temprano, en un Excel. En este apartado verás las cinco formas en que se relacionan, de la más sencilla a la más completa:

| Quiero... | Cómo | Apartado |
|---|---|---|
| Que Power BI lea un Excel sin puerta de enlace | Guardar el Excel en OneDrive o SharePoint y conectarse a él | 6.3.a |
| Llevarme a Excel las cifras de un gráfico | **Exportar datos** desde el objeto visual | 6.3.b |
| Analizar en Excel el modelo publicado, con tablas dinámicas | **Analizar en Excel** | 6.3.c |
| Hacer un informe en Excel con celdas libres conectadas al modelo | Funciones de cubo y segmentaciones | 6.3.d |
| Hacerlo todo en Excel, sin Power BI | Power Query y Power Pivot en Excel | 6.3.e |

En clase lo verás como demostración.

### 6.3.a · Conectar a un Excel guardado en OneDrive o SharePoint

En el curso has conectado a Excel guardados en `C:\`. Funciona, pero en el apartado 6.1 viste el problema: una vez publicado, Power BI Service no ve tu ordenador y, para actualizar, hace falta una puerta de enlace. Si el Excel está en **OneDrive para la empresa** o en **SharePoint**, Service lo lee directamente desde la nube y la actualización programada funciona sin puerta de enlace.

1. Guarda el Excel en OneDrive para la empresa o en una biblioteca de SharePoint.
2. Ábrelo en **Excel de escritorio** y copia su dirección: **Archivo > Información > Copiar ruta de acceso**.
3. En Power BI Desktop, **Inicio > Obtener datos > Web** y pega la dirección. Si termina en `?web=1`, borra esa parte.
4. Cuando pida credenciales, elige **Cuenta de organización** e inicia sesión con tu cuenta de trabajo.
5. A partir de aquí, el Navegador y Power Query funcionan exactamente igual que con un Excel local.

> Si ya tienes un modelo conectado a un Excel local, no hace falta empezar de cero: en Power Query cambia el primer paso (**Origen**) de cada consulta para que apunte a la nueva dirección. Si usaste un parámetro con la ruta, basta con cambiar el parámetro.

> Si tienes muchos archivos en una misma carpeta de SharePoint (por ejemplo, un Excel por mes), usa **Obtener datos > Carpeta de SharePoint** con la dirección del sitio. Es el equivalente en la nube de la conexión a carpeta del capítulo 2.

### 6.3.b · Exportar los datos de un objeto visual

La forma más directa de llevar cifras a Excel: los tres puntos (**...**) de cualquier objeto visual > **Exportar datos**.

- En **Power BI Desktop** exporta un archivo `.csv` con los datos del objeto visual.
- En **Power BI Service**, que es como lo usará casi todo el mundo, pregunta qué quieres exportar:

| Opción | Qué obtienes | Cuándo usarla |
|---|---|---|
| **Datos con diseño actual** | Un `.xlsx` que respeta cómo se ve el objeto visual: filas y columnas de la matriz, formatos y totales | Para presentar o enviar la tabla tal cual |
| **Datos resumidos** | Una tabla plana (`.xlsx` o `.csv`) con los campos y medidas del objeto visual, sin el diseño | Para seguir trabajando los datos en Excel: filtrar, ordenar, cruzar |
| **Datos subyacentes** | Las filas de detalle que hay detrás de cada cifra | Solo si el modelo lo permite y tienes permiso; muchas veces está desactivado |

Pruébalo con una matriz que tenga `Familia` en filas y `Mes nombre` en columnas: con **Datos con diseño actual** obtienes la misma matriz en Excel; con **Datos resumidos**, una tabla larga con una fila por familia y mes.

> La exportación respeta los filtros y segmentaciones que tengas aplicados, y también la seguridad por filas del 6.2: cada persona exporta solo lo que puede ver. Tiene límites de filas y el administrador puede desactivarla. Es una foto fija: si los datos cambian, hay que volver a exportar.

### 6.3.c · Analizar en Excel: Excel conectado al modelo publicado

Exportar da una foto fija. **Analizar en Excel** da algo mucho más potente: un libro de Excel **conectado en vivo** al modelo semántico publicado. Trabajas con tablas dinámicas de Excel, pero los datos, las relaciones y las medidas son los del modelo que has construido en el curso.

**Qué hace falta:**

- Licencia **Power BI Pro** (o que el área de trabajo esté en una capacidad Premium o Fabric).
- Acceso al área de trabajo donde está el modelo, con permiso de **compilación** sobre el modelo semántico. Los administradores, miembros y colaboradores lo tienen; a un visor hay que dárselo.
- Excel de escritorio.

**Cómo se hace:**

1. En Power BI Service, abre el área de trabajo y, en los tres puntos (**...**) del modelo semántico, elige **Analizar en Excel**. También está en el informe: **Exportar > Analizar en Excel**.
2. Power BI crea un libro de Excel conectado al modelo. Ábrelo en Excel de escritorio y, si lo pide, pulsa **Habilitar edición** y **Habilitar contenido**.
3. Aparece una tabla dinámica vacía y, a la derecha, la lista de campos con las tablas y las medidas del modelo, organizadas en sus carpetas.
4. Construye una tabla dinámica: `Familia` en filas, `Ejercicio` en columnas, `Ventas` y `% Margen` en valores.

Fíjate en tres cosas:

- **Las medidas son las del modelo.** `% Margen` sale bien calculado en cada celda y en los totales. Nadie tiene que volver a escribir la fórmula en Excel.
- **La seguridad por filas también se aplica.** Si a esa persona le has asignado el rol `Ruta Igor`, en Excel solo verá las ventas de esa ruta.
- **Los datos se actualizan solos.** Cuando el modelo se actualiza en Service, basta con **Datos > Actualizar todo** en Excel.

> Desde Excel también se llega al mismo sitio sin pasar por Service: **Insertar > Tabla dinámica > De Power BI**, y eliges el modelo semántico.

### 6.3.d · Informes en Excel con funciones de cubo y segmentaciones

Una tabla dinámica impone su forma: filas, columnas y valores. Las **funciones de cubo** permiten llevar cada cifra del modelo a la celda que tú quieras, con el diseño que quieras, como en un informe de Excel hecho a mano. Las dos principales:

- **MIEMBRO.CUBO** devuelve un elemento del modelo: un año, una familia, un mes.
- **VALOR.CUBO** devuelve el valor de una medida para los elementos que le indiques.

Y lo mejor: les puedes pasar **segmentaciones** y **escalas de tiempo**, de modo que todo el informe se filtre a la vez.

**Paso 1 · Que Excel escriba las fórmulas por ti**

Escribir estas fórmulas desde cero es propenso a errores. Lo más cómodo es que Excel las genere:

1. En el libro de **Analizar en Excel**, crea una tabla dinámica con `Familia` en filas, `Ejercicio` en columnas y `Ventas` en valores.
2. **Analizar tabla dinámica > Herramientas OLAP > Convertir en fórmulas**.
3. La tabla dinámica desaparece y cada celda pasa a tener una fórmula. Por ejemplo:

   ```
   =MIEMBRO.CUBO("NombreDeLaConexión";"[DimProducto].[Familia].&[CERVEBEL]")
   =VALOR.CUBO("NombreDeLaConexión";"[Measures].[Ventas]";$A5;B$4)
   ```

   El primer argumento es el nombre de la conexión con el modelo: cópialo tal cual de las fórmulas generadas. `$A5` y `B$4` son las celdas donde están la familia y el año.

Ahora puedes mover esas celdas, borrar filas, intercalar textos o dar el formato que quieras: cada celda sigue conectada al modelo.

**Paso 2 · Segmentaciones y escalas de tiempo**

1. Crea en otra zona una tabla dinámica auxiliar cualquiera conectada al mismo modelo.
2. Con ella seleccionada, **Analizar tabla dinámica > Insertar segmentación de datos** y elige `Familia`. Después, **Insertar escala de tiempo** y elige `Fecha`.
3. Busca el nombre de cada una para usarlo en las fórmulas: clic derecho en la segmentación > **Configuración de segmentación de datos** > **Nombre que se va a usar en fórmulas**. Lo mismo con la escala de tiempo.
4. Añade esos nombres como argumentos de VALOR.CUBO:

   ```
   =VALOR.CUBO("NombreDeLaConexión";"[Measures].[Ventas]";NombreSegmentación;NombreEscalaDeTiempo)
   ```

5. Elige una familia en la segmentación y un periodo en la escala de tiempo: todas las celdas que las incluyan se recalculan.

Con este sistema puedes montar un pequeño cuadro de mando en Excel: una fila de indicadores (`Ventas`, `% Margen`, `Ventas AA`), cada uno con su VALOR.CUBO, y debajo una tabla hecha con MIEMBRO.CUBO y VALOR.CUBO, todo filtrado por las mismas segmentaciones.

**Paso 3 · Un informe de varias hojas que se mueve a la vez**

Si el informe tiene varias hojas, conviene que las segmentaciones se vean en todas y que muestren siempre la misma selección:

1. Copia la segmentación (**Ctrl + C**) y pégala en las otras hojas (**Ctrl + V**). Las copias comparten la selección: lo que eliges en una hoja se refleja en las demás.
2. Las fórmulas de cualquier hoja pueden usar el nombre de la segmentación, porque el nombre es del libro, no de la hoja.
3. Si tienes tablas dinámicas en varias hojas, conéctalas a la misma segmentación: clic derecho en la segmentación > **Conexiones de informe** y marca las tablas dinámicas que debe filtrar.

Resultado: un informe de Excel de varias hojas que se filtra entero, de forma coherente, igual que una página de Power BI con segmentaciones sincronizadas (5.4.a).

> El libro sigue conectado al modelo publicado. Cuando el modelo se actualiza, **Datos > Actualizar todo** pone al día todas las hojas, sin copiar ni pegar datos.

### 6.3.e · Todo en Excel: Power Query y Power Pivot

Lo que has hecho en Power BI Desktop también se puede hacer dentro de Excel. No es casualidad: Power Query y el motor del modelo (Power Pivot en Excel) son las mismas piezas que usa Power BI.

| En Power BI Desktop | En Excel |
|---|---|
| Power Query | **Datos > Obtener datos**: el mismo editor y el mismo lenguaje M |
| El modelo: tablas, relaciones, tabla de fechas | **Power Pivot**: el modelo de datos del libro |
| Medidas DAX | Medidas DAX en Power Pivot, con las mismas funciones |
| Objetos visuales | Tablas y gráficos dinámicos, y funciones de cubo |

**Paso 1 · Las consultas**

1. En Excel, **Datos > Obtener datos > De un archivo > Desde un libro de Excel** y conecta con `BD_Ventas.xlsx`. Se abre el mismo editor de Power Query que conoces.
2. Atajo: no hace falta repetir las transformaciones. En el Power Query de Power BI Desktop, selecciona las consultas en el panel de la izquierda, **Ctrl + C**, y pégalas con **Ctrl + V** en el panel de consultas del Power Query de Excel. Si las rutas de los archivos son las mismas, funcionan tal cual.
3. Al terminar, **Inicio > Cerrar y cargar > Cerrar y cargar en…**. Elige **Solo crear conexión** y marca **Agregar estos datos al modelo de datos**. Así las tablas van al modelo, no a hojas de Excel, y no tienen el límite de filas de una hoja.

**Paso 2 · El modelo en Power Pivot**

1. Abre Power Pivot: **Datos > Herramientas de datos > Administrar modelo de datos** (o la pestaña **Power Pivot > Administrar**, si la tienes activada).
2. **Vista de diagrama**: relaciona las tablas arrastrando cada clave de la tabla de hechos a su dimensión, igual que en la vista de modelo de Power BI.
3. Selecciona `DimFecha` y márcala como tabla de fechas: **Diseño > Marcar como tabla de fechas**.

**Paso 3 · Las medidas**

1. En la pestaña **Power Pivot** de Excel, **Medidas > Nueva medida**, o escríbelas en el área de cálculo, debajo de cada tabla, en la vista de datos de Power Pivot.
2. Crea `Ventas`, `Margen` y `% Margen` con las mismas fórmulas del capítulo 4. El DAX es el mismo.

**Paso 4 · El informe**

1. **Insertar > Tabla dinámica > Desde el modelo de datos de este libro**.
2. Construye la misma tabla dinámica que en el 6.3.c. Las funciones de cubo y las segmentaciones del 6.3.d también funcionan sobre este modelo.

> El camino también funciona al revés: un libro con Power Query y Power Pivot se puede llevar a Power BI con **Archivo > Importar > Libro de Power Query, Power Pivot o Power View** en Power BI Desktop. Las consultas, el modelo y las medidas pasan a Power BI.

### 6.3.f · ¿Excel o Power BI?

| | Todo en Excel | Power BI |
|---|---|---|
| Preparar datos (Power Query) | Sí | Sí |
| Modelo y medidas DAX | Sí, con Power Pivot | Sí |
| Visualización | Tablas y gráficos dinámicos | Objetos visuales interactivos, tooltips, marcadores, obtener detalles… |
| Compartir | Enviar el archivo, con todos sus datos dentro | Publicar: cada persona abre el informe con sus permisos |
| Seguridad por filas | No | Sí (6.2) |
| Actualización automática | Manual, al abrir el libro | Programada en Service |
| La IA consulta el modelo (6.4) | No | Sí |

**Regla práctica:** si el análisis es para ti o para un equipo pequeño que ya vive en Excel, Excel con Power Pivot puede bastar. Si hay que compartirlo con más personas, controlar quién ve qué o actualizarlo cada día sin intervención, Power BI. Y lo más habitual en la práctica es la combinación: **el modelo en Power BI y Excel conectado a él** con Analizar en Excel. Una sola versión de los datos y de las medidas, y cada uno trabaja con la herramienta que prefiere.

---

## 6.4 La IA consulta el modelo

![Del dato a la respuesta](infografias/17_ciclo.svg)

Al principio del curso dijimos que cada vez más la inteligencia artificial consultará directamente el modelo y generará informes al vuelo. Ya está ocurriendo, por dos caminos:

- **Copilot en Power BI.** El asistente de Microsoft integrado en Power BI. Responde preguntas en lenguaje natural sobre el modelo, propone páginas de informe y resume lo que muestran. Necesita una capacidad de Fabric de pago en la empresa, así que no siempre está disponible.
- **Asistentes de IA conectados al modelo.** Asistentes como Claude pueden conectarse a un modelo de Power BI a través de conectores (servidores MCP), tanto en Power BI Desktop como en Fabric. El asistente lee las tablas, las relaciones, las medidas y sus descripciones, escribe las consultas DAX necesarias y puede devolverte la respuesta, una tabla o un gráfico hecho al momento.

En clase verás una demostración: una pregunta escrita en lenguaje normal («¿qué familias han crecido más en 2025 frente a 2024, comparando de enero a septiembre?») y cómo el asistente la responde consultando el modelo que has construido en este curso.

### Un paso más: la IA construye la aplicación (versión preliminar)

Microsoft acaba de presentar **Power BI Desktop for Apps**, en versión preliminar. Es un adelanto de hacia dónde va todo: te conectas a un modelo semántico publicado, **describes en un chat lo que quieres** y un agente de IA construye una aplicación interactiva con los datos y las medidas del modelo. Después la puedes retocar pidiéndoselo en el chat o editándola a mano, y publicarla en un área de trabajo.

Lo que conviene saber:

- **Produce una aplicación de Fabric, no un informe de Power BI.** No convierte las páginas ni los objetos visuales de un informe existente: parte del modelo.
- **No crea ni modifica el modelo.** Usa las tablas, relaciones y medidas que ya tiene. Por eso, otra vez, un modelo claro da mejores resultados.
- **Requisitos** (en el momento de escribir esto): Power BI Desktop de noviembre de 2026 o posterior, Windows 11, una cuenta de Power BI con acceso al modelo (permiso de compilación) y **una cuenta de GitHub con licencia de GitHub Copilot**, que es el motor de IA que usa. El modelo tiene que estar **publicado en Service**; no funciona con un modelo abierto solo en Desktop. Para publicar la aplicación hace falta un área de trabajo con capacidad de Fabric.
- **Cómo se activa:** en Power BI Desktop, en la configuración, **Características en versión preliminar** > **Power BI Desktop for Apps**. Después se abre desde la pantalla de inicio o, con un informe abierto, desde la pestaña **Inicio**.
- **Es una versión preliminar:** los nombres, los requisitos y el funcionamiento pueden cambiar, y tarda unos minutos en construir la aplicación.

La clave está en **cómo se le pide**. Una petición vaga («hazme un informe de ventas») da un resultado genérico. Una petición concreta, que diga para quién es, qué preguntas debe responder y con qué medidas del modelo, da algo útil a la primera. Por ejemplo:

```
Crea una aplicación de análisis de ventas para la dirección comercial de una
distribuidora de bebidas y alimentación. Usa solo las medidas que ya existen
en el modelo; no inventes cálculos nuevos.

Una sola página, con:
1. Arriba, cuatro indicadores: Ventas, LY Ventas (ventas del año anterior),
   Ventas YoY% (variación) y Nº Clientes.
2. Un gráfico de líneas con Ventas y LY Ventas por mes.
3. Un ranking de las 10 rutas (DimRuta[Ruta]) con más Ventas.
4. Un ranking de las 10 familias (DimProducto[Familia]) con más Ventas.

Filtros: Ejercicio y Mes (de DimFecha), y Ruta.
Textos en castellano, diseño sobrio, cifras en euros sin decimales.
```

> Fíjate en lo que hace este mensaje: dice para quién es, limita el alcance a una página (cuanto más pides, más tarda), nombra las medidas y columnas exactas del modelo y prohíbe inventar cálculos. Es lo mismo que le pedirías a una persona que no conoce tu empresa.

Sea cual sea la herramienta, la idea es la misma que en toda esta sección: **la IA trabaja sobre el modelo**. Las tablas bien relacionadas, los nombres de negocio y las medidas con descripción que has hecho en el curso son lo que permite que la IA construya algo correcto.

### Por qué todo lo anterior importa más que nunca

La IA no adivina. Trabaja con lo que encuentra en el modelo, y por eso responde mejor cuando:

| Lo que hiciste en el curso | Por qué ayuda a la IA |
|---|---|
| Separar hechos y dimensiones (cap. 2 y 3) | Entiende qué se mide y por qué se puede filtrar |
| Relaciones de uno a varios bien hechas (cap. 3) | Los filtros llegan donde tienen que llegar |
| Nombres de negocio: `Cliente`, no `nomCom` (cap. 2 y 3) | Entiende tu pregunta con tus palabras |
| Ocultar claves y columnas de importe (cap. 3) | Usa las medidas correctas, no columnas sueltas |
| Medidas con nombre claro y descripción (cap. 4) | Sabe qué calcula cada una sin tener que suponer |
| Fila «Sin ruta» en lugar de «(En blanco)» (cap. 3) | No tiene que interpretar huecos |

Un modelo desordenado da respuestas desordenadas, aunque la IA sea muy buena. **El valor está en el modelo.**

> **Revisa siempre lo que responde la IA.** Es rápida, pero puede equivocarse, sobre todo con preguntas ambiguas. Con lo que has aprendido sabrás comprobarlo: ¿compara periodos equivalentes?, ¿usa la medida correcta?, ¿cuadra con la matriz?

---

## 6.5 Cierre

Has recorrido el camino completo:

1. **Orígenes:** conectaste con Excel, CSV, carpetas y la web.
2. **Power Query:** limpiaste y transformaste los datos hasta convertirlos en tablas de hechos y dimensiones.
3. **Modelo:** relacionaste las tablas en estrella, añadiste un calendario y una segunda tabla de hechos.
4. **DAX:** creaste medidas que responden a casi cualquier pregunta de negocio.
5. **Informe:** construiste una página de inicio y una de detalle, con marcadores, parámetros de campo, tooltips y cálculos visuales.
6. **Publicar, Excel e IA:** viste cómo se comparte el resultado, cómo cada persona ve solo sus datos, cómo se trabaja con Excel conectado al modelo y cómo la IA lo aprovecha.

Si tuvieras que quedarte con una sola idea del curso: **dedica el tiempo a los datos y al modelo.** Los gráficos se hacen en minutos, y cada vez más los hará la IA por ti. Un buen modelo no lo hace nadie más que tú.
