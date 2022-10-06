# EL CICLO DE VIDA DIRIGIDO POR MODELOS.

Se identifican las mismas fases. Una de las mayores diferencias está en el tipo de los artefactos que se crean durante el proceso de desarrollo, es decir, modelos que pueden ser comprendidos por una computadora.

Existen distintos tipos de modelos:

1. Modelos con alto nivel de abstracción independientes de cualquier metodología computacional, (CIMs).
2. Modelos independientes de cualquier tecnología de implementación (PIMs (Platform Independent Model)),
3. Modelos que especifican el sistema en términos de construcciones de implementación disponibles en alguna tecnología específica. (PSMs (Platform Specific Model))
4. Modelos que representan el código fuente en sí mismo, (IMs (Implementation Model)).

En el desarrollo de software tradicional, las transformaciones de modelo a modelo, o de modelo a código son hechas mayormente con intervención humana. pero generalmente no van más allá de la generación de algún esqueleto de código que luego se debe completar manualmente.

Muchas herramientas pueden transformar un PSM a código; no hay nada nuevo en eso. Dado que un PSM es un modelo muy cercano al código, esta transformación no es demasiado compleja. 
Lo novedoso que propone MDD es que las transformaciones entre modelos (por ejemplo de un PIM a PSMs) sean automatizadas.

# Orígenes de MDD
Este es un nuevo paradigma de desarrollo de software, pero con sus principios fundamentales reformulados y asociados a modelos pre-existentes. Basado en la Ingeniería de Software basada en modelos, pero enriquecida por el agregado de _Transformación Automáticas entre Modelos_. 
Esta Transformación Automática es definida en el libro “A Discipline of Programming” como un _proceso de desarrollar un diseño o implementación más detallado a partir de una especificación abstracta a través de una secuencia de pasos matemáticamente justificados_ el cual _mantiene la corrección con respecto a la especificación original._

# BENEFICIOS DE MDD.
Este paradigma permite mejorar las practicas que se toman en cuenta al momento de desarrollar software, entre estas ventajas tenemos:

* ### INCREMENTO EN LA PRODUCTIVIDAD:
MDD reduce los costos de desarrollo de software mediante la generación automática del código y otros artefactos a partir de los modelos, lo cual incrementa la productividad de los desarrolladores. 

* ### ADAPTACIÓN A LOS CAMBIOS TECNOLÓGICOS:
la tecnología hace que los componentes de software se vuelvan obsoletos rápidamente. MDD ayuda a solucionar este problema a través de una arquitectura fácil de mantener donde los cambios se implementan rápida y consistentemente,
habilitando una migración eficiente de los componentes hacia las nuevas tecnologías.
Dichos cambios se realizan modificando la transformación del PIM al PSM.
La nueva transformación es reaplicada sobre los modelos originales para producir artefactos de implementación actualizados y además permite que una mala decisión pueda fácilmente ser enmendada.

* ### ADAPTACIÓN A LOS CAMBIOS EN LOS REQUISITOS:
adaptarse a los cambios es un requerimiento clave para los negocios, y los sistemas informáticos deben ser capaces de soportarlos. Cuando usamos un proceso MDD, agregar o modificar una funcionalidad de negocios es una tarea bastante sencilla, ya que el trabajo de automatización ya está hecho. Se agrega una nueva función, sólo necesitamos desarrollar el modelo específico para esa nueva función y puede ser reusada.

* ### CONSISTENCIA:
La aplicación manual de las prácticas de codificación y diseño es una tarea  propensa a errores. A través de la automatización MDD favorece la generación consistente de los artefactos.

* ### REUSO:
Esta inversión se va amortizando a medida que los modelos y las transformaciones son reusados, el reuso de artefactos ya probados incrementa la confianza en el desarrollo de nuevas funcionalidades y reduce los riesgos ya que los temas técnicos han sido previamente resueltos.

* ### Mejoras en la comunicación con los usuarios:
Los modelos están enfocados en el dominio del problema obviando detalles poco relevantes en el comportamiento lógico del sistema, ayudando a alinear de mejor manera al software con los objetivos del usuario.

* ### Mejoras en la comunicación con los usuarios::
Con esta ayuda se ahorrará tiempo en el análisis y desarrollo del software ya que podremos enforcar nuestra miradas a otros aspectos del mismo. Es válido acotar que dicho modelado no solo son útiles para la documentación, sino que estos forman parte del sistema, permitiendo a estos siempre estar conectados.

* ### Captura de la experiencia:
Cuando el personal experto plasma su conocimiento en estos modelos, permiten al resto del equipo nutrirse de este conocimiento por la fácil comprensión del modelado, sin la necesidad de una explicación adicional.

* ### Los modelos son productos de larga duración:
Estos modelos al estar enfocados en un alto nivel, no son agentes de cambio cuando se trata de alguna actualización en sus plataformas, a menos que algún proceso del negocio lo requiera.

* ### Posibilidad de demorar las decisiones tecnológicas:
En este paradigma, durante las primeras etapas del desarrollo, se focaliza más en el modelado de la solución, permitiendo escoger un plataforma tecnológica en etapas más maduras del desarrollo del software una vez que se posea la información necesaria para la elección de la misma.