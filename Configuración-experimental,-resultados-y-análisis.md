# Configuración experimental

## 1. Componentes y Materiales Utilizados
* **HARDWARE**

> * **Sensores**:
> > * MQ-2 (gas).
> > * KY-026 (flama).
> > * DS18B20 (temperatura).

> * **Actuadores**:
> > * LED RGB (indicadores de alerta).
> > * Buzzer (alarma).
> > * Pantalla LCD 16x2 (visualización de datos).# Resultados

* **SOFTWARE**
> > * Arduino IDE para la programación.
> > * PlantUML para documentación.
> > * Servidor web para la visualización de datos.

## 2. Procedimiento Experimental
* **Conexión del Hardware**
> * Cableado de sensores a los pines correspondientes del Arduino.
> * Conexión de actuadores al microcontrolador.
> * Verificación de la alimentación y conexión a tierra.

![Imagen de WhatsApp 2025-03-24 a las 19 23 53_c1563aff](https://github.com/user-attachments/assets/2ca7e2be-79fe-4019-bc54-6156e0afa5fa)


* **Programación y Carga del Código**
> * Implementación de hilos de ejecución para lectura de sensores y activación de actuadores.
> * Configuración de umbrales de activación según valores predefinidos.
> * Uso de interrupciones para optimizar respuesta del sistema.

* **Pruebas y Validación**
> * **Lectura de Sensore**s: Exponer los sensores a diferentes condiciones y comprobar los valores obtenidos.
> * **Activación de Actuadores**: Evaluar el encendido de los LEDs y el buzzer según los umbrales establecidos.
> * **Comunicación entre Módulos**: Verificar que los datos sean enviados correctamente al LCD y que los hilos no interfieran entre sí.}
> * **Medición de Tiempos de Respuesta**: Determinar la latencia entre la lectura del sensor y la activación del actuador.

* **Variables de Control y Medición**
> * **Variables medidas**:
> > * Concentración de gas (ppm).
> > * Temperatura (°C).
> > * Presencia de flama (0 o 1).
> * **Acciones Esperadas**:
> > * LED RGB cambia de color según nivel de riesgo.
> > * Buzzer activa alarma si se superan umbrales.
> > * LCD muestra datos en tiempo real.

# Análisis
* **Comparación de Valores Esperados vs. Medidos**:
> * Se registraron valores de temperatura, concentración de gas y detección de llama en diferentes condiciones ambientales.
> * Se compararon los datos obtenidos con valores de referencia para determinar la precisión de los sensores.
> * Se analizaron posibles desviaciones en las mediciones y se aplicaron calibraciones necesarias.

* **Ajuste de Umbrales de Seguridad**:
> * Se probaron diferentes umbrales para la activación del buzzer y LEDs
> * Se ajustaron valores límite para reducir falsas alarmas y mejorar la detección efectiva de incendios.
> * Se implementó una lógica de histéresis para evitar activaciones erráticas.

* **Optimización del Código y Rendimiento**:
> * Se reorganizó la ejecución de los hilos para minimizar el impacto en el rendimiento del ESP32.
> * Se mejoró la gestión de interrupciones para evitar bloqueos en la lectura de sensores.
> * Se optimizó la actualización del servidor web embebido para mejorar la velocidad de respuesta.

* **Evaluación del Consumo Energético**:
> * Se midió el consumo eléctrico del sistema en diferentes estados de operación.
> * Se implementaron estrategias para reducir el consumo en espera, como apagar LEDs cuando no haya alertas activas.
> * Se evaluó la posibilidad de operar con una fuente de energía alternativa, como baterías recargables.