STL Model parts : [Cube Calibration Ext Bi-Color](https://github.com/5axes/Calibration-Shapes/blob/master/models/HollowCalibrationCube.stl) & [Cube Calibration Int Bi-Color](https://github.com/5axes/Calibration-Shapes/blob/master/models/HollowCenterCube.stl)

This model allow you to print a calibration cube in Bi-Color Mode 

![CalibrationCube](https://github.com/5axes/Calibration-Shapes/blob/master/images/CubeCalibrationBiColor.jpg)

Default size of the standard cube is 20x20x20mm.

Licence for the standard calibration cube: [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/legalcode)


## Printing Conditions
     - Nozzle Size : 0.4
     - Layer Height : 0.2
     - Initial Layer Height : 0.2
     - Line Width : 0.4
     - Wall Line Count : 3
     - Top/Bottom Thickness : 0.8 mm
     - Infill Density : 8%


**Printing Time = 37mn**

# Instructions

The plugin should normaly associate to the exterior cube the Extruder 0 and for the interior Extrudor 1 if the current machine is a Multi-Extruder machine configuration.

First step associate the right extruder to the right "Cube". Then to be sure to get the inner cube in the right position, **Merge** both element ( Select the elements and use the shortcut Ctrl+Alt+G)

![Both element merged](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/CubeCalibrationBiColorMerged.jpg)

![Slicing result in Cura with Bi-Color mode](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/CubeCalibrationBiColorResult.jpg)