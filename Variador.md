## Modelo 616G5
## Parámetros originales del archivo C1P15_02.prm.txt 
estos parámetros fueron configurados por el fabricante de la cnc (ojo, no son los parámetros por defecto del fabricante del variador). 

Parámetro|Descripción | Valor por Defecto del Fabricante del Variador |Configuración del Fabricante de la CNC|Configuración Retrofit|Unidad de Medida 
-- | -- | -- | -- | -- | --
A1-00|Select Language||4||
A1-01|Access Level||4||
A1-02|Control Method||0||
A1-03|Init Parameters||0||
A1-04|Enter Password||0||
A1-05|Select Password||0||
A2-01|User Parameter 1||0||h
A2-02|User Parameter 2||0||h
A2-03|User Parameter 3||0||h
A2-04|User Parameter 4||0||h
A2-05|User Parameter 5||0||h
A2-06|User Parameter 6||0||h
A2-07|User Parameter 7||0||h
A2-08|User Parameter 8||0||h
A2-09|User Parameter 9||0||h
A2-10|User Parameter 10||0||h
A2-11|User Parameter 11||0||h
A2-12|User Parameter 12||0||h
A2-13|User Parameter 13||0||h
A2-14|User Parameter 14||0||h
A2-15|User Parameter 15||0||h
A2-16|User Parameter 16||0||h
A2-17|User Parameter 17||0||h
A2-18|User Parameter 18||0||h
A2-19|User Parameter 19||0||h
A2-20|User Parameter 20||0||h
A2-21|User Parameter 21||0||h
A2-22|User Parameter 22||0||h
A2-23|User Parameter 23||0||h
A2-24|User Parameter 24||0||h
A2-25|User Parameter 25||0||h
A2-26|User Parameter 26||0||h
A2-27|User Parameter 27||0||h
A2-28|User Parameter 28||0||h
A2-29|User Parameter 29||0||h
A2-30|User Parameter 30||0||h
A2-31|User Parameter 31||0||h
A2-32|User Parameter 32||0||h
B1-01|Reference Source||2||
B1-02|Run Source||2||
B1-03|Stopping Method||0||
B1-04|Reverse Oper||0||
B1-05|Zero-Speed Oper||0||
B1-06|Cntl Input Scan||0||
B1-07|Cycle Extrn RUN||0||
B1-08|RUN CMD at PRG||0|| 
B1-09|L/R Select@Drive||0||
B2-01|DCInj Start Freq||.5||Hz
B2-02|DCInj Current||50||%
B2-03|DCInj Time @Start||0||sec
B2-04|DCInj Time @Stop||.5||sec
B2-05|DCInj P Gain||.05||
B2-06|DCIntgl Time||100||msec
B2-07|DCInj Limit||15||%
B2-08|Field Comp@start||0||%
B3-01|SpdSrch at Start||0||
B3-02|SpdSrch Current||150||%
B3-03|SpdSrch Dec Time||2||sec
B3-04|SpdSrch V/F||100||%
B4-01|Delay-ON Timer||0||sec
B4-02|Delay-OFF Timer||0||sec
B5-01|PID Mode||0||
B5-02|PID Gain||1||
B5-03|PID I Time||1||sec
B5-04|PID I Limit||100||%
B5-05|PID D Time||0||sec
B5-06|PID Limit||100||%
B5-07|PID Offset||0||%
B5-08|PID Delay Time||0||sec
B5-09|Output Level Sel||0||
B5-10|Output Gain||1||
B5-11|Output Rev Sel||0||
B5-12|Fb los Det Sel||0||
B5-13|Fb los Det Lvl||0||%
B5-14|Fb los Det Time||1||sec
B6-01|Dwell Ref @ Start||0||Hz
B6-02|Dwell Time @ Start||0||sec
B6-03|Dwell Ref @ Stop||0||Hz
B6-04|Dwell Time @ Stop||0||sec
B7-01|Droop gain||0||%
B7-02|Droop Delay Time||.05||sec
B8-01|Energy Save Gain||80||%
B8-02|Energy Save Freq||0||Hz
B8-03|Energy Save Sel||0||


