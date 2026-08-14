# Contexto

Juanita Smith y sus familiares quieren navegar por el sitio web de netflix.com desde su casa, utilizando sus dispositivos, tales como computadoras personales y teléfonos celulares, a través de una red y comunicación de datos.

# Solución Propuesta

## Desarrollo de la Solución

Para que Juanita y su familia puedan navegar por netflix.com, requieren en primer lugar conectarse a Internet mediante una red de área local que les permita acceder al servicio de manera estable. Para reproducir contenido en calidad HD, Netflix recomienda una velocidad de conexión a Internet de 3 Mbps o superior [1].

Esta red debe ser capaz de conectar dispositivos tanto por Wi-Fi como por cableado. Según los modelos OSI y TCP/IP, esta comunicación inicia en la capa física, donde los datos se representan como bits y se transmiten a través de medios guiados o no guiados para llegar del emisor al receptor.

Los medios guiados, constituidos por cableado físico, permiten la transmisión mediante señales eléctricas u ópticas, según el tipo de cable empleado. Para la comunicación Ethernet mediante cableado se utiliza el estándar IEEE 802.3, mientras que para las comunicaciones de redes inalámbricas WLAN se utiliza la familia IEEE 802.11 [2], [3].

En la red doméstica propuesta, el cableado Ethernet permite conectar dispositivos mediante medios físicos, mientras que la comunicación Wi-Fi permite conectar dispositivos inalámbricos, tales como teléfonos celulares y computadoras personales. De esta manera, la LAN de la casa de Juanita puede comunicarse con una red externa para acceder al servidor web que representa el servicio de Netflix dentro de la simulación.

Por su parte, los medios no guiados se comunican usando ondas electromagnéticas, cuya frecuencia depende del tipo de tecnología implementada y de las bandas del espectro radioeléctrico utilizadas. En la solución propuesta se emplea Wi-Fi para la conexión inalámbrica de los dispositivos de la red doméstica, mediante IEEE 802.11 [2].

### Capa de enlace de datos y capa de red en el contexto

En la capa de enlace de datos se realiza la comunicación dentro de cada segmento de red mediante tecnologías como Ethernet o Wi-Fi, además del direccionamiento físico mediante direcciones MAC. En la capa de red se utiliza el protocolo IP para identificar los dispositivos y permitir el encaminamiento de los paquetes entre diferentes redes.

Para que los dispositivos de Juanita puedan comunicarse con el servidor remoto, el Home Router funciona como dispositivo de interconexión entre la red doméstica y la red externa. Además, puede realizar NAT para permitir la comunicación entre los dispositivos de la red local y la red externa.

También se utiliza DHCP para facilitar la configuración automática de los parámetros de red de los dispositivos, como la dirección IP, la máscara de subred, la puerta de enlace predeterminada y, según la configuración, el servidor DNS.

El servicio DNS permite resolver el nombre de dominio netflix.com hacia la dirección IP del servidor web utilizado en la simulación. De esta forma, el dispositivo de Juanita puede utilizar el nombre de dominio para acceder al servidor remoto sin necesidad de conocer directamente su dirección IP.

Finalmente, es importante mencionar brevemente la capa de aplicación, donde Juanita debe autenticarse para poder acceder a los contenidos disponibles para su suscripción. En Cisco Packet Tracer, este comportamiento se representa mediante el acceso al servidor web configurado para simular el servicio de Netflix.

## Topología de Red

La topología de red propuesta corresponde a una red SOHO, de tipo estrella, donde se emplea un Home Router como dispositivo central de la red doméstica. Los dispositivos finales se conectan al Home Router mediante conexiones cableadas o inalámbricas, dependiendo de las capacidades de cada dispositivo.

La red doméstica corresponde a una LAN, mientras que el segmento inalámbrico corresponde a una WLAN. La comunicación entre la red doméstica y el servidor remoto representa una conexión WAN dentro de la simulación.

El Home Router permite la conexión de los dispositivos de la familia mediante Wi-Fi y mediante conexiones Ethernet. Sus características de velocidad, número de puertos y cobertura deben especificarse de acuerdo con el dispositivo utilizado en Cisco Packet Tracer.

