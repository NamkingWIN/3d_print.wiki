# Configuration for MKS-TS35 V2.0 working with klipper screen
I have read and followed by this [guide](https://github.com/willngton/3DPrinterConfig/blob/main/mks_ts35/mks_ts35_guide_archived.md) from [willngton](https://github.com/willngton). Unfortunately, this post base on the old OS (raspbian) so it does not work on the new OS (raspberry Pi os) anymore. Some steps will be change from this guide, and I will show you about it.

Lets begin...
Prepare your os on sdcard for raspberry pi with update and ready to work!
1. The very first step is the wiring for MKS-TS35-V2.0 and raspberry pi. We can do from the this [guide](https://github.com/willngton/3DPrinterConfig/blob/main/mks_ts35/mks_ts35_guide_archived.md)

![](https://github.com/willngton/3DPrinterConfig/blob/main/docs/images/mks_ts35_pinout_klipperscreen.png)

2. Edit your /boot/config.txt to enable the display over dtoverlays. This step also same the old guide 
`$sudo nano /boot/config.txt`

 * add bellow content to the end and save

>     hdmi_force_hotplug=1
> 
>     hdmi_cvt=hdmi_cvt=400 300 60 1 0 0 0
> 
>     hdmi_group=2
> 
>     hdmi_mode=1
>
>     hdmi_mode=87
>
>     dtparam=spi=on
>
>     dtoverlay=tinylcd35,rotate=270,speed=36000000,touch,touchgpio=23,fps=10

Reboot the raspberry pi and you will see your MKS-TS35 begin working (some lines on boot screen will appear). That is a good news!!! (make sure the wiring is done and right)

3. Install all applications for your printer: klipper, moonraker, klipper screen,... (or what ever you want) from [kiauh](https://github.com/th33xitus/kiauh)

Reboot raspberry and the wait for a minutes, the klipper screen will loaded. 

4. But now, the touch maybe work incorrectly. So you can rotate the touch by follow [these step](https://github.com/willngton/3DPrinterConfig/blob/main/mks_ts35/mks_ts35_guide_archived.md#touchscreen-touch-rotation) 

This configuration work well on my screen (rotate 90 degree clockwise)

>         Section "InputClass"
>
>             Identifier "libinput touchscreen catchall"
>
>             MatchIsTouchscreen "on"
>
>             Option "TransformationMatrix" "0 -1 1 1 0 0 0 0 1"
>
>             MatchDevicePath "/dev/input/event*"
>
>             Driver "libinput"
>
>         EndSection

Reboot rapberry pi again and check your touch screen.

5. Maybe you need to calibrate the touch, this also done by this [Touch Screen Configuration - Semi-automated, this will enable touch using ADS7846](https://github.com/willngton/3DPrinterConfig/blob/main/mks_ts35/mks_ts35_guide_archived.md#touch-screen-configuration---semi-automated-this-will-enable-touch-using-ads7846)

Thats all and gook luck!
