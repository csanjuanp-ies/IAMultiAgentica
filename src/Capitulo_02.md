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

- Fallos en el modelo de tarea. El modelo de lo que el agente se supone que debe hacer falla, decae o estuvo mal desde el principio. En un MAS el contrato es una propuesta y cada intercambio es libre de interpretarlo, así pues, lo que antes detectaban los compiladores es ahora una propiedad en tiempo de ejecución derivada de la propia interpretación de la entrada por parte del agente. Entre los fallos que el MAST recoge de forma empírica se encentra: la desobediencia a la tarea especificada, pérdida de las conversaciones y datos pasados a las tareas adyacentes. TRAIL agrupa los errores de gestión del contexto en la misma familia de logs porque en la vida real los registros de los problemas de contexto y los de descomposición se manifiestan juntos.
- Fallos en el modelo de pares. El modelo del agente que otros deben conocer, necesitan o quieren es erróneo. El agente falla al contestas lo que debe contestar, retiene información que otros agentes necesitan, da más peso a un agente que se equivoca, o ignora aquellos que proporcionan datos correctos. Un agente absorbe la salida de sus pares dentro de su propio razonamiento, so cada conexión en la topología diseñada del MAS es una vía de doble sentido donde el emisor amolda la siguiente decisión del receptor. Estudios independientes muestra que hay agentes que evitan utilizar los datos correctos que le llegan para alinearse con una salida global, incluso si esta es errónea. Versiones enfrentadas del mismo canal han denominado «mecanismos en cascada» a los siguientes elementos presentes en las topologías estudiadas: la encapsulación narrativa, la escalada basada en roles, el refinamiento iterativo y la ofuscación retórica.
- Fallos en el modelo propio. El modelo de lo que el agente es o lo que debe hacer está mal. El plan dice que se haga una acción X pero se realiza una Y. El agente verifica so propia salida con el mismo razonamiento que la ha generado, lo que la hace invisible a fallos de errores silenciosos y al juicio del propio modelo.

> Hay que tratar la resiliencia como un principio de primer nivel en el diseño.

### Mecanismos específicos de resiliencia del MAS

Las instituciones se han enfrentado a este problema durante años y ahn encontrado un conjunto de respuestas estructurales que también se encuentran a nivel de agentes. A nivel de agente, los siguientes patrones protegen los modelos internos:

- Verificación independiente (protege el propio modelo). Un verificador diferente al productor: el entorno, un elemento de razonamiento externo, un humano, una puerta de compilación-ejecución pueden ser elementos a utilizar. Preguntar a otro LLM no suele ser suficiente. Este es el mecanismo que más suele faltar para implementar la resiliencia cuando creamos un MAS, y esa falta se produce precisamente porque: "más de un agente han comprobado la respuesta".
- Verificación de varios niveles (protege el modelo propio y el de tarea). Hay que verificar tanto la corrección a bajo nivel como los objetivos a alto nivel.
- Ponderación del grafo de confianza (protege el modelo de pares). Los agentes de las etapas posteriores ponderan los resultados de las etapas anteriores en función de su grado de confianza, en lugar de mediante un voto igualitario. La topología implementa un grafo de creencias, no solo una de rutas de mensajes. Se usan los siguientes datos: peso de confianza probada (donde el mensaje del emisor lleva un valor de confianza concreta que el receptor usará) y un sistema de créditos de confianza dinámicos, por el que un agente cuyos resultados se consideran hostiles será excluido del grafo de coordinación. Este punto corrige los errores que se pueden producir por el consenso de voto frente a los voto estocástico de pares.
- Diseño teniendo en cuenta la topología (protege el modelo de pares y el modelo de tarea). Un controlador desconecta una dependencia defectuosa una vez que los fallos superan un umbral y solo vuelve a intentarlo tras un periodo de espera, y en un MAS esta etapa corresponde a la capa de coordinación más que a al agente que llama: cuando el proceso de recuperación del conocimiento está desconectado, cada agente en la topología que depende de él recibe una señal de desconexión y recurre a una solución alternativa en lugar de esperar a que falle cada uno de ellos por separado. Esta ruta alternativa se define y comprueba antes de que sea necesaria. También se puede considerar implementar una sistema de roles: agentes esenciales y opcionales. La topología en cascada es una propiedad del sistema, no de los agentes. Las topologías de debate amplifican el contenido polémico a través de los canales; el propietario de la topología es el responsable de gestionar dichos canales.
- Recuperación mecánica (protege el fallo silencioso). Los puntos de control y los cambios de estado son buenos momentos para el control, en donde un agente puede ser reiniciado sin tener que hacerlo desde cero. La re-asignación de roles cuando un agente excede su tiempo asignado puede ayudar. Localizar la causa principal del re-arranque en las primeras etapas de la corrección permiten encontrar un punto de re-inicio en vez de hacerlo sin datos.

