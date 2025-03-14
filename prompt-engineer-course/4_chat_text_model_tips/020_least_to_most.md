**Resumen general:**

El video explica la técnica de "Least to Most" (De Menos a Más), que es similar a "Chain of Thought" pero se enfoca en construir una solución paso a paso, de forma lineal, comenzando con la menor cantidad de información posible y expandiéndola gradualmente. Se presentan dos ejemplos: 1) crear un esquema de artículo y luego expandir cada punto del esquema, y 2) crear una lista de personajes de Disney y luego generar una biografía para cada personaje.

**Conceptos clave:**

*   **Least to Most (De Menos a Más):** Una técnica de prompting que consiste en comenzar con una tarea simple o una pequeña cantidad de información, y luego expandir gradualmente la solución o la información en pasos sucesivos.
*   **Chain of Thought (Cadena de Pensamiento):** Una técnica donde se le pide al modelo que muestre su razonamiento.
*   **Esquema de artículo (Article Outline):** Una lista estructurada de los puntos principales que se cubrirán en un artículo.
* **Prompt Engineering:** El arte de diseñar prompts.
* **LLM:** Modelo de lenguaje extenso.

**Ejemplos prácticos:**

1.  **Creación de un esquema de artículo y expansión:**
    *   **Paso 1 (Least):** Se le pide al modelo que cree un esquema de artículo.
    *   **Paso 2 (Most):** Se le pide al modelo que expanda cada punto del esquema, generando más detalles o contenido para cada uno.

2.  **Creación de una lista de personajes de Disney y generación de biografías:**
    *   **Paso 1 (Least):** Se le pide al modelo que cree una lista de personajes de Disney.
    *   **Paso 2 (Most):** Se le pide al modelo que genere una biografía para cada personaje de la lista.

**Consejos y buenas prácticas:**

*   **Utiliza "Least to Most" para tareas complejas que se pueden dividir en pasos más pequeños:** Esta técnica puede ayudar a simplificar el proceso y mejorar la calidad de los resultados.
*   **Comienza con la menor cantidad de información posible:** Esto ayuda a guiar al modelo y evitar que se desvíe o genere información irrelevante.
*   **Expande gradualmente la información en cada paso:** En cada paso sucesivo, proporciona al modelo más contexto o información para que pueda construir sobre lo anterior.
*   **Piensa en términos de "perforar hacia abajo" y "expandir hacia afuera":** "Perforar hacia abajo" se refiere a obtener detalles más específicos, mientras que "expandir hacia afuera" se refiere a generar más contenido o información relacionada.
* **Diferencia con Chain of Thought:**
    *   **Chain of Thought:** Se enfoca en el *razonamiento* del modelo. Se le pide que *explique* sus pasos para llegar a una solución. Los pasos están *interconectados* lógicamente.
    *   **Least to Most:** Se enfoca en la *estructura* de la tarea y la *cantidad de información* que se maneja en cada paso. Los pasos son *lineales* y *acumulativos*, pero no necesariamente *interconectados* lógicamente en el sentido de que uno dependa del razonamiento del anterior.

**Dudas o preguntas:**

*   **¿Cómo se puede adaptar "Least to Most" para otras tareas, además de la generación de texto?** *Investigación:* Se podría utilizar para la resolución de problemas, la planificación de tareas, la generación de código, o cualquier tarea que se pueda dividir en pasos incrementales.
*   **¿Cómo se puede combinar "Least to Most" con otras técnicas de prompting, como el "Few-Shot Learning"?** *Investigación:* Se podrían proporcionar ejemplos de cómo realizar cada paso de la tarea, desde el "menos" al "más".
*   **¿Cuáles son las limitaciones de "Least to Most"?** *Investigación:* Puede no ser adecuado para tareas que requieren un razonamiento complejo o una comprensión profunda del contexto desde el principio.
* **¿Podría dar más ejemplos?**
    *   **Planificación de un viaje:**
        1.  **Least:** "Haz una lista de posibles destinos para unas vacaciones de verano."
        2.  **Most (paso 1):** "Para cada destino, enumera las posibles actividades y atracciones."
        3.  **Most (paso 2):** "Para cada actividad, estima el costo y el tiempo requerido."
        4.  **Most (paso 3):** "Crea un itinerario de viaje detallado basado en la información anterior."

    *   **Escritura de un correo electrónico:**
        1.  **Least:** "Escribe el asunto del correo electrónico."
        2.  **Most (paso 1):** "Escribe una lista de los puntos principales que quieres cubrir en el correo."
        3.  **Most (paso 2):** "Expande cada punto en un párrafo."
        4.  **Most (paso 3):** "Agrega un saludo y una despedida."

    *   **Desarrollo de una idea de negocio:**
        1. **Least:** "Genera una idea de negocio."
        2. **Most (paso 1):** "Describe el problema que soluciona la idea."
        3. **Most (paso 2):** "Describe el publico objetivo."
        4. **Most (paso 3):** "Describe la propuesta de valor."
        5. **Most (paso 4):** "Describe un modelo de negocio."
