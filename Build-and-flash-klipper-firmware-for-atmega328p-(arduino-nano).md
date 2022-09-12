My plan is using Arduino nano to control the V0 simple display . Because I can not make the V0 simple display work well with my skr mini v1.1 also raspberry pi zero2 and 3b+. Its also show the screen well after booting but if the printer do some things, the display will cause the mcu (host from raspberry pi or skr mini) overload and klipper will be shutdown. I dont know whats happend and cant find out reason of this. 

Thats why I want to use arduino nano to control this display.

Here are my steps to make the arduino work with klipper:
## 1. Update the bootloader for your arduino nano. 

I use [optiboot](https://github.com/Optiboot/optiboot).
You will need the usbasp device to flash bootloader for nano ( That I used same [this](https://www.aliexpress.com/item/1005001870199876.html?spm=a2g0o.search0304.0.0.31886f71LABLjU&algo_pvid=9574113b-e3ba-4970-821d-cff6148566ed&algo_exp_id=9574113b-e3ba-4970-821d-cff6148566ed-5&pdp_ext_f=%7B%22sku_id%22%3A%2212000017952210589%22%7D&pdp_npi=2%40dis%21VND%2196209.0%2176920.0%21%21%21%21%21%40210318c916629553151083631eab4f%2112000017952210589%21sea))

Make sure you connect the arduino nano and uspasp over iscp pins on arduino nano right. This image below provide you all pins on arduino nano (include iscp pins)

### Arduino nano pinout
![](https://www.avrfreaks.net/sites/default/files/nano_0.png)

Now, Flashing bootloader by follow this [this](https://www.electronics-lab.com/burning-the-bootloader-on-atmega328-using-usbasp-programmer/) and [this](https://www.instructables.com/USBASP-Installation-in-Windows-10/) or view on the summary on bellow:

All we need:

     1. AVRdude software (flash tool) --> [Link](http://download.savannah.gnu.org/releases/avrdude/)

     2. Zadig (install the usbasp driver) --> [Link](https://zadig.akeo.ie/downloads/)

### First thing is install driver for usbasp: open Zadig application and following images below

![](https://content.instructables.com/ORIG/FPR/189O/K4Z238ST/FPR189OK4Z238ST.png?auto=webp&frame=1&fit=bounds&md=43783153729bc61dd3eef78f6022bdf2)

![](https://content.instructables.com/ORIG/F9S/62CZ/K4Z238SU/F9S62CZK4Z238SU.png?auto=webp&frame=1&fit=bounds&md=07b4cd69a5f0463cbb2ef95fb9f3e297)

![](https://content.instructables.com/ORIG/FEL/QVG4/K4Z238SV/FELQVG4K4Z238SV.png?auto=webp&frame=1&fit=bounds&md=096caabf56478fdb2b9de567be64ba75)

![](https://content.instructables.com/ORIG/F1R/ITRH/K4Z238SW/F1RITRHK4Z238SW.png?auto=webp&frame=1&fit=bounds&md=6205628fc991da119527d1cec7bb0f93)

![](https://content.instructables.com/ORIG/F5O/0P4E/K4Z23B19/F5O0P4EK4Z23B19.png?auto=webp&frame=1&fit=bounds&md=350c4d424bd23c6af071a3bf2efbacbc)

### Flashing time: open AVRdude application and follow at below

![](https://www.electronics-lab.com/wp-content/uploads/2018/03/Avrdude-USBasp.png)

![](https://www.electronics-lab.com/wp-content/uploads/2018/03/Avrdude-USBasp2.png)

![](https://www.electronics-lab.com/wp-content/uploads/2018/03/Avrdude-USBasp3.png)

![](https://www.electronics-lab.com/wp-content/uploads/2018/03/Avrdude-USBasp4.png)

![](https://www.electronics-lab.com/wp-content/uploads/2018/03/Avrdude-USBasp5.png)

OK, now you have a arduino nano with new bootloader

## 2. Build firmware for atmega328p (arduino nano)

You can follow the guide from klipper website to build firware. I use 16Mhz for clock

Recently, the bullseye based distributions OS will cause the error when compiled the firmware that look like below:

     ...

     Linking out/klipper.elf 

     /usr/lib/gcc/avr/5.4.0/../../../avr/bin/ld: out/klipper.elf section  .data' will not fit in region `text' 

     /usr/lib/gcc/avr/5.4.0/../../../avr/bin/ld: address 0x800bc7 of out/klipper.elf section `.bss' is not within region `data' 

     /usr/lib/gcc/avr/5.4.0/../../../avr/bin/ld: address 0x800bc7 of out/klipper.elf section `.bss' is not within region `data' 

     /usr/lib/gcc/avr/5.4.0/../../../avr/bin/ld: region `text' overflowed by 1598 bytes 

    collect2: error: ld returned 1 exit status 

Please fix by [this guide](https://github.com/Klipper3d/klipper/issues/4938#issuecomment-1094246978)

After that, you can compile the firmware successfully.

Next step, flash firmware to arduino nano: just do by this code

      `make flash FLASH_DEVICE=/dev/serial/by-id/usb-1a86_USB2.0-Serial-if00-port0`

Attention: change the id according to your board ( use "ls /dev/serial/by-id" to check).

Check the id of your board and implement to printer.cfg to import mcu(atmega328p) to your printer

You can use port pin mapped from arduino nano from [the image upper](https://github.com/NamkingWIN/3d_print/wiki/Build-and-flash-klipper-firmware-for-atmega328p-(arduino-nano)#arduino-nano-pinout) to config your pin on cfg file.

Thats all and good luck!  
