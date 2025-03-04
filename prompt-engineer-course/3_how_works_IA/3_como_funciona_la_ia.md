# Tokens y tokenization
- Cada modelo tiene un limite de tokens que puede manejar

### consejos para evitar llegar al limite de tokens
- Acortar el prompt
- Chunking: dividir el prompt en partes
- Windowed chunking: dividir el prompt en partes y usar el contexto para generar el siguiente chunk
- Summarisation: resumir el prompt en un numero de tokens mas pequeño

NOTA: investigar el limite de tokens de cada modelo moderno de IA, profundizar un poco mas en que es embedings y el proceso matematico estadistico que se aplica para generar las respuestas.

# Alucinaciones en la IA:
- Alucinaciones: son respuestas que no son reales, son imaginarias, son falsas.

# Chat Models vs Reasoning Models:
### Chat Models
- son modelos que generan respuestas de forma secuencial, es decir, una respuesta depende de la anterior.
- Hay tres tipos de mensajes:
-- System Message: es un mensaje que indica el comportamiento del modelo.
-- User Message: es un mensaje que indica la entrada del usuario.
-- Assistant Message: es un mensaje que indica la respuesta del modelo.
- Hay muchos tipos de chat models, como por ejemplo:
-- ChatGPT (GPT-4)
-- Claude (Sonnet 3.5)
-- Gemini (Gemini 1.5 Pro)
-- Bard (Gemini Pro)
-- Dify (Llama 3.1)

### Reasoning Models
- son modelos que generan respuestas de forma independiente, cada respuesta requiere un podre computacional mas alto por lo que son mas lentos. Se caracterizan por tardar potencialmente varios minutos en generar una respuesta y es recomendable usarlo para tareas complejas que requieran un razonamiento profundo y un mayor nivel cognitivo del modelo.

- Utilizan algo llamado escalado computacional en tiempo de prueba

NOTA: los modelos de chat son mas susceptibles a alucinaciones que los modelos de razonamiento.


# When To Use A Chat Model / Reasoning Model


# Best Practices
- For tasks that require increased accuracy/reduced error use reasoning models.
- For tasks such as copywriting or content generation, use smaller models.
- Reasoning models take time to respond, so have another task that you’re working on whilst waiting for the response.

