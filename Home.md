Welcome to the Ender_3_Pro_BLTouch_Marlin_2.0.X wiki!

This repo contributes to the Marlin 2.0.x firmware. It is configured to work with an Creality Ender 3 Pro.

The Printer is configured as followed:

* Creality Silent Board V4.2.7
* Creality BLTouch connected to the BLTouch Connector
* BLV Linear Guide Kit
* Stock Extruder
* Z-Limit switch removed

All changes are listed in the readme.md

***

The following changes have to be done to the starting g-code of your slicer:

M140 S{material_bed_temperature_layer_0} ; Set Heat Bed temperature28
M105 ; Report Temps
M190 S{material_bed_temperature_layer_0} ; Wait for Heat Bed temperature

G28 ; Home all axis
G29 ; Bed Leveling

M104 S{material_print_temperature_layer_0} ; Set Extruder temperature
M105 ; Report Temps
M109 S{material_print_temperature_layer_0} ; Wait for Extruder temperature
G92 E0 ; Reset Extruder
G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
G1 X0.1 Y20 Z0.3 F5000.0 ; Move to start position
G1 X0.1 Y200.0 Z0.3 F1500.0 E15 ; Draw the first line
G1 X0.4 Y200.0 Z0.3 F5000.0 ; Move to side a little
G1 X0.4 Y20 Z0.3 F1500.0 E30 ; Draw the second line
G92 E0 ; Reset Extruder
G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
G1 X5 Y20 Z0.3 F5000.0 ; Move over to prevent blob squish

