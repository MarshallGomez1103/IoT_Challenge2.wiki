# 6. Configuración experimental y validación

---

## 6.1. Objetivo de la validación

El proceso de validación técnica del **Water Monitoring System (WMS)** tuvo como objetivo principal evaluar el comportamiento del prototipo funcional bajo condiciones controladas que simulen los escenarios del Fenómeno de El Niño. 

Específicamente, buscamos comprobar la precisión de la adquisición de datos, la latencia de respuesta del servidor web asíncrono embebido, el correcto funcionamiento de la lógica de fusión del Índice de Riesgo (IR), el mecanismo de tolerancia a fallas de sensado (manejo de `NaN`), y la efectividad instantánea de los sistemas de silenciamiento de alarmas tanto físicos como remotos.

---

## 6.2. Configuración experimental

El protocolo de pruebas y validación se llevó a cabo el **26 de septiembre de 2026** en el laboratorio de Internet de las Cosas de la Universidad de la Sabana. El montaje experimental constó de los siguientes elementos:

*   **Recipiente de Prueba:** Una vasija plástica cilíndrica de 5 litros con una escala de altura de 30 cm, simulando un reservorio local de Sabana Centro.
*   **Controlador y Alimentación:** Microcontrolador NodeMCU ESP32-WROOM-32D alimentado de forma continua a través de su puerto Micro-USB por un adaptador de pared regulado de 5V y 2A.
*   **Infraestructura de Red:** Configuración del ESP32 en modo Punto de Acceso (AP), generando la red local `WMS_SABANA_CENTRO` en el canal 6, sin conexión a internet externa.

### Instrumentos de Referencia Empleados

Para verificar la fidelidad de las lecturas del dispositivo, se contrastaron los valores adquiridos con los siguientes instrumentos de laboratorio:

| Variable | Instrumento de Referencia | Precisión del Instrumento |
| :--- | :--- | :--- |
| **Distancia / Nivel** | Cinta métrica metálica industrial | $\pm 1$ mm |
| **Temperatura y Humedad** | Termohigrómetro digital calibrado | $\pm 0.5^\circ\text{C}$ / $\pm 3\%$ HR |
| **Radiación (Luz)** | Luxómetro digital de mano | $\pm 4\%$ de lectura |

### Procedimiento de Calibración

1.  **Calibración de Nivel:** Se fijó el sensor ultrasónico en el soporte superior del recipiente. Con el recipiente vacío (distancia de 25 cm al fondo), se calibró la lectura por software para representar un **0% de nivel**. Se llenó el recipiente con agua hasta dejar una distancia de 5 cm al sensor, calibrando esta medida como el **100% de nivel**.
2.  **Calibración del Luxómetro BH1750:** Se realizaron mediciones concurrentes en tres escenarios de iluminación (laboratorio a oscuras, iluminación estándar de oficina y luz directa focalizada) comparando la salida del sensor con el luxómetro de referencia, ajustando la ganancia y el factor de atenuación física del difusor traslúcido.

---

## 6.3. Variables observadas y Registro de Datos

Durante las sesiones de prueba se registraron de manera continua las siguientes variables con una periodicidad fija de **2 segundos** y una duración de sesión de 15 minutos:
*   Distancia medida al agua (cm).
*   Temperatura ambiente ($^\circ\text{C}$) y Humedad relativa ($\%$).
*   Presión atmosférica (hPa).
*   Radiación solar / Iluminación (lx).
*   Índice de Riesgo ($IR$, escala adimensional de 0.0 a 1.0).
*   Latencia de respuesta de la API JSON `/api/data` (ms).

### Registro en Casos de Falla de Conectividad o Sensado

En caso de simular una desconexión física de los sensores, el firmware se configuró para imprimir logs técnicos automáticos por el monitor serial a 115200 baudios, detallando el cambio de estado de la bandera `sensor_error` y el almacenamiento del último valor estable en el historial dinámico para evitar la interrupción abrupta de la visualización web.

---

## 6.4. Protocolo de pruebas

A continuación, se describen los casos de prueba diseñados para evaluar sistemáticamente cada requisito del sistema:

### Caso de Prueba 1: Adquisición de Datos y Estado Normal
*   **Condición Inicial:** Recipiente lleno a un nivel del 90% (distancia de 7 cm al sensor), temperatura en $22^\circ\text{C}$ y radiación estándar.
*   **Pasos:**
    1. Energizar el dispositivo y esperar la inicialización de la red Wi-Fi.
    2. Conectar un teléfono celular a la red `WMS_SABANA_CENTRO`.
    3. Acceder a la dirección IP `192.168.4.1` a través del navegador.
*   **Resultado Esperado:** La pantalla LCD local muestra "Nivel: OK". El LED RGB se ilumina de color Verde. El Dashboard carga correctamente tras ingresar las credenciales de Login y muestra los valores en tiempo real sincronizados con la LCD. El buzzer permanece en silencio.

