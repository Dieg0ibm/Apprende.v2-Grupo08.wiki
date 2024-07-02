# **Pruebas con ApacheJmeter**
# Explicación y parámetros
Se realizaron tres pruebas distintas para diferentes endpoints de la API, con el objetivo de medir su capacidad para soportar múltiples entradas en tiempos reducidos. A continuación, se detallan las pruebas:
1. Prueba 1: Envío de propuestas
* Simulación: 250 talleristas enviando propuestas
* Duración: 10 segundos
2. Prueba 2: Búsqueda de talleristas
* Simulación: 20 trabajadores de Apprende realizando búsquedas
* Duración: 10 segundos
3. Prueba 3: Obtención de información de usuarios
* Simulación: Obtención de información de 300 usuarios
* Duración: 10 segundos

# Justificación de simulaciones
Las cantidades de solicitudes escogidas para cada prueba fueron estimadas como el peor caso posible dentro de la API, considerando escenarios relativamente extremos. Según las conversaciones con el cliente, no se espera que cuenten con miles de trabajadores ni múltiples talleristas accediendo simultáneamente al sistema

# Resultados de las pruebas
Para ningún caso de prueba se presentaron fallos en el sistema, respondiendo de manera adecuada todas las simulaciones.
### 1. Prueba 1: Envío de propuestas

<img width="1118" alt="Tiempos de respuesta propuesta" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/72a7b4b1-2229-4050-a624-045c4f923d65">

<img width="1118" alt="Estadisticas propuesta" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/77c8fece-df8f-411e-b373-858748680159">

### 2. Prueba 2: Búsqueda de talleristas

<img width="1118" alt="Tiempos de respuesta busqueda" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/c2f2b58a-03a2-431d-b3a3-0f340ce5a91f">

<img width="1118" alt="Estadisticas busqueda" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/675f73b8-594a-4243-8b5d-385df2d99219">


### 3. Prueba 3: Obtención de información de usuarios

<img width="1118" alt="Tiempo de respuesta obtener datos" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/151a11d3-608f-48dd-9c0e-86ba9b3c2ea0">

<img width="1118" alt="Estadisticas obtener datos" src="https://github.com/Dieg0ibm/Apprende.v2-Grupo08/assets/128761663/ed8544ae-7796-4347-80dc-0574e526073a">



