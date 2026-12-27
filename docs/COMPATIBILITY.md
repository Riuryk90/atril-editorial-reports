# Compatibilidad comprobada / Verified compatibility

Pruebas del 2026-12-27 en Windows 11, con datos ficticios. «No probado» significa exactamente eso.

| Entorno / Environment | Resultado | Detalle |
|---|---|---|
| Claude Code 2.1.358: instalar el plugin desde GitHub | PASS | Perfil limpio |
| Claude Code: `claude plugin validate` | PASS | Plugin y marketplace |
| Claude Code: generar informes siguiendo la Skill | PASS | Benchmark de 10 páginas y serie trimestral, con PDF (Microsoft Edge). El agente recibió la ruta de la Skill; la activación automática no se probó |
| Codex CLI 0.179, modelo gpt-6.1-terra: estados financieros | PASS con reservas | Tres corridas: la primera salió sin gráficos; tras reforzar las instrucciones, la tercera quedó completa, con algún rótulo pequeño. La Skill se cargó desde `.agents/skills` |
| Codex: instalar como plugin desde el repositorio | No probado | |
| claude.ai (chat) y escritorio | No probado | |
| ChatGPT | No probado | |
| Activación automática por el pedido | No probado | |
| Directorio de Anthropic: validación, envío y publicación | PASS | Versión 1.0.0 (`edb5c72`) publicada el 2026-12-27 para Claude Code, Cowork y las apps de Claude. El escaneo pasó con avisos de política. Lo informa el portal; instalar desde el directorio aún no se ha probado |
| Portal de OpenAI | No probado | Requiere identidad verificada |
| macOS y Linux | No probado | |

Con modelos más pequeños o con menos razonamiento, espere informes más simples: revise que cada página tenga su gráfico.

_English: verified on Windows 11 with fictitious data. Claude Code install and report generation pass; Codex passes with reservations (small chart labels, and a weaker first run before the instructions were reinforced). Version 1.0.0 was published in Anthropic’s plugin directory on 2026-12-27 (scan passed with policy warnings). Everything marked "No probado" has not been tested._
