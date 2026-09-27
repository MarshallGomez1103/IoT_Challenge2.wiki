# 10. Referencias y Anexos (WMS)

---

## 10.1. Referencias Bibliográficas (IEEE)

A continuación, se listan las fuentes formales que respaldan el desarrollo del proyecto, la justificación de la crisis hidrometeorológica provocada por el Fenómeno de El Niño en la Sabana de Bogotá y Cundinamarca durante el año 2026, y las bases científicas del diseño de sistemas IoT embebidos:

*   <span id="ref-1">**[1]**</span> Ministerio de Ambiente y Desarrollo Sostenible, "Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance", Minambiente, Bogotá, Colombia, Boletín de Prensa, jun. 2026. Disponible en: [https://www.minambiente.gov.co](https://www.minambiente.gov.co/gobierno-confirma-inicio-del-fenomeno-de-el-nino-y-alerta-sobre-su-alcance/)
*   <span id="ref-2">**[2]**</span> El Nuevo Siglo, "Bogotá se blinda ante un nuevo fenómeno de El Niño", El Nuevo Siglo, Bogotá, Colombia, sep. 2026. Disponible en: [https://www.elnuevosiglo.com.co](https://www.elnuevosiglo.com.co/bogota-se-blinda-ante-un-nuevo-fenomeno-de-el-nino)
*   <span id="ref-3">**[3]**</span> La Silla Vacía, "El fenómeno del niño 2026: guía para adaptarnos y mitigar sus efectos", La Silla Vacía, Colombia, sep. 2026. Disponible en: [https://www.lasillavacia.com](https://www.lasillavacia.com/el-fenomeno-del-nino-2026)
*   <span id="ref-4">**[4]**</span> WWF Colombia, "¿Cómo podemos adaptarnos al fenómeno de El Niño en Colombia?", WWF, Cali, Colombia, ago. 2026. Disponible en: [https://www.wwf.org.co](https://www.wwf.org.co/como-podemos-adaptarnos-al-fenomeno-de-el-nino-en-colombia)
*   <span id="ref-5">**[5]**</span> IDEAM, "Boletín de predicción climática de septiembre de 2026", Instituto de Hidrología, Meteorología y Estudios Ambientales, Bogotá, Colombia, Boletín No. 345, sep. 2026.
*   <span id="ref-6">**[6]**</span> CAR (Corporación Autónoma Regional de Cundinamarca), "Informe técnico sobre vulnerabilidad hídrica en municipios de Sabana Centro", CAR, Cundinamarca, jul. 2026.
*   <span id="ref-7">**[7]**</span> J. Aranda and H. Carrillo, "Sistemas IoT distribuidos de bajo costo para monitoreo hidrometeorológico continuo", *IEEE Latin America Transactions*, vol. 24, no. 3, pp. 120-128, mar. 2026.
*   <span id="ref-8">**[8]**</span> M. Terán, J. Aranda, H. Carrillo, D. Mendez, and C. Parra, "IoT-based System for Indoor Location using Bluetooth Low Energy," in *2017 IEEE International Conference on Robotics and Automation*, 2017, pp. 1-6.

---

## 10.2. Anexos del Proyecto

Para complementar la lectura y facilitar la auditoría y replicabilidad de nuestra solución, el repositorio contiene los siguientes recursos técnicos complementarios:

### Anexo A: Código Fuente Modular del ESP32
El firmware completo, estructurado bajo la metodología no-bloqueante asíncrona, se encuentra documentado línea por línea en la carpeta principal del repositorio. Puede acceder a él directamente desde aquí:
> **`[Código Fuente del Proyecto (C++)](10-Referencias-y-anexos)`** *(Enlace relativo a su archivo .ino)*

### Anexo B: Diagrama de Conexiones Eléctricas
El esquemático eléctrico detallado con las conexiones del microcontrolador ESP32, el divisor de tensión para proteger el pin GPIO19 y el bus I2C paralelo compartido se encuentra alojado en formato digital de alta resolución:
> **`[Esquemático Circuital del Hardware](10-Referencias-y-anexos)`** *(Enlace relativo a su archivo de imagen)*

### Anexo C: Video Demostrativo de Validación (Máximo 5 Minutos)
El video explicativo del funcionamiento del prototipo en tiempo real, donde se detallan las pruebas de vaciado crítico, el silenciamiento de la alarma y la conexión de los celulares al Dashboard web local asíncrono, se encuentra disponible para su visualización:
> **[Ver Video de Validación en MS Teams / Stream](URL_DE_SU_VIDEO_DE_VALIDACION)**

---
<p align="center"><i>Universidad de la Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2)</i></p>
