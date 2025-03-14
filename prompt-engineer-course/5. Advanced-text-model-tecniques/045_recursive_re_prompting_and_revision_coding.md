**Resumen general:**

El video explica la técnica de "recursive reprompting and revision" (re-pregunta y revisión recursivas), basada en un *paper* que introduce un sistema para generar historias largas y coherentes con GPT-3. La idea central es dividir el proceso de generación en múltiples etapas: planificación (premisa, ambientación, personajes, trama), borrador (generación de cada punto de la trama) y revisión (detección y corrección de inconsistencias). Se enfatiza que no es necesario hacer todo en un solo prompt, sino que se pueden realizar múltiples llamadas al modelo de lenguaje (LLM), pasando información relevante entre cada llamada.

**Conceptos clave:**

*   **Recursive Reprompting and Revision:** Una técnica para generar contenido largo y coherente dividiendo el proceso en múltiples etapas y utilizando múltiples prompts.
*   **Planificación (Planning):** Generar los elementos básicos de la historia (premisa, ambientación, personajes, trama) de forma recursiva, donde cada elemento se basa en los anteriores.
*   **Borrador (Drafting):** Generar el texto de cada punto de la trama, proporcionando al LLM el contexto relevante (resumen de la historia hasta el momento, eventos inmediatamente anteriores y posteriores).
*   **Revisión (Revision):** Detectar y corregir inconsistencias lógicas en la historia generada, volviendo a preguntar al LLM.
*   **GPT-3 / GPT-4 / 3.5:** Los modelos de lenguaje de OpenAI utilizados en el ejemplo.
*   **Héroe del viaje (Hero's Journey):** Un patrón narrativo común en muchas historias, donde un héroe se embarca en una aventura, enfrenta desafíos y regresa transformado.
* **Prompt Engineering:** El arte de crear prompts.
* **LLM:** Modelo de lenguaje extenso.

**Ejemplos prácticos:**

1.  **Planificación:**
    *   **Premisa:** "Un nuevo graduado en derecho regresa a casa para comenzar una carrera, pero lucha contra el sistema de justicia roto".
    *   **Ambientación:** Se genera la ambientación basada en la premisa (ej: "una ciudad rural en Kentucky llamada Cedar Ridge").
    *   **Personajes:** Se generan los personajes basados en la premisa y la ambientación (ej: "Harper Davis, una decidida joven de 25 años").
    *   **Trama:** Se genera una lista de puntos de la trama basados en la premisa, la ambientación y los personajes (ej: "Harper regresa a su ciudad natal y se da cuenta de que las cosas han cambiado").

2.  **Borrador:**
    *   Se itera sobre cada punto de la trama.
    *   Para cada punto, se proporciona al LLM:
        *   Resumen de la historia hasta el momento.
        *   Eventos inmediatamente anteriores al punto actual.
        *   Eventos inmediatamente posteriores al punto actual.
        *   Contexto relevante (personajes, ambientación).
    *   El LLM genera el texto para ese punto de la trama.

3.  **Revisión:**
    *   Se extraen los "hechos" de cada sección de la historia.
    *   Se comparan los hechos de diferentes secciones para detectar inconsistencias.
    *   Si se encuentran inconsistencias, se pide al LLM que edite la historia para corregirlas.

**Consejos y buenas prácticas:**

*   **Divide el problema en partes más pequeñas:** No intentes generar todo el contenido en un solo prompt. Divide el proceso en etapas lógicas y utiliza múltiples prompts.
*   **Pasa información relevante entre prompts:** Asegúrate de que el LLM tenga el contexto necesario en cada etapa, proporcionándole información generada previamente.
*   **Utiliza la recursividad:** Genera elementos de forma recursiva, donde cada elemento se basa en los anteriores (ej: la ambientación se basa en la premisa, los personajes se basan en la premisa y la ambientación).
*   **Revisa y corrige:** No asumas que el LLM generará contenido perfecto a la primera. Implementa un mecanismo de revisión para detectar y corregir errores e inconsistencias.
*   **Experimenta:** Prueba diferentes enfoques y parámetros para encontrar lo que funciona mejor para tu caso de uso específico.
* **El re-prompting no es exclusivo de la generación de historias:** Se puede adaptar para cualquier tarea que requiera generar contenido largo y coherente.
* **El paper original se enfocaba en historias, sin embargo esta técnica se puede generalizar**
* **La revisión no necesita de un sistema complejo:** En el *paper* original se propone un complejo sistema, sin embargo, el video simplifica el proceso de revision.

**Dudas o preguntas:**

*   **¿Cómo se puede adaptar esta técnica para generar otros tipos de contenido, además de historias?** *Investigación:* Se puede adaptar para generar artículos, informes, guiones, código, o cualquier otro tipo de contenido que se beneficie de una estructura y coherencia.
*   **¿Qué otras técnicas de revisión se pueden utilizar, además de la detección de inconsistencias basada en hechos?** *Investigación:* Se pueden utilizar técnicas como la verificación de estilo, la evaluación de la calidad del lenguaje, o la comparación con un conjunto de datos de referencia.
*   **¿Cómo se puede escalar esta técnica para generar contenido muy largo, como novelas completas?** *Investigación:* Se pueden utilizar técnicas como la generación jerárquica (dividir la historia en capítulos, secciones, etc.) o la memoria a largo plazo (utilizando una base de datos vectorial para almacenar información relevante).
* **¿Se puede aplicar *Chain of Thought* a esta técnica?**
    *Investigación:* Sí, se puede (y se *debería*) aplicar *Chain of Thought* (CoT) en varias etapas del proceso de *recursive reprompting and revision*:

    *   **Planificación:** Al generar cada elemento (ambientación, personajes, trama), se puede pedir al LLM que explique su razonamiento. Por ejemplo: "Genera la ambientación para esta historia. Explica por qué elegiste esa ambientación".
    *   **Borrador:** Al generar cada punto de la trama, se puede pedir al LLM que explique cómo ese punto se relaciona con los anteriores y con el contexto general. Por ejemplo: "Escribe el siguiente punto de la trama. Explica cómo se conecta con lo que ya ha sucedido y con los personajes".
    *   **Revisión:** Al detectar inconsistencias, se puede pedir al LLM que explique por qué son inconsistencias y cómo corregirlas. Por ejemplo: "Detecta inconsistencias en este texto. Explica por qué son inconsistencias y sugiere cómo reescribir el texto para corregirlas".
*   **¿Cómo se decide si una inconsistencia es tal?** *Investigación:* La detección de inconsistencias se basa en la *comparación de hechos* extraídos de diferentes partes del texto. El proceso, tal como se describe en el video, implica:

    1.  **Extracción de hechos:** Para cada sección del texto, se le pide al LLM que enumere los hechos que se pueden inferir de esa sección.
    2.  **Comparación de hechos:** Se comparan los hechos de una sección con los hechos de secciones anteriores.
    3.  **Identificación de inconsistencias:** Si un hecho de una sección contradice un hecho de una sección anterior, se considera una inconsistencia.
    4.  **Corrección:** Si se detecta una inconsistencia, se le pide al LLM que reescriba la sección para resolverla.
