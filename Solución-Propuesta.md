# Solución Propuesta:

Nuestra solución consiste en el desarrollo de un sistema IoT basado en un microcontrolador que monitorea en tiempo real las condiciones ambientales de los cerros orientales de Bogotá para detectar incendios de manera temprana. Utilizamos sensores de temperatura, gas, humedad y detección de llama para recolectar datos y procesarlos en un algoritmo de decisión. Si se detecta un aumento significativo de temperatura, presencia de humo o gases peligrosos, el sistema activa alarmas visuales y sonoras en el lugar del incidente, notificando a las autoridades locales sin depender de redes de comunicación externas. Además, se implementa un “tablero de control” accesible desde dispositivos conectados a la WLAN local proporcionada por la alcaldía, permitiendo a las autoridades monitorear el sistema en tiempo real y recibir alertas de manera remota. Este enfoque integrado facilita una respuesta rápida y eficiente para minimizar los daños ambientales y proteger a las comunidades cercanas.

# Restricciones de diseño identificadas:

Se optó por el uso exclusivo del microcontrolador PIC16F877A para la implementación del sistema, evitando el uso de otros microcontroladores y manteniendo la comunicación in situ, sin depender de internet o redes externas para el funcionamiento básico. Las notificaciones de alarmas o alertas se realizan mediante un buzzer y una pantalla LCD, garantizando una respuesta inmediata en el lugar del incidente.

Desde el punto de vista económico, se utilizaron únicamente los elementos proporcionados en clase, incluyendo cables, sensores (temperatura, gas, flama y humedad), actuadores (buzzer y LCD), así como la tecnología WLAN proporcionada por la alcaldía para la conexión al tablero de control. De esta manera, se evita la compra de nuevos componentes adicionales, manteniendo el proyecto dentro de un presupuesto limitado.

Durante el desarrollo del sistema, se presentaron dificultades relacionadas con el entorno de pruebas en el laboratorio y el tiempo disponible para completar el proyecto tanto dentro como fuera del aula. Además, se identificaron restricciones asociadas a la programación del microcontrolador y la configuración de la interfaz web para asegurar su funcionamiento adecuado en la red WLAN local.

# Diagrama de bloques y arquitectura
![image](https://github.com/user-attachments/assets/206cf41d-fa5b-4824-820f-75fe74178c20)

![image](https://github.com/user-attachments/assets/15910348-0101-47fa-88f7-471508874993)

# Desarrollo de Teorico Modular
## Criterios de diseño establecido

1. Modularidad y Organización del Sistema:
> * Percepción (sensores que captan variables de entorno)
> * Computación (procesamiento de datos en el ESP32)
> * Comunicación (Wifi y servidor web)
> * Actuación (respuesta del sistema a las condiciones detectadas)

2. Selección de sensores y actuadores apropiados
> *  DS18B20: Para temperatura, porque es preciso y usa comunicación digital.
> *  MQ-2: Para detección de gases, considerando su sensibilidad a gases inflamables.
> *  KY-026: Para detección de flama, dado que responde bien a luz infrarroja de alta intensidad.

3.  Uso Eficiente de Pines y Comunicación
> * Se asignaron pines adecuados a cada componente considerando la arquitectura del ESP32.
> * Se usa I2C para la pantalla LCD, minimizando el uso de pines digitales.
> * Se usaron pines analógicos para sensores que requieren medición de voltaje variable.

4. Interfaz de Usuario y Comunicación
> * Se usa una pantalla LCD para mostrar datos en tiempo real.
> * Se integra WiFi para transmisión de datos (según lo que se observa en el código).
> * Se activan actuadores (buzzer, LED RGB) para alertas visuales y sonoras.

5. Respuesta Rápida y Seguridad del Sistema
> * Los sensores deben leer valores en tiempo real para respuestas inmediatas
> * Se establecen umbrales de alerta para activar actuadores en situaciones peligrosas.
> * Se minimiza el consumo de energía cuando no es necesario activar componentes.

## Diagramas UML

![image](https://github.com/user-attachments/assets/d6430842-26b1-4292-89b2-ca1125548ce6)

## Estandares de diseño de ingenieria aplicada

* Estándares de Sensores y Electrónica:
> * IEEE 1451: Interfaces de sensores inteligentes para interoperabilidad y precisión.
> * IEC 61131-2: Estándar para dispositivos de automatización industrial, aplicable a sensores y actuadores.

* Estándares de Comunicación y Datos:
> * I2C: Protocolo de comunicación entre sensores y el microcontrolador.  [3, 8]
> * UART (RS-232/RS-485): Si se utiliza comunicación en serie para depuración o intercambio de datos con otros dispositivos.
> * SPI (Serial Peripheral Interface): Aplicado si se requiere comunicación de alta velocidad con ciertos módulos.

* Estándares de Seguridad y Fiabilidad:
> * ISO 13849: Seguridad funcional en sistemas de control, aplicable a la gestión de alarmas y actuadores.
> * IEC 60204-1: Seguridad eléctrica en máquinas, asegurando conexiones seguras en los dispositivos.

* Estándares de Diseño de Hardware y Software:
> * IEEE 12207: Procesos de ciclo de vida del software, asegurando buenas prácticas en el desarrollo del código.
> * ISO/IEC 9126: Calidad del software, evaluando mantenibilidad, funcionalidad y eficiencia.

