# Gráficos

Dibuja cada gráfico como SVG incrustado, generado por tu programa desde el registro de cifras. Sin librerías externas ni imágenes de gráficos.

## Elegir

| Pregunta | Gráfico |
|---|---|
| Quién está arriba | barras horizontales ordenadas, propia destacada, línea de mediana |
| Qué subió y qué bajó | barras divergentes desde cero |
| Cómo cambió cada entidad entre dos períodos | puntos unidos (antes hueco, ahora lleno) |
| De dónde viene el cambio del total | cascada: inicio, aportes, final |
| De qué está compuesto | barra apilada al 100 % por período |
| Cómo evoluciona (tres o más períodos) | líneas, propia gruesa, rotuladas al final |
| Posición en muchos indicadores | tabla con puesto marcado en puntos |
| Relación entre dos indicadores | dispersión con medianas; no sugiere causa |

## Medidas

- El `viewBox` usa las medidas del hueco en píxeles CSS (milímetros por 3,78): así un texto de 11 se imprime a unos 8 pt. En A4 con titular de una línea, el hueco del gráfico mide: exhibición (`w3`) 700 × 480; exhibición con franja de implicación debajo 700 × 420; cada gráfico de un `duo` 450 × 410; columna `w1` 210 × 480. Resta 40 de alto si el titular ocupa dos líneas.
- El dibujo ocupa todo el alto y el ancho del `viewBox`: reparte las filas o sube el eje hasta los bordes. Con pocas categorías, barras más gruesas y separadas, no un gráfico pequeño centrado.
- Texto entre 10 y 13. Valores al final de cada marca, sin rejilla innecesaria.
- Barras siempre desde cero. Puntos y líneas pueden acotar la escala si se dice en la nota. En una cascada cuyos aportes quedarían como rayas, corta el eje de los totales, dibuja la marca de corte y dilo en la nota.
- La línea de mediana o de referencia se dibuja antes que las barras y los valores, para que no los cruce.
- Reserva ancho para la etiqueta más larga y para el valor: comprueba que nada se corte ni se pise (un valor negativo no debe chocar con las etiquetas).
- Sobre claro: entidad propia `#6a4fd6`; las demás `#c5c9e3` (solo marcas; sus rótulos en `#666b90`); mediana o total `#1b2158`; favorable `#1f9d6b`, desfavorable `#c2453a`.
- Sobre oscuro: rótulos `#dde0f6`; entidad propia `#3fd0e0`; las demás `#5c64a8`; mediana o total `#ffffff`.
- Un SVG que llena una foto o una portada lleva `preserveAspectRatio="xMidYMid slice"`.
- Toda marca se entiende sola o está en una leyenda dentro del mismo gráfico.
- Unidades distintas no comparten escala.

## Ejemplo: barras horizontales

Con `n` filas en un alto `H`: paso = H / n, grosor = 0,6 × paso, escala = (ancho útil) / máximo.

```svg
<svg viewBox="0 0 700 180" role="img" aria-label="Indicador por entidad, 2026">
  <text x="150" y="34" text-anchor="end" font-size="12" font-weight="700" fill="#1b2158">Entidad propia</text>
  <rect x="160" y="18" width="330" height="24" rx="2" fill="#6a4fd6"/>
  <text x="498" y="34" font-size="12" font-weight="700" fill="#1b2158">45,6 %</text>
  <text x="150" y="74" text-anchor="end" font-size="12" fill="#343a5e">Comparador A</text>
  <rect x="160" y="58" width="319" height="24" rx="2" fill="#c5c9e3"/>
  <text x="487" y="74" font-size="12" fill="#343a5e">44,1 %</text>
  <line x1="508" y1="8" x2="508" y2="150" stroke="#1b2158" stroke-width="1" stroke-dasharray="3 3"/>
  <text x="508" y="166" text-anchor="middle" font-size="10" fill="#666b90">Mediana 50,5 %</text>
</svg>
```

## Cascada

Ordena: total inicial, aportes (verde hacia arriba, rojo hacia abajo, cada uno empezando donde terminó el anterior), total final. Comprueba que inicial más aportes sea exactamente el final antes de dibujar.

## Accesibilidad

Cada SVG lleva `role="img"` y un `aria-label` que dice qué muestra. El color nunca es la única señal.
