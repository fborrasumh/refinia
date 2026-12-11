# Cambios

## v3.1.0 — 2026-12-11

Comprobación de la cadena Doctoralia → NarrativIA → RefinIA.

- Paso 1: tarjeta opcional «Viene de Doctoralia y NarrativIA» para subir la ejecución de Doctoralia (.json) y el JSON de NarrativIA (`narrativia.resultados/1`). Se guardan con la revisión.
- Controles exactos, sin IA (funcionan en «Solo exactitud»):
  - referencias del artículo que no están en el corpus de Doctoralia, y referencias de la revisión de Doctoralia que no llegan al artículo;
  - hallazgos de NarrativIA cuyas cifras se conservan, en parte o no aparecen (aviso si falta uno principal);
  - cifras rotuladas (AUC, OR, t, F…) distintas de las de NarrativIA, en todo el artículo;
  - cifras de Resultados que NarrativIA no respalda.
- Nueva sección «Cadena de la investigación» en el panel de exactitud; los avisos entran en los comentarios y en las exportaciones.
- Probada con el ejemplo y JSON de prueba (sin clave y sin red).

## v3.0.0 — 2026-10-20

Reconstrucción sobre la skill forja-app-builder.

- Interfaz en español, inglés y portugués.
- Proveedores OpenAI, Google Gemini y Anthropic Claude con la clave de cada persona y selector de modelos; sin IA local.
- Aviso previo con muestra y enmascarado de correos, teléfonos y DNI antes de enviar texto al proveedor.
- Comentarios calculados por código guardados como datos y redactados en el idioma activo.
- Los fallos de consultas a la IA se muestran («revisión incompleta») y la revisión se detiene si fallan las primeras sin éxito.
- Informes en Word (.docx) y CSV escritos en el navegador, sin red; carta de respuesta en Word.
- Estimación de coste con precios escritos por la persona.
- Portugués en la detección de encabezados, «Referências» y qui-quadrado.
- Las revisiones guardadas con la 2.0 siguen abriéndose.
- Probada con IA, OpenAlex y Crossref simulados (77 comprobaciones); no con claves reales.

## v1.0.0 — 2026-08-31

Primera versión pública de RefinIA.

- Ingesta de manuscritos en PDF (pdf.js), DOCX (mammoth) o texto pegado, con
  reconstrucción de párrafos y detección de secciones.
- Revisión por seis lentes independientes en paralelo: exactitud y datos,
  razonamiento matemático, método y estadística, consistencia interna,
  referencias y atribución, argumentación y claridad.
- Pasada de consistencia entre secciones sobre el esqueleto factual del
  documento (afirmaciones, cifras y definiciones con cita literal).
- Verificador que descarta hallazgos no sostenidos, genéricos o duplicados.
- Anclaje de cada comentario a su posición exacta en el texto, con espina
  lateral de densidad de problemas.
- Gestión de comentarios (resuelto / descartado), chat de seguimiento y
  comprobación de la versión revisada comentario a comentario.
- Exportación a Markdown, Word, JSON y borrador de carta de respuesta.
- Persistencia local en IndexedDB. Clave de OpenAI en localStorage.