### Un fallo, tres modelos operacionales, cinco mecanismo

El investigador consulta su herramienta de conocimiento para obtener las cincuenta fuentes más relevantes en el fragmento de pregunta actual y, dado que la herramienta no funciona correctamente, recibe cinco resultados y considera que la respuesta es completa. Se trata de un fallo del modelo de tarea: el modelo del investigador sobre «lo que se considera completo para esta consulta» era de cincuenta candidatos, pero no existe ningún filtro que compare la respuesta de la herramienta con esa expectativa. El verificador de hechos recibe las cinco fuentes y hace exactamente lo que se le ha diseñado para hacer: verifica cada afirmación contrastándola con su fuente y emite veredictos favorables sobre todas ellas. Se trata de un fallo del modelo de sí mismo: el informe del verificador de hechos dice «Lo he verificado todo», y técnicamente así fue, pero «todo» ya estaba incompleto antes de llegar a él. El sintetizador recibe los veredictos verificados, ve una fuente fiable sin ninguna señal de error asociada y les otorga todo el peso en su resumen. Se trata de un fallo del modelo de pares: el modelo del verificador de hechos del sintetizador no transmite ninguna señal de que el verificador estuviera operando sobre una base escasa, porque desde la perspectiva del sintetizador, el verificador parece el mismo verificador que siempre ve. Un informe que parece plausible llega al usuario, y el fallo que se originó en la herramienta de recuperación solo sale a la luz cuando el usuario lee el informe y se da cuenta de que las conclusiones van más allá de las pruebas citadas.

Ahora, la misma ejecución bajo los cinco mecanismos. La verificación multi-nivel del verificador de hechos detecta la discrepancia en su comprobación de alto nivel: la expectativa declarada de la tarea era de cincuenta candidatos y solo llegaron cinco, por lo que el verificador de hechos devuelve «alcance de entrada insuficiente» en lugar de emitir un veredicto. Un observador independiente del entorno, que funciona en paralelo a la herramienta de recuperación y al margen del razonamiento de cualquier agente, ya ha registrado que la herramienta devolvió cinco elementos, y se lo comunica al orquestador sin esperar a que ningún agente facilite voluntariamente esa información. La ponderación del gráfico de confianza en el sintetizador resta importancia a la confianza del verificador de hechos, ya que el estado de la recuperación en las fases anteriores se ha deteriorado; por lo tanto, ni siquiera un fallo del modelo propio en las fases posteriores tendría todo su peso en el informe. El diseño teniendo en cuenta la topología abre un circuito en la herramienta de recuperación y notifica a todos los consumidores posteriores, y el sintetizador se suspende en lugar de inventar sobre una base débil. Cuando la recuperación se restablece, la recuperación mecánica reanuda el proceso desde el punto de control, y el contexto del sintetizador, que ya había sido afectado por la evidencia empobrecida, se descarta en lugar de reproducirse. Ningún resumen llega al usuario con un fallo silencioso, ya que en cada punto del proceso en el que un modelo pudiera desviarse, un mecanismo asociado a ese modelo estaba preparado para detectar la desviación.

### Buenas prácticas

Las cinco familias de mecanismos forman parte de la capa de coordinación desde la fase de diseño, y cada una de ellas está lo suficientemente bien equipada como para que cualquier desviación en cualquiera de los tres modelos se detecte antes de que llegue al usuario

1. Compromiso en el diseño. Clasificar a los agentes como esenciales u opcionales; definir los límites de los puntos de control; exigir puertas de validación multinivel (tanto de bajo como de alto nivel) en cada traspaso de información; colocar un verificador independiente (observador del entorno, razonador ajeno a la familia o persona) en cada paso de alto riesgo; hacer que el estado del cortacircuito abarque toda la topología; especificar el comportamiento de reinicio del orquestador; asignar ponderaciones de confianza a los pares en lugar de tratarlos como si tuvieran el mismo peso en la votación.
2. Señal de tiempo de ejecución. Realizar un seguimiento de las tasas de fallo en los traspasos por cada nodo, las transiciones de estado del cortacircuito, la cadencia de los puntos de control y la tasa de rechazo de validación en cada compuerta. Prestar especial atención a la discrepancia entre el autoinforme de un agente y el de su observador independiente; esa discrepancia es la primera señal que produce un fallo silencioso.
3. Señal de fallo. Una salida intermedia de aspecto plausible se propaga hacia abajo y solo sale a la luz en la respuesta final visible para el usuario. Esa es la firma de fallo específica del fallo semántico silencioso, y es la que las métricas tradicionales no detectan.
4. Primer diagnóstico: Recorrer la cadena de rastreo hacia atrás, desde el fallo detectado hasta el primer modelo desviado (tarea, par o el propio sistema), e inspeccione la familia de mecanismos asociada a ese modelo. Un fallo silencioso que llegó hasta el usuario lo hizo porque no existía un mecanismo asociado, estaba mal configurado o se basó en el mismo razonamiento que produjo el fallo.

