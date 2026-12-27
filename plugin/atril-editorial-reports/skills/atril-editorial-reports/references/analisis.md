# Análisis de los datos

Calcula todo con código. El objetivo no es describir la tabla: es responder qué decidir y con qué evidencia.

## 1. Ficha de los datos

Antes de calcular, anota: archivos, períodos, entidades, indicadores, unidad de cada uno, sentido (mayor o menor es mejor, o ninguno), valores ausentes y alcance. Comprueba:

- unidades iguales entre períodos y entidades; si no, no compares y dilo;
- totales que deberían cuadrar con sus partes (activos = pasivos + patrimonio, total = suma de líneas);
- duplicados, filas repetidas y cifras que se contradicen entre archivos;
- cambios de definición o de perímetro declarados en los archivos.

Un ausente se muestra «s/d». Nunca es cero. Una discrepancia se muestra como discrepancia: no elijas la cifra que más conviene.

## 2. Registro de cifras

Cada cifra que pueda aparecer en el informe tiene una fila: identificador, entidad, indicador, período, valor sin redondear, unidad, texto formateado, origen (archivo y fila) o fórmula con los identificadores que usa. El informe solo cita textos formateados de este registro. Entrégalo como `cifras.csv`.

## 3. Cálculos

| Situación | Calcula |
|---|---|
| Dos períodos | cambio absoluto y relativo. En indicadores que ya son porcentajes, el cambio va en puntos porcentuales (pp) o puntos básicos, nunca en % |
| Varias entidades | posición de cada una según el sentido, líder, mediana, brecha con el líder y con la mediana |
| Totales con partes | peso de cada parte, aporte de cada parte al cambio del total, concentración |
| Dos indicadores relacionados | cuál crece más y el cociente entre ambos, si tiene sentido (por ejemplo ingreso por cliente) |
| Estados financieros | composición del activo, pasivo y resultado, variaciones, y razones estándar solo si todos sus componentes están: declara fórmula y si usa saldo de cierre o promedio |
| Tres o más períodos | evolución, cambio acumulado y promedio por período, volatilidad, cambios inusuales |
| Dos o más años con datos intraanuales | estacionalidad |
| Seis o más períodos y lo piden | proyección como escenario, con método, supuestos y rango; nunca como certeza. Método simple y declarado: tendencia lineal, multiplicada por el índice estacional si hay dos años o más; rango = ± dos desviaciones estándar de los residuos del ajuste |

Con dos períodos no hay tendencia. Con menos datos de los que exige un método, no lo apliques y explica por qué.

## 4. Hallazgos

Genera candidatos y puntúalos por tamaño, novedad y utilidad para la decisión:

- lo único que empeora, o lo que empeora solo en la entidad propia y no en las demás;
- lo que crece mientras lo que debería acompañarlo no crece;
- la brecha grande y accionable frente al líder, y la que se cerró o se abrió;
- la concentración: una parte que explica casi todo el total o casi todo el cambio;
- el cambio de posición;
- las compensaciones: se gana en uno y se cede en otro.

Para cada candidato anota qué datos van **en contra** y qué otra lectura admite (por ejemplo, un cociente que baja porque creció el denominador). Si un titular favorable convive con un retroceso, ambos van en la página.

## 5. Límites que hay que declarar

No hay causalidad en una comparación. Anota qué haría falta para explicar cada hallazgo (detalle por producto, segmento, costos, fechas de corte, definiciones). Eso alimenta la página de prioridades y la de método.
