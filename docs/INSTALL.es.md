# Instalación

**Español** · [English](INSTALL.md) · [Volver al README](../README.es.md)

La Skill son archivos de texto e imágenes: no hay nada que compilar ni dependencias que instalar. Para el PDF automático, su asistente debe poder ejecutar código y abrir un navegador; sin eso recibe el HTML y lo imprime.

## Claude (claude.ai y escritorio)

1. Active **Ejecución de código y creación de archivos** en los ajustes.
2. **Personalizar > Plugins > Add > Add marketplace** y pegue `https://github.com/Riuryk90/atril-editorial-reports`.
3. Instale **Atril Editorial Reports**.

## Claude Code

```bash
claude plugin marketplace add Riuryk90/atril-editorial-reports
claude plugin install atril-editorial-reports@riuryk90-atril
```

## Codex (OpenAI)

```bash
codex plugin marketplace add Riuryk90/atril-editorial-reports
```

Después abra la lista de plugins de Codex e instale **Atril Editorial Reports**. Alternativa: copie la carpeta `plugin/atril-editorial-reports/skills/atril-editorial-reports` a `.agents/skills/` de su proyecto.

## Copia manual (cualquier agente compatible con Agent Skills)

Descargue el repositorio y copie `plugin/atril-editorial-reports/skills/atril-editorial-reports` a la carpeta de Skills de su agente (en Claude Code: `.claude/skills/`).

## ZIP

El ZIP de la carpeta `plugin/atril-editorial-reports` sirve para **Upload plugin** (Claude) y para el portal de OpenAI.

## Comprobar y desinstalar

Pida: «usa la skill Atril con sus datos de ejemplo de benchmark». Para desinstalar, quite el plugin desde la misma pantalla o borre la carpeta copiada.
