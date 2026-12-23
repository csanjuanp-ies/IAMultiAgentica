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

