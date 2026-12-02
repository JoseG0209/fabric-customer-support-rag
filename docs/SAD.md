# SAD — Fabric Customer Support RAG

Versión: 0.1 — arquitectura inicial.
Estado: diseño pendiente de ejecución y validación.
Documento relacionado: `docs/SRS.md`.

## 1. Vista general

El proyecto tendrá un workspace de Microsoft Fabric, un Lakehouse, un Dataflow Gen2 y dos notebooks. GitHub guardará código y documentación; GitHub Actions verificará lógica local sin llamar a Gemini.

La preparación y las consultas se ejecutarán manualmente durante esta demostración. No habrá despliegue continuo ni ejecución programada.

## 2. Componentes

| Elemento | Nombre propuesto | Responsabilidad |
|---|---|---|
| Workspace | `ws-support-rag-dev` | Agrupar los elementos del proyecto. |
| Lakehouse | `lh_support_rag` | Conservar el CSV, el helper Python y las tablas Delta. |
| Dataflow Gen2 | `df_prepare_knowledge` | Explorar el CSV con Power Query, validar, normalizar y quitar duplicados. Escribir Bronze y Silver. |
| Notebook 01 | `01_Generate_Embeddings` | Leer y validar Silver, llamar al modelo de embeddings y escribir Gold. |
| Notebook 02 | `02_RAG_Engine` | Vectorizar la consulta, recuperar artículos y solicitar una respuesta con fuentes. |
| Helper Python | `src/rag_core.py` | Compartir funciones de similitud, recuperación y construcción del prompt entre notebooks y pruebas. |
| Repositorio | `fabric-customer-support-rag` | Versionar los archivos que vayamos construyendo. |

## 3. Almacenamiento y preparación

Se conservará `data/knowledge_base.csv` en el proyecto y se cargará una copia en Files del Lakehouse. El Dataflow leerá esa copia mediante una conexión compatible, que comprobaremos al configurar el entorno.

En Power Query se crearán dos salidas basadas en el mismo origen:

- `bronze_knowledge`: 30 filas originales, con las cuatro columnas de texto, sin aplicar limpieza.
- `silver_knowledge`: 24 artículos tras quitar espacios, normalizar categorías, excluir campos vacíos y eliminar duplicados exactos.

La consulta de Silver partirá del origen compartido; no dependerá de que la escritura de Bronze termine primero. Si un ID conserva contenidos distintos después de normalizar, se deberá producir un error antes de publicar Silver. Registraremos los conteos y motivos de exclusión.

Las tablas se cargarán mediante reemplazo, no anexado, para evitar acumulación de filas en este lote pequeño. La configuración concreta de destinos se verificará en Fabric. Las dos escrituras no se consideran una transacción conjunta; si falla alguna, se corregirá y se repetirá antes de avanzar.

Los nombres lógicos se adaptarán al esquema del Lakehouse si lo requiere, por ejemplo `dbo.silver_knowledge`.

## 4. Embeddings y Gold

Notebook 01 combinará pregunta y respuesta de cada artículo para generar su embedding real con la API de Gemini y el SDK `google-genai`.

`gold_knowledge` conservará las cuatro columnas originales y añadirá `embedding` y `embedding_model`. Se usará una dimensión objetivo de 768, sujeta a comprobar que el modelo disponible la admite. Antes de ejecutar se confirmarán modelo, dimensión, cuota y acceso sin costo; todavía no están verificados.

Todos los artículos y consultas usarán el mismo modelo y dimensión, con los tipos de tarea adecuados para recuperación cuando estén disponibles. Un cambio de modelo o dimensión obliga a regenerar Gold completo.

Antes de reemplazar Gold se validarán 24 IDs únicos y vectores finitos, no nulos y de longitud uniforme. La escritura será de reemplazo. Si falla la preparación, no se utilizará una Gold anterior como si perteneciera a la ejecución actual.

## 5. Consulta RAG

Notebook 02 ejecutará este proceso:

1. Recibir una pregunta en español.
2. Generar su embedding con la configuración compatible con Gold.
3. Compararlo con los 24 artículos mediante similitud coseno en Python.
4. Recuperar hasta tres artículos por encima de un umbral inicial de 0.55.
5. Si no hay artículos admitidos, informar que falta información sin llamar al modelo generativo.
6. Si hay contexto, enviarlo junto con la pregunta a un modelo Gemini Flash disponible y pedir una respuesta en español con IDs de fuentes.
7. Comprobar que los IDs citados pertenecen al contexto y revisar manualmente que el contenido responde a la pregunta y respeta las fuentes.

El umbral es una hipótesis que se calibrará con consultas conocidas y sin cobertura. Una similitud alta no garantiza pertinencia ni equivale a confianza. El modelo debe poder indicar información insuficiente incluso cuando reciba artículos.

Con 24 documentos la búsqueda exacta en memoria es suficiente. No se añadirá una base vectorial externa. Esta solución recupera información; no entrena el modelo.

## 6. Seguridad, código y validación

- La credencial Gemini se proporcionará mediante un mecanismo seguro disponible en el entorno; nunca se escribirá en celdas, salidas, archivos versionados o chat.
- La capacidad de Fabric y el acceso gratuito a la API son requisitos por confirmar antes de ejecutar. No se activará infraestructura de pago para esta demo.
- `data/`, `docs/`, `notebooks/`, `src/` y `tests/` contendrán los archivos que construyamos progresivamente. `.github/workflows/` alojará el CI cuando lo preparemos.
- `fabric/` se reservará para definiciones generadas por la integración nativa. Comprobaremos su disponibilidad y compatibilidad con los elementos usados; cualquier bloqueo quedará documentado. No fabricaremos esos artefactos manualmente.
- GitHub versionará código, configuración no sensible y el CSV sintético. Las tablas físicas del Lakehouse no viajan por Git.
- La misma versión de `rag_core.py` usada en pruebas se copiará a Files para utilizarla en el notebook.
- CI validará el dataset y funciones Python sin secretos. Los notebooks, transformaciones y llamadas reales se comprobarán en Fabric.

## 7. Orden de implementación

Documentación inicial → repositorio y archivos base → workspace y Lakehouse → Dataflow y validación Bronze/Silver → embeddings y Gold → consultas RAG → pruebas y CI → evidencias finales.

Cualquier requisito no completado se registrará como pendiente o bloqueado; este documento describe una propuesta y no demuestra ejecución.