## Parámetros Actuales en el Variador
Solo aparecen los que se han cambiado, los demas son parametros por defecto del **fabricante del variador.**

La inicializacion se hace con 2 wires B1-02

Parámetro|Descripción | valor |Unidad de Medida
-- | -- | -- | --
B1-01 |Reference Source| 1|
B1-02 |          | 1|
C1-01 | |2| sec
C1-02 | |3| sec
C1-09 | |3| sec
C1-11 | |0.0| Hz
E1-01 | |380| VAC
E1-03 | |VF|
E1-04 | |666.7| Hz
E1-05 | |380| VAC
E1-06 | |295.0| Hz
E1-07 | |233.3| Hz
E1-08 | |300| VAC
E1-09 | |1.5| Hz
E1-10 | |10| VAC
E1-11 | |0.0| Hz
E1-12 | |0.0| VAC
E1-13 | |0.0| VAC
E2-01 | |37.5| A
E2-03 | |0.6| A
E2-05 | |0.29| Ω
H3-01 | |0|
H3-02 | |220|%
 


## Caracteristicas del Motor 
Asynchronous Triphase Motor|   |   |   |  
-- | -- | -- | -- | --
V = | 220 | 380 | 380 | 380
Hz = | 233 | 400 | 500 | 800
rpm = | 7000 | 12000 | 15000 | 24000
KW (s1) = | 9 | 15 | 15 | 6
A = | 34 | 34 | 34 | 17.4
cos φ = | 0.82 |   |   |  
η = | 0.85 |   |   |  
poli = | 4 |   |   |  

