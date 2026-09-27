# Diseño de la Solución: Arquitectura y Modelo de Negocio

---

> ### Filosofía de Diseño: "Todo en Uno"
> A diferencia de los sistemas IoT fragmentados, el **Water Monitoring System (WMS)** fue concebido bajo una arquitectura centralizada. La premisa es simple pero poderosa: un único módulo robusto, hermético y de despliegue táctico (*Plug & Play*). No requiere ensamblajes complejos en campo; basta con fijarlo, energizarlo y el monitoreo comienza.

---

## Arquitectura General del Módulo Físico

El diseño del dispositivo integra la captura de datos, el procesamiento y la interfaz de usuario en un solo chasis. A continuación, se presenta el modelo 3D del prototipo y la distribución estratégica de sus componentes:

<p align="center">
<img width="1376" height="768" alt="modelo 3d" src="https://github.com/user-attachments/assets/91a25c84-689a-4682-8b60-813d07a89c59" />
</p>

### Desglose de la Interfaz y Sensores
* **Interfaz Local:** Pantalla LCD superior y matriz de botones (*Push Buttons*) para navegación in-situ y desactivación manual de alarmas.
* **Percepción Hidráulica:** Sensor ultrasónico orientado hacia la superficie del agua para el cálculo preciso del nivel.
* **Percepción Meteorológica:** Sensor de luz superior y ranuras de ventilación laterales (*Vents*) para la captura de temperatura, humedad y presión.
* **Alertas Físicas:** *Buzzer* integrado para la emisión de alarmas sonoras inmediatas ante caídas críticas del nivel hídrico.

---

## Evolución del Sistema y Criterios de Diseño

El paso del primer al segundo corte estuvo guiado por la necesidad de descentralizar la visualización. Mientras que la primera versión obligaba al operador a realizar lecturas físicas en el sitio del sensor, el nuevo diseño incorpora un servidor web local embebido con Dashboard. Esto permite a las autoridades locales auditar los históricos de datos de manera inalámbrica y segura desde su celular o PC.

Para garantizar la viabilidad del proyecto, el equipo estableció los siguientes criterios medibles de ingeniería:

1. **Costo de Producción:** El prototipo se diseñó bajo una estricta política de bajo costo, reutilizando materiales del corte anterior (maderas resistentes tratadas para la carcasa, cableado y sensores) y adquiriendo únicamente los transductores estrictamente necesarios.
2. **Precisión de Medida:** Margen de error inferior al 5% en la medición de distancia hídrica y alta fidelidad en variables meteorológicas, priorizando la confiabilidad del dato debido al valor del recurso monitoreado.
3. **Seguridad y Control:** Acceso restringido a la WLAN local protegida mediante autenticación segura por Login en el Dashboard web.

---

## Arquitectura de Software e Interfaces de Conexión

El firmware del WMS se diseñó utilizando el estándar de modelado UML, estructurando el código de manera modular para separar la adquisición del sensado de las funciones de red:
[MÓDULO DE ADQUISICIÓN] --(Variables)--> [MÓDULO DE FUSIÓN] --(JSON)--> [MÓDULO SERVIDOR WEB]
(HC-SR04 por ISR) (Cálculo de IR) (Puerto 80 / Login)
(DHT22, BH1750, BMP180) |
v
[ACTUACIÓN LOCAL IN-SITU]
(LCD, LED RGB y Buzzer)
code
Code
### División de Carga (ESP32 vs. Cliente Web)

Para no saturar la capacidad de procesamiento de la CPU del ESP32, la carga de trabajo se distribuyó estratégicamente:

* **Ejecución en el ESP32:** Se encarga de la captura concurrente de los sensores (ECHO por interrupción asíncrona), el cálculo de la ecuación de fusión del Índice de Riesgo, el almacenamiento en memoria RAM de un buffer con las últimas 20 lecturas históricas, y el procesamiento del Login.
* **Ejecución en el Cliente (Navegador Celular/PC):** El navegador del usuario recibe la estructura liviana de HTML, CSS y JavaScript desde el ESP32. El navegador del cliente es el encargado de procesar y renderizar los gráficos del Dashboard dinámicamente mediante peticiones REST asíncronas, descargando a la CPU del ESP32 de tareas de renderizado complejas.

---

## Lógica de Fusión de Sensores: Ecuación de Índice de Riesgo (IR)

Para evaluar de forma integral la amenaza de sequía y evaporación bajo el impacto de El Niño, implementamos un algoritmo de fusión sensorial que genera un único **Índice de Riesgo (IR)** normalizado entre 0 y 1:

