This electronic limit switch employs a [Microchip PIC10F200](http://ww1.microchip.com/downloads/en/DeviceDoc/41239D.pdf) microcontroller to monitor inputs and control the relay.

To compile and flash the firmware, you’ll need:

- [MPLAB X IDE](https://www.microchip.com/en-us/tools-resources/develop/mplab-x-ide) (v6.0 or later recommended)
- [XC8 Compiler](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers/xc8) (v2.40 or later)

To program the PIC10F200 microcontroller, use MPLAB IPE provided by Microchip. 

- Connect the programmer (such as [PICkit 3](https://www.microchip.com/en-us/development-tool/pg164130) or [PICkit 4](https://www.microchip.com/en-us/development-tool/pg164140)) to the target device and open [MPLAB IPE](https://www.microchip.com/en-us/tools-resources/production/mplab-integrated-programming-environment). (This microcontroller can be programmed using programming pads on the PCB or a [SOT23 ZIF programming adapters](https://s.click.aliexpress.com/e/_oEeYRPW).)

[[images/ICSP-pinout.png]]

- Select the correct MCU (PIC10F200) and programmer/debugger from the MPLAB IPE dropdown menus. 
- Load the generated .hex file from the `dist/` folder.
- Click *Connect* to detect the device.
- Press *Program* to flash the firmware. 