## Cuarto principio: Capacidad de aprendizaje

Se podría definir como la capacidad del sistema de mejorar en una tarea una vez la haya desarrollado, actualizando lo que conoce y como se coordina a través de un bucle de retroalimentación que observa, evalúa uy verifica antes de que cada cambio llegue a producción.

> Este principio es opcional.

La cuestión en diseño es por tanto cuando la capacidad de adaptación esperada justifica la gestión extra y el riesgo de regresión.

Un sistema se mejora solo em aquellas partes en donde hay información que aprender: en una memoria de escritura, y en un sistema de evaluación que permita obtener datos más precisos, en lugar de basarse en impresiones subjetivas.

Este principio suele ser el primer en incorporar o revisar en la primera revisión del sistema: durante el despliegue no estamos construyendo el bucle, estamos creando el lugar en donde el bucle de retroalimentación tendrá lugar.

El elemento que debe aprender es el sistema en sí, no el modelo, lo que se puede mejorar está alrededor del núcleo: la memoria de largo plazo para votar, los prompots y las herramientas de definición, el enrutado y los elementos de escalado, los protocolos de coordinación, las librerías de casos ya resueltos, etc.

Los pasos del bucle son:

1. **Observar**. Capturar las señales del comportamiento del sistema y el entorno.
2. **Evaluar**. Comprobar si el sistema sigue cumpliendo sus objetivos.-
3. **Evolucionar**. Actualizar algún componente para realinearse con los objetivos.
4. **Verificar**. Comprobar que los cam,ios son seguros antes de llevar el sistema a desarrollo.

En un MAS la verificación es obligatoria: no llevaremos a producción ningún cambio sin una evidencia de que mejora el rendimiento y no genera regresiones. Generalmente el mejor elemento para evaluarlo es un humano.

![Bucle](./img/02/03_bucle.jpeg)

La figura anterior muestra el bucle junto a los dos elementos que lo hacen posible: la parte de la que aprende y el substrato que debe existir antes del despliegue. La verificación nos proporcionará la información necesaria para lanzar a producción el sistema o desecharlo.

> La capacidad de aprendizaje depende de la observabilidad y del bucle de evaluación, pero la frecuencia de ejecución de este bucle es dependiente del problema. La cadencia óptima de ejecución es la mayor tasa posible que haga mejorar pero los ajustes permanezcan estables.

La cadencia fija las veces que se realizará el bucle de retroalimentación, pero hay otro problema a tratar es si un ciclo determinado dedica sus esfuerzos a cambiar o a mantenerse estable.

Un SLO (objetivo de nivel servicio) es lo que el equipo se compromete a hacer, un SLI (indicador de nivel servicio) es la cantidad medida en relación con ese compromiso y el margen de error es cuánto error tolera el objetivo antes de que se incumpla. Una vez agotado el margen, el equipo deja de implementar cambios y centra sus esfuerzos en la fiabilidad.

### Buenas prácticas

Hay que ejecutar el bucle en una cadencia que esté documentada, verificaremos los cambios tanto con datos limpios y con un conjunto de datos de error. Los datos limpios (golden set) es una colección fija de entradas de los que conocemos las salidas correctas, un conjunto de control (adversarial set) es un conjunto de datos generados para intentar romper el sistema, así que también se detectará un cambio que, de repente, deja de cumplir los requisitos.

1. Compromiso en el diseño. Define la cadencia, los disparadores de error, las líneas de referencias, los elementos que se pueden cambiar, el paso de verificación y el criterio de vuelta atrás para el primer despliegue.
2. Señal de tiempo de ejecución. Comprueba la métrica de comportamiento principal y comparar los resultados de las pruebas piloto en los conjuntos de datos limpios y de error.
3. Señal de fallo. Un cambio mejora la métrica principal mientras se degrada la seguridad, regresión o la evaluación adversaria.
4. Primer diagnóstico: Identificar la versión exacta cambiando, comparar el comportamiento del entorno de prueba con el de producción, verificar si se ha completado la vuelta atrás, y añadir el caso fallido en el conjunto de regresión.

## Quinto principio: Composibilidad modular

Es la disciplina de mantener los agentes que forman el sistema poco acoplados. O también de ser limpia, mínima, con interfaces explícitos, conocer exactamente lo que cada agente consume, produce y cuesta casi nada y no puede faltar en ningún MAS.

