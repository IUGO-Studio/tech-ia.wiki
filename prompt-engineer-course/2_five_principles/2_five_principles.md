### 1. Giving direction
- Describe the desired style in detail, or reference a relevant persona

### 2. Specify the format
- Define what rules to follow, and the required structure of the response
- Esto principio es importante ya que nos ayuda a que el modelo nos de el formato requerido asi se ejecute el prompt 100 veces.
- La respuesta de un prompt puede servir como entrada de otro prompt.

### 3. Provide examples
- Insert a diverse set of test cases where the task was done correctly
- Es una de las cosas que los investigadores comprueban cuando evaluan un nuevo modelo y es probar prompts sin ejemplos o con un ejemplo vs dos vs tres ejemplos o vs 100 ejemplos. y esto es llamado zero shot, one shot y few shot.
- Agregar ejemplos puede mejorar la fiabilidad de la respuesta, pero agregar demasiados ejemplos puede llevar un costo en la creatividad de la respuesta.

### 4. Evaluate quality
- Identify errors and rate responses, testing what drives performance
- Es una estrategia para obtener mejores prompts. Consiste en probar muchas veces el prompt y ver que tanto falla o acierta.

### 5. Divide labor
- Split task into multiples steps chained together for complex goals.
- No siempre podremos hacer algo muy complejo en un solo prompt, por lo que es importante dividir el trabajo en pasos y encadenarlos para obtener un resultado final.
