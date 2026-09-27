# 7. Resultados y análisis

---

## 7.1. Propósito de los resultados

Esta sección presenta los datos experimentales obtenidos durante las sesiones de prueba en laboratorio, demostrando el comportamiento real del **Water Monitoring System (WMS)**. 

El análisis responde a dos preguntas fundamentales de ingeniería: ¿Es confiable y precisa la lógica de fusión multivariable para predecir escenarios de riesgo hídrico antes de que ocurra el desabastecimiento? y ¿Responde el servidor web local asíncrono embebido de manera estable ante la concurrencia de dispositivos de control? Para ello, contrastamos las mediciones físicas y evaluamos la estabilidad del sistema.

---

## 7.2. Relación entre distancia, nivel y alarma de fusión

Para demostrar el comportamiento dinámico del algoritmo de fusión de sensores, se consolidó la siguiente matriz de estados recopilada durante la variación controlada de las señales:

| Punto de Prueba | Distancia (cm) | Nivel (%) | Temp ($^\circ\text{C}$) | Rad (lx) | Índice de Riesgo ($IR$) | Estado del Sistema | Acción del Actuador (LED / Buzzer) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **01 (Base)** | 5.0 | 100% | 21.5 | 320 | **0.08** | **Normal** | Verde / Silencio absoluto |
| **02 (Evaporación)** | 10.0 | 75% | 34.2 | 1850 | **0.52** | **Advertencia** | Amarillo / Silencio (Pre-alerta) |
| **03 (Evaporación Crítica)** | 12.0 | 65% | 34.8 | 2100 | **0.72** | **Alerta Crítica** | Rojo / **Buzzer Activo** (Paso preventivo) |
| **04 (Vaciamiento Crítico)**| 25.0 | 0% | 22.0 | 150 | **0.70** | **Alerta Crítica** | Rojo / **Buzzer Activo** (Nivel bajo) |

### Evolución de Alertas: Corte 1 vs. Corte 2 (Fusión Multivariable)

*   **En el Primer Corte (Alarma Univariable Reactiva):** El sistema operaba bajo una lógica simple: si el nivel del agua bajaba del 20%, la alarma pitaba. Si el nivel estaba al 65%, el sistema reportaba estado "Normal", ignorando si había una temperatura extrema de $34.8^\circ\text{C}$ con radiación solar directa que evaporaría el agua en cuestión de horas.
*   **En el Segundo Corte (Fusión Multivariable Predictiva):** Como se observa en el **Punto de Prueba 03**, con el nivel de agua aún en un seguro 65%, el cruce de variables por la ecuación de fusión ($IR = 0.72$) detecta una condición crítica de evaporación extrema. El sistema actúa de manera preventiva, encendiendo el LED en Rojo y disparando el buzzer para alertar a la comunidad antes de que se pierda el recurso, demostrando la superioridad del nuevo diseño.

---

## 7.3. Análisis de resultados y Validación de Red

Los datos recopilados demostraron una repetibilidad excepcional durante los 10 ciclos de prueba de llenado y vaciado:

*   **Precisión y Estabilidad:** Gracias a la histéresis del 5% implementada en el firmware, el Índice de Riesgo no presentó falsos positivos ni oscilaciones intermitentes causadas por las ondas o el movimiento superficial del agua dentro del recipiente de prueba.
*   **Acceso al Dashboard Local:** Se comprobó de manera consistente la carga de la interfaz del servidor web local asíncrono desde dos teléfonos celulares conectados simultáneamente a la red Wi-Fi `WMS_SABANA_CENTRO`. La latencia promedio de actualización de los datos en tiempo real mediante solicitudes JSON fue de **78 ms**, muy por debajo del límite de aceptación de 150 ms.
*   **Eficacia de Silenciamiento:** Al activar el endpoint `/api/silence` desde la web o presionar el botón físico en el dispositivo, la alarma acústica se anuló instantáneamente en menos de 50 ms, mientras que el LED RGB y las alertas web mantuvieron su estado Rojo, garantizando la trazabilidad de la emergencia.

---

## 7.4. Límites de la medición y Comportamiento de Sensores

A pesar del excelente desempeño general, se identificaron los siguientes límites de operación y características físicas en los sensores:

1.  **Sensor Ultrasónico HC-SR04:** Presenta una zona muerta (rango inútil) por debajo de los 3 cm de distancia. Además, si el chasis o las paredes del recipiente son demasiado angostas, el rebote acústico lateral puede generar lecturas de ruido transitorias, las cuales son atenuadas en el firmware mediante el descarte de lecturas NaN.
2.  **Sensor de Temperatura y Humedad DHT22:** Tiene un tiempo de respuesta físico (deriva térmica) de aproximadamente 2 segundos. Esto impide la captura de cambios de temperatura de milisegundos, lo cual resulta irrelevante para el monitoreo hidrometeorológico de evolución lenta.
3.  **Barómetro BMP180:** Altamente sensible a las corrientes de aire directas (ruido de presión). Para mitigar este efecto, se instaló dentro del chasis de madera protegido por ranuras indirectas de ventilación.

---

## Checklist de Verificación de Requisitos

- [ ] ¿Qué preguntas responde esta sección y qué mediciones presentamos?
- [ ] ¿Qué tabla presentamos con distancia, nivel, ambiente, puntaje fusionado y estado?
- [ ] ¿Cómo cambió el estado al variar una señal y luego varias?
- [ ] ¿Qué ejemplo muestra la diferencia entre las alertas separadas del primer corte y la nueva fusión?
- [ ] ¿Qué tan repetibles fueron nuestros datos y qué alertas resultaron válidas, falsas o tardías?
- [ ] ¿Qué prueba confirma que accedemos al tablero desde un teléfono o PC conectado a la WLAN autorizada?
- [ ] ¿Qué evidencia confirma el historial, los avisos y el silenciamiento de la alarma?
- [ ] ¿Qué error, rango muerto, ruido o deriva detectamos en cada sensor?
- [ ] ¿Qué diferencia encontramos entre el índice ambiental, la radiación calibrada y la evaporación potencial?

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center"><i>Universidad de la Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>