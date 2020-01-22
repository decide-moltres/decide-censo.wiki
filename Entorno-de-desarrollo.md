Para el desarrollo de nuestro proyecto, todos los miembros del equipo han acordado unánimemente la utilización de una máquina virtual con Ubuntu instalado como sistema operativo. El entorno de desarrollo empleado para nuestro proyecto está constituido por:

**Sistema Operativo:** Ubuntu 18.04.3, es un sistema operativo de código abierto y libre para computadores. Es una distribución de Linux basada en Debian. Actualmente corre en computadores de escritorio y servidores. Está orientado al usuario promedio, con un fuerte enfoque en la facilidad de uso y en mejorar la experiencia del usuario. Está compuesto de múltiple software normalmente distribuido bajo una licencia libre o de código abierto.

**Máquina Virtual:** Oracle VM VirtualBox 6.0.12,es un software de virtualización para arquitecturas x86/amd64. Actualmente es desarrollado por Oracle Corporation como parte de su familia de productos de virtualización. Por medio de esta aplicación es posible instalar sistemas operativos adicionales, conocidos como «sistemas invitados», dentro de otro sistema operativo «anfitrión», cada uno con su propio ambiente virtual. Entre los sistemas operativos soportados (en modo anfitrión) se encuentran GNU/Linux, Mac OS X, OS/2 Warp, Genode,1​ Windows y Solaris/OpenSolaris, y dentro de ellos es posible virtualizar los sistemas operativos FreeBSD, GNU/Linux, OpenBSD, OS/2 Warp, Windows, Solaris, MS-DOS, Genode y muchos otros.

VirtualBox ofrece algunas funcionalidades interesantes, como la ejecución de máquinas virtuales de forma remota, por medio del Remote Desktop Protocol (RDP), soporte iSCSI, aunque estas opciones no están disponibles en la versión OSE.

En cuanto a la emulación de hardware, los discos duros de los sistemas invitados son almacenados en los sistemas anfitriones como archivos individuales en un contenedor llamado Virtual Disk Image, incompatible con los demás softwares de virtualización.

Otra de las funciones que presenta es la de montar imágenes ISO como unidades virtuales ópticas de CD o DVD, o como un disquete.

**Visual Studio Code:** es un editor de código fuente desarrollado por Microsoft para Windows , Linux y macOS. Incluye soporte para la depuración, control integrado de Git, resaltado de sintaxis, finalización inteligente de código, fragmentos y refactorización de código. También es personalizable, por lo que los usuarios pueden cambiar el tema del editor, los atajos de teclado y las preferencias. Es gratuito y de código abierto, aunque la descarga oficial está bajo software propietario requiriendo tus datos de uso del programa legalmente. 

Se ha acordado usar Visual Studio Code como entorno de desarrollo ya que nos permite una visualización y edición del código muy fácil, intuitiva y eficiente. Además de proporcionar herramientas para la depuración del código, lo cual resulta muy útil pues facilita la tarea de los desarrolladores a la hora de detectar errores en el código y arreglarlos.

Otro punto a tener en cuenta de este gestor de código, es su integración con Github lo cual nos ha resultado bastante beneficioso, pues nos permite tener a disposición los cambios realizados en los numerosos archivos del proyecto a través de las diferentes versiones de los mismos, detectar en qué versión se ha producido el error y arreglarlo de una manera rápida y sencilla.

A parte de esto, también cuenta con un terminal integrado, para poder ejecutar los comandos del proyecto como ejecutar las pruebas de los diferentes módulos, o lanzar el proyecto en local o en docker, crear el entorno virtual, etc. sin necesidad de abrir la consola de comandos de Ubuntu.

**Base de Datos:** la base de datos empleada en nuestro proyecto PostgreSQL 10

Django 2.0
