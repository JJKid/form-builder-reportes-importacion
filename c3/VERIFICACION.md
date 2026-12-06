# Verificación de las encuestas del C3

El 3 de noviembre de 2026 se consultaron las 152 encuestas visibles en la cuenta autorizada de `surveys.c3.unam.mx`. Se utilizaron las definiciones recibidas ese día y el código local actualizado de Form Builder. No fue necesario reutilizar resultados del reporte anterior.

| Resultado | Encuestas |
| --- | ---: |
| Sin advertencias | 108 |
| Con advertencias, sin preguntas omitidas | 25 |
| Con preguntas omitidas | 6 |
| Rechazadas por condiciones que no pasan la validación | 5 |
| Vacía | 8 |
| **Total** | **152** |

Las 139 encuestas de las tres primeras filas produjeron formularios con preguntas. De las ocho sin preguntas para contestar, siete devolvieron «No groups found» y una sólo contenía grupos vacíos. Las cinco rechazadas contienen comparaciones con opciones inexistentes o con un tipo de respuesta incompatible; el HTML identifica cada expresión y las preguntas afectadas.

## Consulta de sólo lectura

El recolector bloqueó todas las operaciones remotas salvo abrir y cerrar su sesión, listar encuestas y leer propiedades de encuestas, idiomas, grupos y preguntas. También bloqueó la exportación de respuestas de participantes. No se publicaron encuestas, no se enviaron respuestas y no se modificaron ajustes de LimeSurvey.

Se procesaron dos encuestas a la vez, con un máximo compartido de ocho solicitudes simultáneas. Dos lecturas superaron el primer plazo de 120 segundos; se repitieron únicamente esas dos, con un plazo de 1 200 segundos. Ambas terminaron de leerse: una se convirtió y la otra presentó los mismos problemas de condiciones registrados anteriormente. Ninguna quedó clasificada por un fallo de conexión o espera. Las fechas, las operaciones remotas y las versiones utilizadas están en [ejecucion.json](ejecucion.json).

## Conversión y generación de formularios

Se comprobó cada una de las 140 definiciones que llegaron a SurveyStructure: las 139 con preguntas y la que sólo contenía grupos. Se validó el contrato y se generaron Formly, su presentación por grupos y el diccionario con las bibliotecas locales actuales. Se guardaron los campos Formly como JSON y se comprobó que los temporizadores conservaran su configuración. Las comprobaciones adicionales de publicación identificaron la definición sin preguntas.

Se convirtieron 60 temporizadores de tres encuestas. Dos preguntas tienen un aviso programado para cuando queden siete segundos, aunque su temporizador completo dura seis. Se descartó ese aviso y se conservaron la duración y la acción al terminar. El reporte muestra estos casos junto a las preguntas afectadas.

Pasaron cinco pruebas del importador de temporizadores, tres del parser, tres de Ionic en Chrome y tres de Material en Chrome. Comprobaron cuenta regresiva, avisos, bloqueo al terminar, avance automático y restricciones de navegación con preguntas preparadas. No se contestaron manualmente todas las pantallas de las encuestas institucionales.

## Imágenes

Se encontraron 60 URL diferentes en las imágenes extraídas de las preguntas convertidas. Se consultaron sin credenciales los 47 enlaces de los dominios públicos del C3 admitidos: siete devolvieron imágenes y 40 no estuvieron disponibles. Entre las causas hay respuestas 404 y redirecciones que unen el dominio con la ruta sin una barra. Los 13 enlaces de otros servidores quedaron sin consultar; el reporte los identifica así.

La comprobación de imágenes se presenta por separado del resultado de conversión. Cada URL conserva la pregunta a la que pertenece y el resultado observado. Los enlaces HTTP requieren además revisar su carga desde una aplicación HTTPS.

## Revisión del reporte publicado

Pasaron trece pruebas del recolector y de las explicaciones del reporte, incluidas el bloqueo de escrituras, las referencias entre encuestas y la conservación de fechas al reutilizar evidencia anterior. En Chrome se comprobaron filtros, búsqueda y vista móvil. Las pruebas del generador comprobaron el tratamiento del HTML y JavaScript como datos.

El [detalle por encuesta](encuestas.json) conserva los diagnósticos técnicos. El [HTML](REPORTE.html) muestra el texto de las preguntas afectadas y sus expresiones o ajustes. La sección «Preguntas originales recibidas de LimeSurvey» conserva el JSON de las preguntas de las 37 encuestas con incidencias para las que se recibió una definición. Incluye los programas escritos en esas preguntas como texto, sin ejecutarlos. Las otras siete encuestas con incidencias no devolvieron grupos y no permitieron consultar sus preguntas. No se incluyen respuestas de participantes ni credenciales. El reporte de la segunda cuenta conserva sus cuatro archivos originales sin cambios.

