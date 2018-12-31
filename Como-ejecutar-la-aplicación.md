# Pasos para ejecutar la aplicación

Para correr los servicios soap, son necesarios los siguientes paquetes:

* .Net Core Runtime -> [Instalación de .Net Core Runtime](https://github.com/JorgeNiebla/ServiciosSOAP/wiki/Instalaci%C3%B3n-de-.Net-Core)
* Git

La versión utilizada de SOAP es las 1.2.

Ejecutar de la siguiente manera:

1. Abrir la consola de comandos, para windows seria msdos (cmd) y para linux seria su shell correspondiente.

![Consola de comandos](https://raw.githubusercontent.com/JorgeNiebla/ServiciosSOAP/master/Documentacion/Imagenes/Consola%20de%20comandos.PNG)

2. Siguiente paso es posicionarse en la ubicación para descargar el proyecto, como por ejemplo en mi caso sería la carpeta projects (cd projects) y descargar el proyecto ejecutando "git clone https://github.com/JorgeNiebla/ServiciosSOAP.git".

![Descargar proyecto](https://raw.githubusercontent.com/JorgeNiebla/ServiciosSOAP/master/Documentacion/Imagenes/Descargar%20proyecto.PNG)

3. Una vez descargado el proyecto, procedemos a ejecutar los paquetes compilados posicionándonos en el proyecto (ServiciosSOAP) desde la consola de comandos y posteriormente en la carpeta de "Ejecutables".

![Ubicar Ejecutables](https://raw.githubusercontent.com/JorgeNiebla/ServiciosSOAP/master/Documentacion/Imagenes/Ubicar%20Ejecutables.PNG)

4. Corremos el servidor (ServiciosSOAP.dll) ejecutando desde la consola "dotnet ServiciosSOAP/ServiciosSOAP.dll"

![Correr servidor](https://raw.githubusercontent.com/JorgeNiebla/ServiciosSOAP/master/Documentacion/Imagenes/Correr%20servidor.PNG)

5. Finalmente para comprobar que nuestros servicios están corriendo exitosamente, corremos el cliente abriendo otra consola de comandos y posicionándonos en la carpeta de "Ejecutables" para posteriormente correrlo con el comando "dotnet Cliente/Cliente.dll".

![Correr cliente](https://raw.githubusercontent.com/JorgeNiebla/ServiciosSOAP/master/Documentacion/Imagenes/Correr%20cliente.PNG)

Nota Importante: los ejecutables/compilados son portables por lo que no deberia existir algun problema ejecutandolos independientemente del SO, ya sea windows, linux o macOs.

Para ver información de los servicios, por favor seguir la siguiente página [Especificación de los Servicios](https://github.com/JorgeNiebla/ServiciosSOAP/wiki/Especificaci%C3%B3n-de-los-Servicios)