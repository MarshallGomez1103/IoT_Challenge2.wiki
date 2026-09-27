# Water Monitoring System (WMS)
> **Solución IoT de Bajo Costo para la Resiliencia Hídrica ante el Fenómeno de El Niño**

---

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge&logo=espressif" alt="Plataforma">
  <img src="https://img.shields.io/badge/Language-C%2B%2B%20(Arduino%20IDE)-00599C?style=for-the-badge&logo=c%2B%2B" alt="Lenguaje">
  <img src="https://img.shields.io/badge/Status-Functional%20Prototype-success?style=for-the-badge" alt="Estado">
</p>

---

Para revisar el histórico y los avances iniciales de este proyecto, puede acceder a la primera fase de desarrollo aquí: [Documentación de la Versión 1 - Primer Corte](1-Contexto-del-reto-y-requisitos).

---

## Introducción y Evolución del Prototipo

El Water Monitoring System (WMS) es una solución de hardware y software embebido diseñada para el monitoreo hidrometeorológico continuo. Esta versión del prototipo representa una evolución sustancial respecto al diseño del primer corte. El nuevo enfoque propone una arquitectura de hardware mucho más compacta y plug-and-play, corrigiendo deficiencias mecánicas y optimizando la distribución espacial de los componentes para facilitar su transporte e instalación en campo. A pesar de los cambios físicos, el sistema mantiene intacta su filosofía central: proveer una herramienta comunitaria y gubernamental confiable para medir el estado del agua y prevenir emergencias.

---

## Desglose Técnico de Medición y Visualización

Para responder a las exigencias del reto, el prototipo integra un conjunto específico de hardware que permite capturar múltiples variables ambientales y procesarlas localmente:

*   **Nivel del Agua:** Medido de forma continua a través del sensor ultrasónico HC-SR04, ideal para depósitos y reservorios.
*   **Radiación Solar:** Capturada con el sensor BH1750, cuya viabilidad y justificación técnica fueron previamente sustentadas con el docente.
*   **Condiciones Meteorológicas:** El sensor DHT22 se encarga de recopilar temperatura y humedad relativa, mientras que el sensor BMP180 registra la presión atmosférica local.
*   **Alertas In-Situ:** Un buzzer activo y un LED RGB actúan como sistemas de alarma física inmediata ante niveles críticos de sequía o variaciones térmicas extremas.
*   **Visualización Local:** Los datos se despliegan directamente en una pantalla LCD 16X2. Mediante un botón físico acoplado al dispositivo, el operador puede alternar entre las diferentes vistas de las variables medidas de forma interactiva.

---

## Contextualización y Justificación de la Problemática

El departamento de Cundinamarca y la Sabana de Bogotá atraviesan una situación crítica debido a la intensificación del Fenómeno de El Niño durante el año 2026 [1]. La disminución severa de las precipitaciones y el aumento anómalo de las temperaturas han provocado un marcado descenso en los niveles de almacenamiento de los reservorios y embalses de la región, incrementando el riesgo de desabastecimiento crónico de agua potable y afectando el equilibrio ecológico [2], [3]. 

Dado que la topografía andina dificulta la monitorización centralizada tradicional, el WMS complementa los esfuerzos gubernamentales proporcionando métricas de bajo costo y fácil despliegue [4]. El valor de esta solución reside en su capacidad para ofrecer a las comunidades rurales y autoridades locales datos en tiempo real que faciliten la toma de decisiones anticipadas sobre racionamiento y protección del recurso.

---

## El Rol del ESP32 y el Salto Tecnológico del Segundo Corte

En el primer hito del proyecto, la placa ESP32 operaba únicamente como un nodo de adquisición de datos que mostraba la información de forma local en el módulo LCD. Para esta segunda entrega, el sistema ha sido potenciado para actuar como un servidor web embebido independiente. 

