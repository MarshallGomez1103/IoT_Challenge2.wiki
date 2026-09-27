# Contexto del Reto y Requisitos

---

## La Crisis Climática en Colombia: El Impacto de El Niño

En el presente año 2026, Colombia ha enfrentado uno de sus escenarios climáticos más graves de las últimas décadas debido a la confirmación oficial, por parte del Gobierno Nacional, del inicio del Fenómeno de El Niño [[1]](10-Referencias-y-anexos#ref-1). Esto ha implicado severas consecuencias, tales como la escasez de precipitaciones y anomalías térmicas. 

Como resultado, se han desencadenado alertas en múltiples municipios, afectando críticamente la estabilidad de las fuentes hídricas. Según informes del IDEAM [[5]](10-Referencias-y-anexos#ref-5) y la Gobernación de Cundinamarca, esta situación exige acciones inmediatas, cruzando variables atmosféricas y niveles hidráulicos locales [[3]](10-Referencias-y-anexos#ref-3):

| Cifras de la Emergencia | Impacto Territorial |
| :--- | :--- |
| **Déficit de Lluvias:** Afectación severa y prolongada en las cuencas altas abastecedoras de Sabana Centro [[5]](10-Referencias-y-anexos#ref-5). | **Riesgo Inminente:** 20 municipios de Cundinamarca en nivel de riesgo extremo por desabastecimiento hídrico e incendios según análisis de la CAR [[6]](10-Referencias-y-anexos#ref-6). |
| **Escenarios de Riesgo:** 16 tipificaciones de riesgo en Bogotá y la Sabana, incluyendo caídas críticas en el nivel de los embalses [[3]](10-Referencias-y-anexos#ref-3). | **Impacto Sistémico:** Amenaza directa al suministro de agua potable comunitaria, la agricultura y la salud pública [[4]](10-Referencias-y-anexos#ref-4). |

A partir de esta urgencia técnica y ambiental, se plantea la siguiente **pregunta guía del proyecto**:

> *¿Cómo diseñar un sistema embebido de bajo costo que monitoree el nivel de agua y variables ambientales, identifique localmente una posible condición de escasez y emita alertas visuales y sonoras in-situ, adicionalmente de forma local con WLAN, sin utilizar protocolos de comunicación externos como MQTT?*

---

## Criterios de Diseño y Operación

El desarrollo del WMS se rige por especificaciones técnicas que garantizan su viabilidad operativa en entornos rurales:

* **Despliegue "Plug and Play":** El dispositivo está diseñado para una instalación inmediata en los puntos críticos de suministro y almacenamiento. Su puesta en marcha requiere un esfuerzo técnico mínimo, permitiendo que las autoridades locales activen el monitoreo rápidamente sin necesidad de configuraciones de red complejas.
* **Notificación "In-Situ":** La resiliencia comunitaria depende de la velocidad de reacción. El sistema integra alarmas físicas (sonoras/visuales) y una pantalla local que informan de manera instantánea a los habitantes de la zona sobre caídas críticas en los niveles de agua, sin depender de dispositivos móviles o acceso a internet.
* **Tablero de Control Local y Seguro (Dashboard):** Para un análisis exhaustivo de estadísticas e históricos, el sistema aloja un servidor web embebido. Las autoridades pueden conectarse mediante credenciales seguras exclusivamente a la red Wi-Fi (WLAN) de la zona para auditar datos, revisar eventualidades y desactivar alarmas remotamente de forma segura.

---

## Alcance de la Entrega

Casi la totalidad de las especificaciones y restricciones técnicas de este proyecto se tomaron directamente del enunciado del reto provisto por el docente. No obstante, como equipo decidimos aportar valor agregado mediante el diseño estético de la carcasa, una interfaz del *Dashboard* web local amigable y la implementación de un *Login* seguro para la administración del dispositivo.

Como trabajo futuro programado para el tercer corte, se tiene contemplada la implementación de un modelo de *TinyML* para análisis predictivo local en el ESP32, asegurando una evolución robusta y la modernización continua del sistema.

---

## Conectividad y Adquisición Concurrente de Datos

El diseño del prototipo se enfrenta a limitaciones de infraestructura. Para garantizar su funcionamiento, se establecieron decisiones de ingeniería basadas en arquitecturas de comunicación y modularidad de IoT industrial [[7]](10-Referencias-y-anexos#ref-7):

### Simulación de la WLAN Autorizada

> **[INSERTE AQUÍ: Captura de pantalla de la interfaz del Dashboard web y la pantalla de Login]**

Para simular de manera efectiva la red de área local inalámbrica de las autoridades locales sin depender de infraestructura externa, configuramos el ESP32 para operar como un **Punto de Acceso (Hotspot)** local sin conexión a internet. 

Cualquier dispositivo móvil o computador se conecta de forma directa a esta red local segura generada por la placa. A través de este enlace, el equipo puede cargar la interfaz web local, procesar la autenticación y acceder al tablero de control, garantizando que el tráfico de datos permanezca restringido exclusivamente a las inmediaciones físicas del hardware de monitoreo.

### Captura Eficiente de la Señal de Eco (ECHO) por Interrupción

> **[INSERTE AQUÍ: Diagrama de flujo detallando la interacción entre la ISR y el superloop]**

Con el fin de evitar el uso de funciones bloqueantes como `pulseIn()` (que detendrían la CPU del microcontrolador e interrumpirían el flujo del servidor web local), implementamos la captura del sensor ultrasónico HC-SR04 utilizando **interrupciones por cambio de estado (CHANGE)** en el pin de ECHO:

1. El pin de TRIGGER del sensor se activa con un pulso rápido de 10 microsegundos generado en el ciclo secuencial del `superloop`.
2. Al iniciar la señal de retorno en el pin de ECHO, la transición a estado alto (RISING) dispara la Rutina de Servicio de Interrupción (ISR), donde únicamente registramos el tiempo inicial mediante la función `micros()`.
3. Al finalizar la señal de retorno (FALLING), la interrupción se dispara nuevamente para capturar el tiempo de finalización y calcular la diferencia en microsegundos, almacenando el resultado en una variable de tipo `volatile`.
4. El procesamiento matemático (conversión a centímetros) y las lecturas del resto de sensores (BH1750, DHT22, BMP180) se ejecutan de forma asíncrona dentro de la rutina principal del `superloop`. Esto nos permite realizar lecturas concurrentes y dinámicas en tiempo real sin requerir hilos ni tareas adicionales, siguiendo patrones consolidados de sistemas embebidos [[8]](10-Referencias-y-anexos#ref-8).

### Recuperación y Rearmado del Hardware

El hardware fue reensamblado casi en su totalidad para mejorar su resistencia  y facilitar su transporte. Logramos recuperar y reutilizar exitosamente el módulo ESP32 y los sensores del primer corte, reajustando el conexionado y el mapeo de pines para acoplarlos de manera segura a la nueva placa de prototipado.

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center">
<img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/7afcec9a-7d19-48e8-bbe3-85ac4d98a8df" />
</p>
<p align="center"><i>Universidad de La Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>