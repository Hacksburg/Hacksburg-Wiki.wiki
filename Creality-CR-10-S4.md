  * Specifications
      * **Build Area:** 400x400x400 mm (Roughly 15.75x15.75x15.75 inches)
      * Has a heated bed (heats slowly, max 75 C, see **Known Issues** section)
      * Can work PLA, ABS and other materials with upgrade
      * **Workflow:** Standalone, prints gcode via micro-SD card, can be connected to computer via USB
      * Marlin Firmware

  * G-code Production
      * STL is converted to GCode using a *slicer program* which produces GCode of slices of the modeling file for the 3D printer to print. The CR-10 can use any slicer that exports g-code; Cura, Slic3r, Simplify3D, etc. Cura sample profiles for the CR-10 can be found [here](https://drive.google.com/drive/folders/0B8YtcJJuU6QSUDFFTEdpUWRrMEE?usp=sharing). They may require some experimentation to tune perfectly.

## Printing on the CR-10

  - Use Cura or another Slicer to open your STL file.
  - Position the model on the virtual print bed (see known issues section), and make sure the scale and orientation are correct.
  - Make sure the extruder and bed temperatures are set properly (see below).
  - Make sure the slicer settings are configured properly.
  - Slice the file and save it to the micro-SD card
  - Insert the micro-SD card into the printer **Note:** The SD card goes into the printer upside down!
  - Navigate to "Print from SD card". You may need to refresh the list to find your file. **Note:** The display shows only the first 15 characters of the filename, so save your files accordingly.
  - Select your file and begin printing
  - In the event of a printing error, press the dial and navigate to **Stop Print** and wait for the printer to stop moving, then navigate to Prepare:Move Axis:Move Z:10 mm and turn the dial to move the extruder above the print bed.
  - After the print finishes, **wait for the bed to cool before removing it.**

| Material | Extruder Temperature | Bed Temperature |
| --- | --- | --- |
| PLA | 205 C | 50 C |
| ABS* | N/A | N/A |
| PETG* | N/A | N/A |

*These materials have not yet been tested. They may require modifications to the printer (enclosure, upgraded bed, etc) to be used. If you determine specifications and techniques for these materials, please add that information to the page.

Your filament may require some adjustment to these values, there are many calibration tools available on Thingiverse to help in this process

## Known issues
  - The bed heater is undersized and struggles to reach high temperatures
      - The temperature can be raised by insulating the bed with cork or high temp foam, building an enclosure, replacing the heater, or a combination of the above
      - Building an enclosure would also help with reducing distortion when printing larger models or when printing with ABS
  - The Y-axis is very heavy because it moves the bed, heater, and glass buildplate. If printing too fast, this can cause ringing or ghosting on the print surface and missed steps causing prints to fail
      - Reduce the Y-axis acceleration and jerk settings in the slicer, you can try an acceleration of 800 and jerk of 5 as a starting point
      - Replacing the buildplate with a lighter alternative, increasing the motor current, or increasing the size of the motor may also help
  - The build plate sags in the middle making it difficult to print large objects
      - Currently, pieces of aluminum foil have been stacked between the bed carrige and the glass build plate to bring the center up
      - A jack has also been printed to lift the center of the build plate, but is not in use
      - A thicker build plate may also help, but would possibly worsen the ringing seen in prints
      - A bed leving sensor could be added to perform mesh bed leveling