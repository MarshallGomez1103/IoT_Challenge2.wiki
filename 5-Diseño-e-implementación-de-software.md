# 5. Diseño e implementación de software

---

## 5.1. Descripción general

El firmware del **Water Monitoring System (WMS)** fue desarrollado en C++ utilizando el entorno de desarrollo Arduino IDE 2.3.2. Para garantizar un rendimiento óptimo de la CPU del microcontrolador ESP32 y evitar retrasos en las peticiones HTTP de la red local, se implementaron las siguientes herramientas y bibliotecas técnicas:

*   **Core ESP32 de Espressif (v2.0.17):** Proporciona las herramientas del compilador y la abstracción de hardware para la placa.
*   **ESPAsyncWebServer y AsyncTCP:** Bibliotecas asíncronas de servidor web de alto rendimiento. Al operar de forma asíncrona, las peticiones HTTP de los clientes se atienden en segundo plano a través de eventos, liberando al hilo principal de tareas bloqueantes.
*   **Adafruit Unified Sensor & DHT:** Para la lectura del sensor digital de temperatura y humedad DHT22.
*   **Adafruit BMP085 (BMP180):** Para la captura de la presión atmosférica local.
*   **BH1750 (por Christopher Laws):** Para la adquisición de la radiación solar y lumínica por el bus I2C.
*   **LiquidCrystal_I2C:** Para el despliegue de datos locales en la pantalla LCD.

### El Superloop No-Bloqueante

Para que el servidor web local y la interfaz in-situ respondan sin demoras, se erradicó por completo el uso de la función bloqueante `delay()`. En su lugar, el `superloop` opera bajo una máquina de estados temporizada utilizando la función `millis()`:

