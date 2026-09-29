# Diseño e Implementación de Hardware

---

## Arquitectura de Hardware y Evolución del Diseño

Para documentar la interconexión física de los componentes, el equipo desarrolló el hardware a través de un proceso iterativo, asegurando que cada conexión fuera estable antes de soldar o ensamblar la versión final:

1.  **Ideación (Esquemático a Lápiz):** Todo comenzó con un boceto a mano alzada. Esta primera iteración nos permitió discutir en equipo cómo queríamos reestructurar el hardware de la versión anterior, definir la distribución de cargas en la protoboard y acordar qué pines del ESP32 serían los más adecuados para evitar interferencias.
2.  **Validación Digital:** Una vez definida la idea, pasamos a simular el circuito para comprobar que no hubiese cortocircuitos o conflictos de voltaje.
3.  **Diagrama UML:** Finalmente, formalizamos las entradas y salidas mediante un diagrama de despliegue para conectar el hardware con la arquitectura de software.

> **[INSERTE AQUÍ: Esquemático a Lápiz - Primera Iteración]**  
> *Boceto original de ingeniería que muestra el ruteo de pines inicial.*

> **[INSERTE AQUÍ: Diagrama de Bloques y Despliegue UML]**  
> *Representación formal de cómo el ESP32 se comunica con los periféricos de entrada (sensores) y salida (LCD, Buzzer, LED).*

---

## Catálogo de Componentes (Sensores y Actuadores)

Para mantener el estándar de bajo costo, la suite de componentes centralizados por el microcontrolador **ESP32** se definió de la siguiente manera. 

*Nota de Ingeniería:* Inicialmente se planeó usar el sensor I2C BH1750 para la radiación solar, pero debido a problemas de disponibilidad y suministro, pivotamos hacia un **Fotorresistor (LDR)** analógico. Esta decisión nos permitió mantener el cronograma sin sacrificar la medición de la variable lumínica.

| Componente | Variable | Descripción Técnica y Función en el Prototipo | Documentación |
| :--- | :--- | :--- | :--- |
| **HC-SR04** | **Nivel del Agua** | Sensor ultrasónico de 5V. Emite pulsos acústicos a 40 kHz. En nuestra maqueta, es el encargado de medir la distancia hacia la superficie del agua para calcular el porcentaje de vaciado del tanque. | [Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) |
| **DHT11 / DHT22** | **Temp. y Humedad** | Sensor meteorológico digital. Utiliza un termistor y un sensor capacitivo de humedad. Vital para estimar la probabilidad de evaporación acelerada en la zona. | [Datasheet](https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf) |
| **BMP180** | **Presión Atmosférica** | Barómetro digital de alta precisión operado por I2C. Detecta variaciones sutiles en el ambiente. *(En pruebas de laboratorio, se encapsuló en un globo para simular cambios de presión de forma manual).* | [Datasheet](https://cdn-shop.adafruit.com/datasheets/BST-BMP180-DS000-09.pdf) |
| **Fotorresistor (LDR)** | **Radiación / Luz** | Resistencia variable inducida por luz. Conectada a un pin analógico (ADC) del ESP32 para medir la intensidad lumínica (día/noche/nublado) como factor de evaporación. | [Datasheet](https://learn.adafruit.com/photocells/overview) |
| **LCD 16x2 + Módulo I2C** | **Visualización In-Situ** | Pantalla de cristal líquido con un expansor PCF8574 que reduce los pines necesarios a solo dos (SDA y SCL). | [Referencia](https://components101.com/displays/16x2-lcd-pinout-datasheet) |
| **Pulsador (Button)** | **Interacción** | Botón físico configurado con resistencia *Pull-Up* interna del ESP32. Permite al usuario alternar entre vistas de la LCD o silenciar alarmas. | N/A |
| **Buzzer Activo + LED RGB** | **Alarma Local** | Sistema de notificación. El *buzzer* emite la alerta sonora, mientras el LED RGB usa modulación PWM para mostrar el color del riesgo (Verde, Ámbar o Rojo). | N/A |

---

## Mapeo de Pines y Conexiones del Montaje Real

El conexionado eléctrico del WMS se diseñó para equilibrar el consumo y asegurar lecturas limpias. 

> **[INSERTE AQUÍ: Simulación en Proteus del Circuito Final]**  
> *Diagrama esquemático digital validando las conexiones antes del montaje físico.*

> **[INSERTE AQUÍ: Fotografía clara del conexionado real en la PCB/Carcasa]**

| Pin ESP32 | Señal | Componente | Alimentación | Observaciones / Configuración |
| :---: | :---: | :--- | :---: | :--- |
| **GPIO21** | SDA | LCD 16x2, BMP180 | 5V / 3.3V | Comparten el Bus I2C físico en paralelo. |
| **GPIO22** | SCL | LCD 16x2, BMP180 | 5V / 3.3V | Comparten el Bus I2C físico en paralelo. |
| **GPIO18** | TRIGGER | Sensor HC-SR04 | 5V | Pulso de disparo de 10 $\mu s$ generado en el loop. |
| **GPIO19** | ECHO | Sensor HC-SR04 | 5V | **Divisor de Tensión** (R1=1kΩ, R2=2kΩ) para protección. |
| **GPIO27** | DATA | Sensor DHT11/22 | 3.3V | Lectura digital del sensor meteorológico. |
| **GPIO34** | ADC | Fotorresistor (LDR) | 3.3V | Lectura analógica de la intensidad lumínica. |
| **GPIO14** | Button | Pulsador | 3.3V | Resistencia *Pull-Up* interna; activa interrupción. |
| **GPIO33** | Digital | Buzzer Activo | 5V | Activado en bajo (`LOW`) para emitir sonido. |
| **GPIO25** | PWM | LED RGB (Rojo) | 3.3V | Cátodo común con resistencia de 220Ω. |
| **GPIO26** | PWM | LED RGB (Verde) | 3.3V | Cátodo común con resistencia de 220Ω. |
| **GPIO32** | PWM | LED RGB (Azul) | 3.3V | Cátodo común con resistencia de 220Ω. |

### Protección Eléctrica del GPIO19 (ECHO del HC-SR04)

El sensor HC-SR04 necesita 5V para funcionar, lo que significa que su pin ECHO devuelve pulsos a 5V. Como los pines del ESP32 solo soportan 3.3V, conectarlo directamente freiría el microcontrolador. 

Para solucionar esto, intercalamos un **divisor de tensión** sencillo en la línea de ECHO:

$$\text{V}_{out} = \text{V}_{in} \cdot \frac{\text{R}_2}{\text{R}_1 + \text{R}_2} = 5\text{V} \cdot \frac{2\text{k}\Omega}{1\text{k}\Omega + 2\text{k}\Omega} \approx 3.33\text{V}$$

Esta atenuación protege al pin GPIO19 garantizando que lea los pulsos perfectamente sin sobrecargarse.

### Compartición del Bus I2C

Gracias al protocolo I2C, la pantalla LCD (dirección `0x27`) y el barómetro BMP180 (dirección `0x77`) comparten los mismos dos cables físicos (GPIO21 y GPIO22) sin estorbarse, lo que nos ahorró mucho espacio y cableado en el diseño compacto.

---

## Calibración Experimental y Adquisición de Datos

Durante las pruebas, amarramos el algoritmo de código a las distancias físicas de nuestro contenedor de prueba. Ajustamos el LDR definiendo un rango de voltaje en los valores ADC (`3500` para oscuro, `600` para luz directa) para normalizar su lectura de 0 a 100%.

Para el nivel del agua, correlacionamos la distancia con la capacidad del tanque:
*   **Tanque Lleno (100% de agua):** Distancia al sensor de **5 cm**.
*   **Tanque Vacío / Nivel Crítico (0% de agua):** Distancia al sensor de **15 cm** (configurable según la profundidad del reservorio real).

La ecuación dinámica que transforma los centímetros a un porcentaje de capacidad de agua comprensible es:

$$\text{Capacidad (\%)} = \frac{15 - \text{distancia}}{15 - 5} \times 100$$

*Ejemplo: Si el sensor lee 10 cm, la ecuación resulta en `(15 - 10) / 10 * 100 = 50%` de agua restante.*

### Captura Ininterrumpida por ISR (Sensor Ultrasónico)

Para medir el nivel del agua sin usar la función `pulseIn()` (que pausa el procesador y arruina la conexión Wi-Fi del servidor), configuramos el pin ECHO (GPIO19) como una interrupción de cambio de estado (`CHANGE`). La lógica funciona así:

1.  El código principal envía un pulso (TRIGGER) de 10 $\mu s$ y sigue trabajando.
2.  Cuando la onda de sonido regresa, el pin ECHO cambia a estado ALTO. La interrupción se dispara, ve que es un flanco de subida, y guarda la estampa de tiempo actual (`micros()`).
3.  Cuando el pulso ECHO termina y cambia a estado BAJO, la interrupción se vuelve a disparar. Calcula el tiempo transcurrido (ancho del pulso) y levanta una bandera booleana (`echoReady = true`).
4.  El bucle principal (`superloop`) detecta esa bandera, calcula la distancia matemáticamente (`tiempo * 0.0343 / 2`), y resetea la interrupción. ¡Cero bloqueos en el procesador!

### Consumo Eléctrico y Alimentación

Respetando el criterio de diseño *Plug-and-Play*, el sistema no requiere fuentes de poder complejas ni protoboards anexas. Se alimenta de forma segura a través de un **cargador de pared estándar de 5V y 2A** (similar al de cualquier celular moderno), conectado directamente al puerto Micro-USB/USB-C del ESP32. 

El consumo de corriente fue medido para garantizar que el cargador estuviera sobrado:
*   **Estado Inactivo (Sensado básico):** ~85 mA.
*   **Transmisión de Red local (Dashboard activo):** ~120 mA.
*   **Estado de Alarma Crítica (Buzzer, LED RGB y LCD encendidos):** ~165 mA.

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center">
<img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/fdeecd68-8050-45ac-865e-bc33f4f0778f" />
</p>
<p align="center"><i>Universidad de La Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>