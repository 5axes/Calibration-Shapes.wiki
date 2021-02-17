This is an elegant Bridge test. The initial design has been slightly modified to add the distance from the bridge on each branch.

[Bridge Spiral test](https://github.com/5axes/Calibration-Shapes/blob/master/models/BridgeTest.stl)

![Bridge Spiral test](https://github.com/5axes/Calibration-Shapes/blob/master/images/BridgeTest.jpg)

Licence for the Customizable Bridge test : [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/legalcode), Neon22 [https://www.thingiverse.com/thing:912248](https://www.thingiverse.com/thing:912248)

### Printing Conditions
     - Nozzle Size : 0.4
     - Layer Height : 0.2
     - Initial Layer Height : 0.2
     - Line Width : 0.4
     - Wall Line Count : 3
     - Top/Bottom Thickness : 0.8 mm
     - Enable Bridge Settings : True

**Printing Time = 45mn**

## Instructions

Print and observe the overhangs. Cura provides a number of ways with which to improve bridging. First of all check if the option **Enable bridge settings** is enabled. 

When configuring bridging to reduce sagging, consider the following adjustments:
* Reducing the **printing temperature** makes the thermoplastic more viscose, causing it to sag less.
* Reducing the **layer height** or the **line width** reduces the pressure with which the material is pushed out the nozzle. This by itself reduces sagging, but these lines also have a smaller heat capacity, making the fans on the print head more effective at cooling.
* Reducing the **print speed** reduces the pressure with which the material is pushed out the nozzle too. In this case the thermal capacity does not get reduced, but the fans will be blowing on the material longer, which also increases their effectiveness and reduces sagging. If the bridge settings are enabled, the printing speed of bridges can be adjusted separately. Reducing the **printing speed of bridging walls** is effective at improving sloping overhangs. Reducing the **printing speed of bridging skin**  is effective at reducing sagging in completely horizontal overhang areas. There is also a variant of this that adjusts the **speed for overhanging walls**. This setting will kick in even if the surface is not completely horizontal, allowing specific overhang printing speed for sloping walls only.
* Reducing the **flow rate** is similar to reducing the line width. This will reduce the pressure with which the material is pushed out as well as the thermal capacity, allowing the material to solidify faster. This setting can be adjusted as well for just the bridging areas, separately for the **bridge wall material flow** or the **bridge skin material flow**. Reducing the flow for large areas tends to produce gaps in the surface and a ragged look as well though, so visually the overhang might still look bad if this is adjusted. However the dimensional accuracy should be improved.
* Increase the **fan speed** to cool the material faster. This solidifies the material faster, preventing it from drooping down.
* Print the walls from **inside to out**. This will allow the outer wall to lean on top of the adjacent inner wall, which prevents it from falling down. This is most effective with a small **line width**.