$$IR = (w_{nivel} \cdot N_{norm}) + (w_{temp} \cdot T_{norm}) + (w_{rad} \cdot R_{norm})$$

Donde:
* **$N_{norm}$ (Deficiencia de Nivel):** Representa el vacío del reservorio. Toma valor de 1 cuando el nivel del agua desciende por debajo del umbral de seguridad (20% de capacidad). Peso asignado: $w_{nivel} = 0.50$ (la variable más crítica).
* **$T_{norm}$ (Anomalía Térmica):** Temperatura normalizada respecto al extremo de sequía regional ($35^\circ\text{C}$). Peso asignado: $w_{temp} = 0.25$.
* **$R_{norm}$ (Radiación Normalizada):** Radiación solar capturada por el sensor BH1750. Representa la potencia de evaporación por radiación solar. Peso asignado: $w_{rad} = 0.25$.

### Histéresis y Tratamiento de Lecturas Inválidas

* **Histéresis (5%):** Para evitar que el buzzer y el LED de alarma se activen y desactiven repetidamente debido al oleaje superficial del agua, se implementó una zona de histéresis del 5% en la variable de nivel de agua.
* **Tratamiento de NaN (Lecturas Inválidas):** En caso de que un sensor falle o devuelva un valor nulo (`NaN`), el firmware del ESP32 ignora la lectura corrupta y mantiene el último valor válido registrado por hasta 3 ciclos de muestreo consecutivos. Si la falla persiste, el sistema reporta visualmente el estado de "Sensor Error" en la LCD y el Dashboard, pero inhabilita el disparo de la alarma acústica por falso positivo.

---

## Modelo de Negocio (B2G) y Prototipado Físico

El WMS opera bajo un modelo de negocio **Business-to-Government (B2G)**, enfocado en Alianzas Estratégicas con Alcaldías Municipales de Sabana Centro, la CAR e institutos ambientales locales.

### Análisis de Costos y Escalabilidad

El costo de fabricación del prototipo fue de aproximadamente **$120.000 COP** (aprox. **$30 USD**), logrando una reducción drástica gracias al reciclaje del microcontrolador y la madera protectora del chasis. 

* **Para escalar fuera del laboratorio:** Para un despliegue real en intemperie, el chasis de madera se reemplazaría por un gabinete hermético de ABS con certificación IP65, el sensor ultrasónico tradicional se sustituiría por un transductor impermeable JSN-SR04T y se incorporaría un panel solar de 5W con circuito de carga para garantizar autonomía energética absoluta.

---

## Checklist de Verificación de Requisitos

*Utilice esta lista de control en la Wiki para auditar el cumplimiento del contenido de esta sección:*

- [ ] ¿Cómo hicimos evolucionar el sistema del primer corte al segundo y qué necesidad guía ese cambio?
- [ ] ¿Qué criterios medibles fijamos para costo, seguridad, precisión, facilidad de uso y mantenimiento?
- [ ] ¿Qué límites, frecuencia de muestreo y reglas de alarma definimos, y qué mediciones o fuentes respaldan cada decisión?
- [ ] ¿Qué estándares de ingeniería aplicamos y dónde está la evidencia de su uso?
- [ ] ¿Qué diagrama de bloques incluiremos para mostrar hardware, software, conexiones y datos entre módulos?
- [ ] ¿Qué interfaces definimos para conectar adquisición, fusión, red, tablero, visualización y actuación?
- [ ] ¿Qué partes ejecutamos en el ESP32 y cuáles quedan en el celular o computador cliente?
- [ ] ¿Qué módulos componen nuestro firmware y qué diagrama UML coincide con el código que implementamos?
- [ ] ¿Cuál es la ecuación final de fusión, qué representa cada variable y cómo se normalizan sus valores?
- [ ] ¿Qué pruebas realizamos para mostrar que el nivel y las variables ambientales contribuyen al mismo indicador de riesgo?
- [ ] ¿Cómo justificamos pesos, umbrales, histéresis y el tratamiento de lecturas inválidas?
- [ ] ¿Cuál es el costo aproximado de construcción y quién instalaría, operaría y mantendría el dispositivo?
- [ ] ¿Qué elementos podrían escalarse y cuáles limitan una instalación fuera del laboratorio?
- [ ] ¿Qué recipiente y soporte usamos en el prototipo físico y dónde están el render y la foto del montaje final?
- [ ] ¿Qué evidencia reunimos para respaldar las afirmaciones de seguridad y qué límites tiene operar solo en una red local?

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center"><i>Universidad de la Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>