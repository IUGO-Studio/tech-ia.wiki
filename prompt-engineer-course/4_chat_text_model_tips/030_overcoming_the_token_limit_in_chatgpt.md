**Resumen general:**

El video explica cómo superar la limitación de la longitud de contexto de ChatGPT (la cantidad máxima de texto que puede procesar en una sola interacción) utilizando una técnica llamada "chunking" (fragmentación). Se muestra un ejemplo donde se le pide a ChatGPT que genere un esquema de artículo con 20 subtítulos sobre la crisis financiera de 2008 y luego se intenta que escriba el artículo completo basado en ese esquema. Debido a la limitación de longitud de contexto, el modelo no puede generar el artículo completo en una sola respuesta. La solución propuesta es dividir la tarea en fragmentos más pequeños ("chunks"), pidiéndole al modelo que genere secciones detalladas para cada parte del esquema, en lugar de todo el artículo a la vez.

**Conceptos clave:**

*   **Longitud de contexto (Context Length):** La cantidad máxima de texto (medida en tokens) que un modelo de lenguaje puede procesar en una sola interacción.
*   **Chunking (Fragmentación):** La técnica de dividir un texto largo o una tarea compleja en partes más pequeñas y manejables.
*   **Esquema de artículo (Article Outline):** Una lista estructurada de los puntos principales y subpuntos que se cubrirán en un artículo.
* **Prompt Engineering:** El arte de diseñar prompts.
* **LLM:** Modelo de lenguaje extenso.

**Ejemplos prácticos:**

1.  **Intento fallido de generar el artículo completo:**
    *   **Prompt:** "Create an article outline with 20 subheadings about the 2008 financial crash." (Luego) "Write an entire article based on the above subheadings."
    *   **Respuesta:** El modelo genera el esquema, pero al intentar generar el artículo completo, se queda sin tokens y la respuesta queda incompleta.

2.  **Generación de secciones detalladas utilizando "chunking":**
    *   **Prompt:** "Create an article outline with 20 subheadings about the 2008 financial crash." (Luego) "Write an extremely detailed and incredibly long section for all of the below subheadings." (Se proporciona una sección del esquema).
    *   **Respuesta:** El modelo genera una sección detallada para la parte del esquema proporcionada.
    *   Se repite el proceso para cada sección del esquema.

**Consejos y buenas prácticas:**

*   **Utiliza "chunking" para tareas que exceden la longitud de contexto del modelo:** Divide las tareas grandes en partes más pequeñas que el modelo pueda manejar.
*   **Sé específico en tus instrucciones:** Utiliza frases como "extremely detailed" e "incredibly long section" para animar al modelo a generar respuestas más extensas (dentro del límite de cada fragmento).
*   **Itera el proceso:** Genera una sección a la vez, en lugar de intentar generar todo el contenido en una sola respuesta.
*   **Adapta el tamaño de los fragmentos:** El tamaño de cada "chunk" dependerá de la longitud de contexto del modelo y de la complejidad de la tarea.
* **"Extremely detailed and incredibly long section":** Se enfatizan estas expresiones, para obtener la mayor cantidad posible de texto dentro de un chunk.

**Dudas o preguntas:**

*   **¿Cómo se puede determinar el tamaño óptimo de los fragmentos ("chunks") para una tarea determinada?** *Investigación:* Depende de la longitud de contexto del modelo y de la complejidad de la tarea. Se puede experimentar con diferentes tamaños de fragmentos para encontrar el equilibrio adecuado entre la eficiencia y la calidad de la respuesta.
*   **¿Cómo se puede combinar el "chunking" con otras técnicas de prompting, como el "Chain of Thought" o el "Few-Shot Learning"?** *Investigación:* Se puede utilizar "Chain of Thought" para guiar al modelo en la generación de cada fragmento, o se pueden proporcionar ejemplos de fragmentos y sus correspondientes respuestas ("Few-Shot Learning").
*   **¿Cómo se puede asegurar la coherencia entre los diferentes fragmentos generados?** *Investigación:* Se puede proporcionar al modelo información contextual de los fragmentos anteriores al generar cada nuevo fragmento, o se puede implementar una etapa de revisión y edición para asegurar la coherencia general.
* **¿"Chunking" es lo mismo que *Progressive Summarization*?** No, aunque ambas técnicas involucran *dividir* algo en partes, son conceptualmente *diferentes* y se usan para *propósitos distintos*:
    *   ***Chunking:***
        *   **Objetivo:** *Superar limitaciones técnicas* (la longitud de contexto del LLM).
        *   **Proceso:** Dividir una entrada *larga* en partes *más pequeñas* para que el LLM pueda procesarlas *individualmente*.
        *   **Resultado:** Se *combinan* las salidas de cada "chunk" para obtener el resultado final.
    *   ***Progressive Summarization:***
        *   **Objetivo:** *Reducir la complejidad* y *extraer la información esencial* de un texto largo.
        *   **Proceso:** Generar *resúmenes* de forma *iterativa*, donde cada resumen se basa en el resumen anterior.
        *   **Resultado:** Una *jerarquía* de resúmenes, desde los más detallados hasta los más generales.