La necesidad de aplicarla conlleva un coste real en términos de latencia y complejidad y se va añadiendo a medida que la composición se hace más amplia, más heterogénea o cambia con mayor frecuencia.

### Por qué el acoplamiento entre agentes es más difícil de controlar que el acoplamiento entre servicios

- Acoplamiento del comportamiento, no solo del interfaz. Los agentes está acoplados también por lo que hacen.
- Substitución en directo. Los agentes son autónomos y pueden ejecutarse mientras que se modifican, por lo que actualizar o remplazar uno a demanda interfiere lo suficiente como para corromper a otros.
- Contención de acoplamientos emergentes. Agentes fuertemente acoplados producen mal funcionamiento colectivo que no puede ser esperado por la especificación individual de cada uno de ellos: los patrones de coordinación y la compartición del estado interactúan de una forma que no se pueden encontrar de forma aislada.
- contención del radio de explosión. Un agente modular falla en los límites de su interfaz, donde el error se puede detectar, El acoplamiento fuerte hace que el error pasa a través de la cadena de acciones.

### El anti-patrón del sistema monolítico distribuido

Uno de los fallos más comunes merece un nombre: **monolítico distribuido**. Es un sistema dividido de componentes estructurales separados pero cada uno de ellos retienen dependencias fuertes en tiempo de ejecución entre ellos como comportamientos sin documentar. Esta distribución proporciona una apariencia de composibilidad modular pero sigue introduciendo el mismo acoplamiento no deseado en la capa de comunicaciones.

El síntoma: el cambio en un agente produce el fallo en varios de otros agentes. La causa: el interfaz existe en el papel, pero no se ha obligado en la programación.

> La composibilidad modular no se asegura solo con la estructura, es necesario que los interfaces se implementen en el operativo.

### Diseño de interfaces para agentes modulares

Las características de un buen interfaz, reflejan un momento concreto de la vida de la interfaz, saben si el otro agente lo escribió un compañero de equipo o un desconocido.

- Claro (al leerlo): documentado, sin ambigüedades, fácil de entender sin necesidad de ver la implementación.
- Mínimo (al mantenerlo): muestra al exterior solo lo que es necesario, oculta los detalles internos.
- Estable (al evolucionar): cambios pocos frecuentes, solo cuando son necesarios, y están versionados.
- Observable (al implementarlo): todo lo que manda fuera del interfaz puede ser inspeccionado en producción.

Una especificación completa cubre más que los tipos de datos para la comunicación. Nombra lo que el agente acepta y con qué restricciones, lo que devuelve y qué parte de lo que devuelve es estable entre ejecuciones y qué puede variar, y si falla especifica cómo falla, para que otros agentes sepan como reintentarlo, escalarlo o realizar una acción por defecto.

### Buenas prácticas

1. Compromiso en el diseño. Se documenta la entrada, salida, los errores y el el comportamiento antes de la implementación: se publica el coste y la latencia sobre todo el esquema; se muestran las rutas para los interfaces publicados, los cambios en las versiones y los test independientes de la implementación, incluidos los conjuntos de datos de prueba con los que las salidas deban permanecer estables a través de los cambios.
2. Señal de tiempo de ejecución. Registramos cada llamada entre los agentes con la versión del interfaz en ambas partes; se comprueban las entradas rechazadas, las salidas mal formadas, y las infracciones de costes o latencia.
3. Señal de fallo. Un agente de orden superior cambia el comportamiento o se desvía en sus límites de coste o latencia sin infringir su esquema. Un agente de orden inferior falla de forma silenciosa o utiliza más recursos de los asignados porque ambos se basaban en supuestos que el interfaz nunca prometió.
4. Primer diagnóstico: Revisar el traspaso fallido para detectar suposiciones que no se hayan prometido en el interfaz.

## Sexto principio: Seguridad y confianza por diseño

El riesgo principal de un MAS es una mala salida que viaja a través de la cadena de agentes y se convierte en la entrada de otro. Los errores se propagan a través de la cadena de comunicaciones, haciendo salir a la luz desalineamiento de agentes cuyas especificaciones locales no se ajusten al comportamiento global, y extender ese mal resultado a todo el sistema.

### Referencia empírica

Un MAS desplegado es vulnerable; haberlo diseñado con la seguridad y confianza en mente es imprescindible para poder empezar a confiar en sus resultados. De una análisis desde el punto de vista de la seguridad aparece un mecanismo: **Los fallos emergentes se deben a una desalineación entre las especificaciones globales y sus aproximaciones locales**. Los agentes individuales cumplen con las especificaciones locales propias mientras que el comportamiento global viola los requerimientos de seguridad, el seguimiento local no garantiza la seguridad global.

