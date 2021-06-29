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
Pn004|||n.0000|
Pn005|||n.0000|
Pn100|||00040|
Pn101|||02000|
Pn102|||00040|
Pn103|||00000|
Pn104|||00040|
Pn105|||02000|
Pn106|||00040|
Pn107|||00000|
Pn108|||00007|
Pn109|||00000|
Pn10A|||00000|
Pn10B|||n.0000|
Pn10C|||00200|
Pn10D|||00000|
Pn10E|||00000|
Pn10F|||00000|
Pn110|||n.0010|
Pn111|||00100|
Pn112|||00100|
Pn113|||01000|
Pn114|||00200|
Pn115|||00032|
Pn116|||00016|
Pn117|||00100|
Pn118|||00100|
Pn119|||00050|
Pn11A|||01000|
Pn11B|||00050|
Pn11C|||00070|
Pn11D|||00100|
Pn11E|||00100|
Pn11F|||00000|
Pn120|||00000|
Pn121|||00050|
Pn122|||00000|
Pn123|||00000|
Pn200|||n.0000|
Pn201|||16384|
Pn202|||00400|
Pn203|||00001|
Pn204|||00000|
Pn205|||65535|
Pn206|||16384|
Pn207|||n.0010|
Pn208|||00000|
Pn300|||00600|
Pn301|||00100|
Pn302|||00200|
Pn303|||00300|
Pn304|||00500|
Pn305|||00000|
Pn306|||00000|
Pn307|||00040|
Pn308|||00000|
Pn400|||00030|
Pn401|||00100|
Pn402|||00800|
Pn403|||00800|
Pn404|||00100|
Pn405|||00100|
Pn406|||00800|
Pn407|||10000|
Pn408|||n.0000|
Pn409|||02000|
Pn500|||00007|
Pn501|||00010|
Pn502|||00020|
Pn503|||00010|
Pn504|||00007|
Pn505|||01024|
Pn506|||00000|
Pn507|||00100|
Pn508|||00050|
Pn509|||00020|
Pn50A|||n.2801|
Pn50B|||n.8883|
Pn50C|||n.8888|
Pn50D|||n.8888|
Pn50E|||n.3211|
Pn50F|||n.0000|
Pn510|||n.0000|
Pn511|||n.8888|
Pn512|||n.0000|
Pn51A|||00000|
Pn600|||00000|
Pn601|||00000|
Un000|||0000|
Un001|||0000|
Un002|||0000|
Un003|||09557|
Un004|||00210|
Un005||[1.][bit_abajo_izq,bit_arriba_derecha][bit_arriba_izq, bit_arriba_derecha][bit_abajo_izq, bit_abajo_derecha][bit_arriba_izq, bit_arriba_derecha]|
Un006|||[1.][bit_arriba_derecha][bit_arriba_izq, bit_arriba_derecha][bit_arriba_izq, bit_arriba_derecha][bit_abajo_izq,bit_arriba_derecha]|
Un007|||0000|
Un008|||0000|
Un009|||00000|
Un00A|||00000|
Un00B|||00000|
Un00C|||H.0000|
Un00D|||H.0000|
Un100|||[1.][bit_abajo_izq, bit_abajo_derecha][bit_abajo_izq, bit_abajo_derecha][bit_arriba_izq,bit_abajo_derecha][bit_arriba_izq,bit_abajo_derecha]|
Un101|||[1.][bit_abajo_izq, bit_abajo_derecha][bit_abajo_izq, bit_abajo_derecha][bit_abajo_izq, bit_abajo_derecha][bit_abajo_izq, bit_abajo_derecha]|
Un102|||[1.][bit_arriba_izq,bit_abajo_derecha][bit_abajo_izq, bit_abajo_derecha][bit_abajo_izq, bit_abajo_derecha][bit_arriba_izq, bit_arriba_derecha]|
Un103|||00000|
Un||||
Un||||
Un||||
Un||||
Un||||
Un||||
Un||||
Un||||
Un||||
Un||||
Un||||
Un||||
