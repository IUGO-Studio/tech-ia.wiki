**Resumen general:**

El video explica cómo gestionar el límite de la ventana de contexto (context window) de los modelos de lenguaje (LLMs) mediante el conteo de tokens. Se introduce el concepto de ventana de contexto como la cantidad máxima de tokens (tanto de entrada como de salida) que un LLM puede procesar en una sola solicitud. Se muestra una implementación práctica en Python utilizando la biblioteca `tiktoken` de OpenAI para contar tokens y la biblioteca `tenacity` para manejar los límites de tasa (rate limits) y reintentos de las llamadas a la API de OpenAI. El video simula un escenario donde se genera un artículo a partir de una lista de títulos, y se implementa una lógica para eliminar los mensajes más antiguos del historial de chat cuando se alcanza un límite de tokens predefinido (simulando un límite de ventana de contexto pequeño).

**Conceptos clave:**

*   **Ventana de contexto (Context Window):** La cantidad máxima de tokens que un LLM puede procesar en una sola solicitud (suma de los tokens de entrada y salida).
*   **Token:** La unidad básica de texto que un LLM procesa. Puede ser una palabra, parte de una palabra, un signo de puntuación, etc.
*   **Tiktoken:** Una biblioteca de OpenAI para contar tokens de forma rápida y precisa.
*   **Tenacity:** Una biblioteca de Python para manejar reintentos y límites de tasa.
*   **Rate Limit (Límite de tasa):** La cantidad máxima de solicitudes que se pueden hacer a una API en un período de tiempo determinado.
*   **Historial de chat (Chat History):** La secuencia de mensajes (tanto del usuario como del asistente) en una conversación con un LLM.
*   **Mensaje del sistema (System Message):** Un mensaje especial que proporciona instrucciones generales al LLM.
*   **Pruning (Poda):** Eliminar mensajes del historial de chat para reducir el número de tokens.
* **Prompt Engineering:** El arte de crear prompts.
* **LLM:** Modelo de lenguaje extenso.

**Ejemplos prácticos:**

*   **Conteo de tokens:**
    *   Se utiliza la biblioteca `tiktoken` para contar los tokens en una lista de mensajes, teniendo en cuenta el modelo específico (ej: GPT-3.5 Turbo).
    *   Se define una función `num_tokens_from_messages` que calcula el número total de tokens en un historial de chat.

*   **Simulación de generación de artículo con límite de ventana de contexto:**
    *   Se define una lista de títulos de artículos.
    *   Se establece un límite de ventana de contexto artificialmente bajo (2048 tokens).
    *   Se itera sobre los títulos, generando un párrafo para cada uno y agregándolo al historial de chat.
    *   Se cuenta el número de tokens en el historial de chat después de cada iteración.
    *   Si se supera el límite de tokens, se elimina el mensaje más antiguo del usuario (no el mensaje del sistema) del historial de chat.
    *   Se imprimen mensajes indicando cuándo se elimina un mensaje.

**Consejos y buenas prácticas:**

*   **Utiliza `tiktoken` para contar tokens:** Es una forma precisa y eficiente de controlar el uso de tokens.
*   **Implementa lógica de reintento y manejo de límites de tasa:** Utiliza bibliotecas como `tenacity` para manejar los errores de la API y evitar exceder los límites de tasa.
*   **Considera diferentes estrategias de "pruning":** Además de eliminar los mensajes más antiguos, puedes resumir el historial de chat para reducir el número de tokens.
*   **Mantén el mensaje del sistema:** El mensaje del sistema suele contener instrucciones importantes, por lo que generalmente es mejor conservarlo.
*   **Prioriza los mensajes más recientes:** Al eliminar mensajes, generalmente es mejor eliminar los más antiguos, ya que es probable que sean menos relevantes para la conversación actual.
*   **Simula el límite de la ventana de contexto:** Si estás desarrollando una aplicación que interactúa con un LLM, es útil simular un límite de ventana de contexto pequeño para probar cómo se comporta tu aplicación cuando se alcanza el límite real.
*   **Usa las funciones de los paquetes:** En el video, se menciona el uso de las funciones `retry`, `stop_after_attempt` y `wait_random_exponential` del paquete `tenacity` para mejorar la robustez del código.

**Dudas o preguntas:**

*   **¿Cómo se puede adaptar esta técnica para manejar múltiples conversaciones simultáneas con diferentes historiales de chat?** *Investigación:* Se podría utilizar un diccionario o una estructura de datos similar para almacenar el historial de chat de cada conversación, junto con su recuento de tokens.
*   **¿Qué otras estrategias de "pruning" se pueden utilizar además de eliminar mensajes y resumir?** *Investigación:* Se podrían utilizar técnicas como la truncación (eliminar partes de mensajes largos) o la selección de mensajes basada en la relevancia (utilizando embeddings para medir la similitud semántica).
*   **¿Cómo se puede determinar el límite de ventana de contexto de un modelo específico?** *Investigación:* La documentación de la API del modelo (ej: la documentación de OpenAI) debe especificar el límite de ventana de contexto.
*   **¿Qué implicaciones tiene eliminar mensajes del historial de chat en la coherencia y la calidad de la conversación?** *Investigación:* Eliminar mensajes puede hacer que el LLM pierda contexto y genere respuestas menos relevantes o coherentes. Es importante encontrar un equilibrio entre mantener el historial de chat lo más corto posible (para evitar exceder el límite de tokens) y conservar suficiente información para que el LLM pueda generar respuestas de alta calidad.
* **¿Por qué es importante gestionar el context window?** Es importante porque:

    1.  **Límites de los LLMs:** Los LLMs tienen un límite *físico* en la cantidad de texto que pueden procesar a la vez.
    2.  **Costos:** En muchos casos, el costo de usar un LLM se basa en la cantidad de tokens procesados.
    3.  **Rendimiento:** Procesar historiales de chat muy largos puede *ralentizar* las respuestas del LLM.
    4.  **Calidad de la respuesta:** Si el historial es demasiado largo, el LLM puede "perderse" en detalles irrelevantes y generar respuestas de menor calidad.
