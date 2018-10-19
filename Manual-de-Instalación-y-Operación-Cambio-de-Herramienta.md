---
###### DISEÑO Y DESARROLLO DE SITIOS WEB Y APPS MOVILES Email: contacto@lynext.com Sitio web: http://lynext.com Tegucigalpa, Honduras

# MANUAL DE USUARIO
# INSTALACIÓN Y OPERACIÓN DE
# SISTEMA DE CONTROL DE
# HERRAMIENTA DE CNC

###### LYNEXT S.A. DE C.V Ing. Erick Zelaya Ing. Alejandro Delcid
---
##  CONTENIDO

CONCEPTOS BASICOS 
1. INSTALACIÓN
2. ARDUINO IDE
3. AÑADIR LAS BOARDS DE INDUSTRIALS SHIELDS AL IDE DE ARDUINO
4. REVISIONES PREVIAS 
5. JSON SERVER 
6. DISPOSITIVOS CONECTADOS
7. FRECUENCIA DE LOS DISPOSITIVOS
8. SELECCIONAR DISPOSITIVOS
9. PARSER
10. CORS
11. PASO A PASO 
12. G-CODE PARSER 
13. COMO USAR: 
14. COMO SOLUCIONAR ERRORES: 
15.CONTROL DE HERRAMIENTAS
16. CREAR UNA HERRAMIENTA 
17. MODIFICAR UNA HERRAMIENTA
18. BORRAR UNA HERRAMIENTA
19. FUNCIONAMIENTO ESPECIAL DEL COMPONENTE 
20. WIDGET DEL PLC 
21. CONTROLES MANUALES 
22. RESETEAR TINY G 
---
## CONCEPTOS BASICOS
A continuación se listan los componentes técnicos que serán mencionados en el
presente documento, se detalla el significado de cada componente para una mejor
lectura y comprensión de los manuales:
1. **IP:** Es una dirección única que se le asigna a cada equipo conectado a la red
local. Mediante esta dirección otros equipos dentro de la misma red podrán
comunicarse entre ellos. Ejemplo de IP: 192.168.0.1
2. **Servidor:** Computadora que se utiliza para conectar los componentes
asociados a la maquina CNC. La dirección IP del servidor es la 192.168.0.98.
3. **CNC:** Por sus siglas en inglés Computer Numerical Control. Maquina Arrow
ATS cuya función es ejecutar las instrucciones que se le pasaran mediante
código.
4. **Parser:** Pagina web instalada localmente en el servidor cuya función es recibir
el código g generado por el diseñador y formatearlo para luego ser
procesado en la plataforma chilipeppr.
5. **Chilipeppr:** Plataforma web donde se deberá ingresar el código que fue
previamente pasado por la pagina parser y donde se puede comenzar la
ejecución de las instrucciones de diseño.
6. **Arduino:** plataforma open-source de prototipado electrónico que permite a
los usuarios interactuar con objetos electrónicos.
7. **PLC:** Control lógico programable (por sus siglas en inglés) que permite
manipular entradas y salidas lógicas, tanto digitales como analógicas.
8. **Macro:** Codigo de javascript cuya función es ejecutarse cada vez que se
encuentra un cambio de herramienta en el código g.
9. **JSON Server:** Archivo que actua como intermedio entre la plataforma
chilipeppr y Arduino o Tiny G.
10. **TinyG:** Placa programable encargada de interpretar las coordenadas en el
código g.
11. **Terminal:** Programa instalado por defecto en el servidor que ayuda a ejecutar
comandos de administrador.
12. **Puertos:** Como mencionamos anteriormente la IP nos sirve para ingresar a
un determinado equipo dentro de la red pero para acceder a un dispositivo
conectado a ese equipo necesitamos especificar el identificador del
dispositivo que queremos acceder [Arduino o TinyG] para eso necesitamos
especificar los puertos en los cuales están conectados los dispositivos.
13. **CORS:** Cross Origin Resource Sharing. Es un mecanismo que permite la
comunicación entre dominios diferentes. Es decir para comunicarnos desde
chilippepr.com al servidor local [192.168.0.98] tenemos que habilitar esta
opción en el navegador [firefox]. Por defecto esto viene deshabilitado, para
habilitar tenemos que instalar en la máquina que accedemos a chilipeppr un
complemento al navegador [firefox].
14. **Widget:** Componente de chilipeppr que permite controlar y llevar un registro
de la actividad de los procesos que se están ejecutando en segundo plano.
Por ejemplo leer estado de sensores, listado de pasos en ejecución del código
g etc.
---
## INSTALACIÓN
En la Consola de Linux para correr el servidor de la aplicación parser
automáticamente en el reinicio (solo cuando se requiera configurar un servidor
nuevo, por defecto ya está instalado): `~$ npm install pm2 -g`
En la carpeta del proyecto de página-parser ejecutar el comando:
```
~$ sudo pm2 start bin/www
~$ sudo pm2 startup
~$ sudo pm2 save
```
Configurar puertos para el sistema operativo Linux en caso de cambiar de
servidor:
1. Identificar en qué dirección de puerto se encuentra ubicado la placa del tinyG
y del arduino mega, respectivamente
2. En el archivo de macro ubicar el texto "/dev/ttyUSB0", se debe verificar que
esa dirección coincide con el puerto al cual está asociado la placa tinyG
3. Sustituir el texto por el puerto nuevo en el cual se conecta la placa tinyG (en
caso de ser necesario).
4. En el archivo widget-plc.js en la carpeta del proyecto del servidor parser,
ubicar el texto "/dev/ttyACM0"
5. Sustituir la dirección por el puerto nuevo en el cual se conecta la placa de
arduino mega (en caso de ser necesario)
6. Identificar los puertos en Linux al cual se asocia cada placa:
7. Para lograr este objetivo se utiliza Python y el módulo serial. Con la siguiente
lista de instrucciones:
```
~$ sudo python
>>> import serial.tools.list_ports
>>> portlist = serial.tools.list_ports.comports()
>>> conn = []
>>> for device in portlist:
>>> con.append(elemento.device)
>>>print str(conn)
>>> exit()
```
De las instrucciones anteriores se imprime en consola los puertos que están
utilizados del servidor. Los que nos interesa son los puertos ACM que relaciona
con el PLC industrials shields; el puerto USB relaciona con la placa tinyG.
___
## ARDUINO IDE
1. Descargar la última versión de la página oficial de arduino:
https://www.arduino.cc/en/Main/Software
2. Descomprimir y extraer el archivo descargado
3. Ejecutar el script de instalación que se encuentra en la carpeta del archivo
descomprimido. Para ello se debe acceder al archivo mediante la consola y
ejecutar el comando `sudo ./install.sh`. Tal como se muestra en la siguiente
imagen:
4. En la terminal ejecutar el siguiente comando: `ls -l /dev/ttyACM*`. Esta acción
imprime en la pantalla algo como:
**crw-rw---- 1 root dialout 188, 0 5 apr 23.01 ttyACM0**
El 0 al final de ACM indica el archivo al cual se relaciona el arduino con su
respectivo puerto serial.
5. En la terminal ejecutar el siguiente comando:
`sudo usermod -a -G dialout <username>`
En donde se encuentra la etiqueta <username> cambiar por el nombre de
usuario del servidor.
6. Para que todos los cambios se realicen correctamente, se debe reiniciar el
servidor.
## AÑADIR LAS BOARDS DE INDUSTRIALS SHIELDS AL IDE DE ARDUINO
1. Abrir el Arduino IDE
2. Pulsar en la opción “Preferencias” del menú “Archivo” para abrir la ventana de
Preferencias.
3. En el cuadro de texto “Gestor de URLs Adicionales de Tarjetas”, añadir la
dirección:
> http://apps.industrialshields.com/main/arduino/boards/package_industrialshields_index.json
4. Cerrar la ventana de Preferencias con el botón “Ok”.
5. En el menú “Herramientas”, abrir el submenú “Placa”, pulsar sobre la opción
“Gestor de Tarjetas”, para abrir la ventana del Gestor de Tarjetas.
6. Buscar la entrada “industrialshields” en las lista y pulsar sobre el botón
“Instalar”.
7. Una vez realizados estos pasos, ya se puede seleccionar el PLC con el que se
desea trabajar en el menú “Herramientas” > “Placa”: ARDBOX, M-DUINO.