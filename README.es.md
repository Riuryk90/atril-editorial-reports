<p align="center"><img src="docs/brand/banner.es.svg" alt="Atril Editorial Reports" width="100%"></p>

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

<p align="center"><a href="https://github.com/Riuryk90"><img src="docs/brand/author.es.svg" alt="Diseñado y desarrollado por Wincenth Matthews Muñoz" width="480"></a></p>

<p align="center">
<a href="https://riuryk90.github.io/atril-editorial-reports/es.html"><b>Sitio web</b></a> ·
<a href="https://riuryk90.github.io/atril-editorial-reports/wizard/index.html"><b>Asistente de prompts</b></a> ·
<a href="docs/GALLERY.es.md">Galería</a> ·
<a href="docs/INSTALL.es.md">Instalación</a> ·
<a href="docs/PROMPT-LIBRARY.es.md">Biblioteca de prompts</a> ·
<a href="docs/CAPABILITIES.es.md">Capacidades</a>
</p>

> [!IMPORTANT]
> **Community 1.0.0.** Los informes los calcula y redacta un modelo de lenguaje. La Skill le pide trazar y volver a comprobar cada cifra, pero **no garantiza que el informe sea correcto**: revíselo antes de usarlo. No es asesoría financiera, legal ni de inversión, y no audita ni certifica.

Atril es una Skill **hecha solo de instrucciones** que convierte **sus propios datos** y un pedido en lenguaje natural en un informe corporativo editorial: A4 horizontal (o carta), con portada, resumen ejecutivo, índice de respuestas, una pregunta y una conclusión por página, gráficos que se explican solos, prioridades, método y contraportada. No instala programas ni se conecta a servicios.

## Qué recibe

| Archivo | Para qué |
|---|---|
| `informe.html` | El informe, autónomo (sin recursos externos) |
| `informe.pdf` | Cuando su asistente puede abrir un navegador; si no, se imprime desde el HTML |
| `revision.md` | Hoja de revisión con una columna **Decisión** que completa una persona |
| `cifras.csv` | De dónde sale cada cifra: origen o fórmula |

## Así se ve

<table>
<tr><td width="33%"><img src="docs/gallery/01-portada.png" alt="Portada"></td><td width="33%"><img src="docs/gallery/02-resumen.png" alt="Resumen"></td><td width="33%"><img src="docs/gallery/05-cascada.png" alt="Cascada"></td></tr>
</table>

[Ver la galería](docs/GALLERY.es.md) · [Benchmark (PDF, Claude)](docs/downloads/benchmark.pdf) · [Estados financieros (PDF, Codex)](docs/downloads/estados-financieros.pdf) · datos ficticios

## Estructura del informe

1. Portada: logotipo (si lo entrega), período y título.
2. Resumen ejecutivo.
3. Índice de respuestas: cada pregunta con su conclusión breve y su página.
4. Una pregunta por página: titular que concluye, evidencia (gráfico o tabla), lectura e implicación.
5. Prioridades.
6. Método y límites, con la declaración de uso de IA.
7. Contraportada.

## Instalación rápida

**Claude (claude.ai o escritorio):** active la ejecución de código; en **Personalizar > Plugins > Add marketplace** pegue `https://github.com/Riuryk90/atril-editorial-reports` e instale **Atril Editorial Reports**.

**Claude Code:**

```bash
claude plugin marketplace add Riuryk90/atril-editorial-reports
claude plugin install atril-editorial-reports@riuryk90-atril
```

**Codex / ChatGPT y otras opciones:** vea la [guía de instalación](docs/INSTALL.es.md).

## Inicio rápido

Adjunte sus datos y escriba, por ejemplo:

```text
Usa Atril. Con estos dos períodos, prepara un benchmark comercial de mi banco frente a sus
competidores para la gerencia: A4 horizontal, diez páginas de contenido, con gráficos.
```

Para armar el pedido sin escribirlo, use el [asistente de prompts](https://riuryk90.github.io/atril-editorial-reports/wizard/index.html): funciona en su navegador y no envía nada.

## Para qué sirve

Benchmark competitivo, comparación entre períodos, estados financieros, evolución de indicadores, informes de gestión, operación, sostenibilidad o de un consejo. **No** sirve para redactar sin datos, ni para aprobar, auditar o certificar.

Hay datos de ejemplo ficticios en [`ejemplos/`](plugin/atril-editorial-reports/skills/atril-editorial-reports/ejemplos).

## Privacidad y límites

Sus archivos los procesa el asistente de IA que usted usa, según sus condiciones. La Skill no envía nada por su cuenta. Vea [privacidad](PRIVACY.md) y [limitaciones conocidas](docs/LIMITATIONS.md).

## Problemas frecuentes

| Problema | Solución |
|---|---|
| No se genera el PDF | Active la ejecución de código, o abra `informe.html` en Chrome o Edge e imprima: horizontal, sin márgenes, con gráficos de fondo |
| Una página se corta o queda vacía | «Revisa la página N: ajusta el texto o la composición» |
| La Skill no se activa | Nómbrela: «usa la skill Atril» |
| Quiero fotografías | Adjunte las suyas, con derecho a usarlas; sin fotos se usan composiciones abstractas |

## Documentación

[Instalación](docs/INSTALL.es.md) · [Capacidades](docs/CAPABILITIES.es.md) · [Prompts](docs/PROMPT-LIBRARY.es.md) · [Galería](docs/GALLERY.es.md) · [Publicación](docs/PUBLISHING.es.md) · [Compatibilidad](docs/COMPATIBILITY.md) · [Limitaciones](docs/LIMITATIONS.md) · [Cambios](CHANGELOG.md) · [Plan](ROADMAP.md) · [Contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Terceros](THIRD_PARTY_NOTICES.md)

## Licencia y autor

[MIT](LICENSE) © 2026 **Wincenth Matthews Muñoz** ([Riuryk90](https://github.com/Riuryk90)). La licencia no concede derechos sobre marcas ni materiales de terceros que usted incorpore a sus informes.
