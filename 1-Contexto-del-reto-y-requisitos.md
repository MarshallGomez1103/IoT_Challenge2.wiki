# Contexto del Reto y Requisitos

---

## La Crisis Climática en Colombia: El Impacto de El Niño

En el presente año 2026, Colombia ha enfrentado uno de los escenarios climáticos más graves que se han registrado en las últimas décadas debido a la confirmación oficial del Fenómeno de El Niño [[1]](10-Referencias-y-anexos#ref-1). Esto ha implicado consecuencias bastante graves: la escasez prolongada de lluvias y las anomalías térmicas han provocado que el agua de nuestros reservorios se evapore a un ritmo acelerado.

Como resultado, se han desencadenado alertas en múltiples municipios. Según estimaciones ambientales, cerca de **80 municipios en Cundinamarca** han estado bajo algún tipo de alerta circular (naranja o roja) en lo que va del año. Algunos de los impactos más críticos reportados se resumen en la siguiente matriz de consecuencias:

| Tipo de Impacto | Consecuencias y Emergencias Reportadas (2026) |
| :--- | :--- |
| **Déficit Severo de Precipitaciones** | Afectación grave en las cuencas altas abastecedoras de Sabana Centro, con reducciones drásticas en los niveles de los embalses principales durante el primer trimestre [[5]](10-Referencias-y-anexos#ref-5). |
| **Riesgo Territorial Inminente** | Más de 60 municipios declarados en riesgo extremo por desabastecimiento hídrico e incendios, cruzando variables atmosféricas e hidráulicas locales [[6]](10-Referencias-y-anexos#ref-6). |
| **Emergencias Ambientales** | Reportes de múltiples focos de incendios forestales en zonas de reserva (febrero-marzo 2026), agravados por la disminución de la humedad relativa y altas temperaturas [[3]](10-Referencias-y-anexos#ref-3). |
| **Impacto Sistémico y Social** | Racionamientos escalonados obligatorios, amenaza directa al suministro de agua potable comunitaria, pérdidas en la agricultura local y riesgos para la salud pública [[4]](10-Referencias-y-anexos#ref-4). |

Con todo lo anterior, nos planteamos la siguiente pregunta motivadora, la cual ha servido como guía durante todo el proyecto y ha ido evolucionando, conservando su estructura principal:

> *¿Cómo diseñar un sistema embebido de bajo costo que monitoree el nivel de agua y variables ambientales, identifique localmente una posible condición de escasez y emita alertas visuales y sonoras in-situ, adicionalmente de forma local con WLAN, sin utilizar protocolos de comunicación externos como MQTT?*

---

## Criterios de Diseño y Operación

Nuestro WMS se rige por varios criterios de diseño y documentación, respaldados por estándares de ingeniería:

*   **Plug and Play:** El dispositivo está diseñado para no requerir configuraciones complejas. Aunque las autoridades ambientales serán los usuarios principales, la filosofía directa del Internet de las Cosas (IoT) nos exige que debe ser fácil de usar para cualquier público. Por ello, lo diseñamos pensando en que sea intuitivo, requiera un mínimo esfuerzo técnico y no necesite configuraciones de red tediosas.
*   **Notificación In-Situ:** Las limitaciones de conexión inalámbrica en zonas rurales no deberían ser un problema. Imaginemos el peor escenario: perder la conexión WLAN local. Las reacciones ante una emergencia no dan espera, por eso el sistema cuenta con notificaciones físicas (buzzer y LED RGB) y pantalla local para que cualquier persona pueda revisar presencialmente las cifras y el comportamiento del nivel del agua.
*   **Documentación UML:** Para toda la documentación y diseño del software/hardware nos regimos bajo este estándar de ingeniería. Es increíblemente útil para garantizar que cualquier persona o ingeniero externo pueda entender la arquitectura de lo que se hizo.
*   **Dashboard Local:** Aunque se tiene monitoreo in-situ, a veces es mejor evitar desplazamientos largos. Por ello, el servidor web local es una excelente opción para auditar datos, realizar control y tomar decisiones rápidas desde un punto cercano sin hacer grandes recorridos hasta la orilla del reservorio.

---

## Conectividad y Adquisición Concurrente de Datos

El diseño del prototipo se enfrenta a limitaciones de infraestructura. Para garantizar su funcionamiento, tomamos decisiones de ingeniería robustas:

### Simulación de la WLAN Autorizada

> **[INSERTE AQUÍ: Captura de pantalla de la interfaz del Dashboard web y la pantalla de Login]**

Para simular de manera efectiva la red de área local inalámbrica (WLAN) de las autoridades sin depender de infraestructura externa, configuramos el ESP32 para operar como un **Punto de Acceso (Hotspot)** local sin conexión a internet. 

Cualquier dispositivo móvil o computador se conecta de forma directa a esta red local segura generada por la placa. A través de este enlace, el equipo puede cargar la interfaz web, procesar la autenticación y acceder al tablero de control, garantizando que el tráfico de datos permanezca restringido a las inmediaciones físicas del hardware.

### Captura Eficiente de la Señal de Eco (ECHO) por Interrupción

> **[INSERTE AQUÍ: Diagrama de flujo detallando la interacción entre la ISR y el superloop]**

Con el fin de evitar el uso de funciones bloqueantes como `pulseIn()` (que detendrían la CPU e interrumpirían el flujo del servidor web local), implementamos la captura del sensor ultrasónico HC-SR04 utilizando **interrupciones por cambio de estado (CHANGE)** en el pin de ECHO:

1.  El pin de TRIGGER se activa con un pulso rápido de 10 microsegundos generado en el ciclo secuencial del `superloop`.
2.  Al iniciar la señal de retorno, la transición a estado alto (RISING) dispara la Rutina de Servicio de Interrupción (ISR), donde únicamente registramos el tiempo inicial mediante `micros()`.
3.  Al finalizar la señal de retorno (FALLING), la interrupción se dispara nuevamente para capturar el tiempo final y calcular la diferencia en microsegundos, almacenando el resultado en una variable `volatile`.
4.  El procesamiento matemático (conversión a centímetros) y las lecturas del resto de sensores (BH1750, DHT22, BMP180) se ejecutan de forma asíncrona dentro de la rutina principal del `superloop`. Esto permite lecturas concurrentes sin requerir hilos adicionales.

### Recuperación y Rearmado del Hardware

Siempre nos hemos preocupado por la mejora continua. Por ello, evaluamos detalladamente el hardware de la versión anterior para poder cumplir con los estándares requeridos en esta nueva entrega. Logramos recuperar y reutilizar exitosamente el módulo ESP32 y los sensores del primer corte, reajustando el conexionado de manera segura bajo el nuevo enfoque compacto.

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center">
<img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/7afcec9a-7d19-48e8-bbe3-85ac4d98a8df" />
</p>
<p align="center"><i>Universidad de La Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>