# Cinco principios para la ingeniería de prompts

Los cinco principios para la ingeniería de prompts son una guía para crear prompts efectivos que maximicen la calidad y precisión de las respuestas generadas por modelos de lenguaje. Sigue estos principios para obtener los mejores resultados:

**1. Dirección Precisa (Estilo y Persona):**

*   **Descripción Detallada:**  Describe el estilo deseado de la respuesta con el mayor detalle posible.  Especifica el tono (formal, informal, humorístico, etc.), el nivel de detalle, y cualquier otra característica relevante.
*   **Referencia a Personas:**  Si es apropiado, indica al modelo que adopte la perspectiva de una persona o rol específico. Por ejemplo: "Escribe como un experto en marketing digital" o "Responde como si fueras un niño de 8 años".  Esto ayuda a contextualizar la respuesta.

**2. Formato Estricto (Reglas y Estructura):**

*   **Reglas Claras:** Define explícitamente las reglas que el modelo debe seguir. Esto puede incluir restricciones de longitud (número de palabras, caracteres), uso de palabras clave específicas, prohibiciones de ciertos temas, etc.
*   **Estructura Requerida:** Especifica la estructura deseada de la respuesta.  Esto puede ser en forma de lista, tabla, párrafos, código (con el lenguaje especificado), JSON, CSV, etc.  Sé muy preciso.  Por ejemplo:
    *   "Genera una lista con viñetas de 5 puntos."
    *   "Crea una tabla con tres columnas: Nombre, Edad, Profesión."
    *   "Escribe un script en Python que..."
    *   "Dame la salida en formato JSON con las siguientes claves..."
*   **Consistencia (Importancia Crítica):**  Este principio es *fundamental*.  Un formato bien definido asegura que el modelo entregue la respuesta en la estructura requerida, *independientemente* de cuántas veces se ejecute el prompt. La consistencia es clave para la automatización y la integración.
*   **Encadenamiento de Prompts (Prompt Chaining):**  La salida de un prompt puede servir como entrada para otro.  Esto permite construir procesos complejos paso a paso.  Es crucial que el formato de salida del primer prompt sea compatible con el formato de entrada del segundo.

**3. Ejemplos Demostrativos (Zero-shot, One-shot, Few-shot):**

*   **Casos de Prueba:**  Incluye ejemplos de la tarea realizada correctamente. Estos ejemplos deben ser diversos y cubrir diferentes escenarios posibles.
*   **Terminología:**
    *   **Zero-shot:**  El modelo no recibe ningún ejemplo. Se basa únicamente en su conocimiento pre-entrenado.
    *   **One-shot:**  El modelo recibe un único ejemplo.
    *   **Few-shot:**  El modelo recibe varios ejemplos (normalmente entre 2 y 10, aunque puede ser más).
*   **Impacto de los Ejemplos:**  Los investigadores evalúan el rendimiento de los modelos utilizando diferentes números de ejemplos. Generalmente, agregar ejemplos (one-shot o few-shot) mejora significativamente la precisión y fiabilidad de la respuesta en comparación con zero-shot.
*   **Compensación (Creatividad vs. Precisión):**  Si bien agregar ejemplos mejora la precisión, un número excesivo de ejemplos *puede* limitar la creatividad del modelo y llevarlo a simplemente replicar los patrones de los ejemplos. Encuentra el equilibrio adecuado.

**4. Evaluación Rigurosa (Calidad y Rendimiento):**

*   **Identificación de Errores:**  Ejecuta el prompt repetidamente y analiza las respuestas para identificar errores, inconsistencias o desviaciones del formato o estilo deseado.
*   **Calificación de Respuestas:**  Desarrolla un sistema de calificación (puede ser subjetivo o basado en métricas objetivas) para evaluar la calidad de las respuestas.
*   **Experimentación Sistemática:**  Prueba diferentes variaciones del prompt (cambiando la redacción, agregando o quitando ejemplos, modificando las reglas) para determinar qué factores impulsan el rendimiento y la calidad.  Lleva un registro de tus experimentos.

**5. División del Trabajo (Tareas Complejas):**

*   **Descomposición en Subtareas:**  Para tareas complejas, divide el problema en una serie de pasos más pequeños y manejables.
*   **Encadenamiento de Prompts:**  Utiliza el encadenamiento de prompts (como se describe en la sección 2) para conectar los pasos.  Cada prompt realiza una subtarea específica, y la salida de uno se convierte en la entrada del siguiente.
*   **Modularidad:** Este enfoque modular facilita la depuración, el mantenimiento y la reutilización de partes del proceso.
