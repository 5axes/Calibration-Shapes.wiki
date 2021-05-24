Several postprocessing Scripts are included into the plugin to help the user to generate automaticaly the differents Towers.

- [RetractTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/RetractTower.py)
- [SpeedTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/SpeedTower.py)
- [TempFanTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/TempFanTower.py)

These scripts can be copied into the scripts directory via the function **Copy Scripts**

After the next start the scripts must be visible in the Postprocessing scripts list.

![Adding script](https://github.com/5axes/Calibration-Shapes/blob/master/images/plugins.jpg)


TempFanTower.py
-----

Description:  postprocessing-script to easily define an Temptower and not use 10 changeAtZ-scripts

 The default values are set for this temptower PLA model [PLA TempTower 220 - 180°C](https://github.com/5axes/Calibration-Shapes/blob/master/models/TempTowerPLA.stl) . (With a layer height of **0.2 mm**)

- Possibility to define also a Fan Tower , Fan percentage speed are indicated with semi-colon as separator.

![TempFanTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/images/tempfan.jpg)


You can use the Fan Speed with a temptower. It's mainly used with PETG, with PLA fan speed is set to 100% most of the times. To use it try to find the best temperature for your filament. And then in the *Fan values* field you can define the fan speed sequence Ie: **30;25;20;15;10;5;0**

![Fan Option on PETG Tower](https://github.com/5axes/Calibration-Shapes/blob/master/images/FanTower+PETG.png)

In some case you would try to analyse the difference between 3 different temperature and 3 Fan speed.

![Activate Fan Option](https://github.com/5axes/Calibration-Shapes/blob/master/images/ActivateFanTower.png)

## Note

Check that the option **Use Adaptive Layer** is not active. Since the release 1.2.4 when a Tower Model is used, the plugin check if this parameter is not set. If the parameter is set to true then the value is changed and a message is displayed :

![Message adaptive](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/message-adaptive.jpg)


SpeedTower.py
-----
Description:  postprocessing-script to easily define a Speed Tower.

Five options :

           - Jerk   :  Speed variation (M204 S) 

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


# Note

***!!! After the use of the Postprocessing script, don't forget to remove it for your next project !!!***

