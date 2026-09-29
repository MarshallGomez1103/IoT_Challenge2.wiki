# Configuración Experimental y Validación

---

## 6.1. Objetivo de la Validación

El proceso de validación técnica del **Water Monitoring System (WMS)** tuvo como objetivo principal evaluar el comportamiento del prototipo funcional bajo condiciones controladas (aún no en campo) para simular los escenarios de sequía del Fenómeno de El Niño. 

Al igual que se hizo con la primera versión del proyecto, esta sesión buscó comprobar la adquisición de datos, la latencia de respuesta del servidor web, el funcionamiento de las lógicas de alerta y las mejoras implementadas en portabilidad y diseño compacto.

---

## 6.2. Configuración Experimental

El protocolo de pruebas y validación se llevó a cabo el **28 de septiembre de 2026** en los laboratorios de la Universidad de La Sabana, específicamente en el **Edificio B**. El montaje experimental constó de los siguientes elementos:

*   **Recipiente de Prueba:** Un contenedor simulando un reservorio local, lleno con agua para medir las variaciones físicas.
*   **Alimentación (*Plug and Play*):** El módulo WMS fue conectado directamente a la corriente de pared mediante un adaptador estándar, garantizando una alimentación estable sin depender de computadores.
*   **Infraestructura de Red Local:** El ESP32 fue configurado para generar su propio Hotspot. La red emitida se configuró con el SSID `WP01`. Al conectarse a esta red, se ingresaba a la dirección IP estática `192.168.10.7` para cargar el Dashboard de control.

### Procedimiento de Calibración en Laboratorio

Durante la puesta en marcha, se detectaron y corrigieron desfases físicos:
1.  **Sensor Ultrasónico (HC-SR04):** Inicialmente, el sensor estaba arrojando una lectura errónea de 30 cm de vacío, lo cual era físicamente imposible para las dimensiones del recipiente. Se realizaron ajustes en el montaje y en la calibración del código hasta que el sensor registró la medida real del espacio libre de agua, estabilizándose en un rango lógico de **6 a 7 cm**.
2.  **Fotorresistor (LDR):** Se verificó la respuesta del sensor de luz a las variaciones del entorno del laboratorio, determinando que no requería calibraciones profundas adicionales para arrojar valores lógicos de iluminación relativa.

---

## 6.3. Variables Observadas y Latencia

Durante las pruebas, se registraron de manera continua las siguientes variables para verificar su envío al Dashboard:
*   Nivel del agua (espacio libre en cm).
*   Temperatura ambiente y humedad relativa (DHT11).
*   Radiación/Luz relativa (LDR).

**Análisis de Latencia (Delay):**
Uno de los focos principales de la prueba fue medir el tiempo de retardo (*lag*) entre el sensado físico en el prototipo y su visualización en el Dashboard web. Se comprobó exitosamente que la información llega de forma casi instantánea. Gracias a la arquitectura asíncrona y al `superloop` del código, el retardo es imperceptible para el usuario, operando prácticamente en tiempo real.

---

## 6.4. Casos de Prueba

Para esta sesión, se simplificaron los casos de evaluación centrándose en el comportamiento lógico del sistema:

### Caso 1: Adquisición de Datos Lógicos (Entorno Controlado)
*   **Procedimiento:** Se encendió el módulo sobre el recipiente con agua y se monitoreó el Dashboard desde un dispositivo conectado a la red `WP01`.
*   **Resultado:** Se comprobó que el sistema toma medidas reales y lógicas coherentes con el entorno controlado del laboratorio. La temperatura, humedad y distancia reflejaron los valores físicos esperados sin lecturas atípicas (ruido).

### Caso 2: Tolerancia a Desconexión del Cliente
*   **Procedimiento:** Se forzó la desconexión del celular/computador que visualizaba el Dashboard, simulando una pérdida de conexión por parte del usuario.
*   **Resultado:** El módulo WMS demostró independencia. Al desconectarse el cliente, el ESP32 continuó recolectando datos, calculando el riesgo y gestionando las alarmas (LED y buzzer) *in-situ* sin detener su ejecución, protegiendo la verificación física hasta que la conexión remota fue restaurada.

---

## 6.5. Criterios de Validación Aceptados

El prototipo fue considerado funcional tras cumplir con los siguientes criterios:

1.  **Margen de Error Aceptable:** Las mediciones se mantuvieron dentro de un rango lógico y coherente para el entorno de prueba, tras la calibración inicial.
2.  **Tiempo de Carga Óptimo:** La interfaz web cargó de manera fluida y la actualización de los datos se dio sin cuelgues ni congelamientos.
3.  **Repetibilidad:** Se realizaron varios intentos de lectura y conexión, obteniendo resultados consistentes y similares en cada iteración.
4.  **Resolución de Fallos:** Cualquier inconsistencia menor detectada durante la prueba fue corregida de inmediato mediante ajustes rápidos en el código, logrando estabilizar el sistema.

---

## 6.6. Uso Declarativo de Inteligencia Artificial (Desarrollo y Pruebas)

Es importante declarar que, durante la fase de desarrollo y las pruebas de laboratorio, se utilizaron herramientas de Inteligencia Artificial (como ChatGPT o Gemini) como asistentes técnicos de programación. Su uso se limitó exclusivamente a la revisión de fallas de código, depuración de errores lógicos y optimización de sintaxis. 

El diseño arquitectónico, el ensamblaje físico, la calibración real y la ejecución de las pruebas son resultado de un **trabajo analítico realizado 100% por humanos** (el equipo de ingenieros). Para más detalles, consulte la [Página 9: Uso de inteligencia artificial](9-Uso-de-inteligencia-artificial).

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center">
<img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/fdeecd68-8050-45ac-865e-bc33f4f0778f" />
</p>
<p align="center"><i>Universidad de La Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>