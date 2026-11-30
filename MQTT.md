# Conexión MQTT
Las comunicaciones de los dispositivos se realizarán mediante el protocolo MQTT. En este documento se recogen las configuraciones relevantes del sistema.

## Broker
Datos de conexión con el broker:
* Dirección del broker: _10.20.29.74_(rede local ip de servidor)
* Puerto: 1883

## Topics
* Control LED ESP32 de pruebas: 
   *subscricións:
    *_furgoniot/[nodoID]/set/testled_
      Comandos admitidos:
      * _on_: enciende el LED
      * _off_: apaga el LED
* Nodo ventilación:

