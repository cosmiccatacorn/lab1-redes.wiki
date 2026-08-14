# Contexto
Juanita Smith y sus familiares quieren navegar por el sitio web de netflix.com desde su casa, utilizando sus dispositivos, tales como, computadoras personales y teléfonos celulares, a través de una red y comunicación de datos.  


# Solución Propuesta

## Desarrollo de la Solución
Para que Juanita y su familia puedan navegar por netflix.com. requieren en primer lugar conectarse al internet mediante una red de área local que les garantice una velocidad de descarga mínima de 3Mbps [1]. Esta red debe ser capaz de conectar dispositivos tanto por WiFi como cableado. Según los modelos OSI y TCP/IP, esta comunicación inicia en la primera capa, la capa física, donde los datos están en su nivel más elemental (bits), y se transmiten a través de medios guiados o no guiados para llegar del emisor al receptor.
Los medios guiados, constituidos por cableado físico envían pulsos eléctricos o de luz para la transmisión, según el tipo de cable empleado. Los estándares IEEE 802.x y z y w, establecen la manera adecuada para la comunicación mediante cableado. Mencionar ventajas y casos de uso de utp, coaxial y fibra óptica. Además, el cableado permite que la LAN de la casa de Juanita se pueda conectar al internet y acceder a las series y películas alojadas en servidores a kilómetros de distancia.
Por su parte los medios no guiados se comunican usando ondas electromagnéticas, cuya frecuencia depende del tipo de tecnología implementada, así como del uso del espectro radiográfico en el territorio. Los más comunes son el wifi, el bluetooth y la com. satelital, los cuales están regidos por las normativas IEEE 802.x y y z respectivamente. 
Capa DLL y Network en el contexto
Finalmente, es importante mencionar brevemente la capa de aplicación, donde Juanita debe autenticarse para poder acceder a los contenidos disponibles para su suscripción.
## Topología de Red

La topología de red propuesta corresponde a una red SOHO, de tipo estrella, donde se emplea un Home Router. Este tiene un alcance de x m2,cuenta con una velocidad de subida de x Mbps y de descarga de y Mbps. Cuenta con x puertos para conexiones físicas vía Etheret, y tiene n puertos de WiFi disponibles. El ancho de banda es de k, para favorecer el acceso a plataformas de streaming. Sin embargo, dado que el modem usa fibra óptica y el acceso a internet es coaxial, fue necesario emplear un modem que tradujera las señales análogas a digitales. NAT & DNS

Para simular el internet, se utilizó CloudPT, que se encarga del direccionamiento. Server usa DHCP y HTTPS. El server está conectado a un Router 2911, frecuentemente empleado en contextos de alto tráfico, lo cual es ideal para simular la plataforma.

## Implementación en CPT
Implementación lógica de la red en CPT
Desafío al conectar a CloudPT, uso del modem para modulación de señales
Desafío al configurar direcciones IP

## Evaluar la comunicación
Web browser
Ping

# Referencias
[1] Netflix help center, Velocidades recomendadas
# Declaración de Uso de Inteligencia artificial