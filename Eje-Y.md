# Servopack UY1U1

## Conexiones Terminales  
Tipo|Pin|Cable|Nombre de Señal|Grupo|Función|Conexión I/O
----|---|-----|---------------|---- |-------|-----------------------
Digital output|32|NULO|ALM- |Mechatrolink|Turns OFF when an error is detected|8 Arduino8

## Códigos de Configuración 
Parámetro|Función|Valor de Fabrica ServoPack|Valor Fabricante Maquina|Nuevo Valor Retrofit
----|---|-----|---------------|---- 
Fn000|Alarm traceback data display|0 - A02 |0 - A02  |0 - A02
Fn001|Rigidity setting during online autotuning | | d.0004 | 
Fn002| JOG mode operation| |JOG  | 
Fn003|Zero-point search mode | | CSr | 
Fn004| Fixed parameter| |  | 
Fn005|Parameter setting initialization | |P. in it  | 
Fn006|Alarm traceback data clear | |tr Clr  | 
Fn007|Writing to EEPROM moment of inertia ratio data obtained from online autotuning | | d.0000 | 
Fn008|Absolute encoder multiturn reset and encoder alarm reset | |no OP  | 
Fn009| Automatic tuning of analog (speed, torque) reference offset| | rEF _ o | 
Fn00A|Manual adjustment of speed reference offset | | spd -0243| 
Fn00B|Manual adjustment of torque reference offset | | tr9 -0002 | 
Fn00C|Manual zero-adjustment of analog monitor output | | Chi_o -0008| 
Fn00D|Manual gain-adjustment of analog monitor output | | Chi_G -0003 | 
Fn00E| Automatic offset-adjustment of motor current detection signal| |Cur_o  | 
Fn00F| Manual offset-adjustment of motor current detection signal| | Cul_o -0023 | 
Fn010|Password setting (protects parameters from being changed) | | P.0000 | 
Fn011|Motor models display  | | F.0203 | 
Fn012|Software version display | | r.0014 | 
Fn013|Multiturn limit setting change when a Multiturn Limit Disagreement Alarm (A.CC) occurs | |no op  | 
Fn014|Application module detection results clear | | o. in it | 
Pn000|Function Selection Basic Switches|0000|n.0010|
Pn001|Function Selection Application Switches||n.0000|
Pn002|Function Selection Application Switches||n.0000|
Pn003|Function Selection Application Switches||n.0002|
Pn001||||
Pn001||||
Pn001||||
Pn001||||
Pn001||||
Pn001||||
Pn001||||
Pn001||||
Pn001||||
Pn001||||
Pn001||||
Pn001||||
Pn001||||