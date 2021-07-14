**Author** : [dotdash32](https://github.com/dotdash32)

Sample part to test support structures.


This part is designed to allow simple testing of support structures. It has four arms, which each test a different aspect of the support structure. It is designed to help dial in support settings to save to your profile.

[Support Test](https://github.com/5axes/Calibration-Shapes/blob/master/models/SupportTest.stl)


[SCAD Support  Test Model](https://github.com/5axes/Calibration-Shapes/blob/master/models/SupportTest.scad)


![Support Test](https://github.com/5axes/Calibration-Shapes/blob/master/images/SupportTest_SCAP.jpg)

### Geometries

All tests are pushed away from the central support tower, and are dropped below the roof. This means that without support, the print will fail. Since the parts start printing in mid-air, bridging abilities will not affect part quality.

- Floating Sphere
 - A hemisphere to test supports on complex curved surfaces.

- Floating Cube
 - A cuboid to test supports on larger flat surfaces.

### Support Placements
Two arms have a small platform below them. This aids in bed adhesion, but also allows testing of support on top of the model.

- Touching Buildplate
   - Two arms that have nothing below them, support material is built from the bed directly up to the structure.

- Everywhere
  - Two arms with an enlarged shadow of below them. Support material must either come in from the sides (tree), or be built on top of the existing model. This aims to test how well the support works on top of the model, both adhesion and removal.
  - Underneath the cube, there is a flat section. This tests support between two flat surfaces, which is the easiest to clean up.
  - Underneath the sphere is another sphere, a complex surface above and below.

Overall, the supports go in increasing difficulty:

<table role="table">
<thead>
<tr>
<th></th>
<th>Support Attachment</th>
<th>Supported Model</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Buildplate Based</td>
<td>Flat Bottom</td>
</tr>
<tr>
<td>2</td>
<td>Buildplate Based</td>
<td>Curved Bottom</td>
</tr>
<tr>
<td>3</td>
<td>Flat Top</td>
<td>Flat Bottom</td>
</tr>
<tr>
<td>4</td>
<td>Curved Top</td>
<td>Curved Bottom</td>
</tr>
</tbody>
</table>


### Printing Conditions


![Cura image](https://github.com/5axes/Calibration-Shapes/blob/master/images_result/SupportTest_Cura.jpg)

	- Nozzle Size : 0.4
	- Layer Height : 0.2
	- Initial Layer Height : 0.2
	- Line Width : 0.4
	- Wall Line Count : 4
	- Top/Bottom Thickness : 0.8 mm
	- Generate Support : True
	- Support Structure : Normal
	- Support Placement : Everywhere


Beyond enable support, you must figure out what support settings work best for your printer and filament.

This test is explicitly designed for Normal support structure, but will work for Tree supports to an extent. Tree Supports need to have a very shallow angle in order for them to test Everywhere placement. Tree placement is also slightly harder to predict, so the shadows would need to be much larger to always be on top of the model, and the support is less likely to be isolated between each test section.

**Printing Time = 1 hr 0 min** (single extruder)

**Printing Time = 40 min** (dual extruder, does not include toolchanges)