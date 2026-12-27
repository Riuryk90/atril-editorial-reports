# Sistema de diseño

Identidad propia: presentación ejecutiva de azul profundo, con aire y titulares en serifa (peso principal), y el rigor de un informe de consultoría: gráficos numerados, fuente al pie, implicaciones explícitas y tablas sobrias.

## Ritmo

- Portada, resumen y contraportada en **oscuro**.
- Contenido alternando **claro lavanda** (`paper`) y **blanco**; una o dos páginas oscuras intercaladas para marcar un hallazgo mayor.
- Una idea por página. El ojo va primero al titular, luego a la exhibición, luego a la lectura.

## Color

| Uso | Color |
|---|---|
| Fondo oscuro, titulares, total | azul profundo `#1b2158` |
| Entidad propia, rótulos, acento principal | violeta `#6a4fd6` |
| Acento sobre oscuro, comparación secundaria | turquesa `#17a9bd` / `#3fd0e0` |
| Demás entidades | lavanda gris `#c5c9e3` |
| Favorable / desfavorable / atención | `#1f9d6b` / `#c2453a` / `#c98a1b` |

Verde y rojo solo expresan si algo mejora o empeora según el sentido del indicador, siempre con signo o flecha además del color. Si la persona aporta colores de marca, sustituye violeta y azul profundo y comprueba el contraste.

## Tipografía

Titulares en serifa, texto en sin serifa, rótulos y cifras grandes en monoespaciada. La plantilla trae listas de respaldo: no descargues tipografías. Texto corrido desde 9 pt; nada por debajo de 7 pt.

## Fotografía e ilustración

- Usa las fotos que aporte la persona, incrustadas en el HTML. Pregunta si tiene derecho a usarlas.
- La foto es argumento: relaciónala con la conclusión (disciplina: ensayo de danza; riesgo y cobertura: esgrima; futuro: un camino hacia el horizonte; coordinación: remo o cordada; solidez: montañas o estructuras). Evita oficinas, trajes, apretones de manos y monedas. Nunca menores.
- **Si no hay fotos**, dibuja composiciones conceptuales abstractas en SVG (horizonte, trayectorias, capas, anillos, cumbres) con la paleta, cada una distinta y relacionada con la conclusión de su página. No busques ni descargues imágenes.
- **Densidad:** además de portada y contraportada, al menos una de cada tres páginas de contenido lleva imagen: un layout `foto` (columna) o una franja `.band` sobre el gráfico, con `<div class="photo band">`. Si pidieron un informe sobrio o sin imágenes, omítelas.

## Espacio

Ni huecos ni apretones: si sobra, agranda la exhibición o añade una comparación útil; si falta, quita una frase o divide la página. Nunca reduzcas la letra para que quepa.