### Caso de Prueba 2: Descenso de Nivel y Estado Crítico con Alarma
*   **Condición Inicial:** Dispositivo operando en estado normal.
*   **Pasos:**
    1. Vaciar gradualmente el agua del recipiente simulando el vaciado de un reservorio, hasta superar la distancia crítica de 25 cm (nivel inferior al 20%).
*   **Resultado Esperado:** El Índice de Riesgo supera el umbral crítico de 0.70. El LED RGB cambia de Verde a Rojo de manera instantánea. El buzzer se activa emitiendo una alarma acústica continua. La pantalla LCD muestra el mensaje "ALERTA: NIVEL BAJO". El Dashboard web actualiza su interfaz mostrando la notificación de alerta roja.

### Caso de Prueba 3: Silenciamiento Remoto y Físico de Alarma
*   **Condición Inicial:** Sistema en estado de alarma crítica con el buzzer activo.
*   **Pasos (Prueba A - Remota):**
    1. Desde el celular conectado al Dashboard web, presionar el botón de "Silenciar Alarma".
*   **Pasos (Prueba B - Física):**
    1. Restablecer el sistema a estado de alarma.
    2. Presionar el botón físico (*Push Button*) integrado en el chasis del prototipo.
*   **Resultado Esperado:** En ambos casos (A y B), el buzzer detiene su sonido de forma inmediata. El LED RGB permanece en color Rojo y el Dashboard web continúa mostrando el estado de alerta crítica, pero la alarma física sonora es anulada por el operador, demostrando el correcto funcionamiento de la interrupción y el endpoint de silenciamiento.

### Caso de Prueba 4: Tolerancia a Fallos por Desconexión en Caliente
*   **Condición Inicial:** Dispositivo operando en estado normal.
*   **Pasos:**
    1. Desconectar físicamente el pin de datos (DATA) del sensor DHT22 durante la ejecución activa del bucle.
*   **Resultado Esperado:** Durante los primeros 3 ciclos (6 segundos), el sistema mantiene en pantalla y web el último valor térmico válido. Al 4° ciclo, la pantalla LCD despliega el mensaje "Sensor Error" y el Dashboard registra la bandera de error. El LED RGB cambia a un parpadeo de color Amarillo y el buzzer acústico se bloquea para evitar disparos falsos. Al reconectar el sensor, el sistema recupera la lectura normal automáticamente en el siguiente ciclo.

---

## 6.5. Criterios de validación de la Rúbrica

Para considerar exitoso el proceso de validación del prototipo, se establecieron los siguientes umbrales de aceptación métrica:

1.  **Precisión del Nivel de Agua:** El margen de error entre la lectura arrojada por el sensor ultrasónico y la cinta métrica manual de referencia debe ser inferior a **$\pm 1$ cm** en todo el rango útil.
2.  **Latencia del Servidor Local:** El tiempo de carga de la interfaz HTML y la respuesta de las peticiones JSON de la API `/api/data` debe ser inferior a **150 ms** con al menos dos dispositivos conectados concurrentemente.
3.  **Repetibilidad:** El sistema debe responder de manera idéntica y consistente al someterse a 10 ciclos consecutivos de llenado y vaciado crítico.
4.  **Criterio de Prueba Fallida:** El proceso de validación se considera fallido si ocurre un reinicio inesperado de la CPU del ESP32 bajo tráfico web concurrente, si el buzzer no se desactiva instantáneamente al accionar el silenciamiento, o si el Índice de Riesgo no activa la alarma visual/sonora tras permanecer más de 5 segundos por debajo del nivel de agua del 20%.

---

## Checklist de Verificación de Requisitos

*Utilice esta lista de control en la Wiki para auditar el cumplimiento del contenido de esta sección:*

- [ ] ¿Qué comportamiento específico comprobamos en cada sesión?
- [ ] ¿Dónde y cuándo probamos, y qué recipiente, red, placa y alimentación usamos?
- [ ] ¿Qué instrumentos de referencia empleamos y cuál es su precisión?
- [ ] ¿Cómo calibramos el fotoresistor, el nivel lleno y el nivel crítico?
- [ ] ¿Qué variables registramos, con qué unidades, periodicidad y duración?
- [ ] ¿Cómo tomamos datos cuando no había WLAN o fallaba un sensor?
- [ ] ¿Cuál es el paso a paso, la condición inicial y el resultado esperado de cada prueba que realizamos?
- [ ] ¿Cómo ensayamos nivel normal, descendente y crítico, ambiente adverso, tablero, historial, notificación y silencio?
- [ ] ¿Qué datos crudos, capturas y fotos adjuntamos?
- [ ] ¿Qué error o repetibilidad aceptamos y con qué criterio?
- [ ] ¿Cómo comprobamos cada requisito y cada criterio de la rúbrica?
- [ ] ¿Qué resultado consideramos una prueba fallida?

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center"><i>Universidad de la Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>