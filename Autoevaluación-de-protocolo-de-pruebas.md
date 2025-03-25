## Pruebas de Sensores:
* **Prueba de Sensor de Temperatura (DS18B20)**
* Se verificó la correcta lectura de la temperatura ambiente y su respuesta ante un incremento repentino.
* Se validó que el sistema activara la alerta en el LCD y en el buzzer cuando se alcanzaba el umbral de temperatura.

* **Prueba de Sensor de Gas (MQ-2)**
* Se probó el sensor de gas MQ-2 en condiciones normales y simulando una mayor concentración de gases para evaluar su respuesta.
* Se comprobó que el sistema ajustara los umbrales dinámicamente según el valor base de gas obtenido al inicio.

* **Prueba de Sensor de Llama (KY-026)**
* Se verificó que el sensor de llama detectara la presencia de fuego (simulado con una fuente de luz cercana) y activara la alerta correspondiente.
* Se validó que el sistema diferenciara la presencia y ausencia de una llama y ajustara la respuesta en consecuencia.

## Prueba de Buzzer y LEDs
* Se validó que el buzzer sonara únicamente cuando se detectaba una condición de emergencia (fuego, gas o llama) y se desactivara en situaciones normales.
* Se verificó que los LEDs cambiaran de color correctamente según el nivel de alerta:
> * Verde: Condición normal.
> * Amarillo: Advertencia.
> * Rojo: Emergencia o incendio detectado.

## Pruebas de Visualización y Comunicación

* **Prueba de Visualización en LCD**
* Se comprobó que el LCD mostrara correctamente los valores de temperatura, gas y flama en tiempo real.
* Se validó la actualización oportuna de la información y su legibilidad en distintas condiciones de iluminación.

* **Prueba del Servidor Web Embebido**
* Se verificó la correcta transmisión de los datos de sensores al servidor web.
* Se probó la capacidad de desactivar la alarma remotamente desde la interfaz web.
* Se evaluó la estabilidad de la conexión WiFi y la latencia en la actualización de datos.

## CONCLUSIONES:

Los sensores respondieron correctamente a los estímulos esperados, mostrando lecturas precisas en la mayoría de las pruebas. Los LEDs y el buzzer reflejaron adecuadamente los niveles de alerta, permitiendo una respuesta visual y sonora efectiva. La visualización en el LCD fue clara y con actualización rápida. El servidor web embebido permitió el monitoreo remoto exitosamente, con tiempos de respuesta aceptables. Se identificaron oportunidades de optimización en la gestión de interrupciones y en la latencia de actualización de la interfaz web.