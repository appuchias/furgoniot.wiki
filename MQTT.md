# Conexión MQTT
Las comunicaciones de los dispositivos se realizarán mediante el protocolo MQTT. En este documento se recogen las configuraciones relevantes del sistema.

## Broker
Datos de conexión con el broker:
* Dirección del broker: _test.mosquitto.org_
* Puerto: 1883

## Topics
* Control LED ESP32 de pruebas: _devices/furgoniot/testled_
  * Comandos admitidos:
    * _on_: enciende el LED
    * _off_: apaga el LED
* Sensores ESP32 de pruebas: _devices/furgoniot/testout_
  * Información incluida (Separada por ";"):
    * _Temperatura:{n}_ Valor de temperatura leído del DHT11
    * _Humidade:{n}_ Valor de humedad leído del DHT11
* Sensores mydevices de pruebas: _devices/furgoniot/testout_
  * Información incluida:
    * Se simulan todo tipo de sensores con características similares a las del producto final y desde mydevices.com envían diferentes tipos de información en función del tipo de dispositivo. En la implementación final se seguirá un esquema parecido

