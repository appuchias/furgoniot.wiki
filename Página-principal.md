# Grupo II UDC

# FurgonIoT

El grupo consta de los siguientes miembros y sus respectivos roles:

  - **CEO**: Adrián Concheiro Garea. Coordinación de proyecto y documentación.
 - **Jefe de programación**: Pablo Fernández Fernández. Coordinador de área software.
 - **Jefe de diseño hardware**: Diego Losada Gómez. Coordinador de areá hardware.


El proyecto consiste en un sistema IoT para automatizar el mantenimiento de una furgoneta habitable o caravana. Permite ventilar el espacio para regular la temperatura y humedad interior y la concentración de CO2 en el aire. Además, contempla la regulación de persianas o cortinas para limitar la luz exterior y de un módulo para asistir con la inclinación, consistente en un acelerómetro y una pantalla indicadora, de modo que el vehículo se aparque nivelado.


## Sensores y actuadores requeridos

#### Ventilación de la caravana

 - 2 sensores de temperatura y humedad (interior y exterior)
 - Sensor de CO2 (usaremos el SCD30 del que ya disponemos)
 - Servo para regular la apertura.

#### Regulación de la iluminación

 - Sensor de iluminación (usaremos el que ya tenemos)
 - RTC
 - Módulo GPS
 - Actuadore de persianas
 - 2 finales de carrera

#### Medición de la inclinación

 - Acelerómetro
 - Pantalla LCD

## Diagrama de arquitectura cloud
<img width="1240" height="1000" alt="arquitectura_cloud (2)" src="https://github.com/user-attachments/assets/f42b9f32-a541-4f2e-bc4a-fb84f08b6c6a" />

## Implementación de simulación
Para poder implementar una simulación previa a la implementación del prototipo, se crean flujos de datos, tal y como se indican en el diagrama anterior, de sensores simulados a través de mydevices.com y un broker MQTT de prueba disponible en test.mosquitto.org.
### Dispositivos simulados
Se simulan los mismos dispositivos que se necesitarán en el prototipo final
<img width="1890" height="931" alt="Captura de pantalla do 2026-11-23 19-23-57" src="https://github.com/user-attachments/assets/3ebc910d-75b7-4a31-8f87-575fff3b2281" />
Además de crear los dispositivos se crea un conector mqtt con un topic (devices/furgoniot/testout) de prueba en el servidor abierto de mosquitto 
<img width="1890" height="931" alt="Captura de pantalla do 2026-11-23 19-39-32" src="https://github.com/user-attachments/assets/5462faec-aa7f-4ecf-a13f-f4eb07804204" />
Una vez que los dispositivos simulados están emitiendo datos através del broker MQTT, se crea un flujo en NodeRed para recibir lo publicado en el mis
<img width="1890" height="931" alt="Captura de pantalla do 2026-11-23 19-26-21" src="https://github.com/user-attachments/assets/c955024b-604b-4465-a6af-8cc97a27ccc7" />
mo topic y se conecta con un debuger para comprobar la información recibida
