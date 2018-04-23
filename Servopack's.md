# Servopack Entradas
![inputs](https://github.com/oleometal/Arrow-ATS/blob/master/Documentacion/Imagenes/Captura%20de%20pantalla%20de%202018-04-09%2011-37-10.png)

# Servopack Salidas
para las conexiones de las salidas ALO1, ALO2, ALO3, se usara una linea directa hacia el arduino mega y en el codigo se usara el pin como INPUT_PULLUP
![alo1](https://github.com/oleometal/Arrow-ATS/blob/master/Documentacion/Imagenes/Captura%20de%20pantalla%20de%202018-04-09%2011-38-03.png)

# Servopack UX1U1

Tipo|ID|Pin|Nombre de Señal|Grupo|Función|Conexión a los pines de [Arduino8](https://github.com/oleometal/Arrow-ATS/wiki/Arduino8)
----|--|---|---------------|---- |-------|-----------------------
Digital output|O.332|32|ALM- |Mechatrolink|Turns OFF when an error is detected|8
Digital output|O.333|28|/TGON-| Mechatrolink|Detects when the servomotor is rotating|9
Digital output|O.334|30|/S-RDY-|Mechatrolink|ON if there is no alarm when the main circuit power is turned ON|10
Digital output|O.335|33|PAO|Mechatrolink|Phase-A signal|2
Digital output|NULO|34|/PAO|Mechatrolink|Phase-A signal|GND
Digital output|O.336|35|PBO|Mechatrolink|Phase-B signal|3
Digital output|NULO|36|/PBO|Mechatrolink|Phase-B signal|GND
Digital output|O.337|19|PCO|Mechatrolink|Phase-C signal|4
Digital output|NULO|20|/PCO|Mechatrolink|Phase-C signal|GND
Digital output|O.338|37|ALO1|Mechatrolink|Alarm code output|5
Digital output|O.339|38|ALO2|Mechatrolink|Alarm code output|6
Digital output|O.340|39|ALO3|Mechatrolink|Alarm code output|7
Digital output|O.341|26|/COIN-|Mechatrolink|Positioning completed|11
Digital input|I.326|41|/P-CON|Mechatrolink|Function selected by parameter.|14

# Servopack UY1U1

Nombre de Señal | Pin del Servopack UY1U1 | Conexión al Rele | Conexión a los pines de Arduino8, MAC: C4:93:00:04:0E:FB
----------------|------------------------ | ---------------- | -------------------
PAO             |    33     ➡             |        ➡         |      ➡     15


