## Table of Contents
1. [USB Serial Link](#usb-serial-link)
2. [Download the Image](#download-the-image)
3. [Flash the Image to the SD Card](#flash-the-image-to-the-sd-card)
4. [Reading Serial Output](#reading-serial-output)

## Overview
This article is ideal for new developers to test their development board and familiarize with tools available through the Linux terminal. See ST's page on the difference between the [stm32MPU Embedded Software Packages](https://wiki.st.com/stm32mpu/wiki/Which_STM32MPU_Embedded_Software_Package_better_suits_your_needs).

In short:
- Starter Package: Provides a demo launcher with example programs.
- Developer Package: Allows the developer to build applications based on the Linux kernel and uses OpenEmbedded/Yocto for you.
- Distribution Package: The developer uses OpenEmbedded/Yocto to build their own distro and can include other open source or 3rd party tools.

Running the Starter Package also installs the [OpenSTLinux image](https://wiki.st.com/stm32mpu/wiki/OpenSTLinux_distribution) on the board and sets the flash partitions on the SD card for the file system.

## USB Serial Link
Install libusb:
```
sudo apt-get install libusb-1.0-0
```

Move into the following CubeProgrammer folder:
```
cd $HOME/cd STMicroelectronics/STM32Cube/STM32CubeProgrammer/Drivers/rules/
```

Allow STM32CubeProgrammer to access the USB port:
```
sudo cp *.* /etc/udev/rules.d/
```

## Download the Image
Here, I will assume your workspace is inside a folder named `dev`.
```
cd $HOME/dev
```

- Download the [starter package](https://www.st.com/en/embedded-software/stm32mp1starter.html#get-software) from ST's website.
- Move the compressed download to your `dev` folder.

Uncompress:
```
tar xvf en.flash-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz
```

## Flash the Image to the SD Card
Follow the rest of ST's [ST's instructions](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP1_boards/STM32MP157x-DK2/Let%27s_start/Populate_the_target_and_boot_the_image), starting on section __6 Populate the SD Card__.

This [Starter Package page](https://wiki.st.com/stm32mpu/wiki/STM32MP15_Discovery_kits_-_Starter_Package) has more in-depth information. 

Once you flash the SD card, connect an HDMI cable to an external screen and press the RESET button on the board. You should be able to see the OS splash screen and desktop after a couple minutes.

## Reading Serial Output
- Connect your host PC to the board's micro-USB port.
  - This is a virtual port serving as a terminal. The board does this by connecting to a TTY.
  - [What is TTY in Linux?](https://itsfoss.com/what-is-tty-in-linux/)
  - [What do PTY and TTY Mean?](https://www.baeldung.com/linux/pty-vs-tty)

Install `minicom`:
```
sudo apt-get install minicom
```

- The board has two TTY sessions.
  - `ttyS0` corresponds to standard UART.
  - `ttyACM0` corresponds to the STLink interface.

Connect to the STLink interface through board's TTY file:
```
sudo minicom -D /dev/ttyACM0
```

- If `ttyACM0` is not the correct file, check the files in the `$HOME/../../dev/` before and after the board's micro-USB is plugged in to detect the correct file.
- By default, STLink is running with a baud rate of 115200. `minicom` also has this baud rate by default. But, if configuring the settings is ever necessary, do so using the `sudo minicom -s` command.

Press the RESET button, and you will see serial output containing bootup information.

![image](https://github.com/DallasFormulaRacing/DashboardDisplay/assets/71054319/6b5765e6-5ead-471e-b996-33f130fe8f11)

Eventually, you will be given a terminal prompt looking something like `root@stm32mp1:~#` where you can run some commands.

![image](https://github.com/DallasFormulaRacing/DashboardDisplay/assets/71054319/d0059ec9-ad2e-4514-9a23-d67634e0931e)

For more information on the board's TTY, check ST's [How to Use TTY with User Terminal](https://wiki.st.com/stm32mpu/wiki/How_to_use_TTY_with_User_Terminal) page.

