# Codigo:

### Explicación detallada del código:

Este código es para un sistema de monitoreo que utiliza el ESP32 y varios sensores para detectar condiciones anormales, como temperatura alta, gases tóxicos o la presencia de llama. Los resultados se muestran en una pantalla LCD, se manejan mediante una interfaz web y se activan alertas (buzzer, LED RGB) cuando se detectan condiciones peligrosas. Aquí te dejo un desglose detallado de las partes más relevantes del código.

### Estructura y Funcionalidad del Código:

1. *Sensores y Pines*:
   - Se utilizan varios sensores conectados al ESP32:
     - *Sensor de temperatura DS18B20* para medir la temperatura.
     - *Sensor de gas MQ-2* para medir los niveles de gases tóxicos.
     - *Sensor de llama* para detectar la presencia de fuego.
   - Los pines en el ESP32 están definidos en las primeras líneas del código para poder acceder a los diferentes sensores y dispositivos conectados.

2. *LCD (Pantalla)*:
   - Se configura un *LiquidCrystal_I2C* que se utiliza para mostrar la temperatura, el nivel de gas y el estado de la llama. Se visualiza la alerta del sistema en tiempo real.

3. *RGB LED*:
   - Un LED RGB se usa para indicar diferentes estados del sistema. Dependiendo del tipo de alerta, el color del LED cambiará (rojo para incendio, naranja para alerta alta, etc.).

4. *Buzzer*:
   - El buzzer emite un sonido continuo o intermitente para alertar sobre el estado del sistema (fuego, gas alto, etc.).

5. *Servidor Web*:
   - Se crea un servidor web en el ESP32 que permite interactuar con el sistema mediante una interfaz web. A través de la web, se pueden encender o apagar el LCD, el buzzer y el RGB LED. También se pueden ver los registros de los últimos valores leídos de los sensores.

6. *Variables de Estado*:
   - Se definen variables para controlar las alertas (alertaMedia, alertaMediaAlta, incendio), el estado de los dispositivos (LCD, buzzer, RGB) y los registros de los sensores.
   
### *Uso de los Hilos (FreeRTOS)*:

En este código se hace uso de *FreeRTOS*, un sistema operativo en tiempo real que permite la ejecución concurrente de tareas (hilos) en el microcontrolador. ESP32 utiliza FreeRTOS para gestionar múltiples tareas o hilos de ejecución simultáneamente. A continuación, explico cómo se utiliza:

1. *Creación de Tareas (Hilos)*:
   En la función setup(), se crea un hilo utilizando la función xTaskCreate. Este hilo ejecutará la función sensorTask, la cual se encargará de actualizar constantemente el estado de los sensores, el LCD, el RGB LED y el buzzer:

   cpp
   xTaskCreate(sensorTask, "SensorTask", 4096, NULL, 1, NULL);
   

   - **Parámetros de xTaskCreate**:
     - "SensorTask": Nombre de la tarea (hilo).
     - 4096: Tamaño de la pila (en bytes) que se asignará a esta tarea.
     - NULL: Parámetro de entrada para la tarea (no se utiliza en este caso).
     - 1: Prioridad de la tarea (cuanto mayor sea el número, mayor será la prioridad).
     - NULL: Un manejador de la tarea, que no se necesita en este caso.

   El hilo sensorTask se ejecutará en paralelo con el hilo principal (loop()) y actualizará el estado de los sensores y actuará en consecuencia.

2. **Función sensorTask()**:
   Este hilo se ejecuta continuamente y se encarga de:
   - Leer los valores de los sensores (temperatura, gas y llama).
   - Evaluar las condiciones de alerta basadas en los valores de los sensores.
   - Actualizar el LCD, el RGB LED y el buzzer en función del estado del sistema.
   - Almacenar los registros de los datos y enviarlos a la interfaz web.

   El hilo usa la función vTaskDelay(pdMS_TO_TICKS(1000)); para pausarse durante 1 segundo entre cada ciclo de ejecución, lo que permite una ejecución repetitiva cada segundo.

3. **Hilo Principal (loop()):
   El hilo principal (loop()) se encarga de manejar el servidor web. El código en loop() no se bloquea por completo, ya que el servidor web funciona de forma asíncrona. A través de este servidor web, se pueden recibir solicitudes para encender o apagar el LCD, el buzzer y el RGB LED. Además, se sirven los datos actuales y los últimos registros de los sensores a la interfaz web.

   El hilo principal se ejecuta en paralelo con la tarea sensorTask. Aunque el hilo principal está ocupado manejando las solicitudes del cliente web, el hilo sensorTask sigue ejecutándose cada segundo, manteniendo el sistema actualizado en segundo plano.

4. *Sincronización de Tareas*:
   FreeRTOS maneja la ejecución de las tareas, permitiendo que tanto el hilo loop() (servidor web) como el hilo sensorTask() (actualización de sensores y dispositivos) se ejecuten en paralelo sin interferir entre sí.

### Resumen de los Hilos en el Código:

- **Hilo principal (loop()):
  - Maneja el servidor web.
  - Recibe solicitudes del cliente para encender o apagar dispositivos (LCD, buzzer, RGB).
  - Sirve los datos actuales y los registros a la interfaz web.

- **Hilo sensorTask()**:
  - Lee los valores de los sensores.
  - Evalúa las condiciones de alerta (temperatura, gas, llama).
  - Actualiza el LCD, el RGB LED y el buzzer según las alertas.
  - Almacena los registros de los datos de los sensores.

Ambos hilos trabajan de manera independiente y se ejecutan de forma concurrente, gracias a FreeRTOS, lo que permite que el servidor web siga funcionando mientras que los sensores y los dispositivos de salida (LCD, RGB, buzzer) se actualicen en tiempo real.

### ¿Cómo gestionan los hilos la ejecución?

- **La tarea sensorTask** tiene una prioridad más baja (1) y se ejecuta continuamente con un intervalo de 1 segundo (gracias a vTaskDelay).
- **El hilo principal (loop)** se encarga de gestionar la interacción con el usuario a través de la web. A pesar de que loop() no usa vTaskDelay como tal, el servidor web maneja las solicitudes sin bloquear la ejecución del sistema.

De esta forma, el ESP32 es capaz de realizar múltiples tareas concurrentemente sin que una interfiera en la ejecución de la otra, mejorando el rendimiento y la interactividad del sistema.

### ¿Por qué usar hilos en este código?

El uso de hilos permite que el sistema esté constantemente monitoreando los sensores y actualizando el estado sin bloquear la interacción con el usuario a través de la web. Además, permite manejar varias tareas al mismo tiempo, como la actualización de sensores y la gestión de la interfaz web, sin interferencias.


# Actas de reunión

![image](https://github.com/user-attachments/assets/11fee638-5f19-4419-a2e2-3787d701d1b0)
![image](https://github.com/user-attachments/assets/aa56767d-4134-4a2c-9577-111a4725ffd1)
![image](https://github.com/user-attachments/assets/64221c80-1508-46cf-b84e-77b79c00b56f)
