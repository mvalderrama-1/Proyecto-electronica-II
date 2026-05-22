## Matriz de comparación de microcontroladores
| Microcontrolador | Frecuencia (MHz) | SRAM (KB) | Flash (MB) | Cantidad GPIO | Restricción Pines | Salida Analógica | Bluetooth | Wi-Fi |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ESP32-S3** | 240 | 512 | 16 | 45 | 0 | 0 | BLE | Sí |
| **ESP32-WROOM** | 240 | 520 | 4 | 34 | 4 | 2 | BLE & Classic | Sí |
| **Arduino Nano** | 16 | 2 | 0.032 | 22 | 0 | 0 | No | No |
| **Arduino Uno** | 16 | 2 | 0.032 | 20 | 0 | 0 | No | No |
| **Teensy 4.0** | 600 | 1024 | 2 | 40 | 0 | 0 | No | No |
| **Raspberry Pi 4B** | 1500 | 4194304 | MicroSD | 28 | 0 | 0 | BLE & Classic | Sí |

## Matriz de Selección

| Dispositivo | Bluetooth Clásico (x3) | Wi-Fi Integrado (x3) | Almacenamiento (x2) | Costo Accesible (x3) | Puntaje Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **ESP32-S3** | 1 (3) | 5 (15) | 5 (10) | 4 (12) | 40 |
| **ESP32-WROOM** | 5 (15) | 5 (15) | 4 (8) | 5 (15) | **53** |
| **Arduino Nano** | 1 (3) | 1 (3) | 1 (2) | 5 (15) | 23 |
| **Arduino Uno** | 1 (3) | 1 (3) | 1 (2) | 5 (15) | 23 |
| **Teensy 4.0** | 1 (3) | 1 (3) | 3 (6) | 3 (9) | 21 |
| **Raspberry Pi 4B** | 5 (15) | 5 (15) | 5 (10) | 1 (3) | 43 |

##
Para el desarrollo de este proyecto, se llevó a cabo un análisis comparativo de diferentes microcontroladores, estableciendo como requisitos fundamentales: la conectividad inalámbrica dual (Wi-Fi y Bluetooth Classic), una capacidad de almacenamiento adecuada para el firmware y un costo accesible.


Tras evaluar las opciones, se seleccionó el ESP32-WROOM. La razón principal radica en nuestra necesidad estricta de contar con Bluetooth Clásico, una característica que descarta la ESP32-S3, que solo cuenta con BLE. Adicionalmente, el ESP32-WROOM ofrece integración nativa de Wi-Fi, 520 KB de SRAM y 4 MB de memoria Flash, lo cual proporciona un espacio de almacenamiento más que suficiente para manejar la lógica de red y las librerías requeridas sin problemas.

Si bien dispositivos como la Raspberry Pi 4B cumplen con todos los requisitos de memoria y conectividad inalámbrica, su naturaleza de computadora de placa reducida (SBC) la hace estar sobrecualificada para este propósito. Esto se traduce en un costo económico significativamente mayor y un consumo energético que no se justifica para las necesidades del sistema.