```cpp
void loop() {
  unsigned long currentMillis = millis();

  // Estado 1: Lectura de sensores y cálculo de fusión cada 2 segundos
  if (currentMillis - prevSensorMillis >= 2000) {
    ejecutarAdquisicionYFusion();
    prevSensorMillis = currentMillis;
  }

  // Estado 2: Actualización de la pantalla LCD local cada 500 ms
  if (currentMillis - prevLCDMillis >= 500) {
    actualizarPantallaLCD();
    prevLCDMillis = currentMillis;
  }

  // Estado 3: Manejo asíncrono del buzzer y patrones de parpadeo del LED RGB
  procesarSensoresAlertasActuacion();
}
5.2. Módulos de software
El firmware se diseñó de manera modular para garantizar la escalabilidad y facilitar el mantenimiento del código:
Módulo de Adquisición (Sensado): Responsable de leer las señales físicas. Gestiona el disparo del TRIGGER del sensor ultrasónico y recupera los valores del DHT22, BMP180 y BH1750 por el bus I2C.
Módulo de Fusión (Cálculo): Toma los datos crudos, los normaliza de 0 a 1 y calcula el Índice de Riesgo (IR) ponderado.
Módulo Servidor Web: Administra las rutas HTTP (/, /login, /api/data, /api/silence). Utiliza callbacks no bloqueantes para validar credenciales y enviar tramas de datos JSON al Dashboard cliente.
Módulo de Actuación: Controla la interfaz local in-situ (buzzer, LED RGB y LCD).
Cada función y clase en el código incluye un encabezado descriptivo que detalla sus entradas (@param), salidas (@return) y comportamiento interno para cumplir con los estándares técnicos exigidos.
5.3. Flujo general del programa y tolerancia a fallos
El programa sigue un flujo lógico continuo que prioriza la seguridad y la robustez ante fallas físicas del entorno:
code
Code
[INICIO] -> [Inicializar Hardware e I2C] -> [Iniciar Access Point (WMS)]
                                                   |
                                                   v
   +--------------------------------------- [BUCLE PRINCIPAL]
   |                                               |
   |---> (Si falla sensor dht/bmp/bh) -> [Mantener último valor y alertar en LCD/Web]
   |---> (Si nivel es crítico) ---------> [Activar Alarma Local]
   |---> (Petición Web en Celular) -----> [Servir Dashboard por API JSON asíncrona]
Tolerancia a Fallos de Hardware
Falla de Sensores (NaN): Si un sensor meteorológico devuelve un valor nulo o fuera de rango, el firmware conserva el último valor válido registrado por hasta 3 ciclos. Si la falla persiste, levanta la bandera sensor_error, reporta la alerta en el Dashboard y la pantalla LCD, y desactiva el disparo acústico del buzzer para evitar falsas alarmas comunitarias.
Recuperación de Red: Al operar como Punto de Acceso (AP) local generado por la placa, el sistema no depende de internet, lo que elimina el riesgo de pérdida de conexión y garantiza un canal local ininterrumpido.
5.4. Modelo UML conceptual de módulos
La arquitectura implementada se estructura bajo el siguiente modelo UML conceptual, separando las capas de adquisición, negocio y presentación:
code
Code
+------------------+          +-------------------+          +----------------------+
|   Acquisition    | -------- |      Fusion       | -------- |     ServerModule     |
+------------------+          +-------------------+          +----------------------+
| + readDHT()      |          | - weight_level    |          | + startServer()      |
| + readUltrasonic()|          | - weight_temp     |          | + handleLogin()      |
| + readBH1750()   |          | + calculateIR()   |          | + serveJSON()        |
+------------------+          +-------------------+          +----------------------+
         |                              |                               |
         +------------------------------+-------------------------------+
                                        |
                                        v
                            +----------------------+
                            |     ActuatorLCD      |
                            +----------------------+
                            | + refreshLCD()       |
                            | + silenceBuzzer()    |
                            +----------------------+
5.5. Procesamiento de las variables y Lógica de Fusión
El Índice de Riesgo (IR) se calcula en cada ciclo de 2 segundos mediante la normalización lineal de las variables hidráulicas y meteorológicas:
Nivel del Agua (
N
n
o
r
m
N 
norm
​
 
): Convierte la distancia leída por el HC-SR04 de 5 a 25 cm a una escala de deficiencia de 0 a 1 (donde 1 representa vacío crítico).
Evaporación Potencial (
T
n
o
r
m
T 
norm
​
 
 y 
R
n
o
r
m
R 
norm
​
 
): Normaliza la temperatura del DHT22 respecto al extremo regional (
35
∘
C
35 
∘
 C
) y la radiación solar del sensor digital BH1750.
Justificación de Variables Lumínicas
Durante las discusiones del equipo y ante las limitaciones físicas de la radiación solar en laboratorio, se justificó el uso del luxómetro BH1750 como una medida de luz relativa. Para aproximar este dato a la variable física de irradiancia (
W
/
m
2
W/m 
2
 
), se aplica una conversión estequiométrica de espectro corregido de 
126.7
 lx
≈
1
 W/m
2
126.7 lx≈1 W/m 
2
 
, alimentando de forma coherente el cálculo de riesgo.
5.6. Interfaz local y Dashboard Web
El ESP32 genera un Punto de Acceso (AP) con el SSID WMS_SABANA_CENTRO y contraseña agua-segura-2026. Al conectarse, la dirección IP local del dispositivo es 192.168.4.1.
Dashboard Interactivo: Desde el navegador del celular se accede a una pantalla de Login segura. Una vez autenticado, el usuario visualiza los gráficos de nivel históricos y las condiciones climáticas actuales.
Silenciamiento de Alarma: Ante una alerta de nivel crítico, el buzzer sonará de forma continua. El personal autorizado puede silenciar la alarma física haciendo clic en el botón "Silenciar" del Dashboard (el cual envía una petición POST asíncrona a la ruta /api/silence) o presionando el botón físico integrado en el chasis del dispositivo, el cual activa una interrupción que detiene la señal PWM del buzzer de forma segura.
5.7. Código fuente y Dependencias
El sketch final implementado en el ESP32 se distribuye de manera modular, agrupando las credenciales de la red y el login en un archivo de configuración separado para evitar la exposición de datos sensibles.
El firmware ha sido completamente compilado y cargado en la placa de desarrollo, y su correcto funcionamiento se valida mediante la bitácora de ejecución serial a 115200 baudios y las pruebas conjuntas documentadas en el video de validación del proyecto.
Checklist de Verificación de Requisitos

¿Qué bibliotecas, versión del core ESP32 y herramientas utilizamos?

¿Cómo funciona nuestro superloop y qué atiende en cada pasada?

¿Qué entradas, salidas y responsabilidad tiene cada módulo que implementamos?

¿Cómo documentamos cada módulo en el código?

¿Qué diagrama incluiremos para mostrar adquisición, fusión, alarma y tablero?

¿Qué hacemos cuando falla un sensor o se pierde la WLAN?

¿Qué UML incluiremos para representar la arquitectura que implementamos?

¿Qué interfaces y mensajes representa nuestro UML?

¿Cómo calculamos el nivel, el índice ambiental, el riesgo fusionado y el historial?

¿Qué filtro aplicamos y qué mostramos cuando una lectura no es válida?

¿Por qué tratamos el fotoresistor como una medida de luz relativa y no como radiación solar calibrada?

¿Cómo conectamos el ESP32 a la WLAN de la zona y cómo limitamos el acceso?

¿Qué dirección local abrimos desde el PC o celular conectado a esa WLAN?

¿Qué valores e historial presenta nuestro tablero y cómo silenciamos el buzzer?

¿Qué diferencia hay entre el AP de demostración y la WLAN que usamos en la entrega?

¿Cómo normalizamos el riesgo de nivel y el índice ambiental?

¿Cuál es nuestra ecuación final y qué escenarios justifican los pesos?

¿Qué estados y umbrales usamos y cómo funciona la histéresis?

¿Qué alerta presenta nuestro sistema cuando no puede confiar en una lectura?

¿Dónde está nuestro sketch final, cómo configuramos la WLAN sin exponer credenciales y qué dependencias requiere?

¿Qué evidencia muestra que el firmware cargado en el ESP32 coincide con esta versión?
Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](https://www.google.com/url?sa=E&q=10-Referencias-y-anexos).
<p align="center"><i>Universidad de la Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>
```
