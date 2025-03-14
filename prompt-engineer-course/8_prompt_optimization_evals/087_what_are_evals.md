**Resumen general:**

El video explica el concepto de "evals" (abreviatura de "evaluation metrics", métricas de evaluación), que son métodos para medir la alineación entre las respuestas de un modelo de lenguaje (LLM) y los objetivos de negocio. Se describen tres tipos principales de "evals": programáticos, sintéticos y humanos. Se discuten las ventajas y desventajas de cada tipo, y se proporcionan ejemplos prácticos de cómo se pueden implementar.  Se enfatiza la importancia de las "evals" en cualquier proyecto de ingeniería de prompts.

**Conceptos clave:**

*   **Evals (Evaluation Metrics - Métricas de evaluación):** Métodos para medir la calidad, precisión o utilidad de las respuestas generadas por un modelo de lenguaje.
*   **Alineación (Alignment):** El grado en que las respuestas del modelo coinciden con los objetivos o requisitos deseados.
*   **Eval programático (Programmatic Eval):** Una métrica de evaluación que se puede calcular automáticamente mediante código (ej: precisión en preguntas de opción múltiple, longitud de la respuesta).
*   **Eval sintético (Synthetic Eval):** Una métrica de evaluación que utiliza otro modelo de lenguaje (ej: GPT-4) para evaluar la calidad de las respuestas.
*   **Eval humano (Human Eval):** Una métrica de evaluación que involucra a personas evaluando las respuestas del modelo.
*   **Alucinación (Hallucination):** Cuando un modelo de lenguaje genera información falsa o incorrecta.
*   **Latencia (Latency):** El tiempo que tarda en generarse una respuesta.
*   **Cherry-picking:** Seleccionar manualmente los mejores resultados de un conjunto de resultados generados por un modelo.
*   **Pairwise Comparison:** Método de evaluación sintético donde se le pide a un LLM que compare dos respuestas y decida cuál es mejor.
*   **Violation Finding:** Método sintético de evaluación que busca errores comunes en la respuesta.
* **Prompt Engineering:** El arte de diseñar prompts.
* **LLM:** Modelo de lenguaje extenso.

**Tipos de evals y sus características:**

| Tipo de Eval     | Ventajas                                                                 | Desventajas                                                                                   | Ejemplos                                                                                                |
| :--------------- | :----------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------- |
| **Programático** | Rápido, barato, objetivo                                                   | Difícil de aplicar a tareas complejas o subjetivas, limitado a respuestas con formato específico | Precisión en preguntas de opción múltiple, longitud de la respuesta, detección de palabras clave      |
| **Sintético**    | Más flexible que el programático, más barato y rápido que el humano         | Depende de la calidad del modelo evaluador, puede ser costoso y lento para tareas muy complejas    | Uso de GPT-4 para evaluar la concisión, la corrección o el estilo de una respuesta; *pairwise comparison*. |
| **Humano**       | Alta precisión (si los evaluadores son competentes), flexible              | Caro, lento, subjetivo                                                                       | Revisión manual de respuestas, calificaciones de "pulgar arriba/abajo", *cherry-picking*.               |

**Ejemplos prácticos:**

*   **Eval programático:**
    *   Medir la longitud de las respuestas (en palabras o caracteres).
    *   Calcular la precisión en preguntas de opción múltiple.
    *   Detectar alucinaciones comparando las palabras de la respuesta con las palabras de un texto de referencia.

*   **Eval sintético:**
    *   Utilizar una base de datos vectorial para medir la similitud entre la respuesta generada y un texto de referencia (estilo de un autor).
    *   Utilizar GPT-4 para comparar dos respuestas y determinar cuál es mejor (pairwise comparison).
    *   Utilizar GPT-4 para detectar violaciones de reglas predefinidas (ej: uso de lenguaje inapropiado, falta de concisión).

*   **Eval humano:**
    *   "Cherry-picking" (seleccionar manualmente las mejores respuestas).
    *   Calificaciones de "pulgar arriba/abajo".
    *   Revisión manual de respuestas.

**Consejos y buenas prácticas:**

*   **Utiliza "evals" en cada proyecto de ingeniería de prompts:** Las métricas de evaluación son esenciales para medir el progreso y asegurar la calidad de las respuestas del modelo.
*   **Elige el tipo de "eval" adecuado para tu tarea:** Considera la complejidad de la tarea, el presupuesto y el tiempo disponibles.
*   **Combina diferentes tipos de "evals":** Puedes utilizar una combinación de "evals" programáticos, sintéticos y humanos para obtener una evaluación más completa.
*   **Itera y mejora tus prompts basándote en los resultados de las "evals":** Utiliza las métricas de evaluación para identificar áreas de mejora y ajustar tus prompts en consecuencia.
* **"Greg Brockman from OpenAI says":** Se cita una frase que enfatiza la importancia de las evaluaciones.
* **Documentación de OpenAI:** Se asume implícitamente la existencia de una documentación oficial.

**Dudas o preguntas:**

*   **¿Cómo se puede crear un buen conjunto de datos de evaluación para una tarea específica?**  *Investigación:* Depende de la tarea. Puede implicar la recopilación de datos existentes, la creación manual de ejemplos, o la generación de datos sintéticos utilizando un modelo de lenguaje.
*   **¿Cómo se puede asegurar que las "evals" sintéticas sean confiables?** *Investigación:* Se puede utilizar un modelo de lenguaje de alta calidad (ej: GPT-4) como evaluador, proporcionar instrucciones claras y específicas, y realizar pruebas para verificar la consistencia y la precisión de las evaluaciones.
*   **¿Cómo se puede escalar el proceso de evaluación humana para manejar grandes cantidades de datos?** *Investigación:* Se pueden utilizar plataformas de crowdsourcing, herramientas de anotación colaborativa, o técnicas de muestreo para reducir la carga de trabajo de los evaluadores humanos.
* **¿Qué otras métricas, además de las mencionadas, se pueden usar?**
    Además de las métricas mencionadas en el video (precisión, longitud, similitud vectorial, calificaciones humanas), existen *muchas* otras métricas que se pueden usar para evaluar LLMs, dependiendo de la tarea específica. Algunas de ellas son:
    *   **Métricas de texto:**
        *   **BLEU, ROUGE, METEOR:** Miden la *similitud* entre la respuesta generada y una o varias respuestas de *referencia* (útiles para traducción automática y resumen).
        *   **Perplexity:** Mide qué tan bien el modelo *predice* el texto (menor perplexity es mejor).
        *   **Coherencia:** Mide qué tan bien *fluyen* las ideas en la respuesta.
        *   **Relevancia:** Mide qué tan *relevante* es la respuesta para la pregunta o tarea.
        *   **Diversidad:** Mide qué tan *variadas* son las respuestas generadas.
        * **Originalidad**: Mide que tan *única* es la respuesta generada.
    *   **Métricas de clasificación:**
        *   **Accuracy (Precisión):** Porcentaje de respuestas correctas.
        *   **Precision:** De las respuestas clasificadas como positivas, cuántas son realmente positivas.
        *   **Recall:** De todas las respuestas que *deberían* ser positivas, cuántas fueron clasificadas correctamente.
        *   **F1-score:** Media armónica de precision y recall.
        *   **AUC (Area Under the ROC Curve):** Mide la capacidad del modelo para *distinguir* entre clases.
    *   **Métricas específicas de la tarea:**
        *   **Para *question answering*:** Exact Match (EM), F1 score.
        *   **Para *generación de código*:** Tasa de éxito en la ejecución, *code coverage*.
        *   **Para *diálogo*:** Satisfacción del usuario, cumplimiento de la tarea.
        *   **Para *generación de imágenes*:** Calidad percibida, *FID score* (Fréchet Inception Distance).
    *   **Métricas de seguridad y ética:**
        *   **Toxicidad:** Mide la presencia de lenguaje ofensivo o dañino.
        *   **Sesgo:** Mide la presencia de prejuicios en las respuestas.
        *   **Cumplimiento de normas:** Mide si la respuesta cumple con ciertas reglas o políticas.
