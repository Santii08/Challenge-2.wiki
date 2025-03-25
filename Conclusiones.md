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

