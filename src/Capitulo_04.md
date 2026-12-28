# Creando nuestro primer agente

La primera pregunta que nos hacemos es: ¿Qué partes deben existir y ser autónomas y cómo las unimos en un agente?La respuesta es: en fases.

## Anatomía de una agente

Cada agente está compuesto por los mismos cinco elementos. Tener mal configurado uno de ellos cambia lo que el agente percibe, decide o hace.

### Role

Define lo que es el agente: su identidad, su experiencia y las restricciones de comportamiento. En la mayoría de agentes, sobre todo aquellos basados en LLM, el role se expresa como el prompt de sistema.

### Objetivo

¨Define los que el agente está intentando llevar a cabo. Es específico de la tarea y proporciona un mecanismo de terminación.

### Razonamiento

Es el sistema de decisiones. En un agente basado en LLM, el modelo lee el contexto y decide cual será el siguiente movimiento dentro de la estrategia de elección de agente. En cada paso, el cerebro debe dar solución a las siguientes preguntas:

- Cuál es el estado actual
- Qué se debería hacer a continuación
- ¿Se ha conseguido el objetivo?

Un agente itera hasta conseguir el objetivo, adapta su estrategia usando los resultados intermedios para llegar a él.

### Herramientas

Son aquellos elementos funcionales que usa el agente para realizar todo lo que no puede solo (llamadas a APIs, ejecución de código, etc...). Cada herramienta tiene:

- Un nombre
- Una descripción
- Un esquema de datos de entrada y salida
- Una implementación

El modelo no ejecuta las herramientas de forma directa, el emite una llamada estructurada con el nombre de la herramienta y sus parámetros, y el entorno de ejecución la ejecuta, devolviendo al modelo los resultados para la siguiente iteración.

### Memoria

Permite al agente mantener el estado entre iteraciones. La **memoria a corto plazo** es la conversación, la secuencias de mensajes intercambiados entre el usuario, el agente y cualquier herramienta usada que se pasa como parte del prompt. La **memoria a largo plazo** sobrevive a la conversación actual. El **estado compartido** en el caso de un sistema MAS, es el área dónde varios agentes tienen acceso tanto para leer como para escribir compartiendo información entre ellos.

### Cómo interactúan los cinco componentes

![Iteración componentes](img/04/01_interaccioncomponentes.png)

### Qué pasa cuando falta un componente

|Componente faltante|Consecuencia|
|---|---|
|Role|El agente se comporta de forma genérica. Carece de conocimientos especializados en el ámbito, genera resultados incoherentes y no puede integrarse de forma significativa con otros agentes (porque nadie sabe qué esperar de él).|
|Goal|El agente no sabe cuándo detenerse. Genera contenido de forma indefinida, invoca herramientas sin un propósito claro y produce resultados que, aunque técnicamente correctos, son prácticamente inútiles.|
|Brain|El agente no puede tomar decisiones. O bien sigue un guion rígido (sin adaptabilidad) o bien genera acciones aleatorias (sin coherencia). Sin razonamiento, no hay capacidad de acción.|
|Tools|El agente se limita a la generación de texto. No puede consultar bases de datos, llamar a API, ejecutar código ni interactuar con sistemas externos. Se convierte en un auto-completado sofisticado.|
|memory|El agente carece de continuidad. Se repite, olvida instrucciones, pierde la pista del progreso y no puede basarse en el trabajo anterior. Cada interacción empieza desde cero.|

Los cinco elementos que forman un agente están situados en un nivel de abstracción mayor que las **cinco abstracciones del Framework** del capítulo anterior (agentes, mensajes, herramientas, memoria y organización).

### Los agentes no son prompts

Un error de concepción muy común entre los ingenieros ese que construir un agente significa crear un buen prompt. Eso confunde un elemento con todo el sistema:

- Un prompt es una cadena fija; una agente es un bucle.
- Un prompt produce una respuesta única, un agente produce una secuencia de acciones que convergen para conseguir un objetivo.
- Un prompt no tiene herramientas, un agente tiene capacidades.
- Un prompt no tiene memoria más allá del contexto que se le de, un agente maneja el estado de forma explícita.

El otro error común, es el flujo de trabajo de un agente. Un flujo de trabajo encadena prompts con llamadas a herramientas en una secuencia que el desarrollador establece de antemano, por lo que tiene estado y herramientas pero no puede elegir el siguiente paso, está preestablecido. La elección de la siguiente acción es la linea entre un flujo de trabajo y un agente real.

## Razonamiento y generación de decisiones

No todos los problemas tienen que tener el mismo tipo de razonamiento.

### El bucle de observar-pensar-actuar