Ahora, el ESP32 genera su propia red inalámbrica local (Access Point) o se conecta a la WLAN local habilitada por la alcaldía. Al ingresar a esta red, los operadores autorizados pueden acceder a un Dashboard web interactivo. Para garantizar la seguridad de la información, el acceso está protegido mediante una pantalla de Login segura. Desde este panel, es posible monitorear las métricas de manera remota, evaluar el comportamiento del sistema e incluso desactivar las alarmas físicas sin necesidad de realizar una inspección presencial en el punto de medición.

---

## Arquitectura de Software y Limitaciones de la Solución

El diseño de software del WMS se estructuró con un enfoque eficiente que evita sobrecargar el microcontrolador. Para capturar la señal de retorno (ECHO) del sensor ultrasónico HC-SR04, implementamos una rutina de servicio de interrupción (ISR) breve que impide el bloqueo del microprocesador. El resto de las variables físicas y el servidor web local se procesan de forma secuencial dentro del bucle principal (`superloop`). Esto asegura una actualización dinámica de las variables en tiempo real sin requerir la creación de tareas o hilos concurrentes adicionales por parte de nuestro equipo.

Como principal limitación, el sistema opera bajo un entorno de red local cerrada (WLAN), lo que significa que la visualización y control del Dashboard solo están disponibles para dispositivos conectados a la red Wi-Fi del área de supervisión. El acceso global remoto está actualmente restringido debido a la ausencia de un broker MQTT u otros servicios en la nube para esta fase del proyecto.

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

## Checklist de Verificación de Requisitos

*Este checklist interactivo presenta las preguntas planteadas para evaluar el cumplimiento de los objetivos de la entrega. Puede ser marcado en vivo dentro de la Wiki de GitHub:*

- [ ] ¿Cómo identificamos esta versión del prototipo y qué evidencia muestra su funcionamiento?
- [ ] ¿Qué variables medimos y dónde las mostramos?
- [ ] ¿Qué necesidad concreta de Sabana Centro buscamos atender y qué fuentes la respaldan con citas IEEE?
- [ ] ¿Qué hace ahora el ESP32 que no hacía en el primer corte?
- [ ] ¿Qué resultado validamos y qué limitaciones conserva nuestro prototipo?
- [ ] ¿Cuál es nuestro objetivo y qué pruebas mostrarán que lo cumplimos?
- [ ] ¿Cuál es el enlace al repositorio de código y al video de validación?
- [ ] ¿Nuestro video dura máximo cinco minutos, se reproduce desde Teams y nos muestra a todos con la cámara encendida?
- [ ] ¿La arquitectura que presentamos refleja la decisión final de capturar ECHO con una ISR breve y procesar lo demás en el superloop, sin hilos ni tareas creados por el equipo?

---

## Referencias

*   [1] Ministerio de Ambiente y Desarrollo Sostenible, "Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance", Minambiente, Bogotá, Colombia, Boletín de Prensa, jun. 2026. Disponible en: [https://www.minambiente.gov.co](https://www.minambiente.gov.co/gobierno-confirma-inicio-del-fenomeno-de-el-nino-y-alerta-sobre-su-alcance/)
*   [2] El Nuevo Siglo, "Bogotá se blinda ante un nuevo fenómeno de El Niño", El Nuevo Siglo, Bogotá, Colombia, sep. 2026. Disponible en: [https://www.elnuevosiglo.com.co](https://www.elnuevosiglo.com.co/bogota-se-blinda-ante-un-nuevo-fenomeno-de-el-nino)
*   [3] La Silla Vacía, "El fenómeno del niño 2026: guía para adaptarnos y mitigar sus efectos", La Silla Vacía, Colombia, sep. 2026. Disponible en: [https://www.lasillavacia.com](https://www.lasillavacia.com/el-fenomeno-del-nino-2026)
*   [4] WWF Colombia, "¿Cómo podemos adaptarnos al fenómeno de El Niño en Colombia?", WWF, Cali, Colombia, ago. 2026. Disponible en: [https://www.wwf.org.co](https://www.wwf.org.co/como-podemos-adaptarnos-al-fenomeno-de-el-nino-en-colombia)

---
<p align="center"><i>Universidad de la Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>