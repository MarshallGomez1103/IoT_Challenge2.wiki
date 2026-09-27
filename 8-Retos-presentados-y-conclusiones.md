# 8. Retos presentados y conclusiones

---

## 8.1. Retos presentados durante el desarrollo

El desarrollo del **Water Monitoring System (WMS)** estuvo lleno de desafíos de hardware y software que exigieron del equipo una rápida capacidad de resolución y análisis crítico:

### Desafíos en el Hardware y Rearmado

Al recuperar el ESP32 y los sensores del primer corte, nos enfrentamos a problemas de falsos contactos en la protoboard debido al desgaste físico previo. Además, durante el rearmado, el microcontrolador se bloqueaba intermitentemente al encenderse. 

Identificamos que este comportamiento se debía a que estábamos utilizando el pin GPIO12 para el TRIGGER del sensor ultrasónico. El GPIO12 es un **pin de arranque (strapping pin)** en el ESP32; si se detecta en estado alto al iniciar el chip, altera el voltaje de la memoria flash interna y detiene el arranque. La solución consistió en remapear las señales hacia pines neutros de propósito general, garantizando un arranque seguro.

### Optimización de la ISR y el Servidor Web

*   **Bloqueos en la ISR:** En las primeras pruebas, el ESP32 sufría un reinicio crítico por pánico del procesador (`Guru Meditation Error`). Descubrimos que la interrupción del pin ECHO incluía operaciones aritméticas complejas y funciones de impresión por consola (`Serial.print`). Para solucionarlo, eliminamos todo el código pesado de la ISR, dejándola con la única función de capturar el tiempo en microsegundos y levantar una bandera de lectura rápida.
*   **Concurrencia del Servidor Web:** El servidor web estándar bloqueaba el flujo del programa al recibir múltiples peticiones HTTP concurrentes desde los teléfonos celulares de prueba. La migración hacia la biblioteca asíncrona `ESPAsyncWebServer` resolvió este cuello de botella por completo, permitiendo despachar las consultas asíncronas de la API JSON en segundo plano sin ralentizar el `superloop`.

### Adaptación por Retroalimentación Docente

Atendiendo a las valiosas recomendaciones del Dr. Aranda, decidimos no implementar tareas o hilos concurrentes manuales mediante FreeRTOS. El docente nos aconsejó que para un prototipo de sensado local, la sobrecarga generada por el cambio de contexto de tareas y la necesidad de usar semáforos para proteger variables compartidas añadía complejidad innecesaria. En su lugar, optamos por la combinación de una ISR ultraligera para el ultrasónico y una máquina de estados temporizada en el `superloop`, una decisión que simplificó el código y garantizó estabilidad absoluta.

---

## 8.2. Alcance logrado

Durante este segundo corte, el equipo logró alcanzar y verificar con éxito los siguientes hitos técnicos:

1.  **Monitoreo Multivariable:** Medición precisa de nivel, temperatura, humedad relativa y presión atmosférica.
2.  **Lógica de Fusión Funcional:** Implementación matemática del Índice de Riesgo para alertas preventivas de sequía.
3.  **Visualización In-Situ e Inalámbrica:** Despliegue de datos dinámicos en la LCD local y un Dashboard interactivo local con pantalla de Login segura.
4.  **Tolerancia a Fallos:** Lógica de filtrado de lecturas nulas (`NaN`) y mantenimiento de históricos locales.

**Pendientes para el Siguiente Corte:**
El despliegue de un modelo de TinyML para análisis predictivo local fue reprogramado por iniciativa propia de nuestro equipo para el tercer corte, permitiendo consolidar primero una base de comunicaciones y sensado sumamente estable antes de incorporar inteligencia artificial en el borde (*Edge AI*).

---

## 8.3. Conclusiones

*   **Viabilidad del Monitoreo de Bajo Costo:** El proyecto demuestra que es posible diseñar e implementar sistemas IoT altamente efectivos para la resiliencia comunitaria ante el Fenómeno de El Niño sin depender de costosas infraestructuras comerciales.
*   **Poder de la Fusión Sensorial:** Comprobamos que el cruce ponderado de variables (nivel de agua, temperatura y radiación) es sustancialmente superior a las alertas basadas en un solo sensor, permitiendo al sistema actuar de forma preventiva antes de que ocurra la pérdida total del recurso.
*   **Independencia y Seguridad por Red Local:** Operar bajo un esquema de red local cerrada (WLAN) embebida en la placa ofrece un canal de comunicación de alta seguridad, libre de costos de operación mensual y protegido contra ciberataques externos, ideal para la administración municipal rural.

---

## 8.4. Actividades fuera del alcance actual (Trabajo Futuro)

Para llevar el WMS del laboratorio a un despliegue real en campo, se proponen las siguientes mejoras estratégicas:

*   **Sustitución de Hardware Industrial:** Reemplazar el sensor ultrasónico HC-SR04 por el modelo impermeable **JSN-SR04T** y encapsular la electrónica en un gabinete hermético con certificación IP65.
*   **Autonomía Energética:** Integrar una batería de LiPo acoplada a un pequeño panel solar de 5W y reestructurar el firmware para usar los modos de bajo consumo del ESP32 (*Deep Sleep*).
*   **Despliegue de Edge AI:** Incorporar el modelo de TinyML planificado en el tercer corte para predecir la tasa de descenso del nivel del agua basándose en el comportamiento histórico local de la radiación y temperatura.

---

## Checklist de Verificación de Requisitos

- [ ] ¿Qué dificultades tuvimos al recuperar y rearmar las piezas prestadas?
- [ ] ¿Qué problema encontramos en la ISR, Wi-Fi, de arranque o calibración y cómo lo resolvimos?
- [ ] ¿Qué decisiones cambiamos a partir de la retroalimentación del docente?
- [ ] ¿Qué requisitos dejamos verificados, parciales o pendientes?
- [ ] ¿Qué evidencia concreta respalda cada afirmación que hacemos?
- [ ] ¿Qué aprendimos sobre monitoreo hídrico, fusión y comunicación local?
- [ ] ¿Qué muestran nuestros resultados sobre la utilidad del prototipo?
- [ ] ¿Qué trabajo futuro proponemos para mejorar calibración, radiación o evaporación, conectividad, autonomía y despliegue en campo?

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center"><i>Universidad de la Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>
