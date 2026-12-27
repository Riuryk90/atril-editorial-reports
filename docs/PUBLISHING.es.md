# Publicación en los directorios

**Español** · [English](PUBLISHING.md) · [Volver al README](../README.es.md)

Estos pasos los hace **la persona titular de la cuenta**: incluyen aceptar condiciones legales. Publicar no tiene costo adicional al plan que ya tenga; si algún paso pide pagar, deténgase.

## Anthropic (Claude)

1. Entre a <https://claude.ai/directory/manage> con un plan pago y GitHub conectado.
2. **Submit > Plugin** y complete:

| Campo | Valor |
|---|---|
| Plugin name | `atril-editorial-reports` |
| Display name | `Atril Editorial Reports` |
| Repository | `Riuryk90/atril-editorial-reports` |
| Plugin path | `plugin/atril-editorial-reports` |

3. Pulse **Validate**. Si aparece un hallazgo, no envíe: cópielo y corríjalo primero.
4. Ejemplos de uso:

1. Prepara un benchmark comercial de mi banco frente a sus competidores con estos dos períodos, diez páginas.
2. Con esta serie trimestral, muestra la evolución, los cambios inusuales y la estacionalidad.
3. Convierte estos estados financieros de dos años en un informe para el directorio.

5. Soporte: `https://github.com/Riuryk90/atril-editorial-reports/issues`. Privacidad: `https://github.com/Riuryk90/atril-editorial-reports/blob/main/PRIVACY.md`.
6. Lea las condiciones del directorio (incluyen indemnidad, licencia de uso de nombre y documentación, y retiro en cualquier momento) antes de aceptarlas.
7. Declare el uso: genera informes a partir de datos, puede incluir datos financieros, exige revisión humana, no es asesoría.

## OpenAI (ChatGPT y Codex)

1. En <https://platform.openai.com/plugins> complete la **verificación de identidad** de desarrollador.
2. Cree el envío tipo **Skills only** y suba [el ZIP del plugin](downloads/atril-editorial-reports.zip).
3. Ficha: nombre `Atril Editorial Reports`; descripción corta `Informes editoriales con datos`; logo `.claude-plugin/icon.png`; los tres ejemplos de arriba (máximo 128 caracteres cada uno).
4. Enlaces de privacidad y soporte como arriba.

**Riesgo conocido:** OpenAI puede rechazar plugins que no añadan funciones que el modelo no tenga de por sí. Argumento: estructura fija, sistema de diseño, registro de cifras y hoja de revisión. No está garantizado.

## Qué no está garantizado

La aprobación la deciden los revisores de cada directorio. Mientras tanto, cualquiera puede instalar el plugin desde este repositorio.
