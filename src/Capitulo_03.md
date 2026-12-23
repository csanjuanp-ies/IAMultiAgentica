# Frameworks y modelos mentales

Un Framework es un modelo mental con un API. Veremos Cómo un Framework expresa las restricciones en código a través de abstracciones concretas: clases para instanciar, protocolos a utilizar, y patrones de composición para gestionar.

## El rol del Framework en un MAS

> Un Framework es un conjunto de decisiones que alguien ha tomado sobre la coordinación, el estado y el control de flujo.

## Por qué no crear uno desde cero

Generalmente las razones son estructurales, nada que ver con el número de agentes u otras razones.

- La lógica de coordinación es engañosamente compleja. U n Framework proporciona soluciones probadas a las cuestiones relevantes por lo que nos podemos centrar en la lógica del problema más que en cómo hacerlo.
- El manejo del estado requiere disciplina. En una conversación MAS, cada agente acumula contexto. El estado debe ser revisado. sin un Framework, los ingenieros tienden a guardar todo en un diccionario global, lo que es un punto de fallo crítico.
- La observabilidad necesita de eventos. Además es necesario un registro estructurado, un Framework lo proporciona por defecto.
- Velocidad de transformación. Los Framework presentan sus mejores ventajas en cuanto el sistema cambia y hay que adaptarlo, codifican patrones que han sido comprobados.

## Qué proporciona un Framework y que decide por nosotros

Los cinco niveles de abstracción presentes en este capítulo son: agentes, mensajes, herramientas, memoria o estado y organización. La observabilidad se debe implementar a través de los cinco, no interpretándola como una nueva capa encima de todos ellos. Un Framework puede proporcionar alguna o todas las facetas necesarias. El desarrollador del Framework toma un conjunto de decisiones que no podemos evitar: cómo interacciona el HILT (bucle Humano), qué ocurre cuando un paso falla, que aspectos del despliegue se asumen.

|Elemento|Lo que decide el marco|Lo que sigue siendo tuyo|
| --- | --- | --- |
 Agentes|La forma de la abstracción del agente: cómo defines la identidad, las capacidades y el comportamiento (mensaje del sistema, rol, herramientas, configuración del modelo)|Diseño de roles, indicaciones del sistema, límites de los agentes y qué modelo utiliza cada agente.|
 |Mensajes|El contenedor de mensajes y el modelo de enrutamiento: chat por turnos, estado de grafo tipado o traspasos estructurados.|Esquema de la carga útil, qué contexto se transmite y cuál se descarta, y las convenciones del protocolo dentro de tu dominio.|
 |Herramientas|Cómo se declaran, registran, presentan al modelo y ejecutan las herramientas, y cómo fluyen los resultados; qué agente o proxy las ejecuta y en qué entorno aislado.|Implementación de herramientas, contratos de error, reintentos dentro de una herramienta y qué se considera una operación segura.| 
 |Memoria / estado:|dónde reside el historial de la conversación o el estado del flujo de trabajo y quién puede modificarlo; si la memoria corresponde a una conversación en curso, a un estado de grafo tipado o a una recuperación externa| Qué se incluye en el estado, cómo se versiona y si se debe añadir búsqueda vectorial, bases de datos o memoria compartida del equipo como capa superior.|
|Orquestación|El modelo de ejecución: si los agentes se ejecutan como participantes que se turnan en una conversación, como nodos en un grafo o mediante traspasos explícitos; cómo se toma la decisión sobre quién es el siguiente en intervenir|Cuándo realizar bifurcaciones, bucles o cortocircuitos dentro de ese modelo; la lógica de enrutamiento que decide qué agente se ejecuta en cada turno.|
|Observabilidad|Si los rastros, las métricas y los registros de llamadas a herramientas se emiten por defecto o requieren instrumentación manual; el formato de rastreo que genera el entorno de ejecución| Qué elementos se instrumentan más allá de los valores predeterminados, ante qué umbrales se emiten alertas y dónde se almacenan los rastreos y las evaluaciones.|
|HITL|si los enlaces «human-in-the-loop» (HITL) son de primera clase en el entorno de ejecución y en qué parte del mismo, y qué pueden interceptar| Las condiciones de activación, la interfaz de aprobación que ve el usuario humano, la política de escalado y qué ocurre con el estado actual durante una suspensión.|
|Semántica de reintentos|Si los pasos fallidos se vuelven a ejecutar automáticamente, en qué condiciones y en qué límite (paso, llamada a una herramienta o turno de conversación).|Estrategia de retroceso, idempotencia, gestión de fallos parciales y qué se vuelve a intentar frente a qué se muestra al usuario.|
|Marco de implementación|Si el marco asume un único proceso, un servidor de ejecución prolongada o un entorno de ejecución en la nube.|Escalabilidad, empaquetado, gestión de secretos e integración con tu infraestructura.|

