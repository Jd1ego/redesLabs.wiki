# Wiki del laboratorio 1 de Redes e Interconexiones
### Contexto de la situación
 Anita Gonzalez y su familia desean navegar por la página web netflix.com desde la comodidad de su casa, ya sea mediante sus dispositivos móviles o computadores, con base en la anterior información, el reto consiste en diseñar y crear una red de comunicación de datos cuya función sea la de permitir que las personas anteriormente mencionadas puedan acceder a la web de Netflix. Cabe recalcar que con el contexto dado, no se nos da información sobre que familiares viven con Anita, por lo que nos tomamos la libertad de asumir que ella vive con su hermano y su madre, cada uno con sus dispositivos personales, por ejemplo, Anita y su hermano poseen una laptop, la madre posee un computador de escritorio, además de que todos los integrantes de la casa cuentan con un dispositivo móvil o celular.

### Desarrollo de la solución
Antes de comenzar a plantear una solución, pensamos en que dispositivos de red se encuentran en nuestras casas con el objetivo de averiguar que elementos de red básicos se usan para conectar una red, además de tener como referencia lo aprendido en los ejercicios y ejemplos aplicados en el módulo de *Introducción a Cisco Packet Tracer* del curso realizado por *SkillsForAll*. Con base en el anterior procedimiento, logramos identificar los siguientes dispositivos de red:

-**Router inalámbrico**

![image](https://github.com/Jd1ego/redesLabs/assets/140421850/c05579a3-dcf4-4019-ba95-a0bda37908cc)

*Fig 1.* 

-**Cable módem**

![image](https://github.com/Jd1ego/redesLabs/assets/140421850/4732b7d5-1554-44c3-8a75-21d042a6b648)

*Fig 2.*

-**Dispositivo CloudPT de Cisco Packet Tracer**

![image](https://github.com/Jd1ego/redesLabs/assets/140421850/35de42fd-067a-4c8a-a080-b4bcf96856db)

*Fig 3.*

-**Servidor**

![image](https://github.com/Jd1ego/redesLabs/assets/140421850/13f24d67-4d6f-4907-9d6e-964436f0b0cf)

*Fig 4.*

Las funciones de los dispositivos router y módem consisten en distribuir la señal de internet entre los dispositivos presentes y conectar la red local con la compañía proveedora de internet(ISP) respectivamente (información dada por la página de Movistar), paralelamente, el dispositivo CloudPT de Cisco Packet Tracer representa la conexión a internet. Por otro lado, un servidor es *un ordenador especialmente diseñado para procesar información y programas, y distribuirlos a los ordenadores conectados a él.*(FactoríaBIZ), es en este dispositivo donde se alojará la página web de Netflix.

Ahora bien, con los dispositivos identificados, el siguiente paso fue introducirlos en la simulación de Packet Tracer para así realizar sus respectivas configuraciones:

El primer paso fue realizar las conexiones entre los equipos personales que requieran un medio dirigido y el wireless router situado en el hogar usando los puertos fast Ethernet y el puerto LAN de cada dispositivo respectivamente, a su vez este está conectado a un cable modem, ambas conexiones se realizan usando un cable "copper straight-through" o Ethernet par trenzado, la siguiente conexion se hizo con un cable coaxial, el cual conectó el cable modem a la nube usando uno de los puertos de este, por ultimo se realizaron las conexiones de lado del servidor de la compañia de streaming "nexflix" el cual en este caso se conectó usando un Ethernet par trenzado entre el servidor usando el puerto fast Ethernet y la nube.

En segundo lugar, nos dispusimos a configurar las direcciones IP de los dispositivos personales de la casa (Laptop, PC y celulares) con la ayuda de **DHCP**(Protocolo de configuración dinámica de host), la función de dicha herramienta es la de *asignar de manera dinámica y automática una dirección IP [...] desde el router hacia los equipos de la red local*(Sergio de Luz, Redes Zone). Además de la dirección IP, también era necesario definir el DNS Server, pues sin este, la conexión no tendría una dirección para el servidor deseado, por lo que, desde la pestaña de GUI del Router inalámbrico, introducimos una dirección DNS, la dirección IP ya estaba establecida debido a que para el Router también se habilitó el DHCP, de esta forma, tenemos la dirección DNS que se usará para conectar los dispositivos de red con el servidor.

En siguiente lugar se realizó la configuración del servidor, esto haciendo uso de la pestaña "services", llendo al apartado "DHCP" y se modificó el nombre de la pagina en el espacio que lleva por nombre "Poolname", en esta pestaña tambien es posible configurar el Gateway, DNS y la dirección IP.

## Dificultades encontradas en el desarrollo de la solución

En el proceso de diseño de la solución, nos encontramos con un inconveniente en la simulación realizada en Cisco Packet Tracer, puesto que teníamos todas las conexiones realizas apropiadamente, además de la visualización de la página ya creada, sin embargo, al momento de buscar la página en cualquiera de los dispositivos, esta no aparecía o no daba respuesta, se podría decir que fue un obstáculo en el desarrollo de la solución, aunque afortunadamente, logramos descifrar que el error se debía a una mala configuración de las direcciones IP y de DNS Server. Con el problema identificado, corregimos las direcciones y finalmente, la búsqueda de la página desde los dispositivos fue exitosa.

## Conclusiones

El desarrollo de la red de comunicación de datos nos ha permitido comprender la cantidad de procesos que se encuentran detrás de una acción tan simple como una búsqueda de internet, además de comprender la rigurosidad con la que se debe trabajar al momento de diseñar y realizar las conexiones, pues el mínimo error puede causar el mal funcionamiento de la red.

Por último, nos dimos cuenta que si bien la herramienta del DHCP es eficaz para configurar de forma automática las direcciones IP de los dispositivos, sigue siendo necesario realizar ciertas configuraciones de forma manual, como por ejemplo, la configuración del DNS Server.








### Referencias
 **SkillsForAll**: *https://skillsforall.com/course/getting-started-cisco-packet-tracer?courseLang=es-XL*

**Fig.1** tomada de: *https://www.easy.com.co/router-inalambrico-sat-wr5300n/p*

**Fig.2** tomada de: *https://microdynesas.com/712-cable-modems*

**Fig.3** tomada de: *https://tumble1999.github.io/old/how-to/2017/05/14/how-to-recreate-the-internet-in-packet-tracer/*

**Movistar** información tomada de: *https://ww2.movistar.cl/blog/post/conoce-la-diferencia-entre-modem-y-router/#:~:text=El%20router%20es%20un%20aparato,de%20datos%20de%20tu%20hogar.*

**FactoríaBIZ (11 Abril 2022)**: *https://www.factoriabiz.com/que-es-un-servidor-y-para-que-lo-necesito-en-mi-empresa/#:~:text=Un%20servidor%20es%20un%20ordenador,sea%20software%2C%20datos%2C%20etc.*

Sergio de Luz (27 de Diciembre de 2023), Redes Zone: *https://www.redeszone.net/tutoriales/internet/que-es-protocolo-dhcp/*



