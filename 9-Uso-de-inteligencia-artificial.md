# 9. Uso de inteligencia artificial

---

## 9.1. Declaración de uso

En concordancia con las políticas académicas de la Facultad de Ingeniería de la Universidad de la Sabana, el equipo declara que hizo uso ético y de soporte técnico de herramientas de Inteligencia Artificial Generativa durante el desarrollo del **Water Monitoring System (WMS)**. 

Estimamos que aproximadamente un **20-25%** del contenido escrito de la Wiki recibió asistencia directa en forma de corrección de estilo, estructuración en formato Markdown y refinamiento gramatical. Sin embargo, el 100% de las pruebas experimentales, el ensamblaje circuital, la toma de datos reales de laboratorio y las decisiones de arquitectura de ingeniería fueron ejecutados de manera presencial por los integrantes del equipo.

---

## 9.2. Herramientas consultadas

Las consultas y lógicas de validación se llevaron a cabo entre el **20 y el 27 de septiembre de 2026** utilizando las siguientes plataformas:

*   **ChatGPT (GPT-4o):** Para la depuración rápida del código C++, la conversión de unidades lumínicas y la estructuración del flujo secuencial de la API JSON.
*   **Claude 3.5 Sonnet:** Para el refinamiento gramatical, la redacción orgánica de la Wiki técnica y la estructuración formal de las tablas comparativas.
*   **Gemini 1.5 Pro:** Para la conceptualización inicial del Índice de Riesgo y lluvia de ideas sobre cómo simular variables de presión en un entorno controlado.

---

## 9.3. Forma de uso

La asistencia de IA se enfocó principalmente en optimizar la productividad del equipo y acelerar la resolución de problemas técnicos específicos:

*   **Estructuración y Tablas:** Generación y estilización en Markdown de las tablas circuitales de pines, la matriz de responsabilidades y los diagramas conceptuales de flujo.
*   **Plantillas de Código Web:** Generación del esqueleto asíncrono en JavaScript para la actualización dinámica de los gráficos en el Dashboard del celular sin necesidad de recargar la página web.
*   **Análisis Crítico de Errores:** Thomas utilizó prompts interactivos para consultar las causas del error de arranque (*strapping pins*) del ESP32, permitiéndonos identificar rápidamente que el pin GPIO12 estaba interfiriendo con el voltaje de la memoria flash en el encendido.

---

## 9.4. Registro de consultas (Prompts Clave)

Para garantizar la total transparencia del proceso, transcribimos a continuación las instrucciones exactas y las preguntas más críticas que formulamos a los modelos de IA:

1.  **Prompt sobre Concurrencia (Thomas):**  
    > *"Necesito crear un servidor web embebido en un ESP32 que sirva un JSON asíncronamente con datos de sensores. El servidor no debe bloquear el loop de lectura de sensores. ¿Debo usar WebServer estándar o ESPAsyncWebServer? Dame un ejemplo de cómo estructurar una respuesta JSON no bloqueante."*
2.  **Prompt sobre Captura de Ultrasónico (Thomas):**  
    > *"Escribe una rutina de interrupción (ISR) limpia y no bloqueante para capturar el pin ECHO de un HC-SR04 en un ESP32 usando CHANGE. Evita usar pulseIn() o delay() para que no bloquee el microcontrolador."*

---

## 9.5. Validación de respuestas y Descartes

Cada respuesta generada por la IA fue rigurosamente auditada y contrastada por el equipo utilizando fuentes oficiales e instrumentos reales:

*   **Fuentes de Validación:** Evaluamos cada propuesta de código y conexionado contra el *ESP32 Technical Reference Manual (v4.6)* de Espressif y las hojas de datos oficiales de los sensores DHT22 y BMP180.
*   **Sugerencias Descartadas:** 
    *   *Descarte 1 (FreeRTOS):* La IA sugirió inicialmente crear tareas y semáforos concurrentes en FreeRTOS para gestionar el sensado y la red web por separado. Siguiendo el feedback del docente, descartamos esta sugerencia por añadir sobrecarga innecesaria al procesador para un sistema local de bajo consumo.
    *   *Descarte 2 (Lecturas bloqueantes):* Algunos modelos propusieron usar la biblioteca `DHT` estándar con esperas de tiempo explícitas. Esto se rechazó por completo debido a que generaba una latencia inaceptable en las peticiones HTTP de los usuarios.

---

## 9.6. Aplicación específica a la solución

La recomendación técnica más valiosa aplicada al prototipo real fue la sugerencia de declarar la variable que mide el tiempo del pin ECHO como `volatile unsigned long` en la ISR. El compilador de C++ tiende a optimizar variables que no se modifican dentro del flujo secuencial del `loop()`, lo que provocaba que la CPU ignorara las actualizaciones asíncronas de la interrupción. La aplicación de esta palabra clave (`volatile`) solucionó instantáneamente los errores de lectura de distancia a nivel de hardware, garantizando un sensado hídrico de alta precisión.

---

## Checklist de Verificación de Requisitos

*Utilice esta lista de control en la Wiki para auditar el cumplimiento del contenido de esta sección:*

- [ ] ¿Qué asistencia de IA recibimos como equipo?
- [ ] ¿Qué porcentaje aproximado de la escritura final recibió asistencia y cómo lo estimamos?
- [ ] ¿Qué herramientas o modelos utilizamos y en qué fechas?
- [ ] ¿Para qué tareas concretas los consultamos?
- [ ] ¿Qué fragmentos de código, explicaciones, tablas o borradores recibieron asistencia?
- [ ] ¿Qué revisamos, modificamos y asumimos como equipo?
- [ ] ¿Qué enlaces a conversaciones agregamos o qué preguntas e instrucciones exactas transcribimos?
- [ ] ¿Qué hojas de datos, pruebas, fuentes oficiales o mediciones usamos para revisar cada respuesta?
- [ ] ¿Qué sugerencias descartamos y por qué?
- [ ] ¿Qué recomendación aplicamos y dónde se observa en el firmware o la documentación?
- [ ] ¿Cómo verificamos su efecto en el prototipo?

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center"><i>Universidad de la Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>