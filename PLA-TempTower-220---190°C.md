This part is used to print a tower, printed with a different temperature setting for each floor. To help you to change these temperatures a postprocessing script is provided in this Plugin to easily define this tower.

[PLA TempTower 220 - 190°C](https://github.com/5axes/Calibration-Shapes/blob/master/models/TempTowerPLA190°C.stl)

[SCAD Model PLA TempTower 220 - 190°C](https://github.com/5axes/Calibration-Shapes/blob/master/models/TempTowerPLA190°C.scad)


![PLA TempTower 220 - 190°C](https://github.com/5axes/Calibration-Shapes/blob/master/images/TempTowerPLA190°C.jpg)


Based on a design proposed by stoempie, freely adapted by 5@xes  2020. Licence for the TempTower : [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/legalcode), [https://www.thingiverse.com/thing:2493504](https://www.thingiverse.com/thing:2493504)


Associated Postprocessing Script
--

[TempFanTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/scripts/TempFanTower.py)

Settings in the script for a Layer Height : 0.16 (Initial Layer Height : 0.2)

![Settings Script TempTower PLA](https://github.com/5axes/Calibration-Shapes/blob/master/images/Reglage_Script_TempTowerPLA.jpg)

### Note

After the use of the Postprocessing Script, don't forget to remove it for your next project !

## Printing Conditions
     - Nozzle Size : 0.4
     - Layer Height : 0.16
     - Initial Layer Height : 0.2
     - Line Width : 0.4
     - Wall Line Count : 3
     - Top/Bottom Thickness : 0.8 mm
     - Enable Bridge Settings : True
     - Use adaptative layers : False


**Printing Time = 1h28mn**

**Note** : Take care that the option *Use adaptative layers* is not active in your profile !


## Results
The goal is to choose the highest temperature possible that doesn't produce artifacts.

First, you have to analyse the tower. Each floor has the according temperature written on it.

## Notes

Check that the option **Use Adaptive Layer** is not active. Since the release 1.2.4 when a Tower Model is used, the plugin check if this parameter is not set. If the parameter is set to true then the value is changed and a message is displayed :

![Message adaptive](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/message-adaptive.jpg)

This model have been designed to be print with a 0.4 Nozzle. If you want to use the same model, with a bigger nozzle you can do it by activating the option "Remove all holes" in the Mesh fixe section. As many user are opening an issue for that, since the relase 1.2.5 this parameter is automaticaly activated for this model if your nozzle size is bigger than 0.4mm . In this case an information message is displayed in Cura :

![Message adaptive](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/message-meshfix_union_all_remove_holes.jpg)
