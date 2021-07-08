# Calibration Shapes

This plugin adds a menu in the Cura extensions to create some simple shapes to the scene (cube, cylinder, tube) used most of the time to create some fast test parts. The default size for all these shapes is 20 mm. It also offer the possibility to add standard calibration models.

![menu Extensions Calibration Shapes](https://github.com/5axes/Calibration-Shapes/blob/master/images/menu.jpg)

Calibration part
--

You can also load standard test  / calibration  part :

|    Wiki Page    |   Stl Model  |
|-----------------|*------------*|
| - [Calibration Cube XYZ](https://github.com/5axes/Calibration-Shapes/wiki/Calibration-Cube-XYZ) | [Calibration Cube XYZ](https://github.com/5axes/Calibration-Shapes/blob/master/models/CalibrationCube.stl) |

- [PLA  TempTower 220 - 180°C](https://github.com/5axes/Calibration-Shapes/blob/master/models/TempTowerPLA.stl)
- [PLA  TempTower 220 - 190°C](https://github.com/5axes/Calibration-Shapes/blob/master/models/TempTowerPLA190°C.stl)
- [PLA+ TempTower 230 - 200°C](https://github.com/5axes/Calibration-Shapes/blob/master/models/TempTowerPLA+.stl)
- [ABS  TempTower 250 - 210°C](https://github.com/5axes/Calibration-Shapes/blob/master/models/TempTowerABS.stl)
- [PETG TempTower 260 - 230°C](https://github.com/5axes/Calibration-Shapes/blob/master/models/TempTowerPETG.stl)
- [Retract Test part](https://github.com/5axes/Calibration-Shapes/blob/master/models/RetractTest.stl)
- [Retract Tower](https://github.com/5axes/Calibration-Shapes/blob/master/models/RetractTower.stl)
- [Junction Deviation Tower](https://github.com/5axes/Calibration-Shapes/blob/master/models/JunctionDeviationTower.stl)
- [Pressure Advance Tower](https://github.com/5axes/Calibration-Shapes/blob/master/models/PressureAdvTower.stl)
- [Bridge Spiral test](https://github.com/5axes/Calibration-Shapes/blob/master/models/BridgeTest.stl)
- [Support test](https://github.com/5axes/Calibration-Shapes/blob/master/models/SupportTest.stl)
- [Thin Wall Test](https://github.com/5axes/Calibration-Shapes/blob/master/models/ThinWall.stl)
- [Overhang Test](https://github.com/5axes/Calibration-Shapes/blob/master/models/Overhang.stl)
- [Flow Test](https://github.com/5axes/Calibration-Shapes/blob/master/models/FlowTest.stl)
- [Hole Test](https://github.com/5axes/Calibration-Shapes/blob/master/models/HoleTest.stl)
- [Tolerance Test](https://github.com/5axes/Calibration-Shapes/blob/master/models/Tolerance.stl)
- [Support Test](https://github.com/5axes/Calibration-Shapes/blob/master/models/SupportTest.stl)
- [MultiCube Test](https://github.com/5axes/Calibration-Shapes/blob/master/models/MultiCube.stl)

Bed Level : For this part the initial design is scaled to the bed size

- [Bed Level Calibration](https://github.com/5axes/Calibration-Shapes/blob/master/models/ParametricBedLevel.stl)

Multi-Extruder Calibration part

- Cube bi-color
- Cube calibration bi-color
- Extruder Offset Calibration

All the parts have been designed via OpenSCAD. OpenSCAD can be downloaded [here](http://www.openscad.org/downloads.html)

Postprocessing Scripts
--

Several postprocessing Scripts are included into the plugin to help the user to generate automaticaly the differents Towers.

- [RetractTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/RetractTower.py)
- [SpeedTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/SpeedTower.py)
- [TempFanTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/TempFanTower.py)

These scripts can be copied into the scripts directory via the function **Copy Scripts**. 
**After you have copied these scripts, you must restart Cura to see the scripts in the postprocessing scripts list.**

**Note :** Since Cura 4.9 don't need to copy the scripts in the scripts directory anymore. This function have been removed from the menu. 


Standard test part
--

- A cube
- A cylinder
- A tube


Define default size
--

The function **Define default size** gives you the possibility to change the default size for the standard primitives (cube/cylinder/tube).

![define default size](https://github.com/5axes/Calibration-Shapes/blob/master/images/size.jpg)

Using [Trimesh](https://github.com/mikedh/trimesh) function for simple shapes [creation](https://github.com/mikedh/trimesh/blob/master/trimesh/creation.py).

Help
--

This function should normaly redirect you on this Wiki.

