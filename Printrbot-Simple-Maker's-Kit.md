  * Specifications
      * **Build Area:** Roughly 4x4x4 inches
      * Can work PLA and ABS (has heated bed)
      * **Workflow:** Connected to computer with Cura 2.4 series slicer.
      * Portable; can run on battery power
          * Requires at least 12V @ 4A for running without heated bed
          * Running the heated bed on battery power has **not** been tested and is not allowed at present.
  * GCode Production
      * STL is converted to GCode using a *slicer program* which produces GCode of slices of the modeling file for the 3D printer to print. The best slicer for the Printrbot is [Cura](http://wiki.ultimaker.com/Cura), which is preinstalled on the computer. 

## Printing on the Printrbot

  - Use Cura or another slicer to open your STL file.
  - Position the model on the virtual print bed, and make sure the scale and orientation are right.
  - Make sure the extruder and bed temperatures are set properly (see below).
  - Click the print button. Make sure the bed is clear, then click **Print**.
      - If there's a save icon where the print icon should be, there's a connection issue with the 3D printer; check the USB cable and press the reset button on the 3D printer controller board (located on the underside of the printer, below the print bed).
  - In the event of a printing error, click **Cancel** and wait for the printer to stop moving, then click the tool up button to move the tool above the print bed.
  - After the print finishes, **wait for the bed to cool before removing it.**

| Material | Extruder Temperature | Bed Temperature |
|---|---|---|
| PLA | 210 C | 70 C |
| ABS | 230 C | 110 C |