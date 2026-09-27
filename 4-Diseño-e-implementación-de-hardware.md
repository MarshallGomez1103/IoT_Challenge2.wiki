# Diseño e Implementación de Hardware

---

> ### Evolución del Diseño Físico
> La concepción del hardware del **Water Monitoring System (WMS)** no fue un proceso aleatorio, sino el resultado de una organización metódica. El equipo inició con una pregunta fundamental: *"¿Qué información crítica necesitamos mostrar a la comunidad?"* A partir de allí, se definieron las variables físicas a medir y se seleccionaron los componentes. Las limitaciones inherentes al prototipado en laboratorio impulsaron soluciones creativas, como el uso de un globo para simular la presión atmosférica y filtros físicos para la radiación solar.

---

## Arquitectura de Hardware y Esquemáticos

Para documentar la interconexión física de los componentes, el equipo desarrolló múltiples iteraciones visuales antes del ensamblaje final. 

*(Nota para edición: Reemplace los enlaces de los marcadores con las imágenes reales de su proyecto. Se recomienda mantener un tamaño del 70-80% para no saturar la lectura).*

* **[Diagrama de Bloques y Despliegue UML]**
  Representación macro de cómo el ESP32 se comunica con los periféricos de entrada (sensores) y salida (LCD, Buzzer, LED).
  > `<img src="URL_DIAGRAMA_BLOQUES" width="75%">`

* **[Esquemático a Lápiz - Primera Iteración]**
  Boceto original de ingeniería que muestra el ruteo de pines, alimentación y distribución de cargas en la protoboard.
  > `<img src="URL_ESQUEMATICO_LAPIZ" width="75%">`

---

## Catálogo de Componentes (Sensores y Actuadores)

Para mantener el estándar de "bajo costo" sin sacrificar la viabilidad del prototipo, se seleccionó la siguiente suite de sensores y actuadores, todos centralizados por el microcontrolador **ESP32**:

| Componente | Variable / Función | Descripción Técnica en el WMS |
| :--- | :--- | :--- |
| **HC-SR04** | **Nivel del Agua** | Sensor ultrasónico encargado de medir la distancia hacia la superficie del agua. Su lectura permite calcular tanto el nivel actual como estimar el caudal en el punto de monitoreo. |
| **DHT22** | **Temp. y Humedad** | Sensor digital de precisión media-alta para capturar la temperatura ambiente y la humedad relativa, variables críticas para predecir la evaporación. |
| **BMP180** | **Presión Atmosférica** | Barómetro de alta precisión. Durante las pruebas de laboratorio, este sensor (junto al DHT22) se encapsuló en un globo elástico para simular variaciones de presión. |
| **LCD 16x2 + Botón** | **Visualización In-Situ** | Interfaz local para la comunidad. Un *push button* (botón pulsador) configurado mediante interrupciones permite al usuario alternar (cambiar de vista) entre las diferentes variables medidas. |
| **Buzzer + LED RGB** | **Alarma Local** | Sistema de notificación física. El *buzzer* emite alertas sonoras, mientras que el LED multicolor proporciona retroalimentación visual del estado de riesgo (Ej: Verde = Normal, Rojo = Riesgo Crítico). |

---

## El Reto de la Radiación Solar: Hardware vs. Software

Uno de los desafíos más complejos del diseño fue la medición de la radiación solar para estimar la evaporación potencial, un factor crítico durante el Fenómeno de El Niño. 

Para esta fase de prototipo a escala de laboratorio, se seleccionó el sensor digital **BH1750** (luxómetro) por ser una solución económica y de rápida implementación, ideal ante las restricciones de tiempo y presupuesto del proyecto. Si bien no se despliega aún en campo real ni gestiona sistemas críticos, su precisión resulta suficiente para validar el nodo IoT.

Sin embargo, la intensa radiación simulada generaba un problema de **saturación en el hardware**: el límite de 16 bits del ADC (Convertidor Analógico-Digital) del sensor se saturaba al alcanzar los 65,535 Lux. 

### La Solución Híbrida (Física y Lógica)
Para resolver este cuello de botella, el equipo implementó una estrategia en dos frentes, adelantando procesos que se detallarán en la arquitectura de software:

1. **Atenuación Física (Hardware):** Se instaló un filtro difusor físico (acrílico traslúcido) en la cápsula del sensor para reducir la cantidad de luz directa que impacta el fotodiodo, evitando la saturación inmediata.
2. **Compensación por Software:** Se ajustará por código el registro de tiempo de medición (`MTreg`) al mínimo posible. Adicionalmente, se programó una conversión matemática interna en el microcontrolador para pasar de Lux a irradiancia ($W/m^2$) mediante el factor espectral corregido:
   
   > **Fórmula de Conversión Aplicada:**  
   > $126.7 \text{ lx} \approx 1 \text{ W/m}^2$

Esta sinergia entre una modificación física y una conversión por software permitirá obtener lecturas continuas y confiables de radiación solar, alimentando el modelo de evaporación sin colapsar el sistema.

## Preguntas para completar esta página

### Componentes y conexiones

- ¿Qué modelo exacto de ESP32, sensor ambiental, fotoresistor, pantalla, alarma, fuente y materiales instalamos?
- ¿Qué componentes son prestados y cómo identificamos los que se recuperaron del primer corte?
- ¿Qué tabla completamos para relacionar pin, señal, componente, alimentación y observaciones del montaje real?
- ¿Cómo protegemos GPIO19 del nivel de 5 V que puede entregar ECHO del HC-SR04?
- ¿Qué pines y direcciones I²C usamos para LCD y BMP180, y cómo comparten el bus?
- ¿Cómo conectamos el LED, buzzer, botón, DHT11 y fotoresistor?
- ¿Dónde incluimos el esquemático legible con interconexiones, alimentación y tierra común?

### Medición y rearmado

- ¿Qué distancia medimos con el recipiente lleno y en el nivel crítico, y cómo convertimos esas lecturas en nivel o riesgo?
- ¿Qué error, rango útil o incertidumbre observamos al repetir nuestras mediciones?
- ¿Qué tiempos y banderas captura la ISR en los flancos de ECHO, y qué cálculos realiza después el superloop?
- ¿Cómo alimentamos el montaje y qué consumo medimos?
- ¿Qué partes tuvimos que rearmar después del primer corte y qué problemas de conexión o calibración resolvimos?
- ¿Qué sensor de luz y qué procedimiento de calibración usamos realmente, y qué fuente respalda una posible conversión a irradiancia?