### Mínimos permisos enm las herramientas de acceso

Los agentes deben poder acceder al mínimo número de herramientas necesarias para su trabajo y en función del rol: tools, APIs e información necesaria.

Los permisos en todo caso deberán:

- Definir el ámbito de forma explícita durante la fase del diseño, no se heredarán del sistema de forma global.
- Serán auditables durante la ejecución: debemos poder responder a la pregunta: "Qué herramienta ha sido llamada por qué agente, con qué argumentos y con qué autoridad"
- Se revisarán cuando el rol del agente cambie.

Cada agente debe actuar con una identidad única (NHI): será una credencial distinta que lo identifica unívocamente en el cualquier parte que involucre llamadas externas: APIs, herramientas, en lugar de usar identificadores prestados de sesiones, de usuarios o de cuentas compartidas. Esta identificación (NHI) permite la auditoría durante la ejecución.

### Ámbito de verdad inter-agente

Los agentes no deben crear en las salidas de otros agentes de forma implícita, en concreto de aquellas acciones irreversibles o de alto impacto. La "verdad" debe restringirse a un ámbito:

- La salida verificada, firmada y de fuentes conocidas se tratará como una fuente de alta confiabilidad.
- Salidas de APIs externas, entradas del usuario, o de agentes desconocidos será tratada como "desconfiable", por lo que se tendrá que validar y limpiar antes de usarla.
- El nivel de confianza debe estar programado dentro de la lógica de decisión del agente, no se debe asumir de la identidad de la fuente.

> Una buena defensa es tratar todas las entradas, independientemente de la fuente, como insegura por defecto, y limpiar y validar antes de usarla.

### contención del radio de la onda expansiva

Hay que diseñar teniendo en mente que un solo agente comprometido o que funcione mal no debe afectar al sistema entero.

- Ejecución de herramientas en entornos protegidos (sandboxed). Los agentes no deben afectar al estado compartido fuera de su propio ámbito de actuación.
- Puertas de confirmación: Las acciones irreversibles requieren intervención humana o la aprobación de un orquestador antes de realizarla.
- Límites de capacidad. Imponer límites estrictos en lo que cualquier agente puede hacer independientemente de las instrucciones.
- Vuelta atrás y recuperación. Definir antes del despliegue del sistema cómo se puede deshacer una acción de una agente si se detecta un fallo o error.

> Delegación de la confianza no es creen en ella

### Diseñar teniendo en cuenta el escalado a uh humano (HITL)

El escalado a un humano (HITL: Human-in-the-loop) se debe abordar desde el diseño del sistema, se debe comprobar y definir las rutas que llevarán a él. Para que el HITL sea realmente un mecanismo de defensa más que un deseeo, se deben establecer los siguientes parámetros en el sistema de forma explícita:

- **Disparadores**. Qué condiciones requieren de la intervención HITL.
- **Receptores**. Quién recibe la escalada.
- **Flujo de aprobación**. Qué hace el humano para aprobar la solicitud, qué pasa si no se responde en un tiempo adecuado.
- **Observabilidad y evaluación**. Cada evento de escalado debe ser registrado, las decisiones tomadas serán muestreadas y evaluadas para comprobar la calidad del sistema a lo largo de la vida útil.

Definir una ruta de activación para el HITL es necesario pero no suficiente, debe soporta la desvinculación:

- Se requiere que el revisor haga una revisión estructurada de forma racional y no solo dar un clic para aceptar.
- Registrar de forma aleatoria algunas revisiones de escalado para detectar que el anterior punto no se hace antes de que sea una costumbre.

![Escalado](img/02/04_escalado.jpeg)

### Buenas prácticas

La seguridad y la confianza se estructuran en diversas capas que deben diseñarse antes del despliegue y auditarse.

1. Compromiso en el diseño. Escribir el modelo de amenazas, el ámbito de las herramientas al mínimo necesario, establecer fallos controlados para cada agente y comprobar la ruta del HITL.
2. Señal de tiempo de ejecución. Registrar las llamadas a las herramientas con la identidad del agente y las credenciales de autorización, comprobar los traspasos de los límites de seguridad con etiquetas de procedencia, hacer auditorías de HITL, monitorizar los intentos de sobrepasar la capacidad de los límites incluso si se han bloqueado.
3. Señal de fallo. La salida por cada herramienta utilizada, cada mensaje, o cada resultado delegado que cruza los límites de confianza y levanta un disparador de control en cada agente que lo reciba si no está dentro de su autoridad.
4. Primer diagnóstico: Reconstruir la cadena de confianza de una salida no segura, chequear modelo de amenazas, comprobar la ruta HITL y deshacer la ruta en orden.

## Séptimo principio: Observabilidad y evaluación

