# Resultados y Análisis

---

## 7.1. Propósito de los Resultados

Esta sección presenta los datos experimentales consolidados durante las sesiones de prueba en laboratorio del 28 de septiembre. Nuestro propósito es demostrar el comportamiento real del **Water Monitoring System (WMS)** bajo escenarios controlados.

El análisis de estos resultados responde a dos preguntas fundamentales para validar el éxito del prototipo: 
1. ¿Es confiable y coherente la métrica de fusión multivariable para predecir escenarios de riesgo hídrico? 
2. ¿Responde el servidor web local (ESP32) de manera ágil y estable ante las peticiones del Dashboard?

---

## 7.2. Relación entre Distancia, Nivel y Alarma de Fusión

Para evaluar el comportamiento dinámico del algoritmo de fusión de sensores, consolidamos la siguiente matriz de estados recopilada durante la variación controlada de las señales físicas en el recipiente de prueba:

| Punto de Prueba | Distancia (cm) | Nivel (%) | Temp ($^\circ\text{C}$) | Luz Relativa (%) | Índice de Riesgo ($IR$) | Estado del Sistema | Acción del Actuador |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **01 (Normal)** | 5.0 | 100% | 21.5 | 30% | **0.08** | **Normal** | Verde / Silencio absoluto |
| **02 (Evaporación)** | 10.0 | 50% | 31.0 | 80% | **0.52** | **Advertencia** | Amarillo / Silencio (Pre-alerta) |
| **03 (Riesgo Predictivo)** | 12.0 | 30% | 34.8 | 95% | **0.74** | **Alerta Crítica** | Rojo / **Buzzer Activo** |
| **04 (Vacío Crítico)**| 15.0 | 0% | 22.0 | 25% | **0.82** | **Alerta Crítica** | Rojo / **Buzzer Activo** |

### Evolución de Alertas: Corte 1 vs. Corte 2

*   **En el Primer Corte (Lógica Reactiva Básica):** El sistema operaba de forma muy plana. La alarma solo pitaba si el nivel del agua bajaba de un límite estricto. Si el nivel estaba al 30%, el sistema reportaba estado "Normal", ignorando por completo si hacía un calor extremo y un sol directo que evaporaría el recurso en cuestión de horas.
*   **En el Segundo Corte (Fusión Predictiva 80/20):** Como se observa en el **Punto de Prueba 03**, aunque el agua no se ha agotado por completo (está al 30%), el cruce de un ambiente hostil (casi $35^\circ\text{C}$ con altísima luz relativa) dispara el cálculo a un $IR = 0.74$. El sistema actual rebalancea las cargas y actúa de manera predictiva, activando la Alarma Crítica antes de que el agua desaparezca del todo.

---

## 7.3. Análisis de Resultados y Estabilidad del Sistema

Los datos recopilados demostraron que las lecturas son correctas, coherentes y el sistema goza de una excelente estabilidad:

*   **Coherencia de Datos:** Las mediciones tomadas por los sensores in-situ reflejan fielmente los cambios físicos aplicados en el entorno controlado, sin picos irracionales.
*   **Desempeño del Dashboard (Red `WP01`):** Se comprobó una carga muy fluida de la interfaz del servidor web local. La información fluye de forma casi instantánea entre el prototipo y el dispositivo móvil, validando que el `superloop` procesa las peticiones JSON sin frenar la captura de datos.
*   **Eficacia de Silenciamiento:** El silenciamiento remoto vía web o mediante el pulsador físico anuló la alerta sonora al instante, manteniendo el estado visual en el LED y en la pantalla, lo que demuestra un correcto manejo de las interrupciones en el hardware.

---

## 7.4. Límites de la Medición y Comportamiento de Sensores

A pesar del buen desempeño, se identificaron los siguientes límites operativos que condicionan la toma de datos:

1.  **Fotorresistor LDR (Cambio de Métrica Crítico):** Debido a la nula disponibilidad en el mercado local del sensor I2C especializado (BH1750) durante el ensamble, **el equipo pivotó hacia el uso de un LDR analógico**. Esto representa un límite de medición importante: el LDR no entrega valores de irradiancia calibrada en $W/m^2$ ni en luxes (lx). Para solucionar esto, adaptamos el código midiendo la intensidad lumínica como un **Porcentaje de Luz Relativa (0% a 100%)**. Aunque es menos preciso a nivel meteorológico, cumple perfectamente con la lógica de indicar si el tanque está bajo sol directo o sombra.
2.  **Sensor Ultrasónico HC-SR04:** Presenta una zona muerta en distancias menores a 3 cm. En recipientes muy angostos, las ondas de sonido pueden rebotar en las paredes laterales generando ruido en la medición, lo cual mitigamos exitosamente por software descartando picos atípicos.
3.  **Sensor DHT11:** Tiene una resolución térmica menor y un tiempo de respuesta más lento comparado con el DHT22. No obstante, para un sistema de monitoreo hídrico donde los cambios climáticos (evaporación) ocurren de forma lenta a lo largo del día, este límite físico no afecta la eficacia de la alerta.

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center">
<img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/fdeecd68-8050-45ac-865e-bc33f4f0778f" />
</p>
<p align="center"><i>Universidad de La Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>