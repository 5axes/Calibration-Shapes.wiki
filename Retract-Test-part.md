Test part used to test the retract settings. This model is different from the test part : [Retract-Tower](https://github.com/5axes/Calibration-Shapes/wiki/Retract-Tower). It is faster to print and allows to test only one set of parameters. With a thin and conical part the printing time will decrease with each layer. This test should therefore also allow you to test the influence of the parameters related to the **Minimum Layer Time**. 

[Retract Test part](https://github.com/5axes/Calibration-Shapes/blob/master/models/RetractTest.stl)

[SCAD Model Retract Test part](https://github.com/5axes/Calibration-Shapes/blob/master/models/RetractTest.scad)


![Retract Test part](https://github.com/5axes/Calibration-Shapes/blob/master/images/RetractTest.jpg)


### Printing Conditions
     - Enable Retraction : True
     - Nozzle Size : 0.4
     - Layer Height : 0.2
     - Initial Layer Height : 0.2
     - Line Width : 0.4
     - Wall Line Count : 3
     - Top/Bottom Thickness : 0.8 mm
     


**Printing Time = 7 mn**

## Instructions

Print the part and check if you have some strings on your part. If it's the case try to use the [retract tower](https://github.com/5axes/Calibration-Shapes/wiki/Retract-Tower) to find the right settings. You could also try to change in CURA directly the parameters to find the best settings to suppress this strings. The most important parameters you should check in your slicer to minimize the stringing are the following:

- Temperature
- Retraction distance
- Retraction speed

Temperature is a vital factor and probably one of the 5 most important settings in your profile. If you have a lot of stringing you are almost certainly melting at too high a temperature. Remember that all materials have a range of temperatures in which they can be printed, so try lowering the temperature and bringing it closer to the lower limit recommended by the manufacturer. 

If you are already using a very low temperature and still have stringing, check the following points :

 
* While it is not possible to “suck” plastic out of the nozzle, as no negative pressure can be created, it is possible to minimize the pressure on the nozzle by pulling the filament out of the hot zone of our hotend. The shrinkage distance is very dependent on our printer, as both the melter and extruder and the type of extrusion (direct or bowden) must be considered. Most bowden printers perform well with a shrinkage value between **3 mm and 6 mm**, and direct extrusion printers between **0.5 mm and 2 mm**.

* The speed of retraction is another important factor, as the higher the speed the lower the stringing. This speed will depend on the motor of our extruder and also on the type of extrusion. Generally values between **40 mm/s and 60 mm/s** usually works fine.