## Instalar TCP/IP Roadshow en Amiga OS 3.2 (MiSTer)
--------------------------------------------------------
![Template](https://user-images.githubusercontent.com/31018768/121953254-9deade80-cd5d-11eb-8389-5f01099e3be5.png)
[Fuente/Source](https://misterfpga.org/viewtopic.php?t=2063)

1.- Lo primero es instalar RoadShow para amiga. [RoadShow](http://roadshow.apc-tcp.de/index-en.php)

2.- Configurar en el OSD de MiSTer UART Mode (PPP) Baud ( 115200)

3.- Copia la interfaz PPP desde la ubicación de 'almacenamiento' instalada a la carpeta NetInterfaces en DEV: 

    Copy SYS:Storage/NetInterfaces/PPP#? DEVS:NetInterfaces 

4.-Copia el ejemplo del archivo de configuración PPP en un nuevo archivo que puede editar: 

    Copy S:PPP-Configurations/PPP-Example S:PPP-Configurations/PPP

5.- Edita el nuevo archivo de configuraciones:

    Ed S:PPP-Configurations/PPP 



Estas son las líneas sin comentar en mi configuración: 

* interface=PPP
* device=serial.device
* speed=115200
* rtscts=no
* checkcarrier=no
* nullmodem=yes

Todo lo demás, como la cadena de marcado, el nombre de usuario, la contraseña, etc., debe comentarse.

6.- Editar el fichero SYS:S/Network-Startup

    Ed SYS:S/Network-Startup

Añadir al final las siguientes lineas:

    AddNetInterface PPP
    run <NIL: >NIL: ppp_dialer S:PPP-Configurations/PPP

Los archivos de configuración de Internet se encuentran en DEVS: Internet. El único que cambié fue name_resolution para agregar 8.8.8.8 como servidor de nombres. Roadshow viene con algunas utilidades básicas de Internet, como ftp y ping. Tan pronto como ejecute ppp_dialer, debería poder abrir un cli y hacer ping a la dirección IP de su MiSTer para asegurarse de que esté viendo la red local, y luego hacer ping a google.com para asegurarse de que la resolución de nombres esté funcionando.

Reiniciar





