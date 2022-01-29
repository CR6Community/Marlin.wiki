<h1 id="faq"> Frequently Asked Questions (FAQs) About Using the Community Firmware</h1>

Some frequently asked questions. Your question will most likely be answered here!

## How do I know if I have a Creality v4.5.2 or v4.5.3 motherboard?

- You can open your printer - the motherboard version found in the area between the stepper motor connectors and the connectors of the flat cables [as shown here](https://www.reddit.com/r/CR6/comments/k97r5d/creality_cr6_se_new_motherboard_v453/)
- If you have a CR-6 with a serial number before December 2020 (P202J*[month]*K[number]) you will have a v4.5.2 motherboard
- If your stock firmware was v1.0.3.7 or v1.0.2 you have a v4.5.2 motherboard
- If your stock firmware was v1.4.x you have a v4.5.3 motherboard

## I have a v1.1-ERA motherboard. What firmware do I flash?

All CF6 users on our Discord confirm to us that their system works correctly, after flashing the v4.5.3 firmware.  

## I don't want to open my printer. What happens if I install the firmware for the v4.5.3 motherboard on my v4.5.2 motherboard

No smoke - or at least, not due to the firmware. However, during homing the printer won't be able to read the optical sensor on the gantry. So it won't know when to listen to the strain gauge and may drive the nozzle into the print bed. 

## Does it matter if I flash the touch screen or motherboard firmware first?

No - you can flash in either order or you can flash both at once. Though, I advise to flash the touch screen first.

## I'm having trouble flashing the touch screen firmware / things aren't working / I'm seeing garbled or missing text

Try reflashing your touch screen firmware. Read [the flashing instructions](https://github.com/CR6Community/CR-6-touchscreen/blob/extui/src/README.md) *carefully*. The DWIN stock touch screen is *very* picky when it comes to SD cards. Sorry, we nor Creality can't change this.

## After flashing the touch screen it only shows a black display

This has occurred to some users while upgrading to either official or community firmware, but it is unclear why this happens. 

Make sure you haven't accidentally shorted the PCB of the touch screen when you attempted to flash it. Because the DWIN touch screen uses SRAM, it takes a while for the error condition to clear. Turn off the printer for 5 minutes or more and try reflashing the touch screen.

## I have leveling issues / my prints don't stick to the bed

Your Z-offset isn't the same as with a previous firmware due to leveling accuracy improvements.  

Also try cleaning your bed with hot soapy water. You may have touched it or it may just have accumulated too much filament residue.

## My nozzle is driven into the bed

Ensure the optical sensor is properly connected. You can verify this by running command `M119` from a serial monitor, blocking the optical sensor, and running the command again. You should see a difference in the output, regarding the `probe_en` endstop. 

A previous release of the community firmware was (incorrectly) tolerant of this sensor being connected incorrectly. On the v4.5.3 board it should be connected to port J2.

If your sensor is broken, [build the firmware yourself](https://damsteen.nl/blog/2021/01/08/how-to-compile-cr6community-marlin-with-vscode-platformio) with the option '#define PROBE_ACTIVATION_SWITCH` commented out.

## My printer reboots when printing (Creality v4.5.2 boards)

Make sure your SD card isn't corrupt. Also some v4.5.2 boards do not like some types of SD cards.

A small number of v4.5.2 boards also get overloaded by the more features that are enabled by the firmware. For most boards it isn't an issue, but some particular v4.5.2 boards are unstable. Nothing you can do, stock firmware for you only - or upgrade to a v4.5.3 or [a BigTreeTech SKR CR6 board](https://damsteen.nl/blog/2021/01/24/bigtreetrech-skr-cr6-review).

You can also try `CF[version]-cr6-se-v4.5.2-mb-no-watchdog-[date].zip` firmware, but be aware: if the firmware would freeze then there is nothing that prevents the printer from overheating. Use with caution!

## The temperatures go up/down/up/down while bed leveling

That is by design to improve bed leveling accuracy. You can turn that behaviour off by disabling "Better accuracy" in the leveling settings (not recommended).