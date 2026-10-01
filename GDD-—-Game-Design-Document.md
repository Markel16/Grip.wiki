# Objetivos.
 Se busca desarrollar un prototipo vertical de conducción en el que el estado físico del neumático (desgaste, temperatura, agarre) sea un sistema jugable central, no un simple contador cosmético. El objetivo formativo es profundizar en simulación de físicas sobre un motor de vehículos ya existente, sin llegar a escribir un motor de físicas propio desde cero. 
Origen de la idea. La idea surge de una inquietud personal por los juegos de carreras que van más allá del arcade puro, en particular por cómo la Fórmula 1 convierte la gestión de neumáticos en una decisión estratégica tan relevante como la propia conducción. Se plantea trasladar esa capa de gestión a un contexto jugable más accesible. 
Principales referencias, referentes e inspiraciones.

F1 (juego oficial, Codemasters/EA): modelo de referencia para la gestión de neumáticos y estrategia de carrera. 

Wreckfest: referencia de físicas de vehículo arcade con consecuencias tangibles del terreno y el daño. 

Documentación técnica del Chaos Vehicle System de Unreal Engine 5: base técnica sobre la que se construirá el sistema de neumáticos. 

# Scope. 
Se va a hacer: un sistema de desgaste y fricción por rueda que afecte de forma medible al manejo; un circuito único de referencia para validar el sistema; una IA rival sencilla basada en waypoints. 

# No se va a hacer:
 múltiples circuitos, modo multijugador, ni un sistema de daños de carrocería. El scope se mantiene deliberadamente acotado para poder pulir el sistema de neumáticos, que es el núcleo del proyecto. 

# Público objetivo.
 Jugadores habituales de racing arcade (tipo Forza Horizon, Wreckfest) con interés en profundizar en la gestión técnica del vehículo sin llegar al nivel de exigencia de un simulador puro (tipo iRacing o Assetto Corsa).

# Referencias adicionales.
Need for Speed: Shift (2009): referencia histórica de un intento de puente entre arcade y simulación, útil como contraejemplo de accesibilidad. 

# Dirt Rally 2.0:
referencia de comunicación del estado del terreno y del neumático al jugador mediante audio y físicas, sin depender solo de HUD. 

# Documentación.
Pública de Pirelli sobre compuestos de neumático en F1 (comunicados técnicos de temporada): referencia conceptual para las curvas de desgaste por compuesto, sin pretender exactitud de ingeniería real. 

# Riesgo de scope adicional.
 El mayor riesgo de alcance no es técnico sino de diseño: que un sistema de neumáticos demasiado punitivo frustre al jugador en lugar de darle una capa de profundidad. Se prevé mitigarlo con al menos una sesión de playtesting informal a mitad de desarrollo, antes de pulir el resto de sistemas. 

# 1. Overview 

GRIP es un juego de carreras arcade en el que el desgaste y la temperatura de cada neumático se simulan de forma independiente y condicionan en tiempo real el agarre y el manejo del vehículo. El jugador completa vueltas de un circuito único gestionando su ritmo de conducción para equilibrar velocidad y conservación del neumático, en sesiones de 5-10 minutos.

# Flow del proyecto
## flowchart LR 
  A[Menú principal] --> B[Selección de circuito] 
  B --> Q[Clasificación] 
  Q --> C[Carrera] 
  C -->|Vuelta completada| C 
  C -->|Carrera terminada| D[Resultados y resumen de desgaste] 
  D --> A 

# Pilares del proyecto

## Consecuencia física.
 Toda decisión de conducción (frenada, trazada, aceleración) tiene un impacto medible y visible sobre el comportamiento del vehículo. Este pilar guía el diseño de cada sistema: si una feature no altera de forma tangible la física del coche, se revisa su encaje en el proyecto. 

## Legibilidad.
 El jugador debe poder percibir el estado del neumático sin depender únicamente de un HUD numérico (sonido, vibración del mando, comportamiento del coche). Este pilar justifica priorizar el feedback sensorial sobre el informativo. 

## Scope controlado.
 Se prioriza un sistema pulido sobre contenido extenso; ante cualquier duda de alcance, se elige la opción que permita terminar y pulir el sistema de neumáticos. 

# Features y sistemas
## Sistema de desgaste de neumáticos 

* Descripción general: cada una de las cuatro ruedas mantiene un valor de desgaste independiente que aumenta según la fuerza lateral y longitudinal aplicada sobre ella. 

* Objetivos: sostener el pilar de consecuencia física, haciendo que la forma de conducir del jugador tenga un coste acumulable a lo largo de la vuelta. 

* Reglas: acelerar, frenar y girar son los verbos principales que generan desgaste; el objeto principal es el propio vehículo con sus cuatro ruedas como sub-entidades independientes. 

# Tutorialización y accesibilidad
Diseñar un HUD claro con indicador de estado por rueda (color/icono) que permita entender el desgaste sin depender de un tutorial extenso. Los controles serán reconfigurables desde el menú de opciones desde el primer momento, para evitar tener que retrabajar esta parte al final del desarrollo.
## Fricción dinámica 

