## Componentes a Seleccionar

## Seleccion de IMU
| Sensor IMU | Fusión de Sensores | Calibración Automática Integrada | Interfaz de Comunicación | Voltaje de Operación | Precisión/Tolerancia | Costo Relativo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **BNO085 / BNO086** | Sí | Sí | I2C / SPI / UART | 3.3V | Excelente | Muy Alto |
| **BNO055** | Sí | Sí | I2C / UART | 3.3V | Buena | Alto |
| **ICM-20948** | Sí | No | I2C / SPI | 3.3V (Nativo 1.8V) | Muy Buena | Medio-Alto |
| **MPU-9250** | No | No | I2C / SPI | 3.3V | Aceptable | Medio |
| **LSM9DS1** | No | No | I2C / SPI | 3.3V | Aceptable | Medio |
| **BMX160** | No | No | I2C / SPI | 3.3V | Buena | Medio |

Para el sistema de estabilización del aerodeslizador, nuestras prioridades principales eran contar con una IMU que ofreciera fusión de sensores por hardware para no sobrecargar al microcontrolador, que funcionara nativamente con los 3.3V que entrega el ESP32 para una conexión directa, y que mantuviera un costo económico. Basándonos en estas preferencias, seleccionamos el **ICM-20948**, ya que es la opción que logra el mejor equilibrio: integra un procesador dedicado (DMP) para realizar los cálculos matemáticos complejos, se comunica a la perfección sin requerir conversores de voltaje que ocupen espacio extra, y ofrece una excelente tolerancia a las vibraciones del motor por una fracción del precio de otras alternativas de gama alta como la familia BNO.

## Selecención sensor de proximidad
| Sensor de Proximidad | Tecnología | Rango de Medición | Precisión Estimada | Tolerancia al Ruido y Viento | Voltaje de Operación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VL53L0X** | Láser ToF (Time-of-Flight) | 3 cm a 200 cm | ± 1 mm | **Alta** | 2.6V a 3.5V |
| **US-100** | Ultrasónico | 2 cm a 450 cm | ± 3 mm | **Baja** | 3.3V y 5V |
| **Sharp GP2Y0A41SK** | Infrarrojo Analógico (Triangulación) | 4 cm a 30 cm | ± 1 cm | **Media** | 4.5V a 5.5V|
| **HC-SR04** | Ultrasónico| 2 cm a 400 cm | ± 3 mm | **Baja**| 5V|


Basándonos en estas características técnicas, nuestra preferencia es el VL53L0X.
Elegimos este sensor porque su tecnología láser garantiza una medición milimétrica que es completamente inmune al ruido ensordecedor y a las caóticas corrientes de aire que el motor de sustentación genera bajo el chasis. Los sensores ultrasónicos fallarían constantemente en ese entorno al intentar leer el eco del sonido a través de aire en movimiento. Además, el VL53L0X opera de forma nativa en el rango de los 3.3V, permitiendo una conexión limpia y directa a los pines de nuestro ESP32-WROOM sin necesidad de añadir resistencias o conversores de voltaje, como sí lo exigirían el sensor Sharp o el HC-SR04.

## Selección del GPS
| Módulo GPS | Redes Satelitales Soportadas | Tasa de Actualización Máx. | Tiempo de Bloqueo (Arranque en frío) | Interfaz de Comunicación | Costo Relativo |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **NEO-6M** | Solo GPS | 5 Hz | ~27 segundos | UART | Muy Bajo |
| **L76K** | GPS, GLONASS, Galileo, BeiDou | 10 Hz | ~15 segundos | UART | Bajo |
| **NEO-M8N** | GPS, GLONASS, Galileo, BeiDou | 10 Hz | ~26 segundos | UART / I2C | Medio |
| **PA1010D** | GPS, GLONASS, Galileo, BeiDou | 10 Hz | ~15 segundos | I2C / UART | Medio-Alto |
| **NEO-M9N** | 4 redes simultáneas (Máxima precisión) | 25 Hz | ~24 segundos | UART / I2C / SPI | Alto |

Basándonos en estas características técnicas, nuestra preferencia es el NEO-M8N.
Elegimos este módulo porque su soporte para múltiples redes satelitales y su actualización de 10 Hz garantizan un rastreo fluido que captura sin problemas la inercia y los rápidos derrapes del aerodeslizador. Opciones más básicas como el NEO-6M fallarían constantemente en mantener una lectura precisa en este entorno dinámico al limitarse a una sola red y a unos insuficientes 5 Hz, mientras que alternativas superiores como el NEO-M9N representarían un gasto excesivo e innecesario para el proyecto. Además, el NEO-M8N opera de forma nativa en el rango de los 3.3V, permitiendo una conexión limpia y directa a los pines de nuestro ESP32 sin necesidad de añadir conversores de nivel lógico.