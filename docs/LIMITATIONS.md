# Limitaciones conocidas / Known limitations

## Español

- **No hay motor de verificación.** A diferencia de [Corporate Editorial Reports](https://github.com/Riuryk90/corporate-editorial-reports) (versión con programa en Python), Atril es solo instrucciones: el modelo calcula, redacta, dibuja y revisa. Puede equivocarse al leer, calcular o concluir.
- **El resultado varía** según el modelo, el entorno y la ejecución. Dos corridas no producen el mismo informe.
- **PDF:** solo si el asistente puede ejecutar código y abrir un navegador.
- **Tipografías:** se usan las del equipo que genera el informe; el aspecto cambia algo entre sistemas.
- **Imágenes:** sin fotos propias, las ilustraciones son composiciones abstractas sencillas. La Skill no busca ni genera fotografías.
- **Formato:** horizontal (A4 o carta). Sin vertical ni A3.
- **Datos grandes:** series muy largas, decenas de entidades o libros de cálculo complejos pueden leerse mal. Entregue tablas limpias.
- **Causalidad:** una comparación no explica causas; las hipótesis van marcadas con ◇.
- **Accesibilidad** de HTML y PDF: no auditada.
- **Instrucciones ocultas en sus documentos:** la Skill pide ignorarlas, pero ninguna instrucción lo garantiza.
- **No es asesoría** financiera, legal, contable ni de inversión, y no audita ni certifica. Toda cifra requiere revisión de una persona.

## English

- **No verification engine.** Unlike [Corporate Editorial Reports](https://github.com/Riuryk90/corporate-editorial-reports) (the Python-based version), Atril is instructions only: the model computes, writes, draws and checks. It can misread, miscalculate or over-conclude.
- **Results vary** by model, environment and run.
- **PDF** only when the assistant can run code and a browser.
- **Fonts** come from the machine that builds the report.
- **Imagery:** without your photos, pages use simple abstract drawings. It does not search for or generate photographs.
- **Layout:** landscape only (A4 or Letter).
- **Large or messy data** can be misread. Provide clean tables.
- **No causality** from comparisons; hypotheses are marked ◇.
- **Accessibility** of the output has not been audited.
- **Not advice, not an audit.** A person must review every figure.
