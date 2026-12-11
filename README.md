# RefinIA

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22215864.svg)](https://doi.org/10.5281/zenodo.22215864)

**Aplicación:** https://fborrasumh.github.io/refinia/

Revisa un **manuscrito académico** (artículo, tesis o TFM) como lo haría un evaluador exigente. El código recalcula la estadística y verifica las referencias; la IA lee el texto con seis lentes y contrasta lo que atribuyes a una fuente con su resumen. Aplicación de un solo fichero, sin servidor.

**Idiomas:** español (por defecto), inglés y portugués; selector en la barra superior o `?lang=en` / `?lang=pt` en la URL.

## Qué hace

Dos tipos de control. Los **exactos** los hace el código y no dependen de la IA:

- **Estadística recalculada** (al estilo de statcheck): recalcula p a partir de t, F, χ², r y z con sus grados de libertad, teniendo en cuenta el redondeo, y distingue los errores que cambian la conclusión.
- **Coherencia numérica:** porcentajes que no cuadran con su recuento, estimaciones fuera de su IC 95 % e IC que contradicen al valor p.
- **Citas y referencias:** busca cada referencia en OpenAlex y Crossref (inexistentes, retractadas, año, autor o DOI discordantes) y marca citas sin referencia y referencias no citadas.

Los controles con **IA** (con la clave del propio usuario):

- **Seis lentes de lectura** en paralelo (exactitud, razonamiento matemático, método y estadística, consistencia, referencias, argumentación), una pasada entre secciones y un verificador anti-ruido. Cada comentario se ancla a una cita literal del texto; si no se puede anclar, se marca «sin anclaje exacto».
- **Afirmación frente a fuente:** compara lo que atribuyes a un trabajo con su resumen en OpenAlex. Solo juzga con el resumen; si no basta, lo declara.
- **Resolver en el documento:** propone el pasaje reescrito (con evidencia de OpenAlex o Tavily si se activa), con el cambio palabra a palabra, y se puede deshacer. Chat de seguimiento por comentario.
- **Comparar con la versión revisada** y exportación a Word, Markdown, JSON y CSV, más borrador de carta de respuesta a los revisores y registro de cambios.

Si lo exacto y una lente señalan el mismo tramo, prevalece el cálculo. El modo «Solo exactitud» funciona sin clave.

## Novedades de la versión 3.1

- **Cadena Doctoralia → NarrativIA → RefinIA.** En el paso 1 se pueden subir, de forma opcional, la ejecución de Doctoralia (.json) y el JSON de NarrativIA. El código comprueba, sin IA, que las referencias del artículo salen del corpus de Doctoralia (y qué referencias de la revisión no llegan), que se conservan las cifras de cada hallazgo de NarrativIA, qué cifras rotuladas (AUC, OR, t, F…) son distintas de las suyas y qué cifras de Resultados no respalda.

## Novedades de la versión 3.0

- Reconstruida sobre la skill **forja-app-builder**: tres idiomas, OpenAlex/Crossref y proveedores **OpenAI, Google Gemini y Anthropic Claude** con selector de modelos de la clave de cada persona (la 2.0 solo admitía OpenAI y un modelo fijo).
- **Aviso previo** con muestra antes del primer envío de texto, y enmascarado de correos, teléfonos y DNI en todo lo que sale hacia el proveedor.
- Los comentarios calculados por código se guardan como datos y se redactan al pintar, en el idioma activo.
- Si fallan consultas a la IA, la revisión lo dice («revisión incompleta») en lugar de presentar un «sin hallazgos» engañoso; si fallan las primeras sin ningún éxito (clave errónea, sin saldo) se detiene y muestra el error.
- Informes en **Word (.docx)** escritos en el navegador, sin red (la 2.0 exportaba un .doc en HTML).
- El coste se estima con los precios que escribe la persona; ya no hay precios fijados en el código.
- Las revisiones guardadas con la 2.0 en el navegador siguen abriéndose.

## Privacidad

- Se guarda **en el navegador**: el manuscrito, las revisiones (IndexedDB), los ajustes y las claves (localStorage). Nada pasa por un servidor intermedio.
- **Sale hacia el proveedor de IA elegido** el texto del manuscrito por pasajes, con correos, teléfonos y DNI enmascarados, y solo tras confirmar el aviso previo. Las imágenes no se procesan.
- **Sale hacia OpenAlex y Crossref**, sin enmascarar, el título, los autores y el DOI de cada referencia (datos publicados) y, si se escribe, el correo opcional de cortesía. Al resolver un comentario se envían también a OpenAlex (y a Tavily, si se activa con clave) unas palabras de búsqueda derivadas del comentario.
- No pegues manuscritos con datos de personas identificables (por ejemplo, datos clínicos) si tu proveedor o tu institución no lo permiten: el enmascarado solo cubre correos, teléfonos y DNI/NIE.
- La clave de OpenAI se comparte con el resto del catálogo (`ia_openai_key`); las de Gemini y Claude son propias de esta app.

## Límites

- La estadística recalculada solo ve pruebas escritas en formato estándar (`t(58) = 2,10; p = 0,002` y equivalentes). Lo que no reconoce el patrón no se revisa, y no sustituye a la salida del programa estadístico.
- La verificación de referencias depende de que OpenAlex o Crossref conozcan la obra: una referencia legítima (literatura gris, libros, tesis) puede salir «no localizada». Se verifican como máximo 150 referencias y 30 afirmaciones.
- El contraste con la fuente se basa solo en el título y el resumen, no en el texto completo.
- Los comentarios de las lentes son de la IA: pueden equivocarse o dejar problemas sin señalar. Un revisor humano sigue siendo necesario.
- Las lecturas de PDF escaneados no funcionan (no hay OCR).
- Probada con IA y con OpenAlex y Crossref **simulados**; no se ha probado con claves reales de los tres proveedores. El ejemplo precargado necesita internet para verificar sus referencias.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche). ORCID [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573).

## Cómo citar

Borrás Rocher, F. (2026). *RefinIA* (versión 3.0.0) [Software]. Universidad Miguel Hernández de Elche. https://doi.org/10.5281/zenodo.22215864

El DOI es el de concepto: apunta siempre a la última versión. El de cada versión concreta está en [Zenodo](https://doi.org/10.5281/zenodo.22215864). GitHub ofrece la cita en APA y BibTeX con *Cite this repository*, a partir de `CITATION.cff`.

Forma parte del catálogo [Herramientas IA para la academia](https://fborrasumh.github.io/ia/).

## Licencia

MIT © 2026 Fernando Borrás Rocher · Universidad Miguel Hernández de Elche.
