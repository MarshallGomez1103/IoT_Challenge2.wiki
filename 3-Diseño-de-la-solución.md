# Diseño de la Solución: Arquitectura y Modelo de Negocio

---

## Arquitectura General del Módulo Físico

El diseño del dispositivo integra la captura de datos, el procesamiento local y la interfaz de usuario en un solo chasis centralizado (carcasa). A continuación, se presenta el modelo 3D del prototipo, ilustrando la ingeniería de diseño y la distribución estratégica de sus componentes para operar en exteriores:

<p align="center">
<img width="1376" height="768" alt="Gemini_Generated_Image_anoxs6anoxs6anox" src="https://github.com/user-attachments/assets/f04b70ee-c7c7-4796-be5a-4e7c6da1556f" />

</p>

> *Nota: El renderizado 3D de esta carcasa fue conceptualizado con la asistencia de herramientas de Inteligencia Artificial Generativa de imágenes. Para conocer los detalles de los prompts y la validación de esta herramienta, consulte la [Página 9: Uso de inteligencia artificial](9-Uso-de-inteligencia-artificial).*

### Desglose de la Interfaz y Sensores (Especificaciones Técnicas)

Para esta segunda versión, optimizamos la cantidad de componentes, logrando un hardware más eficiente:

*   **Interfaz Local (Control Unificado):** Pantalla [LCD 16x2 (I2C)](https://components101.com/displays/16x2-lcd-pinout-datasheet) acoplada a **un solo botón físico (*Push Button*)**. Se eliminó la matriz de botones anterior para simplificar la navegación in-situ, permitiendo alternar entre pantallas de datos y silenciar alarmas con un solo mando.
*   **Percepción Hidráulica (Nivel):** Sensor ultrasónico [HC-SR04](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf). Ubicado en la parte inferior del chasis y orientado hacia la superficie del agua. Opera a 5V con un rango teórico de 2 a 400 cm, siendo el núcleo de nuestra medición de riesgo.
*   **Percepción Meteorológica y Ambiental:** 
    *   **Luz/Radiación:** Sensor [BH1750 (I2C)](https://www.mouser.com/datasheet/2/348/bh1750fvi-e-186247.pdf) ubicado en la parte superior para medir la intensidad lumínica y estimar la radiación solar.
    *   **Clima:** Sensores [DHT22](https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf) (temperatura y humedad) y [BMP180](https://cdn-shop.adafruit.com/datasheets/BST-BMP180-DS000-09.pdf) (presión atmosférica). Ubicados estratégicamente cerca de las ranuras de ventilación laterales (*Vents*) del chasis para evitar el encapsulamiento térmico.
*   **Alertas Físicas:** Un *Buzzer* activo y un LED RGB integrados para emitir notificaciones visuales y sonoras inmediatas ante emergencias.

---

## Criterios de Diseño e Ingeniería

Para garantizar la viabilidad del proyecto, establecimos criterios medibles respaldados por estándares de ingeniería:

1.  **Diseño Basado en UML:** Toda la arquitectura de software y las interacciones de hardware fueron conceptualizadas previamente utilizando el Lenguaje Unificado de Modelado (UML). Esto nos permitió estructurar la lógica del `superloop` y la interrupción del sensor antes de escribir una sola línea de código, garantizando un desarrollo ordenado.
2.  **Costo de Producción Ultrabajo:** El prototipo se construyó bajo una estricta política de economía circular. Al reciclar materiales de la primera versión (maderas tratadas, ESP32, cableado base), el costo total del dispositivo se redujo a aproximadamente **$90.000 COP** (aprox. **$22 USD**).
3.  **Precisión de Medida (Margen de Error < 5%):** Tolerancia calculada matemáticamente. El sensor HC-SR04 depende de la velocidad del sonido, la cual varía en $0.6 \text{ m/s}$ por cada $1^\circ\text{C}$ de cambio. Al operar a la intemperie (entre $10^\circ\text{C}$ y $25^\circ\text{C}$), este margen del 5% absorbe la desviación acústica sin comprometer la fiabilidad.
4.  **Seguridad WLAN:** El ESP32 funciona como un *Hotspot* cerrado. El acceso a los datos requiere estar en el rango físico de la red y superar una pantalla de *Login* con credenciales, asegurando que solo las autoridades auditen el sistema.

---

## Arquitectura de Software e Interfaces de Conexión

El firmware del WMS se diseñó estructurando el código de manera modular para separar la adquisición física de las funciones de red.

> **[INSERTE AQUÍ: Diagrama UML de Componentes/Despliegue del Software]**

### División de Carga Computacional (Edge Computing)

Para no saturar la CPU del ESP32 y evitar bloqueos, la carga de trabajo se dividió así:

*   **Ejecución en el ESP32 (Servidor):** Realiza el trabajo pesado de hardware. Maneja las interrupciones asíncronas del HC-SR04, ejecuta la matemática de fusión de sensores, guarda el historial en RAM y procesa la autenticación de red.
*   **Ejecución en el Cliente (Navegador):** El dispositivo de la autoridad (celular o PC) recibe archivos livianos (HTML, CSS, JS). Es el procesador del *smartphone* o computador el encargado de consumir la API REST del ESP32 y renderizar la interfaz gráfica del *Dashboard*, liberando al microcontrolador de tareas visuales.

---
## Lógica de Fusión de Sensores: Índice de Riesgo (80/20)

Para evaluar la amenaza de sequía, implementamos un algoritmo de fusión sensorial en el firmware que genera un **Índice de Riesgo (IR)** normalizado (de 0% a 100%). Inspirados en la partición de datos comúnmente usada para entrenar modelos de Inteligencia Artificial (regla de Pareto 80/20), dividimos el peso de las variables para darle prioridad absoluta a la medición física del agua, mientras el clima actúa como un acelerador del riesgo.

En el código (`actualizarFusion()`), esto se representa con la siguiente ecuación principal:

$$RiesgoFusion = (0.80 \cdot RiesgoNivel) + (0.20 \cdot IndiceAmbiental)$$

A continuación, detallamos cómo el código sub-calcula internamente cada uno de estos dos grandes bloques:

### 1. Riesgo de Nivel (El 80% del peso total)
Calculado mediante la función `calcularRiesgoNivel()`. El microcontrolador normaliza la distancia cruda obtenida por el HC-SR04 interpolando entre dos umbrales de calibración:
*   **Nivel Operativo (0% de riesgo):** Distancia mínima al sensor (ej. 5.0 cm).
*   **Nivel Crítico (100% de riesgo):** Distancia máxima permitida (ej. 15.0 cm). 
Si el agua desciende acercándose al nivel crítico, este valor se dispara, aportando hasta 80 puntos al índice total.

### 2. Índice Ambiental (El 20% del peso total)
Calculado mediante la función `calcularIndiceAmbiental()`. Este 20% no es un valor plano, sino que internamente se **sub-calcula** fusionando cuatro variables meteorológicas normalizadas. A cada variable se le asignó un peso específico en el código (basado en referencias de impacto de evaporación):

*   **Luz Relativa / Radiación ($w = 0.7474$):** Capturada por el LDR/BH1750. Es el factor climático que más acelera la evaporación.
*   **Temperatura Alta ($w = 0.1479$):** Capturada por el DHT22.
*   **Aire Seco ($w = 0.1026$):** Calculado a partir de la humedad relativa (DHT22). A menor humedad, mayor riesgo.
*   **Presión Baja ($w = 0.0021$):** Capturada por el BMP180. Afecta marginalmente la tensión superficial del agua.

$$IndiceAmbiental = (0.747 \cdot Luz) + (0.148 \cdot Temp) + (0.103 \cdot Sequedad) + (0.002 \cdot Presion)$$

### Clasificación de Alarmas (Tipo 1 y Tipo 2)

Con base en el Índice de Riesgo (IR) fusionado final, el `superloop` categoriza la emergencia y mitiga falsos positivos (implementando una histéresis técnica para compensar variaciones por oleaje):

*   **Alarma Tipo 2 (Advertencia Preventiva):** Se activa cuando el riesgo fusionado ronda el **70%** o cuando el sistema detecta matemáticamente una velocidad de descenso acelerada (cm/min) que proyecta un desabastecimiento próximo. 
    *   *Acción de Hardware:* LED en color ámbar/amarillo y *buzzer* intermitente.
*   **Alarma Tipo 1 (Alarma Crítica):** Se activa cuando el nivel físico del agua cruza el umbral crítico de distancia, o cuando el riesgo fusionado supera el **85%** (límite de salida de histéresis). Indica desabastecimiento inminente.
    *   *Acción de Hardware:* LED en color rojo y *buzzer* continuo (requiere ser silenciado manualmente vía botón físico o mediante el *Dashboard*).

_____
## Modelo de Negocio (B2G) y Escalabilidad Industrial

El WMS opera bajo un modelo **Business-to-Government (B2G)**, diseñado para crear alianzas con Alcaldías Municipales de Sabana Centro, la CAR y juntas de acueductos veredales.

**De Prototipo a Industria:** Aunque el prototipo actual cumple su función a muy bajo costo ($90.000 COP), su escalabilidad para un despliegue masivo en la intemperie mantendría la misma lógica, pero sustituyendo los materiales físicos:
1.  El chasis central se reemplazaría por un gabinete hermético de ABS con certificación **IP65**.
2.  El HC-SR04 tradicional se sustituiría por un **JSN-SR04T** (transductor ultrasónico impermeable).
3.  Se integraría un pequeño panel solar de 5W y un módulo de carga con baterías de litio 18650, garantizando una autonomía energética total sin depender de la red eléctrica municipal.

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center">
<img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/6cd4a419-2970-403d-b483-f290d89dfa42" />
</p>
<p align="center"><i>Universidad de La Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>