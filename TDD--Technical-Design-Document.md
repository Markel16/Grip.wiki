# 1. Objetivos técnicos.
 Simular fricción por rueda en tiempo real de forma desacoplada del motor de físicas base de Unreal Engine 5, manteniendo 60 FPS estables con las cuatro ruedas calculando desgaste y temperatura cada frame.
# 2. Riesgos técnicos.
 El sistema propio de fricción puede entrar en conflicto con el Chaos Vehicle System de UE5 si se sobrescriben sus valores internos sin control; se prevé mitigar esto exponiendo el desgaste como un multiplicador externo sobre la fricción base del sistema, en lugar de sustituir su cálculo interno. Existe también riesgo de coste de rendimiento si el cálculo de desgaste se realiza en Blueprint; se prevé resolverlo implementando el núcleo del sistema en C++.
# 3. Guías de estilo.
 El código se escribe en C++ para los sistemas core (desgaste, fricción) y en Blueprint para HUD y prototipado de niveles. Nomenclatura según convención UE5 (PascalCase para clases, bPrefijo para booleanos). Toda variable expuesta a Blueprint incluye comentario descriptivo.
# 4. Librerías externas.
 Chaos Vehicle Plugin (incluido en UE5), utilizado como base física del vehículo sobre la que se apoya el sistema de neumáticos.
# 5. Organización de código (UML).
 Pendiente de detallar en la siguiente iteración de la documentación; se ampliará con el diagrama de clases del sistema TireComponent y su relación con el VehicleMovementComponent de Chaos.
# 6. Política de ramas (git).
 Al tratarse de un proyecto individual, se sigue un flujo simplificado con rama main estable y una rama develop para trabajo en curso, con ramas de feature de corta duración que se integran en develop mediante merge.
# 7. Presupuesto de performance. 
Objetivo de 60 FPS estables en la build de referencia; el cálculo de desgaste y fricción por las cuatro ruedas no debe superar el 5% del tiempo de frame.
# 8. Método de entrega de builds.
 Build empaquetada para Windows, distribuida como archivo comprimido a través del repositorio del proyecto.
# 9. Versionado.
 Versionado semántico simple (v0.1, v0.2…) ligado a hitos funcionales: v0.1 marcará el desgaste básico funcionando, v0.2 la fricción dinámica integrada, v0.3 la IA rival.
# 10. Plataforma y requisitos.
 PC (Windows). Requisitos mínimos y recomendados pendientes de definir tras las primeras pruebas de rendimiento del sistema de físicas.
# 11. Elección de engine. 
Aún no está decidido entre Unreal Engine 5 y Unity; se documentan ambas opciones para decidir con criterio antes de cerrar el scope definitivo.