# Conclusiones

La implementación del sistema basado en IoT permitió mejorar la capacidad de detección y respuesta ante incendios en tiempo real. El uso del ESP32, junto con la integración de sensores de temperatura, gas y llama, posibilitó la adquisición de datos de manera eficiente y su procesamiento a través de múltiples hilos de ejecución, optimizando la rapidez del sistema.
El diseño del servidor web embebido en el ESP32 demostró ser una solución efectiva para el monitoreo remoto de las variables ambientales, permitiendo a las autoridades locales supervisar el estado del entorno sin depender de redes externas. Esto representó una mejora significativa respecto al Challenge 1, donde la notificación de alertas estaba restringida únicamente a señales locales como LEDs y buzzer.
Se logró una reducción en el tiempo de respuesta del sistema mediante la implementación de interrupciones y procesos concurrentes, minimizando posibles retardos en la activación de las alarmas. Además, la correcta calibración de los sensores y el ajuste de los umbrales permitió reducir la incidencia de falsas alarmas, mejorando la confiabilidad del sistema.
El uso de un enfoque modular y escalable abre la posibilidad de futuras mejoras, como la integración con sistemas en la nube para almacenamiento y análisis de datos históricos. También se podrían optimizar aún más los recursos energéticos para garantizar una mayor autonomía en entornos de difícil acceso.

# Retos presentados durante el desarrollo del proyecto

* **Calibración de sensores:** Fue necesario realizar ajustes para minimizar mediciones inexactas, especialmente en el sensor MQ-2.
* 

# Trabajo futuro
* **Integración con servicios en la nube:** Permitir el almacenamiento de datos para análisis histórico y predicción de incendios.
* **Optimización del consumo energético:** Implementar estrategias como el uso de baterías recargables o paneles solares.
* **Mejora de la interfaz web:** Diseñar un sistema más intuitivo y visualmente atractivo para facilitar la interpretación de datos en tiempo real.

* **Funcionamiento correcto de la LCD**

* **Comunicación con el servidor**:  la comunicación con el servidor web a veces no servía y se debía a que no se daba respuesta de status 200 a la petición realizada

* **Gestión de Interrupciones**: Antes de usar hilos, intentamos utilizar ISR, pero no tuvimos buenos resultados con esta técnica

# Referencias

[1] J. A. Becerra Gómez, “Aplicación a sistemas inteligentes de transporte del estándar IEEE 1451 en la integración de sistemas empotrados y sensores. Desarrollo de entidades y librerías software para NCAP y TIM.”, Proyecto fin de carrera, Univ. Sevilla, Sevilla, 2010. Accedido el 17 de febrero de 2025. [En línea]. Disponible: 
https://biblus.us.es/bibing/proyectos/abreproy/11904

Dallas Semiconductor, “DS18B20 Digital Thermometer Datasheet,” [Online]. Available: https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf. Accessed: Feb. 2025.

RTVE Noticias, "Los incendios forestales, un peligro cada vez mayor", YouTube, 29 de julio de 2022. [Online]. Available: https://www.youtube.com/watch?v=DrGt9QvT8KU. [Accessed: 17-Feb-2025].

National Institute of Standards and Technology (NIST), “Carbon Monoxide and Fire Risks,” [Online]. Available: https://www.nist.gov/topics/fire-research. Accessed: Feb. 2025.

Keyes, KY-026 Flame Sensor Module Datasheet, 2021. [Online]. Available: https://components101.com/sensors/ky-026-flame-sensor-module. [Accessed: Feb. 2025].}

U.S. Environmental Protection Agency (EPA), Air Quality and Fire Emissions, 2021. [Online]. Available: https://www.epa.gov/air-research/fire-emissions. [Accessed: Feb. 2025].

World Health Organization (WHO), Air Pollution and Health: Exposure to Carbon Monoxide, 2020. [Online]. Available: https://www.who.int/airquality/guidelines/en/. [Accessed: Feb. 2025].

Red+ Noticias, "EN VIVO: Se prenden los cerros orientales de Bogotá, videos y fotos muestran la columna de humo por el incendio", Red+ Noticias, 23 de enero de 2025. [Online]. Available: https://redmas.com.co/EN-VIVO--Se-prenden-los-cerros-orientales-de-Bogota-Videos-y-fotos-muestran-la-columna-de-humo-por-el-incendio-lb202501230001.html. [Accessed: 17-Feb-2025

Meteoblue, "Archivo climático y datos meteorológicos históricos para Bogotá", Meteoblue, 22 de enero de 2024. [Online]. Available: https://www.meteoblue.com/es/tiempo/historyclimate/weatherarchive/bogot%C3%A1_colombia_3688689. [Accessed: 17-Feb-2025].

