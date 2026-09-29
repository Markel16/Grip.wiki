# 1. Overview 

GRIP es un juego de carreras arcade en el que el desgaste y la temperatura de cada neumático se simulan de forma independiente y condicionan en tiempo real el agarre y el manejo del vehículo. El jugador completa vueltas de un circuito único gestionando su ritmo de conducción para equilibrar velocidad y conservación del neumático, en sesiones de 5-10 minutos.

# Pilares del proyecto

## Consecuencia física.
 Toda decisión de conducción (frenada, trazada, aceleración) tiene un impacto medible y visible sobre el comportamiento del vehículo. Este pilar guía el diseño de cada sistema: si una feature no altera de forma tangible la física del coche, se revisa su encaje en el proyecto. 

## Legibilidad.
 El jugador debe poder percibir el estado del neumático sin depender únicamente de un HUD numérico (sonido, vibración del mando, comportamiento del coche). Este pilar justifica priorizar el feedback sensorial sobre el informativo. 

## Scope controlado.
 Se prioriza un sistema pulido sobre contenido extenso; ante cualquier duda de alcance, se elige la opción que permita terminar y pulir el sistema de neumáticos. 