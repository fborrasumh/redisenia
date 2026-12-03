# RediseñIA

De la guía docente a la ficha de rediseño con IA de tu asignatura. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/redisenia/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24760325.svg)](https://doi.org/10.5281/zenodo.24760325)

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

RediseñIA es la app de entrada del programa **MedicinIA** (Facultad de Medicina, UMH). La usa el profesor o profesora **responsable de cada asignatura** para convertir su guía docente en la *ficha de rediseño con IA* a partir de la cual se construye la app de la asignatura.

1. **Guía.** Se sube la guía docente (Word, PDF o texto) o se pega su texto.
2. **Extracción.** La IA extrae código, nombre, titulación, resultados de aprendizaje, temario, evaluación y actividades. El código comprueba cada dato con una cita literal de la guía, detecta identificadores repetidos, pesos que no suman 100 % y pesos que no aparecen en la guía.
3. **Patrones.** El catálogo de MedicinIA tiene seis tipos de actividad con IA (paciente simulado con voz, tutor de pistas, laboratorio o simulador determinista, diagnóstico por imagen, feedback con rúbrica, repetición espaciada). La IA recomienda los que mejor encajan con la guía, con una cita que lo justifica, y **el responsable elige todos los que quiera**. El código no tiene en cuenta los tipos que la IA invente fuera del catálogo ni los resultados de aprendizaje que no existen, y marca las justificaciones sin cita comprobada.
4. **Entrevista.** La IA pregunta solo lo que la guía no dice, en cinco bloques: puntos críticos, práctica que la clase no puede dar, patrones, encaje en la evaluación y material propio. Si falta un bloque, el código añade una pregunta de reserva. Contesta el responsable de la asignatura (con opciones, texto libre, dictado por voz o «No lo sé todavía»).
5. **Ficha.** La IA redacta la ficha con la guía, las respuestas y los patrones elegidos (si no concreta la actividad de alguno, el código lo añade para que el responsable la escriba); cada punto lleva una cita que el código comprueba en la guía o en las respuestas, y se avisan las cifras nuevas. El responsable acepta, cambia o descarta cada punto. Se avisa cuando un patrón necesita clave de IA, porque en MedicinIA la parte evaluable debe funcionar sin clave.
6. **Entrega.** Firma del responsable (nombre, correo y ORCID con dígito de control comprobado), ficha en Word, especificación en Markdown para construir la app con forja-app-builder, ficha en JSON, ZIP con todo y **envío en un clic** al programa (correo @umh.es; la ficha, la guía y la especificación llegan a la hoja de control de la coordinación). El correo con el ZIP queda como alternativa. El responsable confirma que acepta figurar como coautor de su app y su publicación con licencia MIT.

El botón «Ver un ejemplo» recorre todo el proceso con una asignatura ficticia, sin clave de IA, en los tres idiomas.

## Cómo se usa la IA

Con la propia clave de OpenAI, Google Gemini o Anthropic Claude. La clave se guarda solo en el navegador. No hace falta servidor.

## Privacidad

La guía, las respuestas, la ficha y la clave se guardan solo en el navegador (IndexedDB y localStorage). Al usar la IA salen hacia el proveedor elegido el texto de la guía (hasta 40 000 caracteres) y las respuestas, con correos, DNI/NIE y teléfonos enmascarados; antes del primer envío de cada sesión se muestra una muestra de lo que sale y se pide confirmación. El dictado por voz usa el reconocimiento de voz del navegador: en Chrome y Edge el audio lo procesa el servicio de voz del navegador, no esta app. Una ficha completa son tres llamadas a la IA, que paga cada persona con su clave.

## Límites

- La IA puede extraer mal o proponer patrones poco adecuados; el código solo comprueba que las citas existen, no que la interpretación sea correcta. El responsable revisa y decide cada punto.
- La ficha es una propuesta de rediseño, no un informe de calidad ni una modificación oficial de la guía docente.
- Los PDF escaneados sin texto no se leen: hay que pegar el texto.
- El envío en un clic va a un servicio de Google Apps Script de la coordinación del programa, que guarda la ficha en su Google Drive. Envía el nombre, el correo y el ORCID del responsable, la guía docente, las respuestas y la ficha; no envía la clave de IA.
- Probada con IA simulada (incluidas citas inventadas, patrones fuera de catálogo, pesos erróneos y errores de saldo); no se ha probado todavía con una clave real ni con guías docentes reales de la UMH.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche).


ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

## Cómo citar

Borrás Rocher, F. (2026). *RediseñIA* (v1.0.0) [Software]. DOI: [10.5281/zenodo.24760325](https://doi.org/10.5281/zenodo.24760325)

## Licencia

MIT. Véase [LICENSE](LICENSE).
