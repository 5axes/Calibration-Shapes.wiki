Several postprocessing Scripts are included into the plugin to help the user to generate automaticaly the differents Towers.

- [RetractTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/scripts/RetractTower.py)
- [SpeedTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/scripts/SpeedTower.py)
- [TempFanTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/scripts/TempFanTower.py)
- [FlowTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/scripts/FlowTower.py)
- [MaxFlow.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/scripts/MaxFlow.py)

These scripts can be copied into the scripts directory via the function **Copy Scripts**

![Function Copy Scripts](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/bouton_copy.jpg)

After the next start the scripts must be visible in the Postprocessing scripts list.

![Adding script](https://github.com/5axes/Calibration-Shapes/blob/master/images/plugins.jpg)


TempFanTower.py
-----

Description:  postprocessing-script to easily define an Temptower and not use 10 changeAtZ-scripts

 The default values are set for this temptower PLA model [PLA TempTower 220 - 180°C](https://github.com/5axes/Calibration-Shapes/blob/master/models/TempTowerPLA.stl) . (With a layer height of **0.16 mm**)

- Possibility to define also a Fan Tower , Fan percentage speed are indicated with semi-colon as separator.

![TempFanTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/images/tempfan.jpg)


You can use the Fan Speed with a temptower. It's mainly used with PETG, with PLA fan speed is set to 100% most of the times. To use it try to find the best temperature for your filament. And then in the *Fan values* field you can define the fan speed sequence Ie: **30;25;20;15;10;5;0**

![Fan Option on PETG Tower](https://github.com/5axes/Calibration-Shapes/blob/master/images/FanTower+PETG.png)

In some case you would try to analyse the difference between 3 different temperatures and 3 Fan speeds.

![Activate Fan Option](https://github.com/5axes/Calibration-Shapes/blob/master/images/ActivateFanTower.png)


SpeedTower.py
-----
Description:  postprocessing-script to easily define a Speed Tower.

Five options :
           
           - Speed  :  Speed variation (M220 S)  Note the values for the parameter variation are percentage ie from 100 (%) increase by 10 (%)

           - Jerk   :  Jerk variation (M204 S) 

           - Acceleration :  Acceleration variation (M205 X Y) 

           - Junction Deviation :  Junction Deviation variation (M205 J) 
    
           - Marlin Linear  :  Marlin Linear Advance (M900 K)

           - RepRap Pressure  : RepRap Pressure Advance (M572 D0 S)


![SpeedTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/images/speedtower.jpg)


RetractTower.py
-----

Description:  postprocessing-script to easily create a Retract Tower

Two options :

    - Speed    :  Speed variation
	
    - Distance :  Distance retract variation

![RetractTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/images/retract-tower.jpg)


FlowTower.py
-----

Description:  postprocessing-script to easily create a Flow Tower
 The default values are defined for this Flow Tower model : [FlowTower Nozzle 0.4 / Layer height 0.2](https://github.com/5axes/Calibration-Shapes/blob/master/models/Flow-tower-04x02.stl)
- FlowTower from 110% to 90% 
    - Using Set Flow percentage :  [Flow percentage](https://marlinfw.org/docs/gcode/M221.html) (M221 S) 

![FlowTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/images/flowtower.jpg)

MaxFlow.py
-----

Description:  postprocessing-script to easily create a Maximum Flow Test.
 The default values are defined for this Max Flow model : [MaxFlow Test Nozzle 0.4 / Layer height 0.25](https://github.com/5axes/Calibration-Shapes/blob/master/models/MaxFlow.stl)
- Max Flow Test Part from 50% to 150% 
    - Using Speed percentage :  [Speed percentage](https://marlinfw.org/docs/gcode/M220.html) (M220 S) 

![MaxFlow.py](https://github.com/5axes/Calibration-Shapes/blob/master/images/maxflowscript.jpg)

# Note

# ***!!! After the use of the Post Processing script, don't forget to remove it for your next project !!!***

