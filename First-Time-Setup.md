## Preparations

To get started with a assembled Open Book you will need to flash of the latest libros firmware to the Raspberry Pi Pico and supply the firmware with a bootstrap file for the first time it loads.

1. Download the latest [libros firmware](https://github.com/nvts8a/libros/blob/main/releases/libros-LATEST.uf2)
1. Download the [babel.bin](https://github.com/nvts8a/libros/raw/main/releases/babel.bin) bootstrap file
1. Using a **FAT32 formatted MicroSD card**, place the `babel.bin` file on it
1. _Optional-_ as well as [any book txt files](https://github.com/nvts8a/libros/tree/main/test/resources/short-stories) you may want to have on the device

## Flashing the Pico's Firmware

Here you will need to place the Pico on the Open Book into _BOOTSEL mode_ by holding down a button while you power cycle the Open Book, this section may look long, but that's just because I've listed three ways to power cycle the device, but any way you want to should work just as well.

1. Unmount and insert the **MicroSB card** into the Open Book
1. Put the **Pico** in _BOOTSEL mode_ by by performing one of the following methods to power cycle the device -
   1. With the **BOOTSEL Button (A)** on the **Pico** held down, _**do not release**_ until you perform one of the following to power cycle the device...
   1. ...with the **Power Switch (C)** in ON position (up towards the **Pico**), and the **USB Cable (D)** plugged into a computer, press the **Reset Button (B)**
   1. ...with the **USB Cable (D)** plugged into a computer, turn the **Power Switch (C)** from OFF to ON (up towards the **Pico**)
   1. ...with the **Power Switch (C)** ON (up towards the **Pico**), plug in the **USB Cable (D)** to a computer
   1. ...release the **BOOTSEL Button (A)**
1. If methods ii, iii, or iv was performed correctly- holding down and releasing the **BOOTSEL Button** after, you should now see a new _Mass Storage device mounted on your computer_ (like a flash drive) called `RPI-RP2`
1. Drag and drop `libros-LATEST.uf2` into `RPI-RP2`, the **Pico** will automatically detect the new file, power cycle, and boot

<p align="center"><img src="https://user-images.githubusercontent.com/6147298/233689032-d98f5df7-61f7-4d28-87d1-2128ab1556c6.jpg" width="250" /></p>

## First Time Boot

If done correctly, with the `babel.bin` file on the **MicroSD card**, you should see the following screen, only the first time - 

<p align="center"><img src="https://user-images.githubusercontent.com/6147298/233689007-2805c98b-d974-4f66-98fa-a1b824f24ee5.jpg" width="250" /></p>

Then finally, if left to complete on a correctly assembled device, you should now be at the My Library screen of your new Open Book

<p align="center"><img src="https://user-images.githubusercontent.com/6147298/233691134-51e53867-36b9-4f5a-8c10-d52b8855b87e.jpg" width="250" /></p>

You may now, if you wish, delete the `babel.bin` file from your **MicroSD card**. It is no longer needed.
