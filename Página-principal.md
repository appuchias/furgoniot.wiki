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
<img width="1240" height="1000" alt="arquitectura_cloud del proyecto" src="https://github.com/user-attachments/assets/f42b9f32-a541-4f2e-bc4a-fb84f08b6c6a" />