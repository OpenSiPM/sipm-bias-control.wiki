# Firmware installation

Installing firmware is a two stage process.  First you must install a bootloader, and then install the Arudino scketch used to control the bias generator.

## Installing the bootloader

Flashing the bootloader requires an ST-Link V2 programmer.  You can buy these inexpensively online:  https://www.amazon.com/gp/product/B00RYVLN4U/

### Setting up Adafruit Adalink to use the ST-Link

Unfortunately, this is complex on Windows. Adalink requires OpenOCD and python, so you'll need those both in addition to a libusb driver.

Step 1:  Install Python 2.7.x. There is a binary Windows/Mac release for Adalink, but it is ancient and doesn't support our device, so you need to run from Python. Check if you have the correct Python version installed by running 'python --version' in command line.

Step 2:  You might need to install click for Python 2.7 using pip (i.e. pip install -U click). Make sure you are using pip associated with Python 2.7 and that it downloads click 7.1.2.

Step 3:  Install OpenOCD 0.9.0 (https://github.com/OpenSiPM/sipm-bias-control/blob/master/openocd-0.9.0.zip)

Step 4:  Download Adalink python source from here: https://github.com/adafruit/Adafruit_Adalink

Step 5:  (Windows only)  Install the libusbK driver for the ST-Link using Zadig.  Go here and follow the directions:  https://github.com/pbatard/libwdi/wiki/Zadig

Step 6:  Download the bootloader binary:  https://github.com/OpenSiPM/sipm-bias-control/blob/master/firmware/bootloader/bootloader.bin

Step 7:  Plug in the ST-Link and hook the CLK, DIO, GND and RST pins on the ST-Link to the matching pins on the back of the bias board or the Pogo pins on the front, whichever are more convenient.

Step 7:  Use Adalink to install the bootloader.  From the adalink folder, run "python adalink.py -v atsamd21g18 -p stlink -b bootloader.bin 0".  The device should reboot and then show up as a "Trinket M0". Occasionally you may have to run this command twice to get it to recognize the device.

## Setting up the Arduino development tools

Download the Arudino development platform.  Then install the Adafruit board support package:  https://learn.adafruit.com/adafruit-arduino-ide-setup/arduino-1-dot-6-x-ide

From the board manager in the Arduino IDE, install an older version (1.7.3) of the "Adafruit SAMD boards" package. 
Also from the Arduino IDE, go to Tools>ManageLibraries, then find and install "FlashStorage".
Finally, download https://github.com/akuma6099/MCP47FEB and put this in your Arduino libraries folder.

At this point you should be able to select "Adafruit Trinket M0+" as your board, compile sketches and run them on the bias generator. 

## Updating the code

At this point, you can select the appropriate com port in the Arduino software, compile and upload.  The ST-Link programmer is only required if you corrupt the Arduino bootloader.
