# Conexión MQTT
As comunicacións dos dispositivos serán feitas mediante o protocolo MQTT. Neste documento recóllense as configuracións relevantes do sistema
## Broker
Datos de conexión co broker:
* Enderezo do broker: _test.mosquitto.org_
* Porto: 1883
* Credenciais: #TODO
## Topics
* Control led ESP32 de probas: _devices/furgoniot/testled_
  * Comandos admitidos:
    * _on_: acende o led
    * _off_: apaga o led
* Sensores ESP32 de probas: _devices/furgoniot/testout_
  * información incluída:
    * _ValorProba: {n}_ sendo n un número enteiro
