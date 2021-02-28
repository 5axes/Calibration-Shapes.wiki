Several postprocessing Scripts are included into the plugin to help the user to generate automaticaly the differents Towers.

- [RetractTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/RetractTower.py)
- [SpeedTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/SpeedTower.py)
- [TempFanTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/resources/TempFanTower.py)

These scripts can be copied into the scripts directory via the function **Copy Scripts**. After the next start the scripts must be visible in the Postprocessing scripts list.

![Adding script](https://github.com/5axes/Calibration-Shapes/blob/master/images/plugins.jpg)


## TempFanTower.py

Description:  postprocessing-script to easily define an Temptower and not use 10 changeAtZ-scripts

 The default values are for this temptower PLA model [PLA TempTower 220 - 180°C](https://github.com/5axes/Calibration-Shapes/blob/master/models/TempTowerPLA.stl) . (With a layer height of 0.2 mm)

- Possibility to define also a Fan Tower , Fan percentage speed indicate with semi-colon as seprator

![TempFanTower.py](https://github.com/5axes/Calibration-Shapes/blob/master/images/tempfan.jpg)


![PLA Tower 220-180°C](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/platower-stl.jpg)


![TempFanTower settings](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/tempfantower.jpg)


![Change Layer Offset](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/TempFanLayer5.jpg)

![Change Layer](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/TempFanLayer53.jpg)

# Note

**After the use of the Postprocessing scripts, don't forget to remove it for your next project !**
