# 5. Diseño e implementación de software

## 5.1. Descripción general

- ¿Qué bibliotecas, versión del core ESP32 y herramientas utilizamos?
- ¿Cómo funciona nuestro superloop y qué atiende en cada pasada?

## 5.2. Módulos de software

- ¿Qué entradas, salidas y responsabilidad tiene cada módulo que implementamos?
- ¿Cómo documentamos cada módulo en el código?

## 5.3. Flujo general del programa

- ¿Qué diagrama incluiremos para mostrar adquisición, fusión, alarma y tablero?
- ¿Qué hacemos cuando falla un sensor o se pierde la WLAN?

## 5.4. Modelo UML conceptual de módulos

- ¿Qué UML incluiremos para representar la arquitectura que implementamos?
- ¿Qué interfaces y mensajes representa nuestro UML?

## 5.5. Procesamiento de las variables

- ¿Cómo calculamos el nivel, el índice ambiental, el riesgo fusionado y el historial?
- ¿Qué filtro aplicamos y qué mostramos cuando una lectura no es válida?
- ¿Por qué tratamos el fotoresistor como una medida de luz relativa y no como radiación solar calibrada?

## 5.6. Interfaz local

- ¿Cómo conectamos el ESP32 a la WLAN de la zona y cómo limitamos el acceso?
- ¿Qué dirección local abrimos desde el PC o celular conectado a esa WLAN?
- ¿Qué valores e historial presenta nuestro tablero y cómo silenciamos el buzzer?
- ¿Qué diferencia hay entre el AP de demostración y la WLAN que usamos en la entrega?

## 5.7. Lógica de fusión

- ¿Cómo normalizamos el riesgo de nivel y el índice ambiental?
- ¿Cuál es nuestra ecuación final y qué escenarios justifican los pesos?
- ¿Qué estados y umbrales usamos y cómo funciona la histéresis?
- ¿Qué alerta presenta nuestro sistema cuando no puede confiar en una lectura?

## 5.8. Código fuente

- ¿Dónde está nuestro sketch final, cómo configuramos la WLAN sin exponer credenciales y qué dependencias requiere?
- ¿Qué evidencia muestra que el firmware cargado en el ESP32 coincide con esta versión?