## Terminales del [Variador 616G5](https://github.com/oleometal/Arrow-ATS/blob/master/Documentacion/Manuales/Yaskawa/Varispeed/616G5.pdf)        
<table>
  <tr>
    <th>Tipo</th>
    <th>No.</th>
    <th>Signal Name
    <th>Function</th>
    <th>Signal Level</th>
    <th>Conexión I/O</th>
  </tr>
  <tr>
    <td rowspan="9">Sequence input signals</td>
    <td>1</td>
    <td>Forward run/stop command</td>
    <td>Forward run when CLOSED; stopped when OPEN.</td>
    <td rowspan=9>24 VDC, 8 mA Photocoupler isolation
  </tr>
  <tr>
    <td>2</td>
    <td>Reverse run/stop command</td>
    <td>Reverse run when CLOSED; stopped when OPEN.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>External fault input</td>
    <td>Fault when CLOSED; normal when OPEN.</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Fault reset</td>
    <td>Reset when CLOSED</td>
  </tr>
  <tr>
    <td>5</td>
    <td>Multi-step speed reference 1 (Master/auxiliary switch)</td>
    <td>Auxiliary frequency reference when CLOSED.</td>
  </tr> 
  <tr>
    <td>6</td>
    <td>Multi-step speed reference 2</td>
    <td>Multi-step setting 2 when CLOSED.</td> 
  </tr>
  <tr>
    <td>7</td>
    <td>Jog frequency reference</td>
    <td>Jog run when CLOSED.</td>
  </tr>
  <tr>
    <td>8</td>
    <td>External baseblock</td>
    <td>Inverter output stopped when CLOSED.</td>
  </tr>
  <tr>
    <td>11</td>
    <td>Sequence input common</td>
    <td>-</td>
  </tr>
  <tr>
    <td rowspan="7">Analog input signals</td>
    <td>15</td>
    <td>15 V power output</td>
    <td>15 V power supply for analog references</td>
    <td>15 V (Max. current: 20 mA)</td>
  </tr>
  <tr>
    <td>33</td>
    <td>−15 V power output</td>
    <td>−15 V power supply for analog references</td>
    <td>−15 V (Max. current: 20 mA)</td>
  </tr>
  <tr>
    <td>13</td>
    <td>Master speed frequence reference</td>
    <td>−10 to 10 V/−100% to 100% 0 to 10 V/100%</td>
    <td>−10 to 10 V (20 kΩ),0 to 10 V (20 kΩ)</td>
  </tr>
  <tr>
    <td>14</td>
    <td>Master speed frequence reference</td>
    <td>4 to 20 mA/100%, −10 to +10 V/−100% to 100% 0 to +10 V/100%</td>
    <td>4 to 20 mA (250 Ω)</td>
  </tr>
  <tr>
    <td>16</td>
    <td>Multi-function analog input</td>
    <td>−10 to 10 V/−100% to 100% 0 to 10 V/100%</td>
    <td>−10 to 10 V (20 kΩ), 0 to 10 V (20 kΩ)</td>
  </tr>
  <tr>
    <td>17</td>
    <td>Control common</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>12</td>
    <td>Shield wire, optional ground line connection point</td>
    <td>-</td>
    <td>-</td>
  </tr>
   <tr>
    <td rowspan=8>Sequence output signals</td>
    <td>9</td>
    <td>Running signal (1NO contact)</td>
    <td>Operating when CLOSED.</td>
    <td>Dry contacts Contact capacity:1 A max. at 250 VAC 1 A max. at 30 VDC</td>
  </tr>
  <tr>
    <td>10</td>
    <td>Running signal (1NO contact)</td>
    <td>Operating when CLOSED.</td>
    <td>Dry contacts Contact capacity:1 A max. at 250 VAC 1 A max. at 30 VDC</td>
  </tr>
  <tr>
    <td>25</td>
    <td>Zero speed detection</td>
    <td>Zero level (b2-01) or below when CLOSED</td>
    <td>Open-collector output 50 mA max. at 48 V*</td>
  </tr>
  <tr>
    <td>26</td>
    <td>Speed agree detection</td>
    <td>Within ±2 Hz of set frequency when CLOSED.</td>
    <td>Open-collector output 50 mA max. at 48 V*</td>
  </tr>
   <tr>
    <td>27</td>
    <td>Open-collector output common</td>
    <td>-</td>
    <td>Open-collector output 50 mA max. at 48 V*</td>
  </tr>
  <tr>
    <td>18</td>
    <td>Fault output signal (SPDT)</td>
    <td>Fault when CLOSED across 18 and 20 Fault when OPEN across 19 and 20</td>
    <td>Dry contacts Contact capacity: 1 A max.max at 250 VAC 1 A max. at 30 VDC</td>
  </tr>
   <tr>
    <td>19</td>
    <td>Fault output signal (SPDT)</td>
    <td>Fault when CLOSED across 18 and 20 Fault when OPEN across 19 and 20</td>
    <td>Dry contacts Contact capacity: 1 A max.max at 250 VAC 1 A max. at 30 VDC</td>
  </tr>
   <tr>
    <td>20</td>
    <td>Fault output signal (SPDT)</td>
    <td>Fault when CLOSED across 18 and 20 Fault when OPEN across 19 and 20</td>
    <td>Dry contacts Contact capacity: 1 A max.max at 250 VAC 1 A max. at 30 VDC</td>
  </tr>
  <tr>
    <td rowspan=3>Analog output signals</td>  
    <td>21</td>
    <td>Frequency output</td>
    <td>0 to 10 V/100% frequency</td>
    <td>0 to ± 10 V max. ± 5% 2 mA max.</td>
  </tr>
  <tr>
    <td>22</td>
    <td>Common</td>
    <td>-</td>
    <td>0 to ± 10 V max. ± 5% 2 mA max.</td>
  </tr>
  <tr>
    <td>23</td>
    <td>Current monitor</td>
    <td>5 V/Inverter’s rated current</td>
    <td>0 to ± 10 V max. ± 5% 2 mA max.</td>
  </tr>
</table>
