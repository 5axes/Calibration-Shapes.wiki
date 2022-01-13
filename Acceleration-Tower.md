Sample part to properly acceleration and jerk parameter. It’s important to do this step after calibrating the filament temperature to ensure consistent results. The Acceleration and Jerk values can change according to temperature so it’s better to do this at the end. To set the acceleration & Jerk calibration you can use the associated Postprocessing script. 

[Acceleration Tower](https://github.com/5axes/Calibration-Shapes/blob/master/models/AccelerationTower.stl)


[SCAD Model Acceleration Tower](https://github.com/5axes/Calibration-Shapes/blob/master/models/AccelerationTower.scad)



![Retract Tower](https://github.com/5axes/Calibration-Shapes/blob/master/images/AccelerationTower.jpg)


Associated Postprocessing Script
--

[SpeedTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/scripts/SpeedTower.py)

Settings in the script for a Layer Height : 0.2

- Change Layer Offset : 4
- Change Layer : 38
- Display Details on LCD : True (Will add some M117 intsruction to dispaly the current modified value)


### Setting for Acceleration

![Setting distance](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/retract-distance.jpg)

- Starting Value : 1 mm
- Value Increment : 1 mm


![Settings Script RetractTower](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/RetractTowerDistance.jpg)

### Settings for Speed

![Setting speed](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/retract-speed.jpg)

- Starting Value : 10 mm/s
- Value Increment : 10 mm/s


### Note

After the use of the Postprocessing Script, **don't forget to remove it for your next project !**

## Printing Conditions
     - Nozzle Size : 0.4
     - Layer Height : 0.2
     - Initial Layer Height : 0.2
     - Line Width : 0.4
     - Wall Line Count : 1
     - Top Thickness : 0 mm
     - Bottom Thickness : 0.2 mm
     - Use Adaptive Layers : False

**Printing Time = 50mn**

## Notes

**After the use of the Postprocessing Script, don't forget to remove it for your next project !**

Check that the option **Use Adaptive Layer** is not active. Since the release 1.2.4 when a Tower Model is used, the plugin check if this parameter is not set. If the parameter is set to true then the value is changed and a message is displayed :

![Message adaptive](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/message-adaptive.jpg)
