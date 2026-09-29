# flowchart LR 
  A[Menú principal] --> B[Selección de circuito] 
  B --> Q[Clasificación] 
  Q --> C[Carrera] 
  C -->|Vuelta completada| C 
  C -->|Carrera terminada| D[Resultados y resumen de desgaste] 
  D --> A 