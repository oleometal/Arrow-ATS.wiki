# [Varispeed 616G5](https://github.com/oleometal/Arrow-ATS/blob/master/Documentacion/Manuales/Yaskawa/Varispeed/616G5.pdf)        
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