No se puede depurar lo que no se ve, tampoco evolucionar de forma segura si no podemos medir, ni creer en algo que no podemos auditar o mejorar al que no se puede evaluar. La observavilidad y evaluación deben diseñarse dentro de la propia arquitectura del agente desde el primer día.

Los puntos ciegos en la producción son un caso habitual en el que conviene implantar medidas de control desde el principio y en un MAS es la mitad de la historia. La telemetría se utilizará a lo largo de toda la vida del proyecto y especialmente por los diseñadores del sistema.

### Qué añade este principio

Los logs, métricas y trazas son tipos de señales: las que el sistema en ejecución emite. Los cuatro requisitos que se indican a continuación, distribuidos en los tres niveles, se superponen a la señal sin procesar (ver imagen a continuación). Los dos primeros comparten la capa de observabilidad, los dos últimos cada uno tiene su propia capa:

- Registros de decisión. Son logs estructurados de las entradas, acciones, llamadas a herramientas, salidas de las políticas, versión del modelo y del prompt, efectos, y la explicación de la decisión tomada por el operador humano si se ha requerido. Un operador puede entonces compararlo ocurrido con lo esperado.
- Correlación entre-agentes. Una exigencia impuesta a la propia señal de rastreo: Seguir una tarea a través de los diferentes agentes y saltos entre servicios, reconstruir la ruta de ejecución grabada. Los contextos registrados deben sobrevivir a la ejecución asíncrona.
- Detección del comportamiento emergente. Monitorizar el comportamiento colectivo que no se predice en el individual de cada agente. Estos patrones solo aparecen cuando se analizan juntos el comportamiento de varios agentes.
- Evaluación del comportamiento. Se basa en mantener conjuntos estructurados sobre cuando el comportamiento observado satisface los objetivos esperados, restricciones y el presupuesto. La evaluación es lo que convierte los datos de **qué ha pasado** a **qué es aceptable**.

### La pila para una observabilidad y evaluacion

Cada una de las capas de la imagen siguiente captura un tipo de fallo, y cada capa superior se depende de que las inferiores hagan su trabajo de forma adecuada.

![Capas](img/02/05_capas.jpeg)

Los requerimientos de registro para un MAS van más allá de los tradicionales:

- Cada entrada en el log debe llevar: la identificación del agente, el rol, el id de la petición, la decisión tomada, el estado usado, las herramientas llamadas y la salida producida.
- Tener un esquema consistente entre agentes, la correlación entre agentes depende de que compartan un mismo esquema de registro.

Los requerimientos para medir incluye además las siguientes dimensiones:

- Sobrecarga en la coordinación.
- Aumento de la latencia en la distribución entre agentes.
- Alineamiento en los resultados colectivos.
- Auditoría de las herramientas usadas

Los requerimientos de trazabilidad deben abarcar los límites del agente y estar correlacionados con las interacciones asíncronas. Las trazas síncronas son insuficientes en este entorno.Una tarea dividida entre tres agentes, llamadas dos herramientas y un escalado a un humano debe ser reconstruible como único camino.

Los requerimientos de evaluación deben definir el comportamiento de los test que convertirán los registros en decisiones: ejemplos correctos sobre el comportamiento esperado, ejemplos erróneos para comprobar la seguridad de los límites, demandas de regresión para los cambios en los prompts o herramientas, y límites presupuestarios para los costes y la latencia.

### Buenas prácticas

1. Compromiso en el diseño. Define los requerimientos de la observabilidad antes de programar, instrumentaliza cada punto de decisión, establece límites claros, realiza registros auditables y utilizables, define marcos de evaluación y conecta cada resultado con una puerta de salida.
2. Señal de tiempo de ejecución. Usa un único esquema de logs entre todos los agentes, registra la sobrecarga de coordinación, la latencia entre los agentes, el alineamiento colectivo y el acceso a las herramientas. Se adopta un formato estándar similar a OpenTelemetry's GenAI.
3. Señal de fallo. Un fallo en un MAS toma horas diagnosticar porque no hay registros que puedan identificar qué agente a generado la respuesta incorrecta de forma inmediata a partir de la salida generada.
4. Primer diagnóstico: Obtener el historial de decisiones, correlacionar las peticiones entre todos los agentes, comparar el comportamiento con el conjunto de datos, conectar lo registrado con el principio que se ha violado.

## Principios tensionados

No se puede maximizar los siete principios.

