## You need to make an informed decision about whether or not to flash DGUS2 v3.5 kernel upgrade files to your display.

We detailed why it is important, in [How To Flash Firmware to the CR6 printer](https://github.com/CR6Community/Marlin/wiki/How-To-Flash-Firmware-to-the-CR6-printer/).

The easiest way to find the current DGUS2 version is to flash an EMPTY DWIN_SET folder to the display.

We demonstrate the process in [this video](https://youtu.be/5u8kVhSlv5M)

### Here's how it's done:
1. Find a microSD card
2. Partition the card per the Master Boot Record (MBR) standard (DOS mode on a MAC) (GUID Partition Table (GPT) will not work with the display.)
3. Format the card to FAT32, with 4096 allocation unit (sector) size. (This requires a partition size of 16GB or less)
4. Create an EMPTY directory in the root of the card, named DWIN_SET
5. With power off, insert that card into the microSD slot on the display PCB (You'll need to take the back off the display case, to find it.)
6. Taking care not to short the PCB to anything, switch power on.
7. If the display can read your card, the screen will turn blue, the version number of DGUS2 OS currently installed on your display will be written in white across the top of the screen. (Write that down or take a picture, for future reference.)
8. You can ignore the other info on the screen.
9. Power-off
10. Remove the microSD card
11. Either:
* put the display case back together, if you need to take a time-out, or 
* continue to the next steps, if you now intend to flash the Community Firmware.

### EXAMPLE:
Here is an example of a replacement display which arrived from an online vendor, in a Creality box, with no documentation:  
  
<img src="https://user-images.githubusercontent.com/36551518/229612057-d7a48e1f-7fd4-4a66-9c2b-45bb6e7400aa.png" width="300">
    
DGUS2 v1.4 happens to be the version of DGUS that was installed on the Kickstarter printers.  It is quite out of date, now, but it is still bundled in with the 17 May 2020 (Kickstarter) firmware on [the Creality Google Drive.](https://drive.google.com/drive/folders/10-Np-x-ZU_1rkUA9M2IH99KnLTq3AZGd).  
It is also available in the September 2020 v1.0.2 firmware downloadable from [https://forums.creality3dofficial.com/download/cr-series/cr-6-se/](https://forums.creality3dofficial.com/download/cr-series/cr-6-se/) 


### NOTE: If you did not know this before, you just learned something very important about DWIN_SET and DWIN displays:

Although the displays do have a serial interface connected to the mainboard, some programming of DWIN displays can ONLY be done by loading something into a folder called DWIN_SET on a USB card and "flashing" that content to the display, by cycling power ON.

The display bootloader is actually programmed to look in the root directory of the card for that folder, by that exact name, including the capitalization. It will ignore everything else on the card.
