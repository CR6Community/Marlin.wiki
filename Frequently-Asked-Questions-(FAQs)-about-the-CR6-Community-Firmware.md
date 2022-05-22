
***

## The temperatures go up/down/up/down while bed leveling
![image](https://user-images.githubusercontent.com/36551518/162470386-fdb3c774-3bdc-4472-a652-4721bf7a669e.png)

Yep.
That is by design, to improve bed leveling accuracy. It impacts all probing activity.

You can turn that behaviour off by deactivating the "Better Accuracy" switch at the top of the Calibrate->Leveling->Leveling Settings screen (not recommended).

***

## How do I know if I have a Creality v4.5.2 or v4.5.3 or ERA1.1 motherboard?

- You can open your printer - the motherboard version is printed on the face of the board, as highlighted in the pictures below.
- IF you know that the motherboard in your printer was never replaced, then these guidelines may help you make a reasonable guess:
   - If you have a CR-6 with a serial number before December 2020 (P202J*[month]*K[number]) you will have a v4.5.2 motherboard
   - If your stock firmware was v1.0.3.7 or v1.0.2 you have a v4.5.2 motherboard
   - If your stock firmware was v1.4.x or higher, you have a v4.5.3 or 1.1 ERA motherboard
![4 5 2 mainboard_annotated](https://user-images.githubusercontent.com/36551518/162257740-e127402d-8512-4769-b223-45379f0c8396.png)
![4 5 3 mainboard_annotated](https://user-images.githubusercontent.com/36551518/162257804-8ad60c80-5942-4d10-9fb0-1f1588cabb02.png)
![era1 1 0 3_Layout](https://user-images.githubusercontent.com/36551518/162259301-2d5b5bdf-805c-48fa-a4d7-64a25cd79884.jpg)

And this is the BTT SKR CR6 motherboard, in case you have none of the above...

![image](https://user-images.githubusercontent.com/36551518/169708030-00480f84-a3f3-4a87-9c2e-c570f3c176fb.png)

***

## I have a v1.1-ERA motherboard. What firmware do I flash?

![image](https://user-images.githubusercontent.com/36551518/162474960-f50e6ec7-eb5a-4c7e-ae5b-f2b510c71799.png)

All CF6 users on our Discord confirm to us that their ERA-based system works correctly, after flashing the v4.5.3 firmware.  You do, however, need to ensure that the optical sensor is plugged into J705 on the ERA board.  Creality firmware seems tolerant of that sensor being connected to the socket J706, but the Community Firmware is not.  

***

## I don't want to open my printer. What happens if I install the firmware for the v4.5.3 motherboard on my v4.5.2 motherboard

No smoke - or at least, not due to the firmware. However, during homing the printer won't be able to read the optical sensor on the gantry, so it won't know when to listen to the strain gauge and may drive the nozzle into the print bed. 

You will see a "Heaters Failed" warning if you try to heat the bed or nozzle, because Creality changed which pins they connect the heaters to, after 4.5.2, and Marlin notices if the temperature readings don't increase when it turns a heater on.

pins_CREALITY_4.5.2.h reads:

* #define BOARD_NAME "Creality v4.5.2"
* #define HEATER_0_PIN                        PA1   // HEATER1
* #define HEATER_BED_PIN                      PA2   // HOT BED
* #define FAN_PIN                             PA0   // FAN
* #define PROBE_ACTIVATION_SWITCH_PIN         PC6   // Optoswitch to Enable Z Probe

pins_CREALITY_4.5.3.h reads: (same file apparently applies to the ERA board)

* #define HEATER_0_PIN                        PB14  // HEATER1
* #define HEATER_BED_PIN                      PB13  // HOT BED
* #define FAN_PIN                             PB15  // FAN
* #define PROBE_ACTIVATION_SWITCH_PIN         PB2   // Optoswitch to Enable Z Probe
* #define J1_PIN                              PA0
* #define J2_PIN                              PB2
* #define J3_PIN                              PA15
* #define J4_PIN                              PB12

***

## Does it matter if I flash the touch screen or motherboard firmware first?

No - you can flash in either order or you can flash both at once. You can also flash both at once, if you wish.
Until you have flashed both motherboard and display to the same release, though, the system will not work correctly.

***

## I'm having trouble flashing the touch screen firmware / things aren't working / I'm seeing garbled or missing text

Try reflashing your touch screen firmware. Read [the flashing instructions](https://github.com/CR6Community/CR-6-touchscreen/blob/extui/src/README.md) *carefully*. The DWIN stock touch screen is *very* picky when it comes to SD cards. Sorry, we nor Creality can't change this.

***

### The screen says "Bootloader May be Confused"

![image](https://user-images.githubusercontent.com/36551518/162478581-03f59683-a397-4a41-8c1e-c13e0438b17e.png)

If the motherboard does not communicate with the display while booting, and the display has been flashed with CF6.1, then this message screen may appear.
Alternatively, you may see the progress bar fill-up, but then the process freezes.
These events usually mean that the motherboard is having trouble reading the Master Boot Record or the firmware bin file on the SD card you are using to flash the motherboard. You may need to use a different SD card.

NOTE: This problem has occured for users who successfully used the SD card to flash the display but then had trouble flashing the motherboard.  Intermittent cards sometimes work, sometimes don't...

***

## After flashing the touch screen it only shows a black display

Four possible causes of this issue have been identified by our users:

1. The display was not running DGUS2 v3.5, after they flashed it
2. There was a loose socket in the display connector and a burned pin on the display PCB
3. There was a pinched broken wire in the display harness
4. The display was shorted to the frame, during the flashing process

***

### The CF6.1 display firmware bundled with the motherboard firmware only runs on DGUS2 v3.5. You may need the refactored DWIN_SET...

In June 2021, when CF6.1 was released, all CR6 printers were understood to be sold flashed and calibrated with DGUS2 v3.5 or less. The Touchscreen firmware was therefore bundled with a "kernel upgrade" folder containing three BIN files which ensured that the display OS was v3.5 when the firmware was installed.

In the first quarter of 2022, we began to hear of printers running and calibrated with DGUS2 v4.5 or higher. 
Then we learned that:
   1. Installing the DWIN_SET on DGUS2 v4.5 (i.e. not flashing the kernel upgrade files) resulted in a blank screen (clearly backlit, but no menu displayed.)
   2. Installing DGUS2 v3.5 on those displays caused problems because the v4.5 calibration was not compatible with the v3.5 OS. Users found that pressing the menu buttons did not activate the buttons.  The screen was touch-sensitive, but the printer menu was non-functional.

To resolve this problem, we have now published a refactored version of DWIN_SET and revised instructions.  The refactored version will run on all versions of DGUS2 v2.0 or higher, so no kernel upgrade files are required.

This video tutorial explains the issue and the solution: https://youtu.be/IdOybKu1nn8

***

### There may be Display connector issues (NOTE: This failure mode can also cause a display to flicker)

Pull-check the sockets in the display connector, to be sure they are locked in-place.
Take a close-up picture of the display connector header pins on the display PCB and zoom in to that, looking for any evidence of charring or discolouration.  Try lightly sanding those pins, then reconnect & test again for display operation.

***

### Check the display cable where it passes behind the drawer

![image](https://user-images.githubusercontent.com/36551518/162474053-7a3f53ea-7d15-4acb-bea0-1bd0d99dc04f.png)

This cable is sometimes trapped and pinched behind the drawer.

***

### Display shorted to the frame

If you shorted the display to the frame while flashing, the blank screen _may_ be temporary.  
Because the DWIN touch screen uses SRAM, it takes a while for the error condition to clear.  Turn off the printer for 5 minutes or more and try re-flashing the display.

***

## I cannot find the kernel upgrade files

![image](https://user-images.githubusercontent.com/36551518/162477264-1bab4256-917f-46b8-ad6e-857cfe92c47b.png)

![image](https://user-images.githubusercontent.com/36551518/162472235-4d4bab85-ba4b-43b8-9def-0c7a00c0dc10.png)

Make sure that the name of the .zip file you are using starts with: "CF6.1 - Final..."  If it doesn't, then you are looking in the wrong file.  Go here [https://github.com/CR6Community/Marlin/releases/tag/v2.0.8.1-cr6-community-release-6.1](https://github.com/CR6Community/Marlin/releases/tag/v2.0.8.1-cr6-community-release-6.1), scroll to the bottom, and download the correct file.

***

## I followed one of the flashing reference videos and they don't copy any kernel upgrade files...

Be aware that the videos we posted may have been recorded before version 6.1 Final was released.  As of version 6.1, flashing the kernel files to the display is NOT OPTIONAL, even if the folks in those videos don't do it.  [This video tutorial series](https://www.youtube.com/watch?v=Q6738aiEKkU&list=PLfDSKnF0RNcYDkxM5mYtyuvlTfMAMD-Nr) shows the correct way to find, copy and flash CF6.1-Final to your printer.

***

## I have leveling issues / my prints don't stick to the bed
There are two primary causes for this problem:

1. Your printer may not be configured correctly, to keep the nozzle at the correct distance from the surface of the print bed.
2. Your print bed might not be clean

***

### I think I have leveling issues
#### Your Z-Offset may be wrong

The Z-offset measured by CF6.1 may not be the same as with your previous firmware. 
  There is no assurance that 0.20mm - as recommended by Creality on their stock firmware - will be correct with the Community Firmware. 
  Use the Calibrate menu to measure the new Z Offset. The new value will be stored for you automatically.

***

#### Your Automatic Bed Leveling (ABL) system may not be working well.  

  One of the most significant differences between the Creality stock firmware and the Community Firmware is the starkly different design philosophy of the ABL function.
- The Creality firmware performs ABL with a series of rapid hard "knocks" to the bed. 
- The Community Firmware performs ABL with a series of slow soft taps, and with the Heaters cycled Off/On at each touch, to reduce electrical noise. (A behaviour you can switch off by deactivating the "Better Accuracy" switch at the top of the Calibrate->Leveling->Leveling Settings screen)

  Ideally, the difference between the actual Z position at which the nozzle strikes the bed and the Z position recorded at the point when the ABL system records the "bed-striking" event should be precisely equal to the Z-Offset value, every time.  When the Community Firmware development team began this project, they found that, instead, the Z Offset value on the stock printer tended to vary significantly, from one time to the next, which compromised both print adhesion and print quality.  The actual design of the ABL system has not been released by Creality. The CF6.1 developers have instead done their best to reverse-engineer its design and to hypothesize and anticipate its vulnerabilities to error. They then designed the Community firmware to make the best possible use of Creality's actual hardware/firmware design, treating it as a "Black Box" that they could not modify.  The CF6.1 developer's design decisions may be impacting your printer's performance.  Review each of these carefully, to see whether you might be having one of these known issues:
* You may have deactivated "Better (Probing) Accuracy"
* The Probe Activation Force may be too high

***

#### You may have deactivated "Better (Probing) Accuracy"

  To mitigate the risk that the ABL function might be compromised by Electro-Magnetic Interference (EMI) from the heaters and fans, the Community Firmware - by default - turns-off the heaters and the part cooling fan during each probing event. (The hot end cooling fan is not controllable, so that remains an unmitigated risk.)  

 To accommodate users for whom the impact of the heater cycling behaviour on the nozzle temperature is unacceptable, the Community Firmware includes a "Better Accuracy" button.  (Note: this setting impacts all probing activity  i.e. both Homing and ABL)
This behaviour can be switched off by deactivating the "Better Accuracy" switch at the top of the Calibrate->Leveling->Leveling Settings screen. The Developers caution that doing so may compromise the quality of your ABL mesh.

***

#### The Probe Activation Force may be too high

![image](https://user-images.githubusercontent.com/36551518/162486028-a8c7c636-cf12-4960-b081-a58b30bf45f9.png)
![image](https://user-images.githubusercontent.com/36551518/162486288-77c97acd-badb-4ff5-b7ab-e0e3ed522391.png)
_(Picture credits - @Sebazzz)_

The probe activation force may be too high, or there may be an unintended static force stressing the gauge.  
Our users often report that Creality deliver their CR6 printers with high probe activation forces (often 500-1000g or more), while CF6.1 users often find they need to reduce that activation force to ~150g to stop the probe from pushing the bed down at each probe point.  [This blog by Community Firmware Developer @Sebazzz](https://damsteen.nl/blog/2021/04/19/on-strain-gauge-leveling) explains why and how to tune the probe activation force to work better with CF6.1. (Note: this adjustment impacts all probing activity  i.e. both Homing and ABL)

These lighter activation forces can also make CR6 printers running the CF6.1 firmware more vulnerable to slight stress biases applied to the gauge sensor, through seemingly innocent practices like tie-wrapping the nozzle wire harnesses, or tying the Bowden tube to the wire harness.  Ideally, the measured Z-Offset value should still be  0.20mm, +/- 0.2mm.  If your Z Offset is varying significantly between measurements, then something about your system's physical configuration is putting a variable stress on the gauge, which may not have been noticeable on the Creality stock configuration of firmware and activation force.

If the measured ABL mesh values and/or the measured Z=0 (Home) value are higher than actual, the printer will try to print the first layer too high above the bed, resulting in poor adhesion and poor line separation, as if the Z-Offset was too high.  (It can also cause an incorrect Z-Offset measurement, which will have the opposite effect on the print. (i.e. Measured Z-Offset too high->prints too close to the bed.  ABL measurements too high->prints too far away from the bed.))  If probe measurements are lower than actual (e.g. if the probe is deflecting the bed downward before sensing the bed) then the printer will try to print too close to the bed, possibly even trying to gouge a track in the bed.  This effect is typically seen around the edges of the bed, since the center of the bed sits on the carriage and tends to resist deflection (as long as the eccentric nuts are correctly tightened.)

***

### My prints still don't stick to the bed

Sometimes, bad adhesion is just about cleanliness (or the lack thereof.)  A little bit of finger grease can go a long way, when heated to 50-70 degC.  Like oil in a frying pan, it does not stay only where you put it. Like the food in that pan, plastic will not stick to oil or grease.

Try cleaning your bed with hot water and dish soap. 

If your print bed is PEI or PEX, try roughing-up the surface with 000 steel wool or 1200-grit sandpaper.

If you are desperate, you might try an adhesion helper, like hairspray, glue stick, or one of the bespoke commercial products.

***

## My nozzle is driven into the bed

If Creality's "Black Box" ABL system on that breakout board is not sensing enough of a change from the strain gauge, it can drive the head down as far as the Marlin firmware is programmed to allow (2mm in the Community Firmware) before stopping. If the printer is not able to push the nozzle that far, the motor will just keep trying to lower the head further until you power-off the machine.  This behaviour has been known to press a dimple into expensive flexible print beds...    

1. Verify that the ABL system can detect the nozzle striking something (or vice versa)

To determine whether the Black Box is able to detect the nozzle striking the bed, try tapping on the nozzle with an allen key and watch the little blue LED on that break-out board.  If the LED flashes, then the system is working, move on to Check the Optical sensor.

2. Check that the optical sensor subsystem is working

* Ensure that the metal probe attached to the gantry is pointing straight down (some have been bent during shipping).
* Ensure that the metal probe descends in between the two short arms of the optical sensor before the nozzle reqches the bed. Some users have found that their nozzle encounters the bed before that metal tab descends into the optical sensor.  There is a printable mount on repositores like Thingiverse that allows you to mount the optical sensor higher, if required. (There's your clue that you are not the first to have this problem)
* Ensure that the optical sensor is properly connected. You can verify this by running command `M119` from a serial monitor, blocking the optical sensor, and running the command again. You should see a difference in the output, regarding the `probe_en` endstop. 

If the sensor is not working, and if you have one of the Kickstarter machines, those shipped with a spare optical sensor - try installing that.

If your optical sensor is broken and you have no spare, you can [build the firmware yourself](https://damsteen.nl/blog/2021/01/08/how-to-compile-cr6community-marlin-with-vscode-platformio) with the option '#define PROBE_ACTIVATION_SWITCH` commented out.

3. Update your firmware to version 6.1-Final

A previous release of the community firmware was (incorrectly) tolerant of the optical sensor being connected incorrectly. 
* On the 4.5.2 board, it should be connected to J1.
* On the v4.5.3 board it should be connected to port J2. 
* On the 1.1 ERA board, it should be connected to J705.

***
## I want to flash my printer back to Creality stock - how do I do that?

Creality does not include any DGUS2 kernel files in their distributions, but we have feedback from users that suggests this version of Creality stock firmware does run on the CR6 after flashing the printer with CF6.1-Final and the v3.5 kernel upgrade files:

https://img.staticdj.com/0169cd61ccd233c7ba9c501dec15228b.zip

CAUTION: There are multiple versions of firmware in that zip file 

The pair marked "9-language" version 2.1.0.8 have been confirmed to work with DGUS2v3.5 and a 4.5.3/1.1.0.3 motherboard. (ignore the .7z file in that folder.)
![image](https://user-images.githubusercontent.com/36551518/166966277-8df3cd09-08cb-4ff0-b1bc-81842e9f9d0d.png)


***
## My printer reboots when printing (Creality v4.5.2 boards)

Make sure your SD card isn't corrupt. Also some v4.5.2 boards do not "like" some types/brands of SD cards.

A small number of v4.5.2 boards also get overloaded by the more features that are enabled by the firmware. For most boards it isn't an issue, but some particular v4.5.2 boards are unstable. Nothing you can do, stock firmware only, for you - or upgrade to a CR-ERA v1.1.0.3 or, if you can still find one, [a BigTreeTech SKR CR6 board](https://damsteen.nl/blog/2021/01/24/bigtreetrech-skr-cr6-review).

You can also try `CF[version]-cr6-se-v4.5.2-mb-no-watchdog-[date].zip` firmware, but be aware: if the firmware does freeze then there is nothing that prevents the printer from overheating, with the watchdog timer function disabled. Use with caution!
