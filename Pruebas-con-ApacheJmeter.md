
# Explicación y parámetros
Se realizaron tres pruebas distintas para diferentes endpoints de la API, con el objetivo de medir su capacidad para soportar múltiples entradas en tiempos reducidos. A continuación, se detallan las pruebas:
## 1. Prueba 1: Envío de propuestas
* Simulación: 250 talleristas enviando propuestas
* Duración: 10 segundos
## 2. Prueba 2: Búsqueda de talleristas
* Simulación: 20 trabajadores de Apprende realizando búsquedas
* Duración: 10 segundos
## 3. Prueba 3: Obtención de información de usuarios
* Simulación: Obtención de información de 300 usuarios
* Duración: 10 segundos

# Justificación de simulaciones
Las cantidades de solicitudes escogidas para cada prueba fueron estimadas como el peor caso posible dentro de la API, considerando escenarios relativamente extremos. Según las conversaciones con el cliente, no se espera que cuenten con miles de trabajadores ni múltiples talleristas accediendo simultáneamente al sistema

# Resultados de las pruebas
Para ningún caso de prueba se presentaron fallos en el sistema, respondiendo de manera adecuada todas las simulaciones.
### 1. Prueba 1: Envío de propuestas
Esta prueba entregó tiempos de respuestas pequeños levemente superiores a los obtenidos en la prueba 3. Esto se debe a que este endpoint valida que los campos esten correctos y sube las propuestas a la base de datos, teniendo más pasos a seguir que la prueba 3.

<img width="1118" alt="Tiempos de respuesta propuesta" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/72a7b4b1-2229-4050-a624-045c4f923d65">

<img width="1118" alt="Estadisticas propuesta" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/77c8fece-df8f-411e-b373-858748680159">

### 2. Prueba 2: Búsqueda de talleristas
Esta prueba presentó tiempos de respuesta significativamente más altos que las otras 2 pruebas, sin embargo no son tiempos de respuestas alarmantes. El motivo de esto se debe a que la búsqueda es más compleja y requiere más procesamiento que las operaciones de obtención de datos o envío de propuestas.

<img width="1118" alt="Tiempos de respuesta busqueda" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/c2f2b58a-03a2-431d-b3a3-0f340ce5a91f">

<img width="1118" alt="Estadisticas busqueda" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/675f73b8-594a-4243-8b5d-385df2d99219">


### 3. Prueba 3: Obtención de información de usuarios
Esta prueba entregó tiempos de respuestas pequeños pasando todas las simulaciones de manera correcta. Los tiempos de respuesta fueron menores a todas las demás pruebas. Esto se debe a que la obtención de información de usuarios implica consultas del tipo get que consiste netamente en la lectura de datos.

<img width="1118" alt="Tiempo de respuesta obtener datos" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/151a11d3-608f-48dd-9c0e-86ba9b3c2ea0">

<img width="1118" alt="Estadisticas obtener datos" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/ed8544ae-7796-4347-80dc-0574e526073a">



