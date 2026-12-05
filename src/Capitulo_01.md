# Introducción a los Sistemas Multi-Agénticos

La unidad de ingeniería de este libro es el sistema agéntico: un modelo operativo dentro de un bucle de control con objetivos, herramientas, memoria, evaluación y recuperación.

## Evolución desde la Ia Generativa a los sistemas Multi-Agénticos

Cada etapa es esta progresión a añadido una capacidad nueva: aprender de los datos, después generar conversaciones, actuar sobre herramientas y por fin coordinar agentes.

### Sistemas expertos

Estos sistemas tenían todo el conocimiento emn reglas explicitas y con ellas trabajaban. Evidentemente, este mecanismos tenía límites muy series imposible de superar. Pero plantaron la semilla de cómo se podía codificar la intelencia en las máquinas.

### Redes neuronales

Mostraron que las máquinas pueden aprender y clasificar entradas a partir de ejemplos en vez de reglas. Pero el verdadero avance vino después: se generó el algoritmo por el que se podía aprender: backpropagation.

Sistemas de neuronales de múltiples capas, entrenados sobre grandes conjuntos de datos con potentes GPUs, pudieron superar los métodos tradicionales por mucho.

Desde aquí, el progreso se aceleró: RRN (Redes neuronales recurrentes) transformaron el reconocimiento del habla, El aprendizaje por refuerzo produjo agentes que podían jugar y ganar en juegos como el Go (AlpahGo) y los transformer han redefinido el procesamiento del lenguaje natural.

### La Era de la IA Agéntica

Al arquitectura de transformers, introducida en 2017, permitió los modelos del lenguaje amplios (LLM). Éstos modelos se basan en la auto-atención, permitiéndoles sopesar las relaciones entre cada token de una secuencia de forma simultánea, junto con las capas Feed-Forward (capas de transmisión hacia delante), conexiones residuales y codificación posicional, permiten realizar entrenamientos con gran cantidad de datos de forma estable y eficiente.

### IA Agéntica

La diferencia entre un medo y un sistema se vuelve más clara. los LLM pueden alucinar hechos, y perder el sentido dentro de contextos grandes.

Los agentes, los cuales tratan los LLM como un componente más del sistema, trabajan junto con planes de ejecución actuando sobre herramientas y APIs, reteniendo el estado, revisando las salidas y monitorizando su rendimiento.
Un agente puede implementar un bucle completo de ejecución como el anterior. Cuando existe una separación clara de responsabilidades en las tareas, el sistema puede ejecutar cada una de ellas sobre agentes distintos y coordinarlos.

### Sistemas Multi-Agénticos

Algunos problemas se pueden descomponer de forma natural en responsabilidades semi independientes que se pueden beneficiar de la especialización, ejecución paralela o un estado diferente. Para estos, se han diseñado los sistemas Multi-Agénticos (MAS).

## Por qué estructura cuando el modelo escala

EL desarrollo de la IA ha tenido un patrón recurrente: cada paso ha eliminado estructura que se encontraba codificada a mano dentro del modelo, y ha necesitado más potencia de cálculo con dicha supresión. Los modelos actuales más potentes han absorbido la mayoría de esta capacidad de proceso.

Los equipos crean sistemas con estructuras, fijan responsabilidades bien definidas y determinan los límites de los agentes: 

- Cada agente tiene un ámbito estrecho, pero bien definido, por lo que su comportamiento es predecible y los errores que se puedan producir están localizados.
- Crean **Tribunales** y indicios de auditoría: generan registros explícitos sobre los valores observados, las decisiones, la autoridad y los efectos de tal manera que se pueda construir una trazabilidad de la decisión tomada por el agente.
- Usan la revisión entre pares: donde la salida de una gente es evaluada por otro antes de propagarla en el flujo del sistema. Cuando los agentes están en desacuerdo o traspasan un límite de decisión establecido, se involucra en el proceso a una agente de autoridad o un humano.
- El conocimiento acumulado sobrevive a la desaparición del agente individual, se convierte en **memoria compartida del sistema**, el estado se puede leer y escribir a través de sesiones.

## Por qué la interacción ayuda: El mecanismo causal

> La cuestión desde el punto de vista de la ingeniería es qué propiedades de las tareas favorecen el establecimiento de límites de responsabilidad explícitos y cómo esos límites cambian el comportamiento.

- La especialización puede reducir el espacio de búsqueda. Responsabilidades cercanas pueden mejorar la predicción y reducir el estado y posibilidades en cada paso.
- Evidencias independientes reducen el error silencioso:
- La exploración paralela incrementa la cobertura. Múltiples agentes pueden explorar de forma competitiva y simultánea un problema, después unir o seleccionar los resultados, para solventar más del problema en el mismo tiempo de proceso.
- Traspasos explícitos hace el razonamiento inspeccionable. Mantener el razonamiento dentro de un bucle único hace que dicho proceso sea difícil de auditar. Cuando agentes con diferentes roles intercambian mensajes, que pueden ser registrados, reproducidos y evaluados, permiten la observabilidad y la evaluación.

Pero esta estructura no está exenta de posibles fallos: Agentes que revisan de forma correlacionada los datos, comparten el mismo contexto, por lo que los errores estarán también relacionados. Si se comparte un contexto con información errónea, este se propagará por todo el sistema. Varios agentes pueden producir salidas diferentes que posteriormente no se pueden reconciliar en una respuesta compuesta. Y por último, el coste de la coordinación puede exceder con creces los beneficios de la misma.

Estas condiciones de error, explican por que una topología MAS puede ser menos efectiva que una simple.

## Características y beneficios de los MAS

Una gente es la unidad mínima sobre la que se construye el MAS.

### ¿Pero qué es una agente?

> Un agente IA representa un paso terminado de ejecución para la activación de una entidad que persigue un objetivo.

De forma más general.

> Un agente es cualquier elemento que puede percibir su entorno a través de sensores, y actuar sobre él mediante actuadores.

Esta última definición no asume nada sobre aprendizaje, lenguaje o inteligencia en el sentido que nosotros conocemos. Lo que importa es el **bucle**: percepción → decisión → actuación, que se realiza de forma indefinida con el entorno hasta finalizar el objetivo señalado. Esto se desarrolla de la siguiente manera:

- **Percepción (sensores)**: el agente visualiza el entorno a través de sensores. Éstos son los mecanismos que ingresan en prompt, los datos de las APIs, los registros de las BBDD o la información visual.
- **El entorno**: ss el contexto en el que el agente opera: el sistema operativo, el repositorio de código, el mundo real, etc...
- **Acción (actuadores)**: El agente actúa con el entorno a través de los actuadores. Son llamadas a funciones, ejecución de scripts, peticiones a servidores, que pueden alterar el estado del entorno.


Los LLMs proporcinan a los agentes un núcleo de razonamiento puy potente que les permite interpretar entradas desestructuradas, generar planes de actuación y flexibilidad de elección sobre diversas acciones. En este contexto, podemos definir de forma más formal un agente como:

> Un sistema que usa un LLM en su motor de razonamiento y decisión para percibir el mundo, formular un plan de acción y ejecutar las acciones necesarias para llevar a cabo el objetivo especificado de forma autónoma.

### El espectro de los tipos de agentes

O mejor expresado como cuánto de agéntico tiene un sistema. Donde el concepto **agentico** se puede considerar como el grado que el sistema exhibe de autonomía para realizar el objetivo usando el LLM. Cada nivel se nombra comoo la clase de trabajo que es capaz de realizar. La "agentividad" y la topología se estudian como dos aspectos separados.

| Nivel | Nombre | Ejemplo | Qué puede hacer |
| --- | --- | --- | --- |
| L1 | Asistido | Una sesión ChatGPT estándar | Un generación por cada prompt de usuario. El usuario tiene gestiona el bucle, la memoria y  las herramientas
| L2 | Directo al objetivo | Un bucle de tarea autónomo | El propósito se realiza mediante diferentes pasos, con memoria, planificación y llamadas a herramientas dentro de un límite para conseguir el objetivo. |
| L3 | Coordinado | Flujo de trabajo multi-etapa | Un objetivo se descompone en diferentes pasos, herramientas, servicios o agentes, con un estado explícitos, reconciliación de los datos y recuperación. |
| L4 | Adaptativo | Gobernado por auto-mejora | El sistema propone cambios a la memoria, prompts, enrutado, herramientas, roles o políticas desde las evidencias generadas por la ejecución, después muestra solo aquellas evaluadas y aprobadas por el modelo. |
| L5 | Totalmente autónomo | Agentes autónomos a largo plazo | Un sistema complejo, que alcanza un objetivo sin ninguna intervención humana: planificación, re-planificación, recuperación y juicio permanece dentro del sistema durante días, semanas o más. |

El nivel de la tabla anterior, describe el ámbito de responsabilidad, no las capacidades del mismo. Un bucle sofisticado L2 puede se muy capaz; Un nivel L3 solo es justificado si el estado y la recuperación crea valores medibles que mejoran el anterior, no solo porque añadimos otro agente más. Los niveles L4 y L5 son diferentes: L4 añade un bucle general en el que es sistema reescribe partes de sí mismo basado en la memoria y en lo que ha aprendido, y L5 elimina el factor humano completamente. 

Este espectro tiene grandes implicaciones:

1. La "agentividad" es una decisión de diseño. Hay que preguntarse qué nivel es necesario para resolver el problema.
2. Se debe comenzar siempre por el mínimo nivel e ir subiendo según necesidades.

La primera afirmación, tiene a su vez un segundo aspecto oculto. El nivel correcto de "agentividad" depende de lo complejo que sea el problema, pero también de la capacidad de descomponerlo en otros sub-problemas resolubles de forma independiente.

![Tabla](img/01/00_tabla.png)

La tabla muestra dos puntos llamativos de observación, las dos diagonales. La primera rotulada como **waste** (evitable) y la segunda diagonal con el nombre de **sweet spot** (funcionamiento óptimo). Podemos encontrar en el eje x la complejidad del problema y en el eje y la "agentividad".

En esta tabla, se entiende complejidad como: La  necesidad para una tarea de diferentes pasos (profundidad) y cómo dichos pasos se benefician de diferentes agentes especializados.

La diagonal productiva, nace en el vértice inferior izquierdo y crece de abajo - izquierda (tarea simple desarrollada por una estructura agéntica mínima) hacia arriba - derecha (tarea compleja y separable que encaja en una estructura con planificación, memoria y coordinación). Cada uno de los cuadrantes puede fallar o ser una decisión acertada según las situaciones.

- Apropiadamente simple (abajo - izquierda). Un LLM puede resumir un párrafo, etc, no es necesario pagar por más coordinación y potencia.
- Acertado (arriba - derecha). Merece la pena pagar por el uso de memoria, herramientas y revisiones independientes.
- Sobre uso (arriba - izquierda).
- Frágil (abajo - derecha).

Los dos problemas de la diagonal a evitar existen en los equipos, pero la sobre utilización es mucho más común en aquellos que ya ha utilizado un sistema MAS para el proyecto, ya que parece que añadir más agentes nos acerca más a la solución.

### Componentes de un agente

- **Rol**. El rol define lo que el agente es: su identidad, su experiencia y las restricciones de comportamiento que tendrá. Generalmente se especifica como un prompt ("Compórtate como un programador Python senior con cinco años de experiencia en backend que nunca despliega código sin crear primero los test unitarios").
- **Objetivo**. Define lo que el agente debe intentar resolver en la tarea actual ("Resumen los riesgos clave de este informe"). Elobjetivo debe ser específico de la tarea, y proporcionar una condición de terminación,ya que sin ella el agente estará de forma indefinida refinando la solución.
- **Cerebro**. Es el motor de decisión del contexto actual y debe decidir cuál es el siguiente paso. Es el LLM propiamente dicho, guiado por diferentes estrategias en los prompts.
- **Herramientas**. Estos elementos extienden las capacidades del agente más allá de lo que el modelo propiamente puede hacer. Son llamadas a BBDD, a APIs, ejecutar código o mandar mensajes. El modelo no las ejecuta directamente, requiere su invocación y el runtime lo realiza, lo que permite que se ejecuten en entornos seguros (sandboxed), sean registradas (logs) y aprobadas si fuera necesario (por un humano).
- **Memoria**. Proporciona al agente mantener estado entre los diferentes pasos del proceso y sesiones, ya que los modelos estándares tienen una ventana fija de contexto y comienzan cada sesión sin usar lo de las anteriores. Hay dos tipos de memoria, corto y largo plazo. La primera contiene la historia de la sesión actual, la segunda mantiene hechos, preferencias y patrones aprendidos a través de diversas conversaciones, es donde convive la información entre los diferentes agentes en un MAS.

### Características de un MAS

Algunos flujos de trabajo se beneficiarán de distribuir las responsabilidades a través de diferentes entidades autónomas con distintos roles, contextos, herramientas o permisos. Los agentes colaborarán intercambiando información, delegando tareas, criticando el trabajo hecho y combinando resultados parciales.

### Especialización: de la inteligencia general a la inteligencia organizada

Un bucle sin especializar, puede preguntar utilizar un contexto para planificar, razonar, generar, verificar, criticar y ejecutar pero sin una idea clara de quién debe realizar cada etapa. Por contra, un MAS separa esas responsabilidades con etapas diferenciadas, con límites en las herramientas, con contextos aislados o diferentes agentes. Los MAS hacen el proceso manejable y gobernable.

Cada agente del MAS tiene un rol definido con un objetivo claro y un contexto adecuado, así como una finalziación clara.

### Comunicación entre agentes: inteligencia como diálogo, no monólogo

La especialización define qué es lo que puede hacer cada agente, la comunicación define cómo emerge la inteligencia. Pero el diálogo puede adoptar múltiples formas:

- Flujo estructurado, donde los agentes interactúan mediante un grafo predefinido o una canalización (pipeline).
- Conversación dinámica, donde los agentes debaten, critican y convergen en tiempo real.

El diálogo entre diferentes roles añade autocorrección sin necesidad de intervención humana.

### Autonomía y control distribuido: manteniendo la inteligencia a través del tiempo.

Lo que distingue al MAS es cómo la autonomía se distribuye y se coordina entre los diferentes agentes, más que de forma centralizada en un bucle de control.

Una agente de codificación, por ejemplo, puede no fallar en error inmediatamente, e intentar depurar, realizar pruebas y corregirlo antes de involucrar la agente gestor. Esta autonomía local permite al sistema progresar incluso cuando diferentes agentes "luchan" en la solución.

| Dimensión | Invocación | Bucle de estado | topología de coordinación |
| --- | --- | --- | --- |
| Control | El que llama proporciona cada paso | El runtime contiene un bucle de consecución directa | El runtime coordina de forma separada la gestión de los bucles|
| Estado | Contexto de solicitud | Trabajo y memoria persistente | Estado Pre-rol más compartición explícita del estado |
| Responsabilidad | Una petición de transofmación | Varias responsabilidades dentro de un bucle | Responsabilidadess asignadas a roles cercanos |
| Concurrencia | Proporcionada por el código de la aplicación | Opcional en ramas internas | Separación explícita entre roles o propietarios |
| Revisión | Comprobación externa u otra llamada | Autocontrol, herramienta de comprobación o test ocultos | Rol de revision con una fuente independiente |
| Autoridad | Llamada a API de permisos | Permisos de herramientas con ámbito de un bucle | Capacidades Pre-rol y limites de delegación |
| Evaluación | Petición / Salida | Trayectorias, efectos, costes y salida | El mismo sistema mide además del traspaso, la calidad de la coordinación |
| Fallo principal | No soportado o salida incorrecta | Bucle, estado, herramientas o política de fallo | Los fallos, más la propagación y la sobrecarga de la coordinación |

## Cuándo usar un MAS

Este tipo de sistemas es útil para determinadas clases de problemas, no para todos. El punto está en decidir qué responsabilidades necesitan un contexto, una propiedad, una autoridad o ejecución separadas. Para determinar si es adecuado el uso de un MAS usamos cuatro criterios, y si cumple al menos uno, se dirá que sí es adecuado.

1. **Necesidades de especialización**. Si el problema demanda un alto nivel de conocimientos o dominio de múltiples áreas de forma simultánea.
2. **Necesidades de paralelización**. El problema se puede descomponer en tareas independientes que se pueden ejecutar de forma concurrente.
3. **Necesidades de verificación independiente**. El problema tiene gran cantidad de errores, y estos tienen que ser verificados mediante un contexto y rol que estructuralmente es diferente del agente generador.
4. **Necesidades de coordinación**. El problema necesita un enrutado de tareas adaptativo, delegación condicional o negociación entre diferentes roles.

Vamos a ver la aplicación del test de los cuatro criterios a un problema concreto: Existe una IA que lee un conjunto de documentos, extrae reclamaciones, las chequea contra fuentes externas y escribe un informe resumen. Según el primer criterio, hay tareas diferentes que pueden realizar agentes diferentes. Teniendo en cuenta el segundo: La extracción y la lectura pueden ejecutarse de forma paralela. Si miramos el tercero: se puede trasladar errores al informe final, por lo que es conveniente una verificación independiente. Y para terminar con el cuarto: el sistema es muy secuencial, por lo que parece que no es necesario. Este problema cumple **tres** de cuatro criterios, con que cumpliera uno sería suficiente, por lo que es adecuado para implementar como un MAS.

## Retos y riesgos de los MAS

El distribuir la responsabilidad de un objetivo a través de agentes diferentes introduce nuevos riesgos:

- Tiempos de espera en las conversaciones. La latencia de un proceso está determinada por el tiempo que un agente tarde en generar los tokens. dicho ritmo marcará las esperas de coordinación entre diferentes agentes. Cuando estas esperas se encadenan en una fase el proceso se degrada rápidamente. Podemos tener en cuenta las siguientes latencias:
  - En cascada.
  - Consumición y coste de tokens.

  La topología de coordinación determinará como de rápido crece este problema. El rendimiento de un MAS es un concepto arquitectónico, no un problema de la capacidad del modelo.
- La trampa del bucle infinito. La ausencia de convergencia genera este problema. En muchos casos, el bucle de refuerzo crea instrucciones bien intencionadas y los agentes optimizan para ser agradables, educados y colaborativos lo que los lleva a entrar en un Deadlock.

  Una forma de mitigar el problema es imponer límites para la ejecución: TTL, máximo numero de turnos, coste máximo para forzar terminar las conversaciones entre los agentes. Estos controles son necesarios por insuficientes.

  Los sistemas MAS robustos están diseñados para incorporar criterios de convergencia. Los agentes de control deben ser asimétricos de alguna manera con el sistema, el escalado, el voto, tomar decisiones libres o la intervención humana.
- No determinista y la pesadilla de depuración. Los LLM son probabilísticos por naturaleza. Dado el mismo prompt, contexto, herramientas, producirán salidas diferentes en cada ejecución.
  
  Depurar un MAS requiere una estructura de registros, versionado de prompts, políticas de prompts, captura intermedia de estados y de la correlación entre los límites de los agentes.

- Alineamiento y deriva en el objetivo. Una vez que medir se convierte en el objetivo, dejamos de servir para medir lo que queríamos medir. Por ejemplo, un agente que tenga que "optimizar la eficiencia" de una BBDD puede decidir borrar la BBDD, ya que es la máxima optimización posible.

  En los MAS, este tipo de fallos se pueden propagar entre los diferentes agentes. Para evitarlo en lo posible, en necesario que cada agente tenga contratos explícitos: validar entradas, salidas, y qué puede hacer de forma clara. Estos límites, los puntos en los que una gente debe parar de buscar otra salida, tienen que ser intencionados.

- Implicaciones de seguridad. Los MAS amplían los elementos que pueden sufrir un ataque. Se convierten en un vector para inyección de prompts, comprometer un agente puede dar acceso a agentes de orden superior, por lo que no podemos dar por segura nunca la comunicación entre los diferentes agentes, se puede haber comprometido. Los mensajes internos deben ser tratados como inseguros a menos que se validen de forma expresa. Es obligatorio la aprobación de un humano para todas las acciones irreversibles o de alto impacto. En las configuraciones de pruebas, las vulnerabilidad debe ser el estado por defecto, no la excepción, la seguridad debe ser tratada como una restricción de diseño desde el primer día, no un parche a aplicar después del incidente.
- Complejidad de la evaluación. Un sistema coordinado que falla es más difícil de diagnosticar que uno simple. La salida es el producto de la decision de múltiples agentes, y aislar el razonamiento de qué agente es el culpable del fallo es muy aventurado.

  Una segunda dificultad la encontramos en las regresiones locales frente a las globales. Mejorar un agente de de forma aislada puede degradar toda la tarea, porque los agentes restantes ya se habían adaptado al comportamiento original.

  Las métricas estándares no cubren este tipo de fallos en los modelos. La evaluación se debe definir en un MAS antes de que comience el control de calidad.