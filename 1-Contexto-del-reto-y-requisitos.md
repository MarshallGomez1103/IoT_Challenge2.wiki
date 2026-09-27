# Contexto del Reto y Requisitos

---

## La Crisis Climática en Colombia: El Impacto de El Niño

Durante el presente año, el territorio colombiano ha enfrentado uno de los escenarios climáticos más complejos de las últimas décadas debido a la confirmación oficial del inicio del Fenómeno de El Niño [[1]](10-Referencias-y-anexos#ref-1). La escasez de precipitaciones y las anomalías térmicas han desencadenado alertas críticas en múltiples regiones, afectando directamente la seguridad hídrica y la estabilidad de los ecosistemas locales [[2]](10-Referencias-y-anexos#ref-2). 

Según los informes institucionales del IDEAM [[5]](10-Referencias-y-anexos#ref-5) y de la Gobernación de Cundinamarca, la situación en el departamento exige acciones inmediatas, cruzando variables atmosféricas y niveles hidráulicos locales [[3]](10-Referencias-y-anexos#ref-3):

| Cifras de la Emergencia | Impacto Territorial |
| :--- | :--- |
| **Déficit de Lluvias:** Afectación severa y prolongada en las cuencas altas abastecedoras de Sabana Centro [[5]](10-Referencias-y-anexos#ref-5). | **Riesgo Inminente:** 20 municipios de Cundinamarca en nivel de riesgo extremo por desabastecimiento hídrico e incendios según análisis de la CAR [[6]](10-Referencias-y-anexos#ref-6). |
| **Escenarios de Riesgo:** 16 tipificaciones de riesgo en Bogotá y la Sabana, incluyendo caídas críticas en el nivel de los embalses [[3]](10-Referencias-y-anexos#ref-3). | **Impacto Sistémico:** Amenaza directa al suministro de agua potable comunitaria, la agricultura y la salud pública [[4]](10-Referencias-y-anexos#ref-4). |

---

> ### *"¿Cómo es posible que no estemos cuidando cada gota de agua?"*
> 
> En un territorio donde el recurso hídrico solía percibirse como inagotable, la crisis actual nos confronta con una realidad ineludible: la inacción ya no es una opción. Cada litro de agua perdido o mal administrado acelera el desabastecimiento de comunidades enteras. 
>
> A partir de esta urgencia nace el concepto del **Water Monitoring System (WMS)**, respondiendo a la siguiente **pregunta guía del proyecto**:
>
> *¿Cómo diseñar un sistema embebido de bajo costo que monitoree el nivel de agua y variables ambientales, identifique localmente una posible condición de escasez y emita alertas visuales y sonoras in-situ, adicionalmente de forma local con WLAN, sin utilizar protocolos de comunicación externos como MQTT?*

---

## Filosofía de Diseño, Requisitos y Alcance del Segundo Corte

El desarrollo del WMS se rige por tres pilares fundamentales que garantizan su viabilidad operativa en entornos rurales, respondiendo de forma directa a las necesidades del clima actual:

* **Despliegue "Plug and Play"**
  El dispositivo está diseñado para una instalación inmediata en los puntos críticos de suministro y almacenamiento. Su puesta en marcha requiere un esfuerzo técnico mínimo, permitiendo que las autoridades locales activen el monitoreo rápidamente sin necesidad de configuraciones de red complejas.
* **Notificación "In-Situ"**
  La resiliencia comunitaria depende de la velocidad de reacción. El sistema integra alarmas físicas (sonoras/visuales) y una pantalla local que informan de manera instantánea a los habitantes de la zona sobre caídas críticas en los niveles de agua, sin depender de que revisen un teléfono o tengan acceso a internet.
* **Tablero de Control Local y Seguro (Dashboard)**
  Para un análisis exhaustivo de estadísticas e históricos, el sistema aloja un servidor web embebido. Las autoridades pueden conectarse mediante credenciales seguras exclusivamente a la red Wi-Fi (WLAN) de la zona para auditar datos, revisar eventualidades y desactivar alarmas remotamente de forma segura.

### Origen de los Requisitos y Alcance de la Entrega

Casi la totalidad de las especificaciones y restricciones técnicas de este proyecto se tomaron directamente del enunciado del reto provisto por el docente. No obstante, como equipo decidimos aportar valor agregado y creatividad en el diseño estético de la carcasa, la interfaz del Dashboard web local y la implementación de un Login seguro para la administración del dispositivo.

Por iniciativa propia del equipo de desarrollo, planificamos la integración de un modelo de TinyML para análisis predictivo local en el ESP32. Sin embargo, priorizando la estabilidad del servidor web y la lógica concurrente de los sensores en este segundo corte, tomamos la decisión de reprogramar esta ambiciosa funcionalidad como el pilar central del tercer corte, asegurando una implementación robusta y libre de fallos.

---

## Conectividad y Adquisición Concurrente de Datos

El diseño del prototipo se enfrenta a limitaciones severas de infraestructura en zonas vulnerables. Para garantizar su funcionamiento, se establecieron decisiones de ingeniería basadas en arquitecturas de comunicación y modularidad de IoT industrial [[7]](10-Referencias-y-anexos#ref-7):

### Simulación de la WLAN Autorizada

Para simular de manera efectiva la red de área local inalámbrica de las autoridades locales sin depender de infraestructura externa, configuramos el ESP32 para operar como un **Punto de Acceso (Hotspot)** local sin conexión a internet. 

Cualquier dispositivo móvil o computador se conecta de forma directa a esta red local segura generada por la placa. A través de este enlace, el celular o PC puede cargar la interfaz web local, procesar el login y acceder al tablero de control, garantizando que el tráfico de datos permanezca restringido de forma exclusiva a las inmediaciones físicas del hardware de monitoreo.

### Captura Eficiente de la Señal de Eco (ECHO) por Interrupción

Con el fin de evitar el uso de funciones bloqueantes como `pulseIn()` (que detendrían la CPU del microcontrolador e interrumpirían el flujo del servidor web local), implementamos la captura del sensor ultrasónico HC-SR04 utilizando **interrupciones por cambio de estado (CHANGE)** en el pin de ECHO:

1. El pin de TRIGGER del sensor se activa con un pulso rápido de 10 microsegundos generado en el ciclo secuencial del `superloop`.
2. Al iniciar la señal de retorno en el pin de ECHO, la transición a estado alto (RISING) dispara la Rutina de Servicio de Interrupción (ISR), donde únicamente registramos el tiempo inicial mediante la función `micros()`.
3. Al finalizar la señal de retorno (FALLING), la interrupción se dispara nuevamente para capturar el tiempo de finalización y calcular la diferencia en microsegundos, almacenando el resultado en una variable de tipo `volatile`.
4. El procesamiento pesado (conversión matemática a centímetros) y las lecturas del resto de sensores (BH1750, DHT22, BMP180) se ejecutan de forma asíncrona dentro de la rutina principal del `superloop`. Esto nos permite realizar lecturas concurrentes y dinámicas en tiempo real sin requerir hilos ni tareas adicionales de FreeRTOS, siguiendo patrones consolidados de sistemas embebidos de bajo consumo [[8]](10-Referencias-y-anexos#ref-8).

### Recuperación y Rearmado del Hardware

Para esta entrega se realizó un rearmado casi total de la estructura física del dispositivo para mejorar su resistencia mecánica y transporte. No obstante, logramos recuperar y reutilizar exitosamente el módulo ESP32 y los sensores del primer corte, reajustando el conexionado y el mapeo de pines para acoplarlos de manera segura a la nueva placa de prototipado.

---

## Checklist de Verificación de Requisitos

*Utilice esta lista de control en la Wiki para auditar el cumplimiento del contenido de esta sección:*

- [ ] ¿Qué fuentes recientes respaldan cada cifra o afirmación sobre la necesidad hídrica de Sabana Centro y cómo las citamos en formato IEEE?
- [ ] ¿Cuál es la pregunta guía del proyecto que integra nivel del agua, condiciones ambientales, fusión y tablero local?
- [ ] ¿Qué evidencia observable podemos presentar para cada requisito de medición de nivel, índice ambiental, fusión, alarmas y tablero?
- [ ] ¿Cómo comprobamos que el usuario puede ver el historial y las notificaciones, y silenciar la alarma física?
- [ ] ¿Qué requisitos tomamos directamente del enunciado y cuáles decidimos agregar como equipo?
- [ ] ¿Qué partes del segundo corte terminamos, cuáles dejamos parciales y cuáles quedaron fuera de alcance?
- [ ] ¿Qué red Wi-Fi usamos en la entrega, cómo conectamos el celular y qué diferencia hay entre un punto de acceso de demostración y la WLAN autorizada?
- [ ] ¿Cómo implementamos la captura de ECHO mediante una ISR breve y procesamos las demás tareas en el superloop, sin crear hilos o tareas?
- [ ] ¿Qué respuesta nos dio el docente sobre esta división entre interrupción y superloop?
- [ ] ¿Qué piezas prestadas tuvimos que recuperar y rearmar después del primer corte, y qué inconvenientes encontramos?

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center"><i>Universidad de la Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>