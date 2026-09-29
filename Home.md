# Water Monitoring System (WMSV2)
> **Solución IoT de Bajo Costo para el Monitoreo Hídrico ante el Fenómeno de El Niño**

---

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge&logo=espressif" alt="Plataforma">
  <img src="https://img.shields.io/badge/Language-C%2B%2B%20(Arduino%20IDE)-00599C?style=for-the-badge&logo=c%2B%2B" alt="Lenguaje">
  <img src="https://img.shields.io/badge/Status-Functional%20Prototype-success?style=for-the-badge" alt="Estado">
</p>

---

## Introducción y Contextualización del Problema

El departamento de Cundinamarca y, en general, toda la Sabana de Bogotá enfrentan un gran problema actualmente con el inicio del Fenómeno de El Niño. Como lo ha indicado el [Ministerio de Ambiente y Desarrollo Sostenible](https://www.minambiente.gov.co/fenomeno-de-el-nino/), los municipios, ríos y cuerpos de agua se están evaporando muy rápido, aumentando el riesgo de quedar sin abastecimiento.

Por lo cual, se ha decidido crear el WMS (Water Monitoring System). Este es un sistema IoT de bajo costo que permite monitorear de forma precisa y rápida qué está pasando con el agua, a qué nivel está y su relación con temas de evaporación, para poder hacer frente a esta problemática.

Esta nueva versión (V2) es una evolución de nuestro [prototipo anterior](https://github.com/MarshallGomez1103/IoT_Challenge1/wiki). Modificamos su estructura para hacerla más compacta, mejorando su diseño físico bajo un enfoque *plug-and-play* de mucho más fácil uso. Adicionalmente, mantiene intacto su objetivo principal: ser un sistema que permita realizar estas mediciones clave para la protección del recurso hídrico.

> **[INSERTE AQUÍ: Fotografía clara y bien iluminada del prototipo físico V2 funcionando]**

---

## Desglose Técnico de Medición y Visualización

> **[INSERTE AQUÍ: Diagrama de bloques de alto nivel de la arquitectura de hardware]**

Para poder cumplir con el objetivo, el prototipo integra varios dispositivos en su hardware que permiten llegar a las metas de esta medición. Las variables que medimos y las herramientas que utilizamos son:

*   **Nivel del Agua:** Monitoreado mediante el sensor ultrasónico HC-SR04.
*   **Radiación Solar:** Medida a través del sensor BH1750.
*   **Condiciones Meteorológicas:** Usamos el sensor DHT22 para temperatura y humedad, y el BMP180 para la presión atmosférica.
*   **Alertas In-Situ:** Contamos con un buzzer y un LED RGB que emiten alarmas físicas inmediatas.
*   **Visualización Local:** Los datos se muestran en una pantalla LCD 16X2 interactiva mediante un botón.
*   **Dashboard Virtual:** Además, ahora contamos con un panel autoalojado en el ESP32 que permite visualizar toda la información de forma remota.

---

## Implementación del Servidor Web Embebido (ESP32)

Antes, el ESP32 actuaba como una sola placa de control para la adquisición de sensores. Ahora, el sistema genera su propio *hotspot* (Access Point) o se conecta a la red WLAN local que proporcione la entidad o alcaldía correspondiente. 

Al lograr conectarse, el microcontrolador levanta un servidor web embebido (protegido con una pantalla de Login). A través de este portal, se pueden ver las distintas variables que recoge el sistema, monitorear el comportamiento en tiempo real e incluso desactivar las alarmas a distancia sin necesidad de ir hasta el punto de medición.

---

## Arquitectura de Software y Limitaciones

El diseño de software se estructuró de forma que el procesador del ESP32 no se sobrecargue. Para capturar la señal de retorno (ECHO) del sensor ultrasónico, se implementaron Rutinas de Servicio de Interrupción (ISR) que impiden que el procesador se bloquee. 

El procesamiento restante se maneja ejecutando un `superloop`, asegurando así la actualización de todas las variables en tiempo real sin necesidad de recurrir a hilos concurrentes complejos. Como limitación principal, el centro de control y visualización web opera exclusivamente dentro de la red local (WLAN) en la que esté conectado el dispositivo.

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