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