
***

## The temperatures go up/down/up/down while bed leveling
![image](https://user-images.githubusercontent.com/36551518/162470386-fdb3c774-3bdc-4472-a652-4721bf7a669e.png)

Yep.
That is by design, to improve bed leveling accuracy. It impacts all probing activity.

You can turn that behaviour off by deactivating the "Better Accuracy" switch at the top of the Calibrate->Leveling->Leveling Settings screen (not recommended).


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
## My printer reboots when printing (Creality v4.5.2 boards)

Make sure your SD card isn't corrupt. Also some v4.5.2 boards do not "like" some types/brands of SD cards.

A small number of v4.5.2 boards also get overloaded by the more features that are enabled by the firmware. For most boards it isn't an issue, but some particular v4.5.2 boards are unstable. Nothing you can do, stock firmware only, for you - or upgrade to a CR-ERA v1.1.0.3 or, if you can still find one, [a BigTreeTech SKR CR6 board](https://damsteen.nl/blog/2021/01/24/bigtreetrech-skr-cr6-review).

You can also try `CF[version]-cr6-se-v4.5.2-mb-no-watchdog-[date].zip` firmware, but be aware: if the firmware does freeze then there is nothing that prevents the printer from overheating, with the watchdog timer function disabled. Use with caution!
