# Diseño e Implementación de Software

---

## 5.1. Descripción General y Herramientas

El firmware del **Water Monitoring System (WMS)** fue desarrollado en C++ utilizando el entorno de desarrollo Arduino IDE. Para garantizar un rendimiento óptimo de la CPU del microcontrolador ESP32 y asegurar que las peticiones HTTP de la red local se atiendan sin retrasos, el sistema fue estructurado bajo un modelo de concurrencia sin hilos. 

Para lograrlo, se implementaron las siguientes herramientas y bibliotecas nativas:
*   **Core ESP32 de Espressif:** Proporciona las herramientas del compilador y la abstracción de hardware.
*   **WiFi.h y WebServer.h:** Bibliotecas nativas para levantar el servidor web local y gestionar las peticiones HTTP/API REST sin necesidad de librerías asíncronas de terceros.
*   **DHT Sensor Library:** Para la lectura del sensor digital de temperatura y humedad (DHT11).
*   **Adafruit BMP085:** Para la captura de la presión atmosférica por bus I2C.
*   **LiquidCrystal_I2C:** Para el control concurrente de la pantalla LCD local.
*   **Secrets.h:** Archivo de cabecera local para proteger las credenciales (`SSID` y `PASSWORD`) fuera del control de versiones.

---

## 5.2. Arquitectura Concurrente: El Superloop Real

Para que el servidor web local y la interfaz in-situ respondan instantáneamente, se erradicó por completo el uso de la función bloqueante `delay()`. En su lugar, el `superloop` opera bajo una máquina de estados temporizada utilizando la función `millis()`, evaluando en cada ciclo si es el momento adecuado para ejecutar una tarea:

```cpp
void loop() {
  uint32_t ahoraMs = millis();

  // Superloop: atiende red, sensores, fusión, actuadores y pantalla de forma secuencial y rápida.
  atenderWifiYServidor(ahoraMs);
  procesarEcho(ahoraMs);
  reportarEcoSerie(ahoraMs);
  
  if (!esperandoEco && ahoraMs - ultimoDisparoEcoMs >= INTERVALO_ECHO_MS)
    iniciarMedicionEcho(ahoraMs);
    
  leerSensoresAmbientales(ahoraMs);
  actualizarFusion();
  actualizarActuadores(ahoraMs);
  actualizarBoton();
  mostrarLcd(ahoraMs);

  // Guardado de historial en RAM cada 2 segundos
  if (ahoraMs - ultimaMuestraHistorialMs >= INTERVALO_HISTORIAL_MS) {
    ultimaMuestraHistorialMs = ahoraMs;
    guardarMuestra(ahoraMs);
  }
}
```

---

## 5.3. Módulos de Software

El firmware se diseñó de manera modular para garantizar la escalabilidad y facilitar el mantenimiento del código base:

*   **Módulo de Adquisición (Sensado e ISR):** Gestiona las lecturas físicas. La captura del sensor ultrasónico es crítica, por lo que se separó en una Rutina de Servicio de Interrupción (ISR) en el pin ECHO (`capturarEcoISR`). Esta rutina ultracorta registra los flancos de subida y bajada de la onda de sonido usando `micros()` y levanta una bandera para que el superloop procese la distancia sin detener la CPU.
*   **Módulo de Fusión (Cálculo):** Toma los datos crudos, los normaliza y calcula el Índice de Riesgo (IR) aplicando la regla de Pareto (80% para la distancia del agua, 20% para un sub-cálculo ambiental que incluye el fotorresistor LDR, el DHT11 y el BMP180).
*   **Módulo Servidor Web:** Administra las rutas HTTP (`/`, `/api/status`, `/api/history`, `/api/silence`). Responde a las peticiones del Dashboard enviando tramas de datos JSON estructuradas dinámicamente.
*   **Módulo de Actuación:** Controla la interfaz local (parpadeo no bloqueante del LED RGB, intermitencia del buzzer y actualización controlada de la pantalla LCD).

---

## 5.4. Flujo General y Tolerancia a Fallos

El programa sigue un flujo lógico continuo que prioriza la seguridad. Si un componente físico falla, el sistema no debe colapsar:

```text
[INICIO] -> [Inicializar I2C, ISR y Hardware] -> [Iniciar WLAN / AP]
                                                   |
                                                   v
   +--------------------------------------- [BUCLE PRINCIPAL]
   |                                               |
   |---> (Si falla sensor DHT/BMP/LDR) ---> [Asignar NaN, alertar en LCD/Web y pausar Fusión]
   |---> (Si falla HC-SR04) --------------> [Filtro descarta picos. Si persiste: Modo FALLA]
   |---> (Si nivel es crítico) -----------> [Activar Alarma Física (Buzzer/LED Rojo)]
   |---> (Petición Web en Celular) -------> [Servir JSON asíncrono al Dashboard]
```

**Manejo de Errores (NaN):** Si un sensor meteorológico devuelve un valor nulo, la lógica del código conserva el último valor válido. Si la falla persiste, las banderas booleanas (ej. `dhtValido`) cambian a `false`, se reporta el estado `ESTADO_FALLA`, y se inhabilita el disparo acústico para evitar falsas alarmas comunitarias, pero se mantiene activa la medición del nivel del agua.

---

## 5.5. Interfaz Local y Dashboard Web

El ESP32 opera dentro de la red local. Al conectarse y acceder a la dirección IP del dispositivo, el operador visualiza el centro de control:

*[INSERTE AQUÍ: Video demostrativo detallado navegando por el Dashboard interactivo y probando la interfaz]*

*   **Dashboard Interactivo:** Desde el navegador del celular o PC, el sistema sirve una interfaz que carga los gráficos de nivel históricos, indicadores visuales de riesgo y las condiciones climáticas actuales extraídas de la ruta `/api/status`.
*   **Silenciamiento de Alarma:** Ante una alerta crítica tipo 1, el buzzer sonará. mientras que por una tipo 2 no lo hara.
> **Nota:** La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la Página 10: Referencias y anexos.