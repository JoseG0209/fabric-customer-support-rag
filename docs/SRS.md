# SRS — Fabric Customer Support RAG

Versión: 0.1 — requisitos iniciales.
Estado: propuesta para implementación; funcionalidad pendiente de validar.

## 1. Problema y objetivo

Escenario ficticio: una tienda dispone de artículos de soporte y necesita facilitar la búsqueda de respuestas, incluso cuando la consulta utiliza palabras diferentes a las del documento.

Objetivo: construir una demostración que responda preguntas en español utilizando los artículos disponibles e identifique sus fuentes. No se ha medido un ahorro de tiempo de atención.

Usuario principal: personal de soporte.

## 2. Datos de entrada

Archivo sintético: `data/knowledge_base.csv`.

Cada fila representa un artículo con cuatro campos obligatorios: `doc_id`, `category`, `question` y `answer`.

El perfilado del archivo original confirmó 30 filas: 24 artículos completos y únicos, 3 copias duplicadas adicionales y 3 filas incompletas. No se encontraron identificadores con contenidos distintos entre los registros completos.

## 3. Alcance

Incluye exploración y limpieza de datos con Power Query en Dataflow Gen2, preparación de artículos para búsqueda semántica, consultas y respuestas en notebooks, fuentes, versionamiento y pruebas.

Excluye interfaz web, autenticación de usuarios finales, pedidos reales, ejecución de devoluciones, cambios de cuentas, Power BI, Docker, n8n, API propia, despliegue continuo y operación productiva.

## 4. Requerimientos funcionales

| ID | Requerimiento | Criterio de aceptación |
|---|---|---|
| RF-01 | Conservar e ingestar los datos originales | El CSV permanece intacto y la tabla original contiene 30 filas. |
| RF-02 | Explorar y limpiar con Power Query | Se comprueban los problemas detectados y el conjunto limpio contiene 24 artículos completos con identificadores únicos. |
| RF-03 | Preparar los artículos para búsqueda semántica | Cada artículo limpio tiene un embedding finito y no nulo; todos usan el mismo modelo y dimensión que las consultas. Los valores concretos se definirán en el SAD. |
| RF-04 | Recuperar información por significado | «Olvidé mi clave, ¿cómo entro?» recupera KB-001 entre hasta tres artículos ordenados por similitud, sujetos a un umbral documentado. |
| RF-05 | Generar respuestas en español con fuentes | Para «¿Cuántos días tengo para devolver un producto?», una llamada real al modelo responde 15 días después de recibirlo y cita KB-003. Las fuentes citadas pertenecen a los artículos recuperados. |
| RF-06 | Manejar información insuficiente | Ante una consulta de prueba sin cobertura, como «¿Cuál es la política de garantía para compras en Marte?», indica que no dispone de información suficiente para responder. Se revisa también la pertinencia de los artículos recuperados. |
| RF-07 | Permitir reejecución | Dos ejecuciones exitosas con el mismo CSV conservan 30 registros originales y 24 artículos limpios y vectorizados, sin acumular duplicados. |
| RF-08 | Versionar y verificar | Los archivos incorporados al proyecto se versionan en GitHub. Las pruebas locales de datos y recuperación se ejecutan en CI sin credenciales; las llamadas reales y transformaciones se validan en Fabric. La integración nativa con Git se completa si el entorno lo permite y cualquier bloqueo se documenta. |

## 5. Reglas de calidad

- Quitar espacios al inicio y al final de los campos; normalizar categorías a minúsculas.
- Considerar vacío un campo que solo contiene espacios.
- Excluir del conjunto limpio las filas con algún campo obligatorio vacío; conservarlas en el original y registrar el motivo.
- Conservar una sola copia de los duplicados exactos después de normalizar.
- Si un identificador presenta contenidos distintos tras normalizar, detener el procesamiento para revisarlo.
- No inventar identificadores ni respuestas para completar registros.

## 6. Condiciones y restricciones

- Utilizar únicamente información sintética y fundamentar las respuestas en los artículos recuperados.
- No guardar claves ni tokens en código, salidas o repositorio.
- Objetivo de costo: $0, condicionado a capacidad disponible y cuotas; verificar antes de ejecutar servicios.
- La búsqueda semántica y las instrucciones al modelo no garantizan respuestas correctas: comprobar manualmente contenido y fuentes en la demostración.
- La sesión de 60 minutos es una estimación inicial, no un criterio de aceptación.

## 7. Definición de terminado

Evidencia de conteos y limpieza, embeddings reales, consulta conocida con respuesta y fuente, consulta sin cobertura, reejecución sin duplicados, resultados de pruebas y documentación de requisitos cumplidos o bloqueados. No declarar un RAG completo si solo se ejecutó la búsqueda y no la generación real.
