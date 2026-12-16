# Conexión MQTT
Las comunicaciones de los dispositivos se realizarán mediante el protocolo MQTT. En este documento se recogen las configuraciones relevantes del sistema.

## Broker
Se dispone de 2 brokers de MQTT para tener respaldo y aprovechar la proximidad en la red. El más próximo, está instalado en un servidor local (raspberry) que se encuentra en la misma red que los nodos, evitando tener que enrutar los mensajes. El segundo está desplegado en la nube con equipo servidor de características superiores al local.
Los nodos intentan siempre comunicarse a través del broker local primero y si, tras 5 intentos, no logran la conexión, se conectan con el cloudlet. No es preciso establecer diferentes prioridades para distintas tareas, ya que es posible, siendo un vehículo en moviento o en zonas sin cobertura, que siempre sea más favorable o imprescindible, conectarse con el que se encuentra en la misma red que los nodos. Además, tanto las actuaciones sobre los nodos como las lecturas de datos de los mismos, se procesarán en la mayor parte de los casos en el servidor local, no necesitando acceder a la información o modificando estados de los nodos desde una ubicación remota.
Datos de conexión con el broker:
* Dirección del broker: _10.0.0.25_(red local ip de servidor); _192.168.1.139_(cloudlet)
* Puerto: 1883

## Topics
### Todos los nodos: 
   * subscriciones:
     * _furgoniot/[nodoID]/set/testled_
       Comandos admitidos:
       * _on_: enciende el LED
       * _off_: apaga el LED
### Nodo ventilación:
  * subscriciones:
    * _furgoniot/ventilacion/set/ventilador_
      Comandos admitidos:
       * _on_: enciende el ventilador
       * _off_: apaga el ventilador
  * publicaciones:
    * _furgoniot/ventilacion/temp/int/_
      valor publicado:
        * numero con 2 decimales: temperatura medida en ºC
    * _furgoniot/ventilacion/temp/ext/_
      valor publicado:
        * numero con 2 decimales: temperatura medida en ºC
    * _furgoniot/ventilacion/humd/int/_
      valor publicado:
        * numero entero: humedad relativa medida en %
    * _furgoniot/ventilacion/humd/ext/_
      valor publicado:
        * numero entero: humedad relativa medida en %
    * _furgoniot/ventilacion/CO2/_
      valor publicado:
        * numero entero: cantidad de CO2 medida en ppm
### Nodo iluminación:
  * subscriciones:
    * _furgoniot/iluminacion/set/persiana_
      Comandos admitidos:
       * _abrir_: abre persiana hasta final de carrera o señal de stop
       * _cerrar_: cierra persiana hasta final de carrera o señal de stop
       * _stop_: si se está abriendo o cerrando la persian, para antes del fin de carrera
  * publicaciones:
    * _furgoniot/iluminacion/lux/_
      valor publicado:
        * numero entero: iluminaciń medida en lux
    * _furgoniot/iluminacion/pos_
      valor publicado:
        * string: coordenadas x e y da posición gps (formato -> 43.380486, -8.489106)
### Nodo inclinación:
  * subscriciones:
    * _furgoniot/inclinacion/set/info_
      Comandos admitidos:
       * mensaje de texto para publicar en pantalla led
  * publicaciones:
    * _furgoniot/inclinacion/tiltx/_
      valor publicado:
        * numero entero: inclinación en grados positiva o negativa con respecto al eje partes trasera y delantera
    * _furgoniot/inclinacion/tilty/_
      valor publicado:
        * numero entero: inclinación en grados positiva o negativa con respecto al eje partes derecha e izquierda
