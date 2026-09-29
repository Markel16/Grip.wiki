# Desgaste(diseño)
El desgaste de cada rueda se modela como un valor entre 0 (neumático nuevo) y 100 (neumático agotado), que crece según tres factores combinados:
## Desgaste por fuerza lateral: 
proporcional a la intensidad del giro y a la velocidad en el momento del giro; penaliza trazadas agresivas en curva.
##  Desgaste por fuerza longitudinal: 
proporcional a la intensidad de frenada y aceleración bruscas; penaliza frenadas tardías y salidas de curva forzadas.
## Desgaste por superficie: 
multiplicador según el tipo de terreno (asfalto liso, zona de piano, gravilla lateral), aplicado sobre los dos factores anteriores.
A partir de 70 de desgaste el neumático entra en "zona de riesgo": el agarre cae de forma no lineal (más pronunciada cerca de 100) para que el jugador note un punto de inflexión claro y no solo una degradación gradual imperceptible.