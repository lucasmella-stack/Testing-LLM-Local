# Testing LLM Local

Un espacio para compartir pruebas reproducibles de modelos de lenguaje que corren en nuestros equipos. Queremos saber qué modelo sirve para qué tarea, con qué hardware y con qué compromisos de calidad y velocidad.

## Cómo aportar

1. Probá un modelo con un caso que otros puedan repetir.
2. Copiá la ficha de abajo y abrí un [issue nuevo](https://github.com/javiergz28/Testing-LLM-Local/issues/new). Si preferís agregar un archivo al repo, podés mandar un pull request.
3. Para comparar modelos, mantené el mismo prompt, contexto y criterio de evaluación. Si cambiaste hardware, parámetros o herramienta, anotá qué cambió.

## Ficha de prueba

- **Modelo y versión:** nombre exacto, tamaño y enlace a los pesos.
- **Cuantización y herramienta:** por ejemplo, Q4_K_M con Ollama o llama.cpp; incluí la versión.
- **Equipo:** CPU, GPU, RAM, VRAM y sistema operativo, según corresponda.
- **Caso:** tarea, prompt y datos de ejemplo no sensibles.
- **Configuración:** longitud de contexto, temperatura y demás parámetros relevantes.
- **Resultado:** qué resolvió bien y dónde falló. Incluí un ejemplo corto.
- **Rendimiento:** tiempo al primer token, tokens/s y memoria pico, si los mediste.
- **Fecha y notas para repetir la prueba:**

No subas claves, conversaciones privadas, datos personales ni pesos de modelos. Enlazá a la fuente en vez de adjuntarlos.