Para representar la conexión entre la red doméstica y la infraestructura externa, se emplea un modem y el objeto Cloud-PT. En esta simulación, Cloud-PT representa de manera simplificada la infraestructura de red externa o del proveedor de servicios de Internet.

Para simular el Internet, se utilizó Cloud-PT como elemento de interconexión entre la red doméstica y la red remota. En el extremo remoto se utiliza un Router 2911 para representar la infraestructura de encaminamiento, conectado al servidor que representa el centro de datos de Netflix.

El servidor se configura para proporcionar los servicios necesarios para la simulación, incluyendo DNS y el servicio web utilizado para demostrar la navegación mediante Web Browser.

## Implementación en CPT

### Implementación lógica de la red en CPT

La solución fue implementada en Cisco Packet Tracer mediante la conexión de los dispositivos finales de la familia Smith al Home Router. Posteriormente, el Home Router se conectó al modem y este a Cloud-PT para representar la conexión con la red externa.

En el extremo remoto, Cloud-PT se conecta con el Router 2911, que permite comunicar la red externa con el servidor web utilizado para representar el servicio de Netflix.

### Desafíos encontrados

Uno de los desafíos encontrados durante la implementación fue la conexión con Cloud-PT y la configuración del modem, debido a las características de los dispositivos utilizados por Cisco Packet Tracer para representar la conexión con la red externa.

Otro desafío fue la configuración de las direcciones IP de los dispositivos. Para resolver este problema se revisó el direccionamiento requerido por cada segmento de red y se utilizó Inteligencia Artificial como herramienta de apoyo para identificar posibles configuraciones y verificar conceptos relacionados con el direccionamiento IP. Las configuraciones obtenidas fueron posteriormente verificadas y adaptadas a la topología implementada en Cisco Packet Tracer.

## Evaluar la comunicación

En CPT, al acceder al Desktop de los dispositivos, se accedió al Web Browser y al Command Prompt para verificar la conectividad entre el servidor de netflix

### Web Browser

<img width="576" height="412" alt="image" src="https://github.com/user-attachments/assets/2c3ed90e-108e-45a5-8aa0-88c3a01bc122" />


### Ping

Se utilizó el comando ping para comprobar la conectividad entre los dispositivos de la red con netflix.com
(imagen)

### Modo Simulation

Finalmente, se utilizó el modo Simulation de Cisco Packet Tracer para observar el flujo de los paquetes durante la comunicación. Esta herramienta permitió relacionar el funcionamiento de los protocolos utilizados con las diferentes capas del modelo OSI y TCP/IP.

# Referencias

[1] Netflix, “Velocidades de internet recomendadas por Netflix,” Centro de ayuda de Netflix. [En línea]. Disponible en: https://help.netflix.com/es-es/node/306

[2] IEEE, “IEEE Standard for Information technology—Telecommunications and information exchange between systems Local and metropolitan area networks—Specific requirements Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications,” IEEE Std 802.11-2024, 2024.

[3] IEEE, “IEEE Standard for Ethernet,” IEEE Std 802.3-2022, 2022.

[4] Cisco, “Cisco 2900 Series Integrated Services Routers Data Sheet,” Cisco Systems.

# Declaración de Uso de Inteligencia Artificial

Durante el desarrollo del reto se utilizó Inteligencia Artificial como herramienta de apoyo para la revisión de conceptos relacionados con redes y comunicación de datos, direccionamiento IP, ampliar el marco teórico sobre capas superiores de los modelos OSI y TCP-IP, así como corregir de la documentación.

Las respuestas obtenidas mediante Inteligencia Artificial fueron utilizadas como apoyo y no como sustituto del análisis realizado por el equipo. La información técnica fue contrastada con documentación de fabricantes, estándares y fuentes oficiales, y posteriormente se verificó su aplicación dentro de la topología implementada en Cisco Packet Tracer.

Las preguntas realizadas a la herramienta de Inteligencia Artificial y los enlaces o transcripciones correspondientes se incluirán en esta sección de acuerdo con los requisitos establecidos para el laboratorio.

https://share.gemini.google/YrZl03e0BK6d - Configuración de direcciones IP
poner link- Ampliar marco teórico de capas superiores del modelo OSI y TCP-IP

