# Water Monitoring System (WMSV2)
> **Solución IoT de Bajo Costo para la Resiliencia Hídrica ante el Fenómeno de El Niño**

---

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge&logo=espressif" alt="Plataforma">
  <img src="https://img.shields.io/badge/Language-C%2B%2B%20(Arduino%20IDE)-00599C?style=for-the-badge&logo=c%2B%2B" alt="Lenguaje">
  <img src="https://img.shields.io/badge/Status-Functional%20Prototype-success?style=for-the-badge" alt="Estado">
</p>

---

## Introducción y Contextualización del Problema

El departamento de Cundinamarca y la Sabana de Bogotá atraviesan una situación crítica debido a la intensificación del Fenómeno de El Niño durante el año 2026 [[1]](10-Referencias-y-anexos#ref-1). La disminución severa de las precipitaciones y el aumento anómalo de las temperaturas han provocado un marcado descenso en los niveles de almacenamiento de los reservorios y embalses de la región, incrementando el riesgo de desabastecimiento crónico de agua potable y afectando el equilibrio ecológico [[2]](10-Referencias-y-anexos#ref-2), [[3]](10-Referencias-y-anexos#ref-3). 

Para hacer frente a esta problemática se desarrolló el Water Monitoring System (WMS), una solución de hardware y software diseñada para el monitoreo de los cuerpos de agua en Colombia, con el fin de optimizar la gestión y el cuidado del recurso hídrico. 

Esta versión (V2) representa una mejora estructural respecto a nuestro [prototipo del primer corte](https://github.com/MarshallGomez1103/IoT_Challenge1/wiki). Se propone un enfoque de hardware *plug-and-play*, corrigiendo las deficiencias de ensamblaje y movilidad de la versión anterior, e integrando un *dashboard* de control local. El sistema mantiene su objetivo funcional: medir el estado del agua y alertar sobre niveles críticos y condiciones atmosféricas que aceleren la evaporación, proporcionando métricas de bajo costo y fácil despliegue [[4]](10-Referencias-y-anexos#ref-4). Su valor reside en ofrecer a las comunidades rurales y autoridades locales datos en tiempo real para la toma de decisiones anticipadas sobre racionamiento y protección del recurso.

> **[INSERTE AQUÍ: Fotografía clara y bien iluminada del prototipo físico V2 ensamblado]**

---

## Desglose Técnico de Medición y Visualización

> **[INSERTE AQUÍ: Diagrama de bloques de alto nivel de la arquitectura de hardware]**

Para responder a las exigencias del reto, el prototipo integra un conjunto específico de hardware que permite capturar múltiples variables ambientales y procesarlas localmente:

*   **Nivel del Agua:** Medido de forma continua a través del sensor ultrasónico HC-SR04, ideal para depósitos y reservorios.
*   **Radiación Solar:** Capturada con el sensor BH1750, cuya viabilidad y justificación seran detalladas mas adelante.
*   **Condiciones Meteorológicas:** El sensor DHT22 se encarga de recopilar temperatura y humedad relativa, mientras que el sensor BMP180 registra la presión atmosférica local.
*   **Alertas In-Situ:** Un buzzer activo y un LED RGB actúan como sistemas de alarma física inmediata ante niveles críticos de sequía o variaciones térmicas extremas.
*   **Visualización Local:** Los datos se despliegan directamente en una pantalla LCD 16X2. Mediante un botón físico acoplado al dispositivo, el operador puede alternar entre las diferentes vistas de las variables medidas de forma interactiva.

---

## Implementación del Servidor Web Embebido (ESP32)

En el primer hito del proyecto, la placa ESP32 operaba únicamente como un nodo de adquisición de datos que mostraba la información de forma local en el módulo LCD. Para esta segunda entrega, el hardware ha sido reconfigurado para actuar como un servidor web embebido independiente. 

El ESP32 genera su propia red inalámbrica local (Access Point) o se conecta a la WLAN local habilitada por la alcaldía. Al ingresar a esta red, los operadores autorizados pueden acceder a un *Dashboard* web interactivo. Para garantizar la seguridad de la información, el acceso está protegido mediante una pantalla de autenticación (Login). Desde este panel, es posible monitorear las métricas de manera remota dentro de la cobertura de la red, evaluar el comportamiento del sistema e incluso desactivar las alarmas físicas sin necesidad de realizar una inspección presencial en el punto de medición.

---

## Arquitectura de Software y Limitaciones de la Solución

El diseño de software del WMS se estructuró para evitar la sobrecarga de procesamiento en el microcontrolador. Para capturar la señal de retorno (ECHO) del sensor ultrasónico HC-SR04, se implementó una Rutina de Servicio de Interrupción (ISR) breve que impide el bloqueo del microprocesador. El resto de las variables físicas y la gestión del servidor web local se procesan de forma secuencial dentro del bucle principal (`superloop`). Esto asegura la actualización de las variables en tiempo real sin requerir la creación de tareas o hilos concurrentes adicionales.

Como limitación principal, el sistema opera exclusivamente bajo un entorno de red local cerrada (WLAN). La visualización y control del *Dashboard* solo están disponibles para dispositivos conectados a la red Wi-Fi del área de supervisión. El acceso global remoto está restringido debido a la ausencia de un broker MQTT u otros servicios en la nube en esta fase del proyecto.

---

## Centro de Control de la Wiki (Navegación)

*Utilice este panel para explorar detalladamente cada una de las etapas de diseño, desarrollo y validación de nuestro prototipo:*

| Sección | Módulo de Documentación | Descripción Clave |
| :---: | :--- | :--- |
| **01** | **[Contexto del Reto y Requisitos](1-Contexto-del-reto-y-requisitos)** | Análisis de la problemática hídrica y desglose de requerimientos. |
| **02** | **[Equipo, Roles y Contribuciones](2-Equipo-roles-y-contribuciones)** | Estructura del equipo de desarrollo y matriz de responsabilidades. |
| **03** | **[Diseño de la Solución](3-Diseño-de-la-solución)** | Arquitectura general del sistema, restricciones y modelo de negocio. |
| **04** | **[Diseño e Implementación de Hardware](4-Diseño-e-implementación-de-hardware)** | Esquemáticos, sensores, actuadores y estándares de ingeniería aplicados. |
| **05** | **[Diseño e Implementación de Software](5-Diseño-e-implementación-de-software)** | Diagramas UML, lógica de fusión de sensores y desarrollo de hilos/ISR. |
| **06** | **[Configuración Experimental y Validación](6-Configuración-experimental-y-validación)** | Protocolo de pruebas técnicas y autoevaluación del sistema. |
| **07** | **[Resultados y Análisis](7-Resultados-y-análisis)** | Datos obtenidos, comportamiento del prototipo y video demostrativo. |
| **08** | **[Retos Presentados y Conclusiones](8-Retos-presentados-y-conclusiones)** | Lecciones aprendidas durante el desarrollo y trabajo futuro. |
| **09** | **[Uso de Inteligencia Artificial](9-Uso-de-inteligencia-artificial)** | Declaración obligatoria de herramientas de IA, prompts y validación. |
| **10** | **[Referencias y Anexos](10-Referencias-y-anexos)** | Código fuente documentado, enlaces de interés y bibliografía técnica. |
---

<p align="center">
 <img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/3c6d9a65-70ca-4f21-83c9-ff085adb5ca8" />
</p>
<p align="center"><i>Universidad de La Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>