Nosotros lo llamamos la **Anatomía del agente**. Se examina como cada estrategia de razonamiento organiza el ciclo de forma diferente. Este bucle se implementó antes que los agentes basados en LLMs y es el núcleo clásico de la arquitectura en un Agente IA y del aprendizaje reforzado. Lo que cambia con un LLM es la fase de pensar: en vez de tener reglas fijas escritas o políticas de aprendizaje, el razonamiento se realiza por el modelo interpretando un contexto en lenguaje natural.

La fase de observar necesita un contexto completo y relevante. La fase de actual necesita una ejecución fiable de las herramientas para para que los resultados vuelvan a introducirse en la observación sin problemas

### Estrategias de razonamiento

- CoT (Chain-of-Thought) Cadena de pensamiento. Proporciona una estructura que trabaja a través de un conjunto de pasos intermedios de razonamiento, por lo que el modelo produce la cadena de sucesos **antes** de responder. Se suele utilizar para tareas que varios pasos de razonamiento, sobre todo en matemáticas y razonamiento simbólico, un nivel de moderado a alto en la complejidad pero con poca dependencia de herramientas o limitaciones de tiempo. Generalmente este razonamiento se incluye en el prompt de sistema
  > Eres un analista financiero. Cuando analices los datos, razona el problema en un bloc de notas privado, después da una respuesta concisa y razonada de tu conclusión en vez de mostrar cada paso intermedio.

  El *block de notas privado* permite al modelo razonar de forma libre y solo mostrar al usuario una respuesta concisa.
- React (Reasoning + Acting) Razonar y actuar. Intercala rel razonamiento con la acción. El agente alterna: primer razona qué hacer y a continuación lo hace, observa el resultado y razona de nuevo sobre el resultado para decidir la siguiente acción, y así hasta cumplir objetivos. Esta estrategia es buena para tareas muy dependientes de herramientas y en la que cada observación cambia lo que el agente debe hacer a continuación. Un log de esta herramienta puede parecerse a algo como:
  > Pensamiento: Necesito encontrar la cotización de la empresa ACME corp   
  Acción: search_web("cotización de ACME Corp")  
  Observación: ACME Corp cotiza a $142.50 con un alza de 3.2% hoy  
  Pensamiento: Ahora necesito comparar ese resultado con los beneficios del tercer trimestre  
  Acción: query_database("SELECT eps_estimate FROM ...")  
  Observación: EPS estimado de $2.15  
  ...  
  Respuesta: ACME Corp ...
- Reflexión. Añade un paso intermedio de auto-crítica. Después de realizar una tarea, el agente evalúa su propio rendimiento, identifica errores y lo re-intenta incorporando al razonamiento los datos de la reflexión. Elegiremos este modelo cuando la tarea necesite una gran verificación y el primer intento sepamos que no vaya a ser el óptimo. Este mecanismo es **muy caro**.
  Hay que tener cuidado ya que se produce que los errores no detectados por el generador es muy poco probable que el crítico los encuentre, y una crítica errónea pero convincente alejará aún más el intento de la respuesta.
- Tree of Thoughts (ToT) Árbol de pensamiento. Explora múltiples rutas de razonamiento de forma simultánea. Solo lo utilizaremos cuando la tarea tenga un espacio de búsqueda muy amplio, la primera respuesta sea claramente errónea y el coste lo justifique. Es computacionalmente **muy caro** porque cada paso debe ser consensuado varias veces.

|Estrategia|Incertidumbre de la tarea|Dependencia de herramientas|Verificación disponible|Coste|Ideal para|
|---|---|---|---|---|---|
|Directo (sin razonamiento explícito)|Bajo|Ninguna|No es necesario|El más bajo|Clasificación, formato, preguntas y respuestas sencillas|
|Cadena de pensamiento|Medio-alto|Bajo|Opcional|Bajo-medio|Análisis en varios pasos, planificación, explicación|
|ReAct|Medio-alto|Alto|Por paso (observaciones)|Medio|La mayoría de los agentes que utilizan herramientas, búsqueda en la web|
|Reflexión|Alto|Medio|Se necesita un verificador externo|Alto|Generación de código, redacción compleja, investigación|
|Árbol de pensamientos|Alto|Bajo-medio|Se necesita un evaluador comparativo|Muy alto|Planificación estratégica, resolución de problemas complejos|

### Implementación del código

A continuación un ejemplo de código para una estrategia ReAct.

```python
def react_loop(client, model, system_prompt, user_goal, tool_schemas, execue_tool, max_steps=10) -> str:
    messages = [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_goal}
    ]

    for step in range(max_steps):
        response = client.chat_completion.create(
            model=model,
            messages=messages,
            tools=tool_schemas
        )

        message = response.choices[0].message

        if not message.tools_calls:
            return message.content

        for tool_call in message.tools_calls:
            result = execue_tool(tool_call)
            messages.append({
                "role": "tool", 
                "tool_call_id": tool_call.id,
                "content": str(result)})

    return "Max steps reached without completing the task."
```

## Uso de herramientas, memoria e interacción con el entorno