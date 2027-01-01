---
title: "Kumo"
github: "https://github.com/Rexaintreal/Kumo"
description: "A smart, expressive quadruped walking robot with ML and TTS, based on Sesame."
created_at: "2026-11-19"
total_time: "6.8h"
---


## January 1, 2027: The Hack Club "h" is on the top cover!
 
NEW YEAR NEW ME BUT OLD PROJECTS!! back to kumo :D last time i was tracing the logo by hand on the STL mesh. this time i switched to the Sesame STEP file, which has the whole robot and is way easier to edit
 
![Full Sesame assembly in Onshape](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad7.png)
 
the import wasnt smooth. one try failed with faulty geometry and the other one came in with errors, so i used that one
 
![Import notifications](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad8.png)
 
instead of tracing, i got the "h" from the logo SVG converted into a DXF and inserted it into a sketch. it came in HUGE the first time
 
![Logo way too big](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad9.png)
 
fixed the size, rotated it and placed it on the flat part of the top cover
 
![Logo placed on the cover](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad10.png)
 
then extruded it so it sticks out from the cover. happy with how it looks, skipping my name for now
 
![Raised h on the top cover](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad11.png)
 
### Getting the print quote

uploaded all 11 parts to Kura Prints (PLA, Lagoon blue, 0.2mm, 10% infill, 2 walls, supports only on the top cover). L3 and L4 got rejected for having 3 separate parts, so AI helped me clean them into single pieces. the top cover had some tiny loose bits from the import which got cleaned too

![L3 and L4 upload error](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/print_error.png)

quote is ₹232.23 for the parts + ₹94.21 delivery = **₹326.44**. added it to the BOM, so the new total is about $48.31 or ₹4521. not ordering yet

![Print quote](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/print_quote.png)

### Firmware

added the original [Sesame firmware](https://github.com/dorianborian/sesame-robot) by Dorian Todd (Apache-2.0) to the firmware folder. its already set to the S2 Mini pins (servos 1 2 4 6 8 10 13 14, OLED SDA 33 SCL 35), same as my schematic, so no code changes. not compiled or tested yet, will do that when i have Arduino IDE working and the parts
 
**Total time spent: 1.0h**


## December 21, 2026: Starting the 3D model, then taking a break from Kumo

i finally started the 3D model for Kumo and forgot to journal it, so this entry covers that and why i'm pausing the project right after.

### Importing the Sesame files

i imported the original Sesame STL files into Onshape: the three top covers (no ears, enclosed and cat), the bottom cover, the internal frame, the legs (L1 to L4 and R1 to R4) and a couple of the magnetic parts. 

![Sesame files imported into Onshape](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad1.png)

### Opening the top cover

STL files are meshes, so the cover is made of triangles instead of normal features. that's why the Features list only shows Import 1 and every surface is covered in triangle edges. 

![Top cover imported](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad2.png)

### Making a plane and adding the Hack Club logo

i made Plane 1 next to the cover so i'd have something to sketch on.

![Plane 1 added](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad3.png)

then i started Sketch 1 on that plane and inserted the Hack Club icon to see where the logo could go on the cover.

![Logo placed in the sketch](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad4.png)

i went through several versions of the image (icon-rounded, 2 and 3) before it looked right. it was inverted and upside down ig

![Logo on the top of the cover](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad5.png)

### Trying to trace the logo

i started tracing the "h" with a spline so it could turn into real geometry for the cover, but i didn't finish it. i was stopped mid way because i realized i needed to study and paused the thing

![Tracing the h](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/cad6.png)

### Where it stands

- BOM is done, except the 3D printing cost
- schematic is done and passes ERC with 0 errors and 0 warnings, exported as a PDF in the schematics folder
- 3D model: started. i imported the Sesame STLs into Onshape and began placing the Hack Club logo on the top cover, but it's not finished
- still to check once the battery arrives: the real battery specs and the connector pinout with a multimeter

![Kumo schematic](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema12.png)

### Why the 3D model is the hard part

I am confused between actually redesigning the whole body which is hectic and i am not very great at 3d modeling also the already provided original case and 3d files are great but we need to edit it based on our battery dimension and i wanted to make it differnet not just a copy like even adding some extra touch ups works yeah so um let's see i want the hackclub branding maybe my name idk ill figure it out this will take time

the printing will be done by a print on demand service in my city, so i'll need the CAD finished before i can get a quote.

### Taking a break

i'm taking a pause on Kumo because i have end sems till dec 22 and i'm also in the middle of another fabricate project, Amuleto, which has a birthday deadline on Jan 6. i'm not dropping Kumo, i'll be coming back to it in jan frs frs trust :pray

**Total time spent: 0.5h**


## November 29, 2026: Finishing the schematic and passing ERC

i Started at 2:30 pm and the goal was to finish the whole schematic today and it actually worked :D all the custom symbols were already done so this was mostly placing and wiring and then fighting with ERC

### Power section done

added GND and +5V on the buck output and put PWR_FLAGs on both nets so kicad knows they are powered on purpose. battery negative and the buck IN- also share the same GND with a junction dot

![Power section done](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema8.png)

### Standard libraries missing AGAIN

searched for GND and got nothing T_T same problem as the switch yesterday, kicad was only loading my own kumo library and none of the standard ones. this time i didnt make my own symbols and just added the power library by hand in the library manager using the KICAD10_SYMBOL_DIR path. did the same for the Connector library later for the pin headers. still dont know why it does this but it works now :pray

also pressed P instead of A when placing the S2 Mini and wondered why nothing showed up lol im new sorry heh, P is only for power symbols

### ESP32-S2 Mini hooked up

placed my S2 Mini symbol and connected 5V GND and 3V3 to the power nets. kicad matches power symbols by name so i didnt need any wire from the buck to the S2 Mini

![S2 Mini power](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema9.png)

### Servo headers

made one 3 pin header with signal on pin 1, +5V in the middle and GND on the bottom (same as the Sesame guide) then copy pasted it 7 times. at first all 8 had the same SERVO0 label which would have connected every servo to one pin so i renamed them SERVO0 to SERVO7. then i put the same labels on the S2 Mini pins, IO1 2 4 6 8 10 13 14 just like the Sesame firmware so i dont have to change any pins in the code

![Servo headers and labels](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema10.png)

### OLED

last connection, a 4 pin header with GND +3V3 SCL and SDA. SDA goes to IO33 and SCL goes to IO35. used 3.3V instead of 5V for the OLED so the I2C lines stay at 3.3V which is safer for the ESP32. need to check the pin order on the real OLED when it arrives because some modules put VCC first

![S2 Mini pin labels and OLED](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema11.png)

### Cleaning it up

drew dashed boxes around Power MCU Servo connectors and OLED and added some notes: set the LM2596 to 5.1V before connecting anything, battery pinout is provisional and switch the robot off while flashing over USB

![Full schematic](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema12.png)

### ERC

first run gave 3 errors but it was really just one problem. the GND wire next to the S2 Mini looked connected but wasnt landing on the pin end so the pin and the GND symbol were both floating. deleted the wire and drew it again and ERC came back with 0 errors and 0 warnings YAYYY

![ERC passed](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema13.png)

exported the schematic as a [PDF](https://github.com/Rexaintreal/Kumo/blob/main/schematics/kumo.pdf) and all the kicad project files are in the schematics folder

### 3D MODELING HELL YEAH!

schematic is done!! now i can start the 3D parts, still need to measure the real battery when it arrives and check the connector pinout with a multimeter

**Total time spent: 1h**

## November 28, 2026: Wiring the power section

After lunch break i continued working at 3 pm the custom symbols are ready so I moved on to putting the power section together yay :D

### WHERE IS SW_SPST??!

I couldn't find the standard `SW_SPST` symbol because the Switch library wasn't loading in this project (istg idk whats wrong with my kicad im new sowwy) soooooo instead of spending more time debugging the library setup i made a simple SPST switch symbol in my own `kumo` library.
It's just a box with two passive pins. I also had to move the reference and value labels because they were overlapping at first.

![Custom switch symbol](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema5.png)

### Putting things for power together

thenn i added the battery connector, switch and LM2596 buck converter to the schematic while keeping some space between them so there would be space for the wires

![Power section components](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema6.png)

### Wiring

i started with the battery input to the switch and then to the buck converter the battery negative line also needs to be connected to the buck converter's IN- pin without accidentally connecting to the switch
the battery connector pinout is still not final. I'll verify it with a multimeter once the battery arrives

![Power section schematic](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema7.png)
 
**Time spent this session:** 0.3h

---

## November 28, 2026: Starting the schematic and making custom symbols

Started the schematic today in KiCad :D! as kumo is hand wired on a protoboard/breadboard i only need a schematic no pcbs heh i started setting up the project in the schematics folder and filled in the title block with a credit to Sesame since the whole thing is based on it

![Title block](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema1.png)

### Librariess :cryin

It took me a while here kicad is a bit weird with libraries it constantly complained about how kumo as a library already exists and the symbol editor was not allowing me to create any symbols after some help with ai turns out it was in the global library and was set to a file location which never existed i deleted that and saved ti to project library!


### ESP32-S2 Mini symbol

I failed to find any symbol for it so i made my own with only the pins i actually use 10 GPIO pins on the left. IO1 2 4 6 8 10 13 14 are the servos same pins as the Sesame firmware uses for the S2 Mini so i can reuse their code without editing pins IO33 and IO35 are SDA and SCL for the OLED. 5V GND and 3V3 on the right

![S2 Mini symbol](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema2.png)

### LM2596 module

The buck converter is a ready made module so there is nothing inside to draw. Just a box with IN+ IN- OUT+ OUT-. Set all the pins to passive so KiCad does not complain about power pins later

![LM2596 symbol](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema3.png)

### Battery connector

JST SM 4 pin with BAT+ and BAT- and two unconnected pins. This pinout is a guess for now. I will check it with a multimeter when the battery arrives and fix the symbol if its wrong

![Battery connector symbol](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/schema4.png)


**Total time spent: 1.5h**


## November 27, 2026: Finishing the BOM and fixing the power supply

was really busy with practicals finally got time for kumo, The BOM was unfinished last time because the power supply was not sorted T_T so thats what i fixed today in the [BOM](https://github.com/Rexaintreal/Kumo/blob/main/BOM.csv) is done now except the 3D prints whihc will be added later

![Battery listing](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/battery.png)

### Power supply

sooo i picked a 7.4V 1000mAh 2S 145 00 pack with a Charging cable included so no separate charger needed ig its a bit weird as the listing has no reviews and 1000mAh seems too much for 14500 cells so i will check the real specs when i receive it The LM2596 buck stays and will be set to 5.1V with a multimeter before anything gets connected just to be safe :pray

### Connector

intiially i thought of an XH2.54 3 pin pigtail but the battery comes with a 4 pin SM plug so that would not even fit i swapped it for a JST SM 4 pin connector with wire Its only rated for about 1A so the main power path will use the thicker 22AWG silicone wire!

- Final total is about $44.82 or ₹4194

### Not in v1

alsoooo i am skipping the mic and speaker sadly :( for v1 so ML and TTS will come later and 3d printing will be done by a print on demand service in my city so i will get a quote once the CAD is ready!!!

**Total time spent: 0.5h**


## November 19, 2026: Project setup and file structure

Created the file structure and finalized the project scope and features created basic strucutre with all the folders and all made sure it fits well with fabricate sync structure

![Repo setup and project start](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/Journal1.png)

**Total time spent: 0.3h**

## November 20, 2026: Sourcing parts and making the BOM

Spent today picking all the parts for Kumo and putting them in the [BOM](https://github.com/Rexaintreal/Kumo/blob/main/BOM.csv). Its based on Sesame so i started from its parts list and changed stuff to fit my own features like ML and TTS

![Bill of materials](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/BOM.png)

### Brain and display

The brain is an ESP32-S2 Mini. Small with built in wifi and enough pins for all the servos and the screen

![ESP32-S2 Mini](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/esp32s2mini.png)

For the face i went with an OLED so Kumo can show different emotions while walking

![OLED display](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/oled.png)

### Motion and power

Legs run on servo motors, one for each joint

![Motor](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/Motor.png)

Servos pull a lot of current and the ESP32 needs a steady supply so there is a buck converter to bring the battery voltage down. Also added a switch to turn the whole robot on and off

![Buck converter](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/buckConverter.png)

![Switch](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/switch.png)

### Wiring

For connections i got a prototype board, header pins so stuff can be unplugged and terminal wire for the power lines

![Prototype board](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/prototypeBoard.png)

![Header pins](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/headerpins.png)

![Terminal wire](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/terminalWire.png)

Legs move all the time so the wires need to be soft. Silicone wire bends way easier than normal wire and wont snap after a lot of movement

![Silicone wire](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/wiresilicon.png)

### Small hardware

Screws for the body and servo mounts, heat shrink for solder joints and zip ties to keep the cables tidy

![Screws](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/screws.png)

![Heat shrink](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/heatshrink.png)

![Zip ties](https://raw.githubusercontent.com/Rexaintreal/Kumo/main/assets/zipties.png)

### Still unfinished

The BOM is not done yet Still need to fix the power supply and figure out the DC to DC connector setup. Once thats sorted i can start the CAD for the body and legs :3

**Total time spent: 1.7h**
