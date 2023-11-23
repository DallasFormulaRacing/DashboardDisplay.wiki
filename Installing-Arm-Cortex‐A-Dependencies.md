This enables:
- Cross compilation
- Using the required version of the C compiler (GCC)
- etc.

To follow along the [official tutorial](https://wiki.st.com/stm32mpu/wiki/STM32MP1_Developer_Package#Installing_the_Starter_Package), go to  Section 5: _Installing the components to develop software running on Arm Cortex-A (OpenSTLinux distribution)_

## Software Development Kit (SDK)

### Installing the SDK
Create and move to your working directory:
```
mkdir developer-package
cd developer-package
```

Create and move to a sub-folder to keep your SDK **installer**:
```
mkdir sdk-installation
cd sdk-installation
```

- Download the SDK from the [OpenSTLinux Developer Package](https://www.st.com/en/embedded-software/stm32mp1dev.html#overview) page.
  - Run the `uname -m` command and take note of your host architecture.
  - Download the package labeled `Yocto_SDK[your_host_architecture]`.
  - Move this package to `developer-package/sdk-installation`

This example follows a host architecture of `x86_64`, so keep in mind that file/folder names may be slightly different.

Extract the compressed files:
```
tar xvf en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz
```

Make a new folder from your working directory to keep your installer. For the sake of this example, here is my working directory:
```
developer-package/
|-- sdk-installation/
    |-- en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz
    |-- en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/
        |-- yocto manifest files
        |-- installation shell script (ends with .sh)
|-- SDK
    |-- We will install the SDK here
```

From the `sdk-installation/` folder, mark the installation script as an executable:
- I am intentionally shortening the names with `___`.
- Remember, tab completion is your friend! You do not have to manually type this.
```
chmod +x stm32mp1-openstlinux-___-v23.06.21/sdk/st-image-weston-___-v23.06.21.sh
```

Run the installation script, and store it in `developer-package/SDK/`:
- The `-d` flag allows you to specify the target directory to keep the SDK.
```
./stm32mp1-openstlinux-___-v23.06.21/sdk/st-image-weston-___-v23.06.21.sh -d ./../SDK/
```

### Source/Activate the SDK
From the `developer-package/` directory, source the SDK:
- Alternatively, you can use `.` instead of `source`
```
source SDK/environment-setup-cortexa7t2hf-neon-vfpv4-ostl-linux-gnueabi
- This must be done for every new terminal instance that is going to cross-compile.
```

### Verifying the SDK
Call the following environment variables. If successful, the terminal will respond with feedback. Otherwise, the terminal will respond with an empty line.

Check the target architecture:
```
echo $ARCH
```

Check the toolchain prefix:
```
echo $CROSS_COMPILE
```

Check the C compiler version:
```
$CC --version
```

Check the SDK version:
```
echo $OECORE_SDK_VERSION
```

## OpenSTLinux Board Support Package (BSP)
For now, we do not want to modify the BSP nor add Linux kernel modules that are external to the device tree.

## Debug Symbol Files
For now, we are debugging the BSP components using GDB.