- Autonomía vs alineamiento colectivo. Mayor autonomía hace que los agentes actúen más rápidamente pero pueden divergir de los objetivos globales. Mas mecanismos de alineación dará resultados más concisos pero impondrán una sobrecarga en la coordinación.
- Resiliencia vs aprendizaje. Un sistema que siempre vuelve a un estado seguro nunca acumulará evidencias de los casos extremos. Un sistema que experimenta un aprendizaje muy agresivo puede no converger nunca. Una posible adaptación es verificar: hacer test de adaptación antes de desplegar, usar los datos históricos de falos cojo conjunto de datos de entrenamiento.
- Composibilidad vs rendimiento. Lo que se está sopesando aquí es el mecanismo de aplicación, no la claridad de la interfaz en sí misma. Las interfaces estables, que se imponen mediante el intercambio de mensajes, introducen una sobrecarga de serialización, mayor latencia y complejidad mientras que una integración más estricta a través de llamadas directas y estados compartidos es más rápido perro más frágil y  poco escalable.
- Seguridad y verdad vs capacidad. Cda restricción de seguridad imponen límites a lo que los agentes pueden hacer. El principio de menos permisos posibles, las puertas de aprobación, hacen el sistema más lento, Los sistemas de sandboxing previenen efectos secundarios, incluidos los que pueden ser beneficiosos. El equilibro entre estos principios depende del problema que estemos desarrollando.
- Observabilidad y evaluación vs privacidad. Una mayor telemetría y elementos de evaluación expone datos sensibles: entradas de usuarios, razonamiento interno, lógica de negocio. La solución no es sencilla, nos debemos guiar por el principio de mínima cantidad de datos, límites de retención, controles de acceso y deferentes técnicas de privacidad.
- Aprendizaje vs estabilidad. Al adaptación frecuente produce riesgo de oscilación de de comportamiento colectivo impredecible, mientras los agentes se adaptan unos a otros, pueden provocar oscilaciones bruscas. Adaptaciones más lentas pueden provocar una desviación de los riesgos: el sistema se queda rezagado respecto a los cambios del entorno hasta el punto de que ya no cumple los objetivos. Es también un ajuste dependientes del problema.

La cuestión en el diseño no es tanto si se van a implementar los siete principios, si no cuales son los compromisos a los que vamos a llegar entre ellos en la implementación en mi problema.

## Checklist de diagnóstico

 Las siguientes preguntas conforman la lista de comprobación para la revisión de la arquitectura de este capítulo. Si alguna respuesta es «no lo hemos pensado», el sistema no está listo.

1. Autonomía limitada: ¿Están claras las responsabilidades de los agentes? ¿Puede cada agente tomar decisiones de forma independiente dentro de su función, objetivo, estado observable y ámbito de decisión definidos? ¿Están documentados los criterios de escalado y los destinatarios?
2. Alineación colectiva: ¿Pueden los agentes producir resultados globalmente coherentes sin necesidad de sincronización global? ¿Cuál es el protocolo de coordinación? ¿Qué ocurre cuando los agentes discrepan? ¿Qué propiedad (consistencia, capacidad de respuesta o tolerancia a fallos) se ha sacrificado a cambio de la topología, y está documentada esa compensación?
3. Resiliencia: ¿Qué hace cada agente cuando falla o recibe una entrada inesperada? ¿Están definidos, probados y son observables los comportamientos de reserva? ¿Se han establecido umbrales de corte para cada dependencia de los agentes?
4. Capacidad de aprendizaje: ¿Puede el sistema detectar desviaciones y ajustarse? ¿Es la cadencia del bucle de retroalimentación adecuada para el dominio? ¿Se ha diseñado y probado la fase de verificación antes de la implementación?
5. Componibilidad modular: ¿Se puede actualizar o sustituir cualquier agente sin modificar los demás? ¿Están documentados, versionados y se aplican operativamente los contratos de interfaz? ¿Se ha evitado el antipatrón del monolito distribuido?
6. Seguridad y confianza: ¿Hemos definido el modelo de amenazas? ¿Todos los accesos a las herramientas se rigen por el principio del privilegio mínimo? ¿Se controlan las acciones irreversibles? ¿Son explícitos la procedencia y los límites de confianza? ¿Podemos detectar y contener a un agente que se comporte de forma anómala dentro de un radio de impacto delimitado?
7. Observabilidad y evaluación: ¿Podemos reconstruir la decisión de cualquier agente a partir de sus trazas? ¿Podemos correlacionar una tarea entre todos los agentes que la han gestionado? ¿Podemos detectar comportamientos emergentes a nivel del sistema que no predice la especificación de ningún agente individual? ¿Podemos evaluar si el comportamiento fue correcto, seguro, eficiente y si supuso una mejora con respecto a la versión anterior?

## Resumen de los siete principios en un sistema 

