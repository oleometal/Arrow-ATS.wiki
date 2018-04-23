# Servopack Entradas
![inputs](https://github.com/oleometal/Arrow-ATS/blob/master/Documentacion/Imagenes/Captura%20de%20pantalla%20de%202018-04-09%2011-37-10.png)

# Servopack Salidas
para las conexiones de las salidas ALO1, ALO2, ALO3, se usara una linea directa hacia el arduino mega y en el codigo se usara el pin como INPUT_PULLUP
![alo1](https://github.com/oleometal/Arrow-ATS/blob/master/Documentacion/Imagenes/Captura%20de%20pantalla%20de%202018-04-09%2011-38-03.png)

# Servopack UX1U1

Tipo|ID|Pin|Nombre de Señal|Grupo|Función|Conexión a los pines de [Arduino8](https://github.com/oleometal/Arrow-ATS/wiki/Arduino8)
----|--|---|---------------|---- |-------|-----------------------
Digital output|nulo|32|ALM- |Mechatrolink| Servo alarm: Turns OFF when an error is detected.|8
Digital output|/TGON-          |    28  ➡                |     ➡  7  ➡      |      ➡     9
Digital output|/S-RDY-         |    30  ➡                |     ➡  6  ➡      |      ➡     10
Digital output|PAO             |    33  ➡                |        ➡         |      ➡     2
Digital output|/PAO            |    34  ➡                |        ➡         |      ➡     GND
Digital output|PBO             |    35  ➡                |        ➡         |      ➡     3
Digital output|/PBO            |    36  ➡                |        ➡         |      ➡     GND
Digital output|PCO             |    19  ➡                |        ➡         |      ➡     4
Digital output|/PCO            |    20  ➡                |        ➡         |      ➡     GND
Digital output|ALO1            |    37  ➡                |        ➡         |      ➡     5
Digital output|ALO2            |    38  ➡                |        ➡         |      ➡     6
Digital output|ALO3            |    39  ➡                |        ➡         |      ➡     7
Digital output|/COIN-          |    26  ➡                |     ➡  5  ➡      |      ➡     11
Digital input|null            |UX1W3,Azul ➡             |     ➡  4  ➡      |      ➡     12 Limite Home X
Digital output|/P-CON          |41         ⬅             |     ⬅  3  ⬅      |      ⬅     14

# Servopack UY1U1

Nombre de Señal | Pin del Servopack UY1U1 | Conexión al Rele | Conexión a los pines de Arduino8, MAC: C4:93:00:04:0E:FB
----------------|------------------------ | ---------------- | -------------------
PAO             |    33     ➡             |        ➡         |      ➡     15