## Revisión local del 5 de diciembre de 2026

Se reprocesaron las preguntas archivadas de las 37 encuestas con el adaptador actualizado. Se reconstruyeron los grupos a partir de los identificadores y las expresiones disponibles en las preguntas. Esta comprobación reproduce la normalización de las preguntas conservadas. Las cifras y los enlaces del reporte principal corresponden a la consulta histórica del 3 de noviembre.

| Resultado de la revisión local | Encuestas |
| --- | ---: |
| Convertidas con advertencias | 23 |
| Convertidas sin diagnóstico en esta reconstrucción | 2 |
| Convertidas con preguntas omitidas | 6 |
| Rechazadas por condiciones incompatibles | 5 |
| Sin preguntas archivadas | 1 |

«EJEMPLO DE FOTOS» (463558) y «Fotos (Seguimiento 1076)» (297757) conservaron 28 temporizadores cada una. El adaptador lee los mensajes de RC2 en el idioma de la encuesta. En ambas, el segundo aviso de `Q00` solicita siete segundos en un plazo total de seis. Se conservan el valor y el mensaje como diagnósticos, y se aplica el plazo original y el bloqueo al vencer. Los cuatro temporizadores de «FOTOS PRUEBA 1» (216212) forman parte de la consulta histórica y sus preguntas no están en las 37 definiciones archivadas.

Un recorrido independiente con una encuesta sintética en LimeSurvey real comprobó por RC2 la cuenta de seis segundos, el aviso en el idioma de la encuesta, el bloqueo de respuesta y la conservación del temporizador al guardar y publicar en Form Builder.

La exportación LSS 355 de «Fotos (Seguimiento 1076)» tiene SID 142914. La copia corregida incorpora las imágenes suministradas y conserva las 31 preguntas y los 28 temporizadores en SurveyStructure. Los enlaces del catálogo del C3 requieren sus propias correcciones en LimeSurvey para que una importación directa pueda recuperar esas imágenes.

## Incidencias corregibles en origen

- En 548877, 118916, 146893 y 557267 hay condiciones que apuntan a opciones ausentes. Por ejemplo, `P8` en 557267 compara `P7` con `A7`, que no figura entre sus opciones. Revisar cuál era la opción prevista o restaurarla en LimeSurvey.
- En 512678, `SL28` usa un comparador de orden sobre la selección múltiple `SL26`. Expresar la intención como pertenencia a una opción, como conteo de selecciones o como comparación escalar sobre la pregunta que corresponda.
- Las seis conversiones parciales requieren revisar códigos duplicados, opciones vacías, referencias incompletas y tipos excluidos. Los grupos vacíos se pueden completar en el origen. Los scripts del autor que la encuesta necesite para validación o navegación requieren una regla equivalente en el contrato.
- En 762687 y 536293, la reconstrucción no volvió a emitir los avisos históricos sobre `other_replace_text` y `em_validation_q_tip`. Queda comprobar la etiqueta personalizada de «Otra» y la ayuda de validación en el idioma de la encuesta en la conversión y en la interfaz.

## Revisión local del 6 de diciembre de 2026

Se compararon los mismos 37 archivos de preguntas archivadas. Se convirtieron 36 y uno estaba vacío. Las cinco encuestas antes rechazadas ahora producen formularios y conservan 47 avisos sobre condiciones que usan opciones ausentes o comparan una selección múltiple como si fuera una única respuesta. Entre las 31 encuestas que ya se convertían, los avisos pasaron de 161 a 157. La pregunta Q2 de la encuesta 365484 recuperó sus dos escalas. Cinco encuestas conservan preguntas omitidas. Las 36 conversiones generaron sus campos Formly y sus diccionarios de respuestas. La [sección de revisión](REPORTE.html#revision-local) identifica las causas y la [descarga de resultados](revision-local.json) incluye cada encuesta comprobada.

En la prueba con el LSS y las imágenes del ZIP de «Fotos (Seguimiento 1076)», Form Builder mostró 42 referencias con las imágenes incorporadas en el JSON de SurveyStructure. Los 29 enlaces del C3 y sus avisos se conservan abajo para comprobarlos desde otra computadora.
