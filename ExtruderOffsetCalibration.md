STL Model parts : [Calibration Multi Extruder N°1](https://github.com/5axes/Calibration-Shapes/blob/master/models/nozzle-to-nozzle-xy-offset-calibration-pattern-a.stl) & [Calibration Multi Extruder N°2](https://github.com/5axes/Calibration-Shapes/blob/master/models/nozzle-to-nozzle-xy-offset-calibration-pattern-b.stl)

This model allow you to print a Calibration Multi Extruder part used to calibrate the X & Y Offset between 2 Extruder.

![nozzle-to-nozzle-xy-offset-calibration-pattern](https://github.com/5axes/Calibration-Shapes/blob/master/images/ExtruderOffsetCalibration.png)

Author : [rubienr](https://github.com/rubienr)

Original file : [nozzle-to-nozzle-xy-offset-calibration-pattern.scad](https://github.com/rubienr/cad/blob/master/creality-ender-5-plus/printer-test-objects/nozzle-to-nozzle-offset-calibration-pattern/nozzle-to-nozzle-xy-offset-calibration-pattern.scad)

Initial demand : [issues#15](https://github.com/5axes/Calibration-Shapes/issues/15)


Licence for the Calibration Multi Extruder: [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/legalcode)

## Printing Conditions
     - Nozzle Size : 0.4
     - Layer Height : 0.2
     - Initial Layer Height : 0.2
     - Line Width : 0.4
     - Wall Line Count : 3
     - Top/Bottom Thickness : 0.8 mm
     - Infill Density : 8%


**Printing Time = 7mn**


### Instructions

Two neighbouring paratmetrize-able combs where the center teeth are aligned. The one's teeth has an offset of *2mm* the others' teeth offset is *2.2mm* (same principle as the caliper). With that comb you can immediately spot the offset within a rage of *+/-2mm* by finding the teeth that perfectly match. Ideally its the two in the center.


### Arguments OpenScad File

* teeth_count number of teeth
* tooth_width width of one single tooth
* tooth_height height of teeth / comb
* tooth_length length of one single tooth
* teeth_gap space in between teeth
* comb_clearance comb to comb distance
* base_height comb base (optional), set to 0 to disable
* render_mode 0 ... all, 1 for nozzle 1, 2 for nozzle 2

![nozzle-to-nozzle-xy-offset-calibration-pattern OpenScad Script](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/nozzle-to-nozzle-xy-offset-calibration-pattern-openscad.png)
