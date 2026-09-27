# Diseño e Implementación de Hardware

---

## Arquitectura de Hardware y Esquemáticos

Para documentar la interconexión física de los componentes, el equipo desarrolló múltiples iteraciones visuales antes del ensamblaje final.

> **[INSERTE AQUÍ: Diagrama de Bloques y Despliegue UML]**  
> *Representación macro de cómo el ESP32 se comunica con los periféricos de entrada (sensores) y salida (LCD, Buzzer, LED).*

> **[INSERTE AQUÍ: Esquemático a Lápiz - Primera Iteración]**  
> *Boceto original de ingeniería que muestra el ruteo de pines, alimentación y distribución de cargas en la protoboard.*

> **[INSERTE AQUÍ: Simulación en Proteus]**  
> *Diagrama esquemático digital del circuito.*

---

## Catálogo de Componentes (Sensores y Actuadores)

Para mantener el estándar de bajo costo garantizando la viabilidad del prototipo, se seleccionó la siguiente suite de componentes, centralizados por el microcontrolador **ESP32**:

| Componente | Variable / Función | Descripción Técnica en el WMS |
| :--- | :--- | :--- |
| **HC-SR04** | **Nivel del Agua** | Sensor ultrasónico encargado de medir la distancia hacia la superficie del agua para el cálculo del nivel actual. |
| **DHT22** | **Temp. y Humedad** | Sensor digital de precisión media-alta para capturar la temperatura ambiente y la humedad relativa. |
| **BMP180** | **Presión Atmosférica** | Barómetro de alta precisión. (Durante pruebas de laboratorio, se encapsuló en un globo elástico para simular variaciones de presión). |
| **LCD 16x2 + Botón** | **Visualización In-Situ** | Interfaz local. Un pulsador configurado mediante interrupciones permite al usuario alternar entre las variables medidas. |
| **Buzzer + LED RGB** | **Alarma Local** | Sistema de notificación física. El *buzzer* emite alertas sonoras y el LED proporciona retroalimentación visual del nivel de riesgo. |

---

## Mapeo de Pines y Conexiones del Montaje Real

El conexionado del WMS se diseñó para equilibrar el consumo de corriente y evitar interferencias. A continuación, se detalla la matriz de conexiones eléctricas del prototipo funcional:

> **[INSERTE AQUÍ: Fotografía clara del conexionado real en la protoboard/PCB]**

| Pin ESP32 | Señal | Componente | Alimentación | Observaciones / Configuración de Hardware |
| :---: | :---: | :--- | :---: | :--- |
| **GPIO21** | SDA | LCD 16x2, BMP180, BH1750 | 5V / 3.3V | Comparten el Bus I2C físico en paralelo. |
| **GPIO22** | SCL | LCD 16x2, BMP180, BH1750 | 5V / 3.3V | Comparten el Bus I2C físico en paralelo. |
| **GPIO12** | TRIGGER | Sensor Ultrasónico HC-SR04 | 5V | Pulso de disparo de 10 $\mu s$ generado desde el loop. |
| **GPIO19** | ECHO | Sensor Ultrasónico HC-SR04 | 5V | **Protección con Divisor de Tensión** (R1=1kΩ, R2=2kΩ) para reducir la señal de 5V a 3.3V. |
| **GPIO16** | Button | Pulsador de Visualización | 3.3V | Configurado con resistencia Pull-Up interna e interrupción. |
| **GPIO4** | PWM | Buzzer Activo | 5V | Alarma sonora local para alertas críticas. |
| **GPIO18** | Red | LED RGB (Cátodo Común) | 3.3V | Resistencia de protección de 220Ω en serie. |
| **GPIO5** | Green | LED RGB (Cátodo Común) | 3.3V | Resistencia de protección de 220Ω en serie. |
| **GPIO17** | Blue | LED RGB (Cátodo Común) | 3.3V | Resistencia de protección de 220Ω en serie. |
| **GPIO27** | DATA | Sensor DHT22 | 3.3V | Resistencia Pull-Up externa de 4.7kΩ para estabilidad de señal. |

### Protección Eléctrica del GPIO19 (ECHO del HC-SR04)

El sensor ultrasónico HC-SR04 opera con una alimentación obligatoria de 5V, por lo que su pin ECHO emite pulsos con ese mismo voltaje. Dado que los pines GPIO del ESP32 operan estrictamente a 3.3V, conectar el pin ECHO de forma directa dañaría irreversiblemente el microcontrolador. 

Para solucionar esto, se implementó un **divisor de tensión** intercalado en la línea de ECHO:

$$\text{V}_{out} = \text{V}_{in} \cdot \frac{\text{R}_2}{\text{R}_1 + \text{R}_2} = 5\text{V} \cdot \frac{2\text{k}\Omega}{1\text{k}\Omega + 2\text{k}\Omega} \approx 3.33\text{V}$$

Esta atenuación segura garantiza la integridad del pin GPIO19 sin distorsionar los flancos de subida y bajada del pulso.

### Compartición del Bus I2C

Tres periféricos comparten las mismas líneas físicas de SDA (GPIO21) y SCL (GPIO22) de forma concurrente, operando bajo direcciones de hardware únicas en el bus:
* **LCD 16x2 (módulo PCF8574):** Dirección `0x27`.
* **BMP180:** Dirección `0x77`.
* **BH1750:** Dirección `0x23`.

---

## Calibración Experimental y Adquisición de Datos

Durante las pruebas en un entorno controlado, se establecieron los límites físicos para correlacionar la distancia del sensor ultrasónico con la capacidad del tanque de almacenamiento simulado:

* **Tanque Lleno (100%):** Distancia medida de **5 cm**.
* **Nivel Crítico de Sequía (20%):** Distancia medida de **25 cm**.

El cálculo matemático del nivel porcentual del agua se ejecuta dinámicamente según la siguiente ecuación:

$$\text{Nivel (\%)} = \frac{25 - \text{distancia}}{25 - 5} \times 100$$

### Captura Ininterrumpida por ISR

Para medir la distancia sin bloquear la CPU del ESP32, la señal de ECHO se gestiona por interrupción en el pin GPIO19. En cada flanco de subida y bajada se ejecutan los siguientes pasos:
1. Al detectar el flanco de subida (RISING), la ISR almacena el tiempo de inicio usando `micros()`.
2. Al detectar el flanco de bajada (FALLING), calcula la diferencia de tiempo entre ambos flancos y levanta una bandera (`flag`) indicando que una nueva lectura está disponible.
3. El bucle principal (`superloop`) detecta la bandera, calcula la distancia en centímetros y limpia la variable, asegurando que la ISR se ejecute en el menor tiempo posible.

### Consumo Eléctrico

El prototipo se alimenta a través de un cargador USB estándar de 5V y 2A conectado al puerto Micro-USB del ESP32. El consumo de corriente del sistema medido en laboratorio varía según el estado operativo:
* **Estado Inactivo (Sensado básico):** ~85 mA.
* **Transmisión de Red local (Dashboard activo):** ~120 mA.
* **Estado de Alarma Crítica (Buzzer, LED RGB y LCD encendidos):** ~165 mA.

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center">
<img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/fdeecd68-8050-45ac-865e-bc33f4f0778f" />
</p>
<p align="center"><i>Universidad de La Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>