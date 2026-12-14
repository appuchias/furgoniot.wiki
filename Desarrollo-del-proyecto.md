# Simulación inicial
Para poder implementar una simulación previa a la implementación del prototipo, se crean flujos de datos, tal y como se indican en el diagrama anterior, de sensores simulados a través de mydevices.com y un broker MQTT de prueba disponible en test.mosquitto.org.

Las configuraciones MQTT de la fase de prueba, están en la [página](https://github.com/appuchias/furgoniot/wiki/MQTT) donde se registran el resto de topics y mensages admitidas
### Dispositivos simulados
Se simulan los mismos dispositivos que se necesitarán en el prototipo final
<img width="1890" alt="lista de dispositivos creados en mydevices.com" src="https://github.com/user-attachments/assets/3ebc910d-75b7-4a31-8f87-575fff3b2281" />
Además de crear los dispositivos se crea un conector mqtt con un topic (devices/furgoniot/testout) de prueba en el servidor abierto de mosquitto 
<img width="1890" alt="creación de conector mqtt en mydevices.com" src="https://github.com/user-attachments/assets/5462faec-aa7f-4ecf-a13f-f4eb07804204" />
Una vez que los dispositivos simulados están emitiendo datos através del broker MQTT, se crea un flujo en NodeRed para recibir lo publicado en el mismo topic y se conecta con un debug para comprobar la información recibida

<img width="1890" alt="nodo de mqttin en nodered" src="https://github.com/user-attachments/assets/c955024b-604b-4465-a6af-8cc97a27ccc7" />

Además se realiza el mismo proceso de conexión con un debug de datos enviados por openweather usando una api creada para ese fin.
<img width="1890"  alt="nodo de openweater en nodered" src="https://github.com/user-attachments/assets/81bfaf43-d4c1-4c0b-b0f4-abd55d6dc294" />

Por último se crea un panel de prueba con un nodo de dashboard 2.0 de node red
<img width="957" alt="panel de nodered con boton slider e gráfica de proba" src="https://github.com/user-attachments/assets/f8edcc6e-b489-4dd2-a633-d3445f54334d" />

## Simulación de conexión con nodo real de prueba
Para las pruebas se empleó el siguiente nodo con una conexión de un sensor de temperatura y humedad DHT11 a un ESP32 dfrobot_firebeetle2_esp32s3. El nodo ESP envía mediante los topics definidos en la página [MQTT](https://github.com/appuchias/furgoniot/wiki/MQTT) la información de humedad y temperatura leída. A si mismo, se prueba el led incorporado en la placa como actuador controlado remotamente mediante un panel en node que envía la señal de encendido y apagado al ESP

<img width="450" alt="foto del sensor DHT11" src="https://github.com/user-attachments/assets/3a15b8e8-99fa-45cf-9255-39501de44178" />

Una vez conectado el nodo con Node-RED, se puede observar el LED verde de la placa encendido desde el dashboard y las mediciones enviadas por MQTT:

<img width="459" alt="led del nodo respondiendo a señales y topics recibidos en debug de node" src="https://github.com/user-attachments/assets/5d387320-0ec6-4788-8464-7a72299f7b3f" />

# Paso de nube de prueba a equipo local de prueba
Una vez que se comprueba que el sistema funciona de manera coordinada, se pasa de los dispositivos virtuales a prototipos de los nodos finales. Paralelamente al desarrollo del código que controla la lógica de los [nodos](https://github.com/appuchias/furgoniot/wiki/Modelado-de-nodos), se realiza una nueva simulación de la infraestructura pero en equipos locales. Para eso, es necesario montar un servidor de node-red y un broker MQTT en uno de los equipos de desarrollo. 
Se despliega, mediante contenedores docker, los servicios necesarios. Se muestra, a continuación, el archivo de configuración que permite levantar el sistema:
~~~services:
    node-red:
        image: nodered/node-red:latest-minimal
        # container_name: mynodered
        # stdin_open: true
        # tty: true
        ports:
            - 1880:1880
        volumes:
            - ./nodered_data:/data
    eclipse-mosquitto:
        image: eclipse-mosquitto
        # stdin_open: true
        # tty: true
        ports:
            - 1883:1883
        volumes:
            - ./mosquitto_config:/mosquitto/config
~~~
Una vez levantado el sistema, se exporta la configuración de los flujos creados en node y se modifican las configuraciones para que la conexión de los equipos al broker se hagan mediante la ip local.
A continuación se pueden ver capturas de node-red ejecutada en red local y el funcionamento del broker local:
<img width="1890" alt="node-red ejecutándose en red local" src="https://github.com/user-attachments/assets/27a17ec2-f13b-4bb1-bacb-79a9c318dd84" />


<img width="592" alt="captura de recepción de mensajes MQTT" src="https://github.com/user-attachments/assets/80a39a7f-eb5a-4e80-aeae-e9424d60cdc7" />

## Dashboard de control de actuadores

Una vez tenemos desplegados Node-RED y el broker MQTT en local, se realiza una prueba para comprobar que es posible controlar los actuadores desde el dashboard. Para ello, se utiliza como ejemplo el relé encargado de encender y apagar el ventilador del nodo de ventilación y se crea el siguiente flujo en Node-RED que permite enviar los mensajes on y off a través del topic MQTT furgoniot/ventilacion/set/ventilador.

<p align="center">
  <img width="850" alt="Flujo de Node-RED" src="https://github.com/user-attachments/assets/69742748-a407-4cf7-bb98-e1500d3063b6" />
</p>

Para esta prueba, se sustituye el ventilador por una bombilla, de manera que se pueda comprobar visualmente la activación y desactivación del relé.

<p align="center">
  <img width="300" alt="Montaje del nodo" src="https://github.com/user-attachments/assets/73ac8e1d-f91e-4022-b203-ec8f56c6fbc5" />
</p>

A continuación, se muestra el funcionamiento del sistema, encendiendo y apagando la bombilla mediante el interruptor del dashboard.

<p align="center">
  <img width="280" alt="Prueba de funcionamiento" src="https://github.com/user-attachments/assets/e55d3562-b6a6-42be-9913-4a780c0fa3a8" />
  <img width="280" alt="Prueba de funcionamiento" src="https://github.com/user-attachments/assets/dad6f2cc-6a29-4496-b253-b43a27aa19de" />
</p>

<p align="center">
  <img width="400" alt="Dashboard de control" src="https://github.com/user-attachments/assets/70f19bab-769c-4d78-b9fe-80020bb04097" />
</p>

# Paso a nube local
Con el mismo sistema que en el paso anterio, se procede ahora a pasar el sistema de nube, desde el equipo de desarrollo, a un equipo dedicado, en este caso una raspberry pi 5.

## Software

### Sistema operativo
En el equipo dedicado, se instala el sistema operativo propio del fabricante,  Raspberry Pi OS, que está basado en una versión ARM64 de Debian. Este sistma operativo ofrece en su primera ejecución un menú de configuración que deja configurada la red y el equipo con todo lo necesario para instalar el software necesario.

### Mosquitto
Este software está disponible en el repositorio oficial y se puede instalar, junto con un cliente de prueba, mediante apt:

~~~
sudo apt install -y mosquitto
~~~
<!--  mosquitto-clients 
Para configura el broker es necesario establecer una usuaria y contraseña, así como la apertura de un puerto de escucha:

~~~
# Crear usuaria y contraseña
sudo mosquitto_passwd -c /etc/mosquitto/passwd mi_usuario

# Permisos correctos (el broker corre como usuario mosquitto)
sudo chown mosquitto:mosquitto /etc/mosquitto/passwd
sudo chmod 0600 /etc/mosquitto/passwd
~~~

-->

Y en el archivo de configuración _/etc/mosquitto/conf.d/network.conf_ se pone

~~~
listener 1883
allow_anonymous true
~~~
Posteriormente se configurará autenticación mediante usuario y contraseña, pero para las pruebas actuales omitimos esa configuración.

<!-- password_file /etc/mosquitto/passwd 

Ese mismo usuario y contraseña, serán los que se definan en node red y en el código de los nodos que se comuniquen con el broker mediante MQTT -->

### Node Red
La instalación de este servicio se hace mediante un script que está disponible en el enlace _https://github.com/node-red/linux-installers/releases/latest/download/install-update-nodered-deb_

Este script, va realizando preguntas y ya se encarga de descargar construír e instalar todo lo necesario para arrancar el servicio
~~~
sudo systemctl enable nodered.service
~~~

Se puede acceder al servicio desde cualquier equipo de la red en la dirección _http://furgoniot-rpi:1880_
<img width="1392" alt="Screenshot_2026-12-12_12-43-27" src="https://github.com/user-attachments/assets/55794ed8-20b7-40e1-9203-19b382ed8360" />


Para integrar el servicio de Node Red con Mosquitto, se puede hacer en el panel o mediante los comandos
~~~
cd ~/.node-red
node-red-dashboard
npm install node-red-contrib-mqtt
~~~

Finalmente, comprobamos que ambos servicios estén activos:
<img width="1149" alt="Screenshot_2026-12-12_12-42-27" src="https://github.com/user-attachments/assets/af1250a9-7f89-4ecb-8afd-d5e1c8b2a7c3" />