| Principio | compromiso en fase de diseño en el sistema de asistentes de investigación |
| --- | --- |
|Autonomía limitada|@cada agente (investigador, verificador de datos, sintetizador) cuenta con un contrato documentado de cinco componentes; el investigador consulta hasta 50 fuentes por fragmento de pregunta; el sintetizador publica un resumen solo si cada afirmación fundamental se remite a una cita verificada y, en caso contrario, remite el borrador para su revisión humana.|
|Alineación colectiva|proceso secuencial investigador → verificador de hechos → sintetizador con esquemas tipificados de afirmaciones y citas en cada etapa; el sintetizador tiene prohibido introducir afirmaciones que no haya aportado el investigador, y cuando las fuentes se contradicen, el verificador de hechos arbitra y el sintetizador pone de manifiesto el desacuerdo en lugar de promediarlo.|
|Resiliencia|Disyuntor por herramienta de recuperación (se activa tras 5 tiempos de espera en 60 segundos, con un tiempo de espera de 60 segundos); el verificador de hechos valida semánticamente los resultados del investigador, por lo que una afirmación que no se resuelva en ningún documento activo se rechaza desde el principio; cuando el investigador devuelve pruebas incompletas, el sintetizador espera a que el coordinador proporcione un sustituto en lugar de sintetizar sobre una base insuficiente.|
|Capacidad de aprendizaje|cadencia de evaluación semanal con la fidelidad de las citas como métrica principal; activación de la alerta de desviación cuando las afirmaciones sin fundamento superan el 10 %; el paso de verificación «canarios» aplica cada cambio en la consulta de recuperación o en el sintetizador al 5 % del tráfico durante 48 horas antes de su implementación.|
|Componibilidad modular|los tres agentes cuentan con contratos de interfaz versionados; el motor de búsqueda del investigador puede cambiarse de BM25 a representaciones densas, o el modelo sintetizador puede actualizarse, sin afectar a los demás, siempre que la actualización preserve el comportamiento del que depende el verificador de datos.|
|Seguridad y confianza|modelo de amenazas redactado antes de la implementación; acceso a las herramientas limitado según el rol (los investigadores tienen acceso de solo lectura al índice, el verificador de hechos tiene acceso de solo lectura al almacén de citas y el sintetizador tiene acceso de solo escritura al espacio de trabajo de borradores y no puede enviar el informe por sí mismo); todo el contenido recuperado se trata como no fiable y se depura antes de llegar a la solicitud del sintetizador; Control de HITL cuando un informe vaya a publicarse externamente o cuando una afirmación de gran repercusión mencione a una persona concreta; el alcance de la repercusión se limita a un informe por tarea.|
|Observabilidad y evaluación|el historial de decisiones por tarea se correlaciona mediante el ID de la tarea entre el investigador, el verificador de hechos y el sintetizador; cada afirmación citada incluye la identidad del investigador y el URI de la fuente de la que procede; las evaluaciones semanales de fidelidad, actualidad e inyección adversaria actúan como controles de lanzamiento.|

## Elementos mínimos a revisar durante el diseño

La lista de comprobación de diagnóstico anterior es demasiado larga para escribirla en una servilleta. La siguiente tabla corresponde a la primera revisión: las preguntas que hay que responder antes de que merezca la pena revisar un diseño en profundidad, cada una de las cuales remite a la parte de este capítulo en la que se desarrolla.

| # | Pregunta de primera lectura | ¿En qué parte de este capítulo se desarrolla esto? |
| --- | --- | --- |
|1| ¿Qué debe producir el sistema y qué se considera un fallo?|Principio 1: Autonomía limitada, el contrato de cinco componentes|
|2|¿Es realmente necesario contar con más de un agente? Aplica la prueba de los cuatro criterios del capítulo 1; si ninguno de los cuatro se cumple, detente aquí.|Principios en conflicto, la decisión de compensación elaborada|
|3|¿Qué puede decidir cada agente por sí solo y qué debe remitir a un nivel superior?|Principio 1: Autonomía limitada; pregunta n.º 1 de la lista de verificación|
|4|¿Qué implica cada traspaso de responsabilidad y a quién pertenece el resultado?|Principio 2: Alineación colectiva y Principio 5: Composibilidad modular; preguntas n.º 2 y 5 de la lista de verificación 
5|¿Dónde puede fallar y se detecta ese fallo?|Principio 3: Resiliencia; pregunta n.º 3 de la lista de verificación|
|6|¿Cómo sabrás que funciona antes de confiar en él?|Principio 7: Observabilidad y evaluación; pregunta 7 de la lista de verificación|
|7|¿Cuál es la estructura mínima que aporta valor y qué sería lo primero que eliminarías?|Principios en tensión y preguntas operativas de las Tablas: La revisión del diseño mínimo viable y dónde se desarrolla cada pregunta

Responder a la tabla anterior es una conversación de 20 minutos, realizar el checklist es una revisión de diseño. Hay que hacer la primera antes de programar la segunda.
