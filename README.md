3D-Printed Custom Bluetooth Headphones
link to source cad files:https://cad.onshape.com/documents/3575bd83ca0da4c19674dd5e/w/742f138f3f034ec68f880ffc/e/225cbdc35adb2f2d9490a778?renderMode=0&uiState=6b2add4327b4fc995d8fb2ad
what This Project Is & How to Use It
This project is a pair of custom **3D-printed bluetooth headphones** built around a premade Qualcomm QCC3031 Bluetooth audio module. Because the shell, acoustic damping, and how the parts are laid out are custom-designed, i can mess around with the physical acoustics and hardware setup to get the sound i like.

The board should alredy have working firmware on it, so you shouldnt need to flash anything. I also have no experice coding so ideally i wouldnt have to since i dont really know how, though if some functionaly isnt working right i can try to figure it out and make it work.

1. Power on: Flip the main power switch, a spdt to turn the headphones on.
2. Pair: Put the QCC3031 module into pairing mode, you can do that buy holding the play and the vol+ buttons at the same time for 3 seconds, go into Bluetooth settings on your phone, tablet, or pc, and pick the headphones to pair
3. Listen and control: Once your connected, audio plays wirelessly through the drivers. Use the 4 buttons on the headphones for play pause volt + and vol- and plug in the usb C port  to charge it when the battery gets low, there should be a basic gui avalbile, use that to modify the differnt freqencies to your liking, i will definity take some time ot make some sound profiles for these when im done on the gui, will add those files in the repository when im done

How It Works (Audio, power & Control Overview)
Since im using a premade QCC3031 board with its per flashed software :

Wireless audio & DSP:** The QCC3031 module gets the Bluetooth audio stream from your device, decodes supported codecs,SBC AAC, and runs it through its built-in DSP, ewhich i think mean i dont need to code firmware , and that it alredy has a very basic gui and softare which can be used to contorl
Audio output path:The QCC3031 sends audio out through a wire to the left and right headphone drivers, the drivers should be 32ohm impedence, and either biocellose, titanium or gold plated, whatever is cheaperst at the time of cheackout, with the wires running through channels in the headband and earcups.
Power & controls:** A 2500mah 103450 3.7 v battery powers everything through a tp4056 chargin chip, and physical pushbuttons wired to the module's control/PIO pins handle power, pairing, and playback.

Why I Made It
I made these headphones because ive always wanted great audio quality—and past a certain point, good sound" is kinda subjective, Being able to pick my own Bluetooth chip, test different 3d-printed shell materials and earcup shapes, and tune internal damping with different infill patterns gives me way more control over the audio and the build itself. It's been super exciting designing all of this from scratch.

Project Media & Screenshots:
-------WILL ADD SOON
Full 3D Assembly with electronics link to onshape:
---------WILL ADD SOON IN PROGRess
PCB:
just using the premade qcc 3031 board
<img width="310" height="281" alt="image" src="https://github.com/user-attachments/assets/dfe3093f-727f-437f-ab90-842a2d919aac" />


Schematic or Wiring Diagram
<img width="1828" height="1033" alt="image" src="https://github.com/user-attachments/assets/c790b663-2cdf-4d9e-88a3-4dd1ae1c8385" />

3D Render (Kinda, Not Really)
<img width="1321" height="1006" alt="image" src="https://github.com/user-attachments/assets/292e2661-1de3-4e62-9988-7b9af70abc2b" />
<img width="849" height="763" alt="image" src="https://github.com/user-attachments/assets/18594f9e-fcc5-45f5-8e04-ad571cdaaabe" />
<img width="842" height="688" alt="image" src="https://github.com/user-attachments/assets/01a92c89-3993-4cb5-9089-fb70290729b6" />

extra Notes & Acoustic Tuning Ideas
Acoustic tuning: Different filaments, i will use filament but PETG ABS may have differnt ebtter aucostic properties, PLA is just cheapest , wall thicknesses thicker walls probablyt better so the sound dosent get mushy, but im not sure, and infill patterns, ideally the infill would be aas high as possible but also i want to keep them light and not cost too much to order, all these will change how sound bounces around inside and how the bass feels, the presets i will make will be for PLA with 4-5 thich walls and an infill of around 20-40%
