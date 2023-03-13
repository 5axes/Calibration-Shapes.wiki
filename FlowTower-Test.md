This part is used to print a tower, printed with a different flow percentage setting for each floor. To help you to change these flow a postprocessing script is provided in this Plugin to easily define this tower.

[FlowTower](https://github.com/5axes/Calibration-Shapes/blob/master/models/Flow-tower-04x02.stl)

[SCAD Model FlowTower](https://github.com/5axes/Calibration-Shapes/blob/master/models/Flow-tower-04x02.scad)


![Flow Tower](https://github.com/5axes/Calibration-Shapes/blob/master/images/flow_tower.jpg)


Based on a design proposed by Alexander Sudarkin, freely adapted by 5@xes  2020. Licence for the TempTower : [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/legalcode), [https://www.thingiverse.com/thing:4179047](https://www.thingiverse.com/thing:4179047)


Associated Postprocessing Script
--

[FlowTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/scripts/FlowTower.py)

Settings in the script for a Layer Height : 0.2 (Initial Layer Height : 0.2)

![Settings Script TempTower PLA](https://github.com/5axes/Calibration-Shapes/blob/master/images/Reglage_Script_FlowTower.jpg)

### Note

After the use of the Postprocessing Script, **don't forget to remove it for your next project !**

## Printing Conditions
     - Nozzle Size : 0.4
     - Layer Height : 0.2
     - Initial Layer Height : 0.2
     - Z Hop When Retracted : True
     - Line Width : 0.4
     - Wall Line Count : 3
     - Top/Bottom Thickness : 0.8 mm
     - Enable Bridge Settings : True
     - Use adaptative layers : False
     - Support : None
     - Print Thin Walls : True
     
Note : As a hight percentage of Flow can produce a friction between the nozzle and the part, it is recommended to use the option ***Z Hop When Retracted*** to avoid the risks of detachment of the parts during the printing of the tower.

**Printing Time = 2h55mn**

![Flow Tower Result](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/FlowTower/result000.jpg)

## Results
The goal is to choose the right flow percentage.

Print the test part. After printing remove every component one by one, remove the support test and try to plug the pin into every cube made at the same Flow percentage. Those that can be plug together will show you that flow is the right one.

![Flow Tower Result](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/FlowTower/result003.jpg)

The ability to disassemble the elements will also give you an idea of the correct flow rate setting to use. On the picture above we can see that the elements with a flow rate higher than 106% are difficult to detach. We can conclude that this setting will not be suitable for our prints.

By trying to assemble the paired elements you will be able to evaluate for which flow rate you get the best setting.
![Flow Tower Result](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/FlowTower/result001.jpg)

You can also measure the thicknesses for the different pins and validate for which flow you get the right thickness (4mm)
![Results table](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/FlowTower/001.jpg)

We can see on this graph that the most accurate value is obtained for a flow at 100%. The printer and the profile are therefore well adjusted.

![Graphic](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/FlowTower/002.png)




## Notes

Check that the option **Use Adaptive Layer** is not active. Since the release 1.2.4 when a Tower Model is used, the plugin check if this parameter is not set. If the parameter is set to true then the value is changed and a message is displayed :

![Message adaptive](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/message-adaptive.jpg)

This model have been designed to be print with a 0.4 Nozzle. In order to be sure to print the support already integrated in the model the option **Print Thin Walls** must be **active**. To avoid any issue concerning this This parameter is automaticaly activated. To inform the user of this modification an error message is displayed in Cura :

![Message ThinLayer](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/message-fill_outline_gaps.jpg)
