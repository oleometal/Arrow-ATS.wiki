### Antes de la Calibración
*  los ejes, en modo manual estos podrán moverse lento con un pequeño rango de velocidad en el jog, si alcanza un limite electromecánico el controlador debe mandar una alerta de sobre recorrido , el eje se detiene y solo permite movimiento en dirección contraria para salir del sobre recorrido.

### En la Calibración 
Mas o menos debería seguir la secuencia.

* Mandar G28.2 X0 Y0 Z0. poner en este comando cualquier eje que se desee calibrar.
* primero calibra Z para despejar el área después X,Y,W,A,B,C... etc simultáneamente.
* buscar [Limite Home X](https://github.com/oleometal/Arrow-ATS/wiki/Servopack's#servopack-ux1u1) con un movimiento lento y se detiene. 
* luego retrocede y se detiene cuando se libera del interruptor
* posición Zero - el eje se mueve a su posición de zero final
* en este punto se pone una bandera en el controlador para ese eje.
* este proceso se repite para los demás ejes.
* al terminar se pone una bandera para todos los ejes en el controlador.

### Después de la Calibración
* Los ejes no pierden su posición aunque se ponga el paro de emergencia y se empujen con la mano el controlador siempre sabe donde se encuentran en todo momento.
* Limites de software, es la distancia operacional total de recorrido del eje sin tocar los limites electromecánicos