The new 3D Printer has been purchased, see [[this page|Creality CR-10 S4]] for more information!
---
http://reprap.org/wiki/Wilson_II

This is a design I like primarily because it tends towards rigidity.
And scaleablity (i.e. it is easily modified to increase build volume. Would use a Duet electronics board (or else something like a Pica) rather than a ramps. (Oh dual extruders would be nice).

**Pros:**
  * rigid design
  * large and heated build area
  * Pica board definitely an improvement on the RAMPS
  * active community
  * has kits available
  * can be used with SD cards

**Cons:**
  * Expensive
  * Bed-leveling solution not the best; may need tweaking (see [[http://community.reprapwilson3d.com/t/simple-tweak-improves-accuracy-of-z-probe-switch-video/897|here]])
  * Looks like higher-temp materials (PETG, Nylon) out of reach without hot end swap (see  [here](http://community.reprapwilson3d.com/t/e3d-v6-extruder-upgrade/964))
  * May be possible to expand the build area, but a cursory check of the forums hasn't revealed anyone's experience with this; could be uncharted waters
  * Still uses 8-bit Arduino knockoff on the main board; this isn't much of a downside, though, as many 3D printers will have this issue

One other thing to consider is that if you have a good moving cartesian system and you have made it rigid enough, one can change the "tool" (i.e.extruder) and substitute something else laser, router head, ink pin, scanner and have a multiple purpose machine that you can change the tool on and use for a different purpose. Not necessarily suggesting we do that initially but as a design goal, so we could do so later if desired.

http://www.instructables.com/id/Arduino-Controlled-CNC-3D-Printer/
illustrate this idea (not suggesting necessarily this as a candidate).
Here is a commercial device  which illustrates the idea (not suggesting this one because of cost).

Here's one on kickstarter
http://www.snapmaker.com/kickstarter-lead.html

Its very interesting however the build volume is a little small.
And they don't give details on the electronics module.

|Agree that modular tooling around a Cartesian robot would be nice, but there are limited devices that support this. In any event, Kickstarter 3D printers are not an option; many of them go under before production starts, and we would not be guaranteed a machine.|
|---|

As Brent has noticed the Ardunios (except perhaps the Due) are under
CPU powered, something more is needed that is why the Duet is of interest to me. The Ramps board also has other problems so an improved ramps (rambo, pica) to me is the minimum.


Most commercial machines don't seem to be value for the money except for improved software. One disadvantage of a commercial machine unless they  are of an open source design you are at their mercy for repairs, and upgrades.

|Depends on the community. Some commercial designs (like Monoprice's) have a thriving modding community.|
|---|

---


For the 3D printer, I would suggest the Monoprice Maker Select Plus 3D Printer ($399) or the Maker Select 3D Printer v2 ($318)


  * They both are compatible with ABS, PLA, XT Copolyester, PET, TPU, TPC, FPE, PVA, HIPS, Jelly, Foam, Felty
  * They have 7.9" x 7.9" x 7" build volumes
  * There is good community support (they are clones of Wanhao printers and there are many aftermarket upgrade parts and mods available)
  * Both have a 1 year replacement warranty and a a 30-day money back guarantee
  * They are compatible with Cura, Repetier-Host, ReplicatorG, and Simplify 3D
  * Both have USB
  * The Select Plus has a full size SD card slot and touchscreen
  * The Select V2 has a microSD card slot and a knob interface
  * Both come with heated build plates and have steel frames


----


I'm hesitant to share my opinion since I'm not very involved and don't know what the interest is like for the thermoformer. I'm not totally up to date on the status of equipment at the space. So FWIW, it looks to me like thermoformers are very expensive for a limited use case, more useful to commercial production. In other words, how much would it really be used? 


In contrast the 3D printer is a core technology, and the printers at the space previously were either very small or need committment and collaboration to have fully functional. The Mbot printer that was there is actually really decent mechanically other than a severely warped build platform. The support is not great, but if the controller has firmware available that is reliable and usable and supported by a usable software package it should do what most any printer you buy can do. 


At the $500 point, there are not many good sizable 3D printers with heated bed and dual extruders. At the $900 point, you can now get a FlashForge Creator Pro (Makerbot clone). https://smile.amazon.com/FlashForge.../dp/B00I8NM6JO
http://www.flashforge-usa.com/creator-pro/


I'm not the expert on software/firmware on these, in the past I just flashed Makerbot firmware and had the most success with their software. I spent my time printing and optimizing prints, not trying to get it to print. It looks like it probably can work with Sailfish but I haven't been able to confirm details.

----

I have several 3D printers in my classroom. They all were affordable or we could not have purchased them with the limited grant funds I could scrounge up. The following are what I have and know work well: Polar3d, M3d mini, Davinci duo 2.0 and a Davinci 1.0 All in one 3D printer Scanner. I do believe any of these with the exception of the M3d mini meets your requirements. I will say the M3d does a great job though but it's print size is small. Good Luck!