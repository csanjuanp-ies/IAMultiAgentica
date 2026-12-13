# Principios de los Sistemas Multi-Agénticos

Un sistema agéntico combina la capacidad del modelo con un estado, herramientas, control de flujo, evaluación y una política operativa. Estas responsabilidades deben ocurrir dentro de un único bucle (agente) o se pueden dividir entre diferentes agentes y servicios deterministas.

El uso de diferentes agentes para desarrollar pueden producir el comportamiento esperado o cualquier otro, ya que no separan entre la realidad y un flujo de trabajo ordinario.

Las verdaderas cuestiones aquí son dónde reside la autoridad de decisión, cuáles efectos pueden producirse, yu cómo el sistema es controlado y limitado por dicha autoridad.

Los principios de diseño emergen de la teoría de sistemas distribuidos, investigación operativa, seguridad adversativa y experiencia en el desarrollo. Se les conoce como la arquitectura cognitiva.

El uso de esos siete principios debe ser más como una visión crítica, no como una checklist que todo MAS debe cumplir. Los límites de autoridad, la seguridad, la recuperabilidad y la recolección de suficientes evidencias para depurar y evaluar el servicio deben componer el núcleo de todo sistema. La persecución de un mismo objetivo (alineación con el objetivo) debe ser una cuestión primordial cuando se implementa un sistema con múltiples agentes en el que cada uno busca objetivos particulares para conseguirlo. El aprendizaje aparece cuando el resultado emerge del feedback. Lar modularidad y telemetría debería adaptarse al riesgo inherente. La alineación sin criterio nos arrastrará a un cuello de botella, una adaptación insegura puede desviarse del objetivo y la falta de evidencias pude hacer fallar el diagnóstico.

Los sietes principios constituyen un marco técnico-operativo diseñado para los sistemas creados, desarrollado y operados bajos condiciones adversas al escalarlos, no solo son una referencia a analizar.

> Los siete principios son elementos de ingeniería para las restricciones de los sistemas que se han descubierto por las malas.

Los principios trabajan como una cadena de dependencias: on diseño crea el siguiente. Así los limites de autonomía crea la necesidad del alineamiento colectivo, porque los agentes que pueden decidir localmente deben todavía trabajar para un resultado global. El alineamiento depende de entregas seguras, contratos explícitos y la resilencia del runtime, porque durante la coordinación es el momento en el que se puede corromper o enviar información faltante. Cualquier cambio en un sistema que se automodifica con la retroalimentación necesita un bucle de aprendizaje, y dicho bucle solo permanece seguro y estable cuando está limitado por controles de "verdad" y verificado por evaluaciones. La observabilidad y la evaluación está por debajo de todo lo anterior: es cómo el sistema conoce si la autonomía permanece dentro del ámbito necesario, se consigue el alineamiento, la recuperación funciona, se mejora la capacidad de aprendizaje y se mantienen los límites establecidos de forma segura dentro de un margen.

Un MAS es un sistema distribuido con recursos limitados antes que cualquier otra cosa. Cuando los sietes principios no se aplican entonces aparecen los fallos característicos: explosión del uso de tokens y costes; contextos degradados que crecen hasta hacer la latencia de respuesta insostenible y las respuestas sin sentido; y bajo carga, conflictos por el uso de las GPU y las API con limitación de velocidad; creación de agentes sin necesidad. Los MAS mal diseñados pueden llegar a consumir hasta 15 veces más de recursos que un agente único.

La estructura de las tareas es la otra parte del problema. La coordinación da buenos resultados en tareas descomponibles y resulta claramente perjudicial en tareas secuenciales. Un proceso se puede descomponer en tareas paralelas antes de añadir más agentes para intentar recuperarse de la sobrecarga.

## Primer principio: Autonomía limitada

La autonomía es muchas veces **mal interpretada**, en general significa "libertad paa hacer lo que tengas que hacer", en el diseño de MAS tiene un significado más parecido a:

> **La capacidad de un agente de tomar decisiones dentro de un ámbito limitado, usando la información disponible, sujeto a la resolución del objetivo global actuando bajo el rol proporcionado**.

Un agente bien "enfocado" conoce de qué es responsable, qué información tiene permitido ver, y qué decisiones caen dentro de lo permitido. La capacidad de decisión (discrecionalidad) es grande dentro del límite establecido y nula fuera de él, esto es lo que permite que un gran número de agentes trabajen en paralelo sin que cada uno se cuestione las decisiones de los demás.

La autonomía limitada es el mecanismo subyacente entre la distinción de flujo de trabajo y agente. Muchos problemas se pueden gestionar con flujos de trabajo; el uso de agentes solo se debe hacer cuando el problema requiere de decisiones en el momento de la ejecución que no se pueden anticipar.

### Por qué la autonomía es importante

Autonomía sin restricciones produce inconsistencias: los agentes son libres de decidir cualquier camino para llegar al mismo objetivo y el sistema se vuelve impredecible y difícil de depurar. Sin autonomía se genera un cuello de botella: cada decisión se debe escalar a una entidad superior de coordinación, creando un único punto de fallo, un problema de latencia y un sistema que es consistente pero frágil y poco escalable. La autonomía limitada usa límites bien conocidos y delimitados para hacer cada acción independiente predecible y escalable.

**El verificador de datos** hace esto posible. Su ámbito de ejecución, es uno de los cinco componentes de la autonomía: Evalúa de forma "permisiva" pero es estricto a la hora de transmitir: debe investigar cada elemento, evaluarlo y dar un veredicto, siendo posible que no lo almacene en la base de conocimientos. Este funcionamiento hace que el resto de la pipeline se capaz de creer en el veredicto sin necesidad de la intervención humana en cada comprobación,ya que uno y solo un agente es el encargado editar los datos. Los límites son para lo que el agente no puede hacer; eso es lo que permite al resto de agentes actuar según sus decisiones sin tener que vigilar sus movimientos.

Beneficios:

- Baja latencia.
- Mejor tolerancia a fallos.
- Rendimiento que escala con el número de agentes.

### El contrato de autonomía: los cinco componentes

La autonomía de un agente está definida por cinco componentes:

- Role.
- Objetivo.
- Estado observable. La información del agentes que es posible ver y usar para tomar decisiones por los demás.
- Ámbito de decisión: El conjunto de acciones que el agente puede realizar.
- Bucle de retroalimentación: Cómo el resultado de la decisión de un agente es devuelto al sistema para el siguiente ciclo.

![Componentes](img/02/01_tabla.png)

Cada agente opera de forma autónoma con los límites que se le hayan establecido, el sistema monitoriza mediante la retroalimentación y detecta cuando estos límites hay que ajustarlos.

### Buenas prácticas

1. Compromiso en el diseño. Hay que escribir el contrato de autonomía del componente antes de la implementación y desencadenantes de escalado explícitos así como el destinatario.
2. Generar variabilidad entre los agentes con el mismo rol, frecuencia de escalado y toma de decisiones diferente. Por ejemplo, 10% de varianza y un 2% en el escalado de diferencia. Estos valores no son una constante, son un ejemplo.
3. Señal de fallo. Realizar acciones diferentes para entradas similares, o cuando las tasas de escalada se desvían muy por debajo o por encima del rango previsto.
4. Primer diagnóstico: Almacenar los registros de los agentes e investigar lo que el agente observa, decide y promociona frente a lo requerido por su contrato.

#### Ejemplo

El contrato va más allá de la figura del asistente de investigación habitual: pensemos en alguien que propone experimentos dentro de un flujo de trabajo de investigación científica.

- **Función**: Proponente de experimentos.
- **Objetivo**: diseñar experimentos que permitan distinguir entre hipótesis contrapuestas.
- **Estado observable**: resúmenes de la bibliografía, resultados de experimentos anteriores, historial de debates del equipo.
- **Ámbito de decisión**: proponer y llevar a cabo experimentos (hasta 10 por semana); escalar el asunto si se requiere una metodología novedosa o si el experimento afecta a sistemas físicos, biológicos, financieros o que impliquen sujetos humanos.
- **Retroalimentación**: ¿estaban bien diseñados los experimentos propuestos? ¿Aclararon los resultados la hipótesis?

Dentro de estos límites, el agente revisa la bibliografía, propone experimentos y los lleva a cabo sin tener que esperar un permiso cada vez, mientras que el límite máximo evita la experimentación descontrolada y los enfoques novedosos se remiten a una revisión humana. El contrato tiene la misma estructura que el del verificador de datos; solo cambian el rol, el alcance de la decisión y las señales de retroalimentación para adaptarse al ámbito.

### El contrato en un equipo

El contrato tiene el ámbito de agente, pero qué pasa cuando implementamos un MAS y el conjunto de contratos depende en cómo los agentes se tengan que coordinar entre sí. Según esta premisa aparece la siguiente clasificación:

![Componentes](img/02/02_tabla.png)

El alcance limitado se mantiene en ambos niveles de coordinación, lo que permite contar con equipos autónomos cuando el tráfico entre los agentes es bajo y sistemas coordinados cuando es alto; Un alcance amplio diverge cuando el tráfico es bajo y genera deadlocks cuando la necesidad de autoridad es elevada.

La fila superior, es la base a implementar, no el techo: la primera dimensión permite participar en el proceso, pero no elige entre especialistas en paralelo y un flujo de trabajo secuencial; esa decisión corresponde a la segunda dimensión.

## Segundo principio: Alineamiento colectivo

La autonomía es necesaria pero no suficiente: la inteligencia individual de un agente no garantiza la coherencia colectiva. Un agente se puede comportar de forma óptima con un ámbito local pero puede producir un resultado sub-óptimo o incoherente de forma global. Los mecanismos de alineamiento se tienen que diseñar de forma explícita para el problema.

### El problema principal: razonamiento local, incoherencia global

El alineamiento explícito define qué información debe seer compartida, cuando se debe compartir información, an quién debe revisar qué antes que la salida global se genere. El alineamiento (o correlación) no aparece de forma automática: la revisión entre pares y la revisión son procedimientos creados para convertir el trabajo, racional a nivel local, de los especialistas en un todo coherente y ninguno de los dos se lanzan de forma automática.

### Diseño de la coordinación

El hecho de diseñar esa coordinación dio lugar a una decisión que el fracaso por sí solo no había logrado: dónde recae el control. En un orquestador central que tiene y plan y dirige a los demás o los agentes se coordinan entre ellos de forma autónoma.

Centralizar el plan nos proporciona coherencia y control pero concentra todo el trabajo y el contexto en un único sitio; mantener la coordinación entre pares genera más flexibilidad y resiliencia pero multiplica el contexto que cada agente tiene que mantener para estar alineado.

La coordinación también conlleva un coste que ninguna de estas organizaciones tiene en cuenta: el vínculo a través del cual los agentes confían en los resultados de los demás es un vector de ataque. Por lo tanto, una coordinación más estrecha amplía el margen de maniobra que tiene un resultado sesgado o corrupto de elevarse a los demás y a la salida final: la paradoja de la confianza.

### Resolución de conflictos

Cuando un agente está en desacuerdo, el sistema necesita un protocolo:

- **Voto**. La mayoría gana.
- **Voto ponderado**.
- **Arbitraje**. Un juez externo (generalmente humano) desempata.
- **Escalado**.
- **Solución en caso de fin de tiempo**. Si no se alcanza un consenso dentro de unos límites temporales, el sistema realiza una acción por defecto,como un estado de mantenimiento o escalado.

### Buenas prácticas

La alineación se ha convertido en un elemento de ingeniería una vez que el protocolo de coordinación sea explícito

1. Compromiso en el diseño. Define qué cruza los límites entre los agentes, cuando una agente se sincroniza, quién revisa antes de aceptar los datos, cómo se resuelve un conflicto, o cuando es más favorable un orquestador central, pares, o uno híbrido; si se registra con consistencia, responsabilidad y con tolerancia a fallos se sacrifica el diseño.
2. Señal de tiempo de ejecución. Estas señales nos indican cuando el protocolo nos está llevando a lla coherencia o simplemente añadiendo más tráfico.
3. Señal de fallo. Los agentes generan de forma local salidas plausibles que no se pueden reconciliar en una salida coherente final.
4. Primer diagnóstico: Reconstruir la decisión de cada agente de forma local, verificar el estado que se comparte, el protocolo de traspaso, la revisión realizada, las fallas temporales, y las reglas conflictivas que se han ejecutado durante la traza.

Cada mecanismo presentado aquí asume que los agentes se están coordinando y todavía siguen respondiendo.

## Tercer principio: Resiliencia

La **Resiliencia** es la capacidad del sistema para mantener el comportamiento de forma aceptable durante la ejecución y con entradas inesperadas, fallos parciales, salidas degradadas o condiciones adversas. Se trabaja en una escala de tiempo de segundos a minutos; la cuestión responde a **"¿puede el sistema mantener su funcionalidad ahora mismo?"**.

El caso más llamativo en un MAS: una agente que agota el tiempo de espera, una herramienta que devuelve un error o un proceso de orquestación que se reinicia, todos ellos responden a los mecanismos control, reintento, redundancia y re-asignación de roles de la misma manera que lo hace el sistema distribuido subyacente.

Existe un problema específico de los MAS, el fallo silencioso: Un agente informa de algo correcto, y todos los agentes que hay por debajo lo creen, aunque la salida es errónea. No hay ningún error que registrar, porque el error es la propia respuesta: una respuesta generada, bien estructurada y expresada con seguridad, que no da ninguna pista de que sea errónea. El siguiente agente, no tiene nada que objetar, hacer y pasa el resultado incorrecto a la siguiente etapa, y sin darnos cuenta el error se ha propagado a través de múltiples etapas y genera una salida que al leerla parece coherente pero es errónea y es muy difícil comprobar si no tenemos el registro completo.

> La disciplina de la resiliencia en un MAS consiste en negarse a considerar que un contenido es cierto solo por el hecho de haber llegado.

El sistema MAST recopila los fallos que pueden producirse en un MAS a nivel de diseño, coordinación y verificación de fallos, sin que ningún componente se pare. La taxonomía de TRAIL (benchmark de inteligencia artificial) distingue los errores de razonamiento y planificación de los de ejecución.

### El fallo silencioso y los tres modelos

El fallo silencioso no es monolítico. Un agente durante la ejecución genera y mantiene tres modelos internos: un modelo para **la tarea**, un modelo para **sus pares**, y un modelo para **él mismo**. El agente actualiza cada uno de estos modelos por turnos y puedo equivocarse en cualquiera de ellos sin que se detecte ningún error.

Los tres modelos y los fallos:

- Fallos en el modelo de tarea. El modelo de lo que el agente se supone que debe hacer falla, decae o estuvo mal desde el principio. En un MAS el contrato es una propuesta y cada intercambio es libre de interpretarlo, así pues, lo que antes detectaban los compiladores es ahora una propiedad en tiempo de ejecución derivada de la propia interpretación de la entrada por parte del agente.