Cada área explicada en la tabla anterior es dependiente del Framework y también es lo que más costará cambiar en caso de migración.

Un ámbito en particular tiene gran interés: cómo el Framework establece los límites entre el modelo, el elemento que toma las decisiones y los actuadores en el entorno real.

## El Framework como implementador de los principios

Cada Framework es un caso de implementación concreta de los principios estudiados en el capítulo anterior. Para realizar una evaluación de un Framework debemos preguntarnos cómo implementa (o prioriza) cada uno de esos principios, a qué tipos de compromisos a llegado para compensar los principios enfrentados (Ver final del capítulo anterior: principios tensionados). 

## El abanico de los Framework

Podemos establecer los siguientes tipos:

- Conversacionales. El mecanismo de comunicación entre agentes es el diálogo, tipo chat. Los agentes participan de una conversación; la organización emerge de los turnos de conversación asignados a cada uno de ellos y las reglas de finalización.
- Gestionado por un grafo. Los flujos de información se modelan a través de grafos. Los agentes son nodos en el grafo, las aristas del gfafo son las posibles condiciones de transacción del estado.
- Basado en roles. Cada agente tiene un rol asignado. Se definen un conjunto de agentes con diferentes roles, objetivos y funcionalidades, el Framework solo gestiona la delegación entre ellos.
- Minimalistas. Proporcional elementos programáticos mínimos sobre el aPI del LLM, solo con la estructura necesaria para la creación y composición.

Cada categoría refleja un modelo mental diferente o una implementación de la colaboración distinta. La elección debe hacerse teniendo en cuenta cuál es la mejor que encaja en nuestro proyecto, no la que mejor conocemos.

## Evaluación de la maduración de un Framework

1. Ecosistema y comunidad. Comprobar el tamaño, la actividad y tipo de comunidad lo desarrolla.
2. Documentación y fuentes de aprendizaje. La falta de documentación aumenta el tiempo de desarrollo de forma exponencial.
3. Escalabilidad y versionado. Si se desarrolla rápidamente, el cómo los cambios aparecen en la versión estable puede ser determinante, se versiona el API o cambia?. Hay que distinguir también cuándo un Framework tiene ramas estables y experimentales, refleja un alto grado de ingeniería.
4. Desarrollo existentes en producción. Ver si ya existe algún proyecto viable en producción que use el Framework.
5. Observabilidad y trazado.
6. Extensibilidad. Un buen Framework permite extensiones propias sin mucho trabajo.

## El coste de elegir mal

La selección del Framework es una consecuencia con la que viviremos el resto del proyecto, pero se puede revertir si pensamos en abstracciones. El error más común es elegir el Framework en su modo "demostración" en vez de evaluar sus características completas. el segundo error es tratar la elección del Framework como permanente, si fuera necesario se debería poder cambiar de Framework, pero no es automático, hay que tenerlo en cuenta desde el primer día y pensar en abstracciones no concreciones de un Framework.

La mezcla de varios Framework en producción suele ser muy habitual, ya que no hay todavía una solución que se adapte a todos los problemas.

## Abstracciones comunes a todos los Framework

Cada sistema gestiona la coordinación de los MAS a través de múltiples agentes que resuelven los mismos problemas fundamentales.

### Uno: El agente

Cada Framework tiene un concepto de agente: una entidad con identidad propia, un propósito y la capacidad de procesar entradas y generar salidas.

> Nota: Muy similar al concepto de función de la programación modular pero con esteroides.

### Dos: Mensajes y comunicación

Los agentes tienen que intercambiar información, la abstracción de los mensajes determina cómo sucede.

- Mensajes sin estructura. Como texto plano, la forma más fácil.
- Mensajes estructurados. Se lee y escribe en un objeto compartido global.
- Mediante eventos.

Cada aproximación tiene ventajas e inconvenientes.

- Las conversaciones sin estructura son más flexibles y más parecidas al lenguaje humano pero pueden carecer de información importante.
- Los mensajes estructurados, son precisos y deterministas pero requieren de un diseño en el esquema del mensaje y puede convertirse en algo rígido.
- Los eventos, por el contrario, son un balance entre ambas aproximaciones.

> El MCP (Model Context Protocol) estandariza cómo los agentes interaccionan con herramientas externas, NO entre ellos dentro del MAS.

> El A2A (Agent-to-agent protocol) de Google establece como los agentes de diferentes Framework descubren y delegan tareas entre ellos.

### Tres: Herramientas y acciones

Una herramienta es una función que un agente puede invocar para interaccionar con el mundo externo: buscar en la web, preguntar a una BBDD, ejecutar código, llamar a un API o leer un fichero, entre otras. El patrón de uso es el siguiente:

1. Declaración. Se define la herramienta con los parámetros y sus tipos en lenguaje natural.
2. Registro. Se asocia la función a uno o más agentes.
3. Presentación. Se incluye en el contexto del LLM el cómo y para qué usarla.
4. Invocación. El LLM decide utilizarla.
5. Ejecución. El agente llama a la función e inyecta el resultado en el contexto.
6. Continuación. Se procesa el resultado y se sigue con la siguiente iteración.

El uso de herramientas se está extendiendo rápidamente, y la necesidad de extandarización con ella. MCP proporciona un mecanismo estándar para hacer uso de herramientas externas, desde la declaración hasta la ejecución de las mismas. Los MAS pueden incluso aprender por sí mismos a utilizarlas solos.

### Cuatro: Memoria y estado.

La memoria determina que conoce un agente y qué puede recordar.

- Historia de la conversación. La más simple, la transcripción completa de los mensajes intercambiados. El problema es que el contexto crece mucho.
- Grafo de estado. Un objeto de estado se actualiza de forma explícita por cada nodo en cada iteración. Requiere de diseño y no captura la naturaleza de una covnersación.
- Memoria semántica. Se guarda la información en una BBDD vectorial externa y se recupera en cada vuelta solo lo necesario.
- Memoria compartida entre todos. Se guarda y recupera todo de un almacén global común.

La elección de la forma de memoria es un decision arquitectónica que dará forma a lo que el MAS puede y no puede llevar a cabo.

### Cinco: Coordinación

Es el control de flujo entre los diferentes agentes. Podemos apreciar los siguientes modelos:

- Orquestación basada en la conversación (AG2). Los agentes en turnos aportan a la conversación, el orquestador debe seleccionar de forma explícita o implícita el siguiente agente a actuar.
- Orquestación basada en grafos (LangGraph). El flujo lo determina el grafo diseñado. Los nodos son agentes o funciones, y las aristas definen las transiciones, o posibles condiciones en el estado. La organización es explícita, el ingeniero diseña el grafo.
- Orquestación basada en Trasferencia (OpenAI): Un agente puede transferir el control a otro mediante elementos estructurados.

Cada modelo de coordinación expresa los siete principios de forma diferente

|Principio|Basado en la conversación|Basado en grafos|Basado en trasferencia|
| --- | --- | --- | --- |
Autonomía limitada|Alta: los agentes deciden dentro de su función; el alcance se establece en el mensaje del sistema y se aplica únicamente mediante controles en tiempo de ejecución.|Limitada por la estructura del grafo; los nodos ejecutan dentro de las restricciones del grafo.|Media: los agentes deciden cuándo realizar el traspaso; autonomía dentro de los objetivos del traspaso.|
|Alineación colectiva|Implícita a través del diálogo; convergencia no determinista.|Flujo de control explícito y auditable; las salidas de los nodos y los efectos externos pueden seguir siendo estocásticos.|Explícita a través del protocolo de traspaso; transferencia de contexto estructurada.|
|Resiliencia|la conversación puede adaptarse sobre la marcha; el plan de contingencia depende del comportamiento del agente y del gestor.|Las rutas de recuperación pueden codificarse explícitamente en el grafo.|Las rutas de contingencia deben declararse previamente como destinos alternativos de traspaso.|
|Capacidad de aprendizaje|el ajuste de indicaciones y políticas puede mejorar el comportamiento de los agentes con el tiempo|El control de versiones del estado y los puntos de control a nivel de grafo permiten una mejora controlada|Los registros de traspasos y los resultados del enrutamiento pueden ajustar las políticas de delegación.|
Composibilidad modular|los agentes son entidades independientes que pueden combinarse mediante la conversación|Los nodos son intercambiables si las interfaces de estado coinciden; la estructura del grafo define la composición. |Los agentes son independientes y cuentan con contratos de traspaso explícitos.|
|Seguridad y confianza desde el diseño|HITL a través de UserProxyAgent; sin validación de salida integrada; entorno de ejecución aislado disponible, pero de activación voluntaria|El grafo limita las transiciones permitidas; la autoridad de la herramienta y las medidas de seguridad siguen siendo responsabilidad de la aplicación.|Medidas de seguridad integradas para entradas y salidas (SDK de OpenAI); los traspasos limitan el enrutamiento y la estructura de los datos, pero por sí solos no impiden la inyección de prompts.|
|Observabilidad y evaluación|inspección de la transcripción de la conversación; OpenTelemetry integrado (autogen.opentelemetry, rastreo adicional), aunque las evaluaciones siguen siendo externas| inspección del rastreo de la ejecución del grafo; LangSmith proporciona una sólida visibilidad integrada|inspección de la cadena de traspasos; rastreo integrado (SDK de OpenAI, SDK de Claude).|

No existe un modelo superior a otro. Los conversacionales destacan en la creación o exploración, incluso investigación. Para los flujos muy estructurados como secuencias de producción, procesos de aprobación o cadenas de procesamiento de datos, el model basado en grafos sería superior. Por contra, para aquellos sistemas simples con agentes muy especializados, el modelo de traspaso se amolda mucho mejor.

### La pila de abstracción

Esta cinco abstracciones generan una pila que añade reglas para la ejecución. El modelo es responsable en su turno, el marco es soberano en cuanto a la secuencia de los turnos, y la aplicación es responsable de todo lo que ocurre entre medias.

## Introducción a AG2

Cada Framework da una forma cada capa y tiene que vivir con esa elección. AG2 usa texto no estructurado para los mensajes, un sistema conversacional para la organización con diferentes formas de elegir al siguiente agente, un modelo de decisión / ejecución para las llamadas a herramientas, un sistema de historia conversacional por defecto, y las clase ConversableAgent con dos especializaciones para la capa de agentes.

El código de este libro instala y usa el paquete **autogen**, que implementa la clase ConversableAgent clásica, mantenido en su propio repositorio (ag2ai/ag2-classic) en modo de mantenimiento con resolución de errores críticos solo. Trataremos cada trozo de código que se muestre como la forma de programar en agosto de 2026, esto puede haber cambiado, por lo que se recomienda comprobar la documentación.

Elegimos AG2 por:

- El paradigma conversacional se alinea bien con los principios.
- Una organización flexible. Soporta varios patrones de organización (chat de dos agentes, grupo de chat con selección, flujos secuenciales, conversaciones anidadas)
- Abstracciones claras en los agentes. Se definen a través de un rol, un conjunto de herramientas (capacidades) y configuraciones para el LLM subyacente.
- Extensibilidad. Se permite varios tipos de agentes propios, políticas de selección del siguiente agente configurable e integración con sistemas externos.
- Una comunidad activa y un gran ecosistema.

### Conceptos principales en AG2

- **Agentes**. Cada agente es un instancia de ConversableAgent, una entidad que manda mensajes, los recibe y genera réplicas. Tiene dos subtipos
    - AssistantAgent. Configurada con un sistema de mensajes y un LLM, diseñado para generar respuestas y ejecutar herramientas.
    - UserProxyAgent. Actúa como sustituto de un usuario humano, capaz de ejecutar código, proporcionar entradas similares a las dados por respuestas humanas o se puede auto-responder según su configuración.
  
  Un agente ipo UserProxyAgent con **human_input_mode="ALWAYS"** es comporta como un HITL. Si la configuración es **human_input_mode="NEVER"** y la ejecución activada es un ejecutar autónomo.
- **Mensajes** - Historia acumulativa. Se crea una lista tipo chat con los mensajes (role, contenido, metadata) a la que cada participante puede añadir los mensajes.
- **Herramientas**. División decisión/ejecución. Los agentes tiene herramientas, funciones desarrolladas bajo Python. El agente que decide ejecutar la llamada puede ser distinto del que acabe ejecutándola.
- **Memoria**. Por defecto usa un estilo conversacional, es la historia de la conversación en sí misma, es persistente o guardada entre sesiones pero se tendrá que añadir de forma explícita mediante una herramienta de recuperación, un almacén externo vectorial o una política de eliminación de mensajes propia.
- **Organización**. Patrones conversacionales.
    - Chat de dos agentes. Dos agentes intercambian mensajes hasta la finalización. Se implementa en flujos de tarea - respuesta, generación de código y revisión y procesos de pregunta - respuesta.
    - Chat grupal. Una política de selección del siguiente agente determinará el turno de palabra: round-robin, aleatoria, donde el modelo elige el siguiente agente a hablar o cada agente elige el siguiente de forma explícita.
    - Chat secuencial. La salida de un agente es la entrada del siguiente.
    - Agente anidado. Un agente puede inicializar una sub-conversación con otros agentes como parte de la respuesta que está generando. Esto facilita estructuras jerárquicas.

## Síntesis

Los marcos son vehículos para los principios, y el vehículo adecuado depende del destino al que se quiera llegar. Los siete principios del capítulo 2 son el «qué»; las cinco abstracciones que se presentan aquí (agentes, mensajes, herramientas, memoria y orquestación) son el «cómo». Cada marco de trabajo establece una correspondencia entre el «qué» y el «cómo» a su manera, con concesiones que reflejan las suposiciones de sus creadores sobre cómo deberían ser los sistemas multiagente.

La pila de abstracción funciona más como una brújula que como una especificación. Cuando aparezca un nuevo marco de trabajo, pregúntate: ¿cómo define los agentes? ¿Cómo enruta los mensajes? ¿Qué modelo de integración de herramientas asume? ¿Cómo gestiona el estado? ¿Cómo orquesta la ejecución? Esas cinco preguntas ponen de manifiesto las opiniones del marco, sus limitaciones y los tipos de problemas para los que se diseñó, y permanecen constantes a medida que evolucionan las API. 

Con la pila en la mano, los marcos líderes se interpretan como apuestas en cuatro ejes: la forma de cálculo (conversación, grafo explícito, equipos basados en roles, cadenas de traspaso, bucles impulsados por herramientas, generación de código, canalizaciones SOP), postura de seguridad (barreras de seguridad por defecto, concesión de capacidades por herramienta o responsabilidad del ingeniero), superficie de observabilidad (rastreo integrado, acoplado al ecosistema o solo externo) y acoplamiento al ecosistema (ecosistemas de modelos y herramientas «pegajosos» frente a los agnósticos respecto al modelo). El capítulo 10 analiza en profundidad cada uno de los marcos de trabajo líderes a lo largo de estos ejes, con análisis detallados por marco, tablas de comparación multidimensionales, una guía para la toma de decisiones de selección y los errores comunes en la evaluación; aquí nos limitamos a nombrar los ejes para que el lector disponga de una perspectiva antes de la revisión.

El error recurrente a la hora de seleccionar un marco de trabajo consiste en considerarlo como la arquitectura en lugar de como el vehículo de implementación. La estrategia se enmarca en los principios (modelo de coordinación, límites de autonomía, arquitectura de memoria; capítulo 2) y en los patrones (flujos de trabajo secuenciales, debate y reflexión, descomposición de tareas; capítulo 6), con el marco de trabajo como capa subyacente. La pila de abstracción reduce el riesgo de migración, pero abandonar un marco de trabajo puede seguir requiriendo la conversión de puntos de control, adaptadores de esquema de herramientas, cambios en la semántica de los reintentos, migración de memoria, re-asignación de trazas y nuevas pruebas operativas, no solo una nueva sintaxis.

### Checklist de portabilidad

 La reversibilidad que se defiende en "El coste de elegir mal" se consigue mediante prácticas concretas, no con meras intenciones. Utiliza la siguiente lista de comprobación antes de comprometerte con un marco de trabajo y hay que revisarla cada vez que se inicie una conversación sobre migración.

- Contratos de tareas independientes del marco: ¿Se pueden definir las entradas y salidas de cada paso del agente en tipos de datos simples (diccionarios, clases de datos, modelos Pydantic) sin importar el marco? Si el contrato del agente se define únicamente en tipos específicos del marco, la migración implicará reescribir esas interfaces, no solo cambiar el ejecutor.
- Conjunto de pruebas de evaluación externo: ¿Tus pruebas de evaluación están vinculadas a las salidas del agente o dependen de aspectos internos del marco (por ejemplo, acceder directamente al objeto del historial de conversaciones)? Un conjunto de pruebas que comprueba las salidas y mantiene opaco el estado interno sobrevive a un cambio de marco; uno que analiza el estado del marco, no.
- Trazas portátiles: ¿Se emiten tus trazas en un formato abierto (spans de OpenTelemetry, JSON estructurado) a un exportador que no sea específico del marco? Las trazas encerradas en un formato propietario (o disponibles únicamente a través de un panel de control acoplado al marco) se convierten en un obstáculo para la migración cuando la pila de observabilidad debe cambiar junto con el marco. El tratamiento del rastreo en el capítulo 12 aborda en detalle la integración con OTel.
- Límites del adaptador: ¿Existe una capa delgada de adaptador entre tu lógica de negocio y el ejecutor del agente del marco? Un único archivo (o módulo) que traduzca las llamadas del dominio en llamadas del marco hace que la unión sea visible y limita el alcance de un cambio en el marco a ese único límite.

Para terminar señalar un precaución a tener: la selección del Framework no va a reparar una distribución monolítica. Una buena elección hace que la estructura correcta aparezca, pero no proporciona dicha estructura.