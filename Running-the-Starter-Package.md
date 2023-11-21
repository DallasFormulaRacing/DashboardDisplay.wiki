## Table of Contents
1. [USB Serial Link](#usb-serial-link)
2. [Download the Image](#download-the-image)
3. [Flash the Image to the SD Card](#flash-the-image-to-the-sd-card)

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

