# Diseño de la Solución: Arquitectura y Modelo de Negocio

---

## Arquitectura General del Módulo Físico

El diseño del dispositivo integra la captura de datos, el procesamiento y la interfaz de usuario en un solo chasis centralizado. A continuación, se presenta el modelo 3D del prototipo y la distribución estratégica de sus componentes:

<p align="center">
<img width="1376" height="768" alt="modelo 3d" src="https://github.com/user-attachments/assets/91a25c84-689a-4682-8b60-813d07a89c59" />
</p>

> *Nota: El renderizado 3D de esta carcasa fue conceptualizado con la asistencia de herramientas de Inteligencia Artificial Generativa. Para conocer los detalles de los prompts y la validación de esta herramienta, consulte la [Página 9: Uso de inteligencia artificial](9-Uso-de-inteligencia-artificial).*

### Desglose de la Interfaz y Sensores
* **Interfaz Local:** Pantalla LCD superior y matriz de botones (*Push Buttons*) para navegación in-situ y desactivación manual de alarmas.
* **Percepción Hidráulica:** Sensor ultrasónico (HC-SR04) orientado hacia la superficie del agua para el cálculo preciso del nivel.
* **Percepción Meteorológica:** Sensor de luz superior y ranuras de ventilación laterales (*Vents*) para la captura de temperatura, humedad y presión atmosférica.
* **Alertas Físicas:** *Buzzer* integrado para la emisión de alarmas sonoras inmediatas ante caídas críticas del nivel hídrico.

---

## Criterios de Diseño e Ingeniería

Para garantizar la viabilidad del proyecto en el contexto de la crisis hídrica, el equipo estableció los siguientes criterios medibles:

1. **Costo de Producción:** El prototipo se diseñó bajo una estricta política de bajo costo, reutilizando materiales del corte anterior (maderas resistentes tratadas para la carcasa, cableado y ESP32) y adquiriendo únicamente los transductores estrictamente necesarios.
2. **Precisión de Medida (Margen de Error < 5%):** Se estableció una tolerancia del 5% en la medición de nivel. Esta cifra no es arbitraria; el sensor HC-SR04 depende de la velocidad del sonido, la cual varía $0.6 \text{ m/s}$ por cada grado Celsius de cambio en el ambiente. Al operar en la intemperie (con variaciones térmicas entre $10^\circ\text{C}$ y $30^\circ\text{C}$), el 5% absorbe la desviación acústica sin comprometer la confiabilidad de la alerta de desabastecimiento.
3. **Seguridad y Control:** Acceso restringido a la WLAN local, protegida mediante autenticación segura por *Login* en el *Dashboard* web, garantizando que solo autoridades locales auditen los datos.

---

## Arquitectura de Software e Interfaces de Conexión

El firmware del WMS se diseñó estructurando el código de manera modular para separar la adquisición de las funciones de red. 

> **[INSERTE AQUÍ: Diagrama UML de Componentes/Despliegue del Software]**

### División de Carga (ESP32 vs. Cliente Web)

Para no saturar la capacidad de procesamiento de la CPU del ESP32, la carga de trabajo se distribuyó estratégicamente:

* **Ejecución en el ESP32 (Edge Computing):** Se encarga de la captura concurrente de los sensores (ECHO por interrupción asíncrona), el cálculo matemático de la fusión de datos, el almacenamiento en memoria RAM de un *buffer* con las últimas 20 lecturas históricas y la validación de credenciales (*Login*).
* **Ejecución en el Cliente (Navegador Celular/PC):** El dispositivo del usuario recibe la estructura liviana de HTML, CSS y JavaScript. Es el procesador del celular o computador el encargado de renderizar los gráficos del *Dashboard* dinámicamente mediante peticiones REST asíncronas, liberando al ESP32 de tareas gráficas pesadas.

---

## Lógica de Fusión de Sensores: Índice de Riesgo (IR)

Para evaluar de forma integral la amenaza de sequía bajo el impacto del Fenómeno de El Niño, implementamos un algoritmo de fusión sensorial basado en modelos estándar de vulnerabilidad ambiental. Este algoritmo genera un único **Índice de Riesgo (IR)** normalizado entre 0 y 1:

$$IR = (w_{nivel} \cdot N_{norm}) + (w_{temp} \cdot T_{norm}) + (w_{rad} \cdot R_{norm})$$

Donde:
* **$N_{norm}$ (Deficiencia de Nivel):** Representa el vacío del reservorio. Toma valor de 1 cuando el nivel del agua desciende por debajo del umbral de seguridad (20% de capacidad). Peso asignado: $w_{nivel} = 0.50$ (variable crítica principal).
* **$T_{norm}$ (Anomalía Térmica):** Temperatura normalizada respecto al extremo de sequía regional ($35^\circ\text{C}$). Peso asignado: $w_{temp} = 0.25$.
* **$R_{norm}$ (Radiación Normalizada):** Radiación solar capturada por el sensor BH1750, que representa el potencial de evaporación. Peso asignado: $w_{rad} = 0.25$.

### Histéresis y Tratamiento de Lecturas Inválidas

* **Histéresis (5%):** Para evitar que el *buzzer* y el LED de alarma oscilen (se activen y desactiven repetidamente) debido al oleaje superficial del agua, se implementó una zona de histéresis del 5% en la variable de nivel.
* **Tratamiento de NaN (Lecturas Inválidas):** En caso de que un sensor falle o devuelva un valor nulo (`NaN`), el firmware ignora la lectura corrupta y mantiene el último valor válido registrado por hasta 3 ciclos de muestreo. Si la falla persiste, el sistema reporta el estado de "Sensor Error" en la LCD y el *Dashboard*, inhabilitando el disparo de la alarma acústica para evitar falsos positivos.

---

## Modelo de Negocio (B2G) y Prototipado Físico

El WMS opera bajo un modelo de negocio **Business-to-Government (B2G)**, enfocado en alianzas estratégicas con Alcaldías Municipales de Sabana Centro, la CAR (Corporación Autónoma Regional) e institutos ambientales locales.

### Análisis de Costos y Escalabilidad

El costo de fabricación del prototipo funcional fue de aproximadamente **$120.000 COP** (aprox. **$30 USD**), logrando una reducción drástica gracias al reciclaje de componentes. 

**Proyección de Escalabilidad Industrial:** Para un despliegue real en la intemperie, el chasis de madera de este prototipo se reemplazaría por un gabinete hermético de ABS con certificación IP65. El sensor ultrasónico tradicional se sustituiría por un transductor impermeable JSN-SR04T, y se incorporaría un panel solar de 5W con circuito de carga de baterías de litio, garantizando autonomía energética absoluta en zonas rurales sin acceso a la red eléctrica.

---
*Nota: La bibliografía técnica detallada y todos los documentos de referencia se encuentran listados de forma exhaustiva en la [Página 10: Referencias y anexos](10-Referencias-y-anexos).*

---
<p align="center">
 
<img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/6cd4a419-2970-403d-b483-f290d89dfa42" />
</p>
<p align="center"><i>Universidad de La Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>