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

