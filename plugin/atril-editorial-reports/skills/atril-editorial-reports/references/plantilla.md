# Plantilla de páginas

Un solo archivo HTML, sin guiones ni recursos externos. Copia la hoja de estilos completa dentro de la etiqueta de estilo del documento y compón cada página con las estructuras de abajo. Cada página es una sección de tamaño fijo. Para carta horizontal cambia el tamaño de página a `letter landscape` y el de `.page` a 279.4mm por 215.7mm.

## Hoja de estilos

```css
@page { size: A4 landscape; margin: 0; }
:root{
  --navy:#1b2158; --navy-card:#252c6b; --navy-line:#3a4288;
  --paper:#f4f5fb; --line:#e2e4f0; --ink:#1b2158; --text:#343a5e; --muted:#666b90;
  --violet:#6a4fd6; --violet-soft:#eeebfb; --teal:#17a9bd; --teal-light:#3fd0e0; --other:#c5c9e3;
  --green:#1f9d6b; --red:#c2453a; --amber:#c98a1b;
  --serif:"Source Serif 4","Source Serif Pro","Noto Serif",Cambria,Georgia,"DejaVu Serif",serif;
  --sans:Lato,Carlito,"Noto Sans","Segoe UI",Arial,"DejaVu Sans",sans-serif;
  --mono:"IBM Plex Mono","DejaVu Sans Mono",Consolas,"Liberation Mono",monospace;
}
*{box-sizing:border-box;margin:0;padding:0}
html,body{background:#8f92a6}
body{font-family:var(--sans);color:var(--text);font-size:9.5pt;line-height:1.45;-webkit-print-color-adjust:exact;print-color-adjust:exact}
.page{width:297mm;height:209.8mm;position:relative;overflow:hidden;background:#fff;margin:6mm auto;
  padding:13mm 16mm 15mm;display:flex;flex-direction:column;break-after:page;page-break-after:always}
.page:last-child{break-after:auto;page-break-after:auto}
@media print{html,body{background:none}.page{margin:0}}
.paper{background:var(--paper)}
.dark{background:var(--navy);color:#dde0f6}

.eyebrow{font-family:var(--mono);font-size:7.5pt;font-weight:700;letter-spacing:.3em;text-transform:uppercase;color:var(--violet)}
.dark .eyebrow{color:var(--teal-light)}
.title{font-family:var(--serif);font-weight:700;font-size:21pt;line-height:1.18;color:var(--ink);margin-top:3.5mm;max-width:245mm}
.dark .title{color:#fff}
.sub{font-family:var(--mono);font-size:8pt;color:var(--violet);margin-top:2.5mm}
.dark .sub{color:var(--teal-light)}
.body{flex:1;min-height:0;display:flex;gap:5mm;margin-top:6mm}
.stack{flex-direction:column}
.col{display:flex;flex-direction:column;gap:4mm;min-width:0;min-height:0}
.w1{flex:1 1 0}.w2{flex:2 1 0}.w3{flex:3 1 0}

.card{background:#fff;border:1px solid var(--line);border-radius:2mm;padding:4.5mm 5mm;min-height:0;display:flex;flex-direction:column}
.dark .card{background:var(--navy-card);border-color:var(--navy-line)}
.fill{flex:1}
.card h3{font-size:10pt;line-height:1.3;color:var(--ink)}
.dark .card h3{color:#fff}
.tag{font-family:var(--mono);font-size:7pt;letter-spacing:.14em;text-transform:uppercase;color:var(--muted)}
.dark .tag{color:#aab0e0}
.unit{font-size:7.5pt;color:var(--muted);margin-bottom:2mm}
.source{font-size:7pt;color:var(--muted);margin-top:auto;padding-top:2mm}
.dark .source{color:#99a0d0}
.chart{flex:1;min-height:0;width:100%;display:block}
.chart text{font-family:var(--sans)}
.dark .chart text:not([fill]){fill:#dde0f6}

.panel{background:var(--navy);color:#dde0f6;border-radius:2mm;padding:5.5mm;display:flex;flex-direction:column;gap:3.5mm}
.panel h3{font-size:10.5pt;color:var(--teal-light)}
.panel.fill{justify-content:space-around;font-size:10pt}
.panel hr{width:100%;border:0;border-top:1px solid var(--navy-line)}
.panel b{color:#fff}
.dark .panel{background:var(--navy-card)}
.so-what{border-left:1.2mm solid var(--violet);background:var(--violet-soft);border-radius:1mm;padding:3mm 4mm;color:var(--ink)}
.dark .so-what{background:var(--navy-card);border-color:var(--teal-light);color:#fff}

.stats{display:flex;gap:4mm}
.stat{flex:1;background:#fff;border:1px solid var(--line);border-top:1.2mm solid var(--violet);border-radius:2mm;padding:3.5mm 4mm}
.dark .stat{background:var(--navy-card);border-color:var(--navy-line);border-top-color:var(--teal-light)}
.stat .n{font-family:var(--mono);font-size:19pt;font-weight:700;line-height:1.15;color:var(--ink);white-space:nowrap}
.dark .stat .n{color:#fff}
.stat .l{font-size:8pt;color:var(--muted);line-height:1.35;margin-top:1mm}
.dark .stat .l{color:#b9bee8}
.hero{align-items:center;justify-content:center;text-align:center;gap:3mm}
.hero .n{font-family:var(--mono);font-size:30pt;font-weight:700;color:var(--teal);line-height:1.05;white-space:nowrap}
.dark .hero .n{color:var(--teal-light)}

table.data{width:100%;border-collapse:collapse;font-size:8.5pt;line-height:1.3}
table.data th{font-size:7pt;text-transform:uppercase;letter-spacing:.06em;color:var(--muted);text-align:right;padding:1.4mm 2mm;border-bottom:1px solid var(--line)}
table.data td{padding:1.55mm 2mm;border-bottom:1px solid var(--line);text-align:right;font-variant-numeric:tabular-nums}
table.data th:first-child,table.data td:first-child{text-align:left}
table.data tr.focus td{background:var(--violet-soft);color:var(--ink);font-weight:700}
.dark table.data td,.dark table.data th{border-color:var(--navy-line)}
.dark table.data tr:nth-child(odd) td{background:var(--navy-card)}
.dark table.data tr.focus td{background:var(--violet);color:#fff}
table.data.roomy{font-size:9.5pt}table.data.roomy td{padding:3.2mm 2mm}
.up{color:var(--green);font-weight:700}.down{color:var(--red);font-weight:700}

.cards{display:flex;gap:4mm;align-items:stretch;flex:none}
.cards>.card{flex:1 1 0;min-width:0;gap:3mm;font-size:10.5pt}
.num{width:8.5mm;height:8.5mm;border-radius:1.8mm;background:var(--violet);color:#fff;font-family:var(--mono);font-weight:700;font-size:10pt;display:flex;align-items:center;justify-content:center;flex:none}
.basis{margin-top:auto;border-top:1px solid var(--line);padding-top:2.5mm;font-size:8pt;color:var(--muted)}
.dark .basis{border-color:var(--navy-line);color:#aab0e0}

.toc{list-style:none;display:flex;flex-direction:column;flex:1;justify-content:space-between}
.toc li{display:flex;gap:3.5mm;align-items:flex-start;border-bottom:1px solid var(--line);padding:2.2mm 0}
.toc .q{font-size:8pt;color:var(--muted)}
.toc .a{font-family:var(--serif);font-weight:700;font-size:10pt;color:var(--ink);line-height:1.3}
.toc .p{margin-left:auto;font-family:var(--mono);color:var(--muted)}
.dark .toc li{border-color:var(--navy-line)}.dark .toc .a{color:#fff}.dark .toc .q,.dark .toc .p{color:#aab0e0}

.photo{border-radius:2mm;overflow:hidden;background:var(--navy);min-height:0}
.photo img,.photo svg{width:100%;height:100%;object-fit:cover;display:block}

.foot{position:absolute;left:16mm;right:16mm;bottom:6mm;display:flex;justify-content:space-between;
  font-family:var(--mono);font-size:7pt;letter-spacing:.26em;text-transform:uppercase;color:#8a8fb4}

.cover{justify-content:center;padding-left:22mm}
.cover .bars{position:absolute;top:0;right:0;display:flex}
.cover .bars i{display:block;height:5mm;width:30mm;background:var(--violet)}
.cover .bars i+i{width:20mm;background:var(--teal)}
.cover .brand{font-family:var(--mono);font-size:15pt;font-weight:700;letter-spacing:.3em;text-transform:uppercase;color:#fff}
.cover h1{font-family:var(--serif);font-size:34pt;line-height:1.12;color:#fff;max-width:150mm;margin-top:9mm;position:relative;z-index:1}
.cover .lead{font-family:var(--serif);font-style:italic;font-size:14pt;color:var(--teal-light);margin-top:5mm;max-width:150mm;position:relative;z-index:1}
.cover .meta{display:flex;gap:12mm;margin-top:16mm;position:relative;z-index:1}
.cover .meta div{font-size:9pt;color:#fff}
.cover .meta span{display:block;font-family:var(--mono);font-size:7pt;letter-spacing:.2em;text-transform:uppercase;color:#99a0d0}
.art{position:absolute;right:0;top:0;bottom:0;width:115mm}
.art svg,.art img{width:100%;height:100%;object-fit:cover;display:block}
.band{height:38mm;flex:none}
```

## Composición de portada

Cuando no hay fotografía, pon dentro de `.art` una composición como esta, variando formas según el tema (anillos para mercado, trayectorias para evolución, capas para balance, cumbres para competencia):

```svg
<svg viewBox="0 0 435 793" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
  <rect width="435" height="793" fill="#252c6b"/>
  <circle cx="300" cy="330" r="250" fill="none" stroke="#3a4288"/>
  <circle cx="300" cy="330" r="170" fill="none" stroke="#3a4288"/>
  <circle cx="300" cy="330" r="62" fill="#6a4fd6"/>
  <path d="M0 640 C130 640 200 560 300 500 S400 450 435 440" fill="none" stroke="#3fd0e0" stroke-width="3"/>
  <path d="M0 700 C150 690 260 640 435 560" fill="none" stroke="#17a9bd" stroke-width="1.5"/>
</svg>
```

## Estructuras de página

Los textos entre corchetes se reemplazan. Cada página de contenido termina con el pie.

```html
<!-- portada -->
<section class="page dark cover">
  <div class="art">[fotografía o composición SVG abstracta]</div>
  <div class="bars"><i></i><i></i></div>
  <div class="brand">[organización o logotipo]</div>
  <h1>[título]</h1>
  <p class="lead">[una frase: para qué sirve el informe]</p>
  <div class="meta">
    <div><span>Período</span>[período]</div>
    <div><span>Destinatario</span>[destinatario]</div>
    <div><span>Estado</span>Borrador para revisión [· datos ficticios]</div>
  </div>
</section>

<!-- resumen ejecutivo -->
<section class="page dark">
  <p class="eyebrow">Resumen ejecutivo</p>
  <h2 class="title">[tesis]</h2>
  <div class="body stack">
    <div class="stats"><div class="stat"><p class="n">[cifra]</p><p class="l">[entidad, indicador, período, frente a qué]</p></div> [3 o 4]</div>
    <div class="body" style="margin-top:0">
      <div class="col w3"><div class="card fill">[el gráfico que sostiene la tesis]</div></div>
      <div class="col w2"><div class="panel fill">
        <h3>Prioridades ◇</h3><p><b>1. [acción]</b><br>[por qué, con su cifra]</p><hr><p><b>2. [acción]</b><br>[…]</p><hr><p><b>3. [acción]</b><br>[…]</p>
      </div></div>
    </div>
  </div>
  <div class="foot"><span>[organización]</span><span>[NN]</span></div>
</section>

<!-- índice de respuestas -->
<section class="page paper">
  <p class="eyebrow">Índice</p>
  <h2 class="title">[cuántas preguntas y qué responden]</h2>
  <div class="body">
    <ul class="toc"><li><div class="num">1</div><div><p class="q">[pregunta]</p><p class="a">[respuesta en una frase]</p></div><span class="p">[NN]</span></li></ul>
  </div>
  <div class="foot"><span>[organización]</span><span>[NN]</span></div>
</section>

<!-- resumen con índice: para informes de seis páginas de contenido o menos, en lugar de las dos páginas anteriores -->
<section class="page dark">
  <p class="eyebrow">Resumen ejecutivo e índice</p><h2 class="title">[tesis]</h2>
  <div class="body stack">
    <div class="stats">[3 o 4 cifras]</div>
    <div class="body" style="margin-top:0">
      <div class="col w3"><ul class="toc">[una fila por pregunta: número, pregunta, respuesta, página]</ul></div>
      <div class="col w2"><div class="panel fill">[prioridades: título en una línea y una línea de por qué cada una]</div></div>
    </div>
  </div>
  <div class="foot"><span>[organización]</span><span>[NN]</span></div>
</section>

<!-- exhibicion: gráfico y panel de lectura -->
<section class="page paper">
  <p class="eyebrow">[tema]</p>
  <h2 class="title">[titular que concluye]</h2>
  <p class="sub">[pregunta de la página]</p>
  <div class="body">
    <div class="col w3"><div class="card fill">
      <h3>Gráfico [n]. [qué muestra]</h3><p class="unit">[unidad · períodos]</p>
      <svg class="chart" viewBox="0 0 [ancho] [alto]" preserveAspectRatio="xMidYMid meet">[gráfico]</svg>
      <p class="source">Fuente: [archivo]. [nota de lectura si hace falta]</p>
    </div></div>
    <div class="col w1"><div class="panel fill">
      <h3>Lectura</h3><p>[relación que muestran las cifras] ◇</p><hr>
      <h3>Qué implica</h3><p>[decisión o vigilancia] ◇</p><hr>
      <p>[qué no consta y cómo comprobarlo]</p>
    </div></div>
  </div>
  <div class="foot"><span>[organización]</span><span>[NN]</span></div>
</section>

<!-- grafico y tabla: en cada columna, un gráfico arriba y sus cifras debajo -->
<section class="page paper">
  <p class="eyebrow">[tema]</p><h2 class="title">[titular]</h2><p class="sub">[pregunta]</p>
  <div class="body">
    <div class="col w1"><div class="card fill">[gráfico n]</div><div class="card"><table class="data">[cifras del gráfico]</table></div></div>
    <div class="col w1"><div class="card fill">[gráfico n+1]</div><div class="so-what">[qué implica] ◇</div></div>
  </div>
  <div class="foot"><span>[organización]</span><span>[NN]</span></div>
</section>

<!-- cifra: tabla y cifra protagonista -->
<section class="page dark">
  <p class="eyebrow">[tema]</p><h2 class="title">[titular]</h2><p class="sub">[pregunta]</p>
  <div class="body">
    <div class="col w3"><table class="data">[cabecera y filas; la fila propia con class="focus"]</table><p class="source">Fuente: [archivo]</p></div>
    <div class="col w1"><div class="card fill hero"><p class="n">[cifra]</p><h3>[qué es]</h3><p>[contexto] ◇</p></div></div>
  </div>
  <div class="foot"><span>[organización]</span><span>[NN]</span></div>
</section>

<!-- duo: dos gráficos y una implicación -->
<section class="page">
  <p class="eyebrow">[tema]</p><h2 class="title">[titular]</h2><p class="sub">[pregunta]</p>
  <div class="body stack">
    <div class="body" style="margin-top:0">
      <div class="col w1"><div class="card fill">[gráfico n con título, unidad y fuente]</div></div>
      <div class="col w1"><div class="card fill">[gráfico n+1]</div></div>
    </div>
    <div class="so-what">[qué implica la comparación] ◇</div>
  </div>
  <div class="foot"><span>[organización]</span><span>[NN]</span></div>
</section>

<!-- tarjetas: prioridades o frentes -->
<section class="page paper">
  <p class="eyebrow">Prioridades</p><h2 class="title">[titular]</h2>
  <div class="body stack">
    <div class="cards">
      <div class="card"><div class="num">1</div><h3>[acción concreta]</h3><p>[qué hacer primero] ◇</p>
        <p class="basis">Se apoya en: [cifras identificadas]</p></div> [3 o 4]
    </div>
    <div class="card fill">[tabla de seguimiento: prioridad · indicador · valor de hoy · qué revisar · cuándo; class="data roomy"]</div>
    <div class="so-what">Antes de decidir: [qué confirmar]</div>
  </div>
  <div class="foot"><span>[organización]</span><span>[NN]</span></div>
</section>

<!-- foto: conclusión con imagen conceptual -->
<section class="page">
  <p class="eyebrow">[tema]</p><h2 class="title">[titular]</h2><p class="sub">[pregunta]</p>
  <div class="body">
    <div class="col w2">[cifras, gráfico y lectura]</div>
    <div class="col w1"><div class="photo fill">[fotografía o composición SVG]</div></div>
  </div>
  <div class="foot"><span>[organización]</span><span>[NN]</span></div>
</section>

<!-- tabla: posición en muchos indicadores -->
<section class="page paper">
  <p class="eyebrow">[tema]</p><h2 class="title">[titular]</h2><p class="sub">[pregunta]</p>
  <div class="body stack">
    <table class="data">[indicador · unidad · período anterior · actual · puesto · cambio · líder]</table>
    <div class="so-what">[qué implica] ◇</div>
    <p class="source">Fuente: [archivos]. [cómo leer el puesto]</p>
  </div>
  <div class="foot"><span>[organización]</span><span>[NN]</span></div>
</section>

<!-- método y límites -->
<section class="page paper">
  <p class="eyebrow">Método y límites</p><h2 class="title">Qué se calculó y qué no se puede afirmar</h2>
  <div class="body stack">
    <div class="cards">
      <div class="card"><h3>Fuentes y fórmulas</h3><p>[archivos, períodos, fórmulas]</p></div>
      <div class="card"><h3>Límites y uso de IA</h3><p>[límites; ◇ marca interpretación; elaborado con asistencia de IA, requiere revisión humana, no es asesoría ni auditoría]</p></div>
    </div>
    <div class="card fill"><table class="data roomy">[cifra principal · valor · origen o fórmula]</table></div>
  </div>
  <div class="foot"><span>[organización]</span><span>[NN]</span></div>
</section>

<!-- contraportada -->
<section class="page dark cover">
  <div class="art">[la misma composición o fotografía de la portada]</div>
  <div class="bars"><i></i><i></i></div>
  <div class="brand">[organización]</div>
  <h1>[una frase que cierra]</h1>
  <p class="lead">Datos hasta [período]. Borrador para revisión.</p>
</section>
```
