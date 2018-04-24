Diagrama de Conexiones del Control Numérico.

![control](https://github.com/oleometal/Arrow-ATS/blob/master/Documentacion/Imagenes/Captura%20de%20pantalla%20de%202018-04-09%2011-16-23.png)

1.  Al darle poder a la maquina desde el MAIN principal y una vez que el servidor carga el controlador, este hace un barrido de señales empezando por la [linea de seguridad](https://github.com/oleometal/Arrow-ATS/wiki/Circuito-de-Emergencia) 
1.  despues de validar los I/O una segunda barrida se realiza incluyendo [eje X](https://github.com/oleometal/Arrow-ATS/wiki/Eje-X),los demás ejes y el variador.
* Leer [ALM-](https://github.com/oleometal/Arrow-ATS/wiki/Servopack's#servopack-salidas) si el servo esta en alarma
* Leer si hay error o no para las conexiones de las salidas [ALO1, ALO2, ALO3,](https://github.com/oleometal/Arrow-ATS/wiki/Servopack's#servopack-salidas) se usara una linea directa hacia el [Arduino8](https://github.com/oleometal/Arrow-ATS/wiki/Arduino8) y en el codigo se usara el pin como INPUT_PULLUP 


Lista de I/O [Arduino2](https://github.com/oleometal/Arrow-ATS/wiki/Arduino2)

Lista de I/O [Arduino3](https://github.com/oleometal/Arrow-ATS/wiki/Arduino3)

Lista de I/O [Arduino4](https://github.com/oleometal/Arrow-ATS/wiki/Arduino4)

Lista de I/O [Arduino5](https://github.com/oleometal/Arrow-ATS/wiki/Arduino5)

Lista de I/O [Arduino7](https://github.com/oleometal/Arrow-ATS/wiki/Arduino7)