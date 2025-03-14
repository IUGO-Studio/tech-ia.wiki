**Resumen general:**

El video demuestra cómo controlar la longitud de la respuesta generada por un modelo de lenguaje (LLM) especificando la longitud deseada en el prompt. Se muestran dos ejemplos: uno donde se solicitan "dos o tres oraciones" y otro donde se solicitan "tres párrafos largos". Se observa cómo el modelo ajusta la longitud de la respuesta en función de la instrucción proporcionada.

**Conceptos clave:**

*   **Longitud de salida deseada (Desired Output Length):** Una especificación en el prompt que indica la longitud aproximada o el formato de la respuesta que se espera del modelo de lenguaje.
*   **Oración (Sentence):** Una unidad gramatical que expresa una idea completa.
*   **Párrafo (Paragraph):** Un conjunto de oraciones relacionadas que desarrollan un tema o idea particular.
* **Prompt Engineering:** El arte de diseñar prompts.
* **LLM:** Modelo de lenguaje extenso.

**Ejemplos prácticos:**

1.  **Solicitud de dos o tres oraciones:**
    *   **Prompt:** "Generate two to three sentences about why learning prompt engineering is important."
    *   **Respuesta:** El modelo genera tres oraciones sobre la importancia de la ingeniería de prompts.

2.  **Solicitud de tres párrafos largos:**
    *   **Prompt:** "Generate three large paragraphs about why learning prompt engineering is important."
    *   **Respuesta:** El modelo genera tres párrafos largos sobre el mismo tema.

**Consejos y buenas prácticas:**

*   **Especifica la longitud deseada en el prompt:** Utiliza frases como "two to three sentences", "three large paragraphs", "a short summary", "a detailed explanation", etc., para indicar al modelo la longitud aproximada de la respuesta que esperas.
*   **Sé lo más específico posible:** Cuanto más precisa sea tu instrucción sobre la longitud, mejor será el resultado.
*   **Considera el formato:** Además de la longitud, puedes especificar el formato de la respuesta (ej: "a bulleted list", "a numbered list", "a table").
*   **Ajusta el prompt si es necesario:** Si la respuesta no tiene la longitud deseada, modifica el prompt para ser más específico o para proporcionar más contexto.
*   **Ten en cuenta las limitaciones del modelo:** Los modelos de lenguaje no siempre pueden generar respuestas con la longitud exacta solicitada, especialmente si la longitud es muy corta o muy larga.
* **"Aproximado":** Es importante recordar que la especificación de longitud es *aproximada*. El LLM intentará *acercarse* a la longitud solicitada, pero no hay garantía de que sea *exacta*. Los LLMs no *cuentan* palabras o caracteres de forma precisa como lo haría un procesador de texto. Se basan en *estimaciones* basadas en tokens.
* **Tipos de especificaciones:**
    *   **Rangos:** "dos o tres oraciones", "entre 200 y 300 palabras".
    *   **Unidades:** "oraciones", "párrafos", "palabras", "caracteres" (aunque esto último es menos preciso).
    *   **Descripciones cualitativas:** "corto", "largo", "breve", "detallado", "resumido".
    *   **Ejemplos:** Se le puede dar un ejemplo al modelo, del largo aproximado que se busca.

**Dudas o preguntas:**

*   **¿Cómo se puede especificar una longitud de respuesta exacta en lugar de una longitud aproximada?** *Investigación:* No es posible garantizar una longitud exacta con los modelos de lenguaje actuales. Sin embargo, se pueden utilizar técnicas como el "truncamiento" (cortar la respuesta si es demasiado larga) o la "generación iterativa" (volver a generar la respuesta si es demasiado corta) para acercarse a la longitud deseada.
*   **¿Cómo se puede combinar la especificación de longitud con otras técnicas de prompting, como el "Few-Shot Learning" o el "Chain of Thought"?**  *Investigación:* Se pueden incluir ejemplos de salida con la longitud deseada en un prompt de "Few-Shot Learning", o se puede pedir al modelo que razone sobre la longitud adecuada antes de generar la respuesta en un prompt de "Chain of Thought".
*   **¿Cómo afecta la temperatura del modelo a la longitud de la respuesta?** *Investigación:* Una temperatura más alta puede hacer que el modelo genere respuestas más largas y variadas, mientras que una temperatura más baja puede hacer que el modelo genere respuestas más cortas y conservadoras.