Descripción general: el coeficiente de fricción de cada neumático varía según su temperatura (curva de calentamiento y enfriamiento) y según la superficie del circuito sobre la que se encuentra. 

* Objetivos: reforzar la legibilidad física del pilotaje, haciendo que el coche "se sienta" distinto según el estado del neumático. 

* Reglas: no introduce verbos nuevos, pero modula el resultado de acelerar/girar/frenar según el estado interno del sistema de desgaste. 

## IA rival (sistema de apoyo) 

* Descripción general: rival controlado por IA que sigue una ruta de waypoints por el circuito, con una velocidad objetivo ajustada de forma sencilla. 

* Objetivos: dar un punto de referencia y tensión competitiva sin desviar esfuerzo del sistema de neumáticos, que sigue siendo el pilar central. 

* Reglas: no se le aplica el mismo nivel de simulación de neumáticos que al jugador; su dificultad se resuelve ajustando su velocidad máxima por waypoint. 

## Clasificación previa a la carrera 

* Descripción general: antes de la carrera, jugador e IA rival completan una vuelta de clasificación cuyo resultado determina la posición de salida de cada uno en la parrilla. 

* Objetivos: reforzar el pilar de consecuencia física extendiéndolo a una fase previa a la carrera (una vuelta de clasificación mal gestionada, con más desgaste innecesario, deja al jugador en peor posición de salida) y dar sentido narrativo a la posición inicial en parrilla, en lugar de que sea siempre fija. 

* Reglas: reutiliza los mismos verbos de conducción que la carrera (acelerar, frenar, girar); no introduce verbos nuevos. El tiempo de la IA en su vuelta de clasificación se resuelve como un valor calculado (tiempo base del circuito con variación aleatoria acotada), sin necesidad de que la IA "conduzca" visiblemente esa vuelta, lo que mantiene el coste de implementación bajo. 
# Modelo de desgaste
## Desgaste(diseño)
El desgaste de cada rueda se modela como un valor entre 0 (neumático nuevo) y 100 (neumático agotado), que crece según tres factores combinados:
## Desgaste por fuerza lateral: 
proporcional a la intensidad del giro y a la velocidad en el momento del giro; penaliza trazadas agresivas en curva.
##  Desgaste por fuerza longitudinal: 
proporcional a la intensidad de frenada y aceleración bruscas; penaliza frenadas tardías y salidas de curva forzadas.
## Desgaste por superficie 
multiplicador según el tipo de terreno (asfalto liso, zona de piano, gravilla lateral), aplicado sobre los dos factores anteriores.
A partir de 70 de desgaste el neumático entra en "zona de riesgo": el agarre cae de forma no lineal (más pronunciada cerca de 100) para que el jugador note un punto de inflexión claro y no solo una degradación gradual imperceptible.

# Dirección de arte y sonido
## un estilo visual arcade estilizado, sin buscar realismo, para reducir el coste de producción de assets y mantener el foco en el sistema jugable. El audio del motor y de los neumáticos (chirrido progresivo según desgaste) se plantea como el canal principal de feedback.

# Curva de aprendizaje y ritmo de sesión
La primera vuelta se diseña como vuelta de aprendizaje (sin rival activo) para que el jugador entienda el circuito. A partir de la segunda vuelta se activa la IA rival y el desgaste acumulado empieza a ser relevante para el resultado final. Una sesión completa (3 vueltas) está pensada para durar entre 5 y 8 minutos.

# Objetivo de usuarios
El objetivo del jugador es completar la carrera en el mejor tiempo posible sin que el desgaste de los neumáticos llegue a comprometer el control del vehículo antes de cruzar la meta. La condición de derrota implícita es perder el control del coche por exceso de desgaste en un punto crítico del circuito. 

# Sistema de pit stop y cambio de neumaticos

## Descripción general: 
zona específica del circuito donde el jugador puede detenerse a cambiar los cuatro neumáticos, reiniciando su desgaste a cambio de tiempo perdido.
## Objetivos:
convertir la gestión del desgaste en una decisión estratégica real (¿merece la pena parar?) en lugar de solo un factor a minimizar, reforzando el pilar de consecuencia física.
## Reglas: 
detenerse en la zona de pit y mantener el vehículo dentro de ella un tiempo mínimo son los verbos/condiciones que activan el reinicio de desgaste.

# Accesbilidad ampliada
## Modo de asistencia opcional
(frenada asistida, línea de trazada sugerida) activable desde el menú, pensado para jugadores menos habituados al género sin alterar el sistema de neumáticos en sí.
## Indicadores
 de estado del neumático con codificación adicional a color (iconografía/patrones) para no depender únicamente del código de color en el HUD.
## Remapeo
 completo de controles y soporte de mando y teclado desde el primer momento (ya cubierto en la sección de Controles).

# Sistema de puntuación y repeticiones
## Descripción general
al finalizar la carrera se muestra un resumen con tiempo total, desgaste final por rueda y una puntuación que combina ambos factores (no solo velocidad pura).
## Objetivos
dar continuidad y rejugabilidad al prototipo, premiando tanto la velocidad como la gestión, en línea con el pilar de consecuencia física.
## Reglas 
no introduce verbos nuevos; actúa como capa de feedback tras completar la carrera.