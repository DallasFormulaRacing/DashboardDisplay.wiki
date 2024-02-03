Here, we are going to leverage ST's Distribution Package to build an SDK for a Developer Package.

[Reference](https://wiki.st.com/stm32mpu/wiki/How_to_build_and_use_an_SDK_for_QT).

[Example article](https://barenakedembedded.com/how-to-set-up-stm32mp1-with-qt/).

## Install Dependencies

### Install Repo

```
  sudo apt-get update
  sudo apt-get install repo
```

Verify:

```
repo version
```

### Packages Required by OpenEmbedded/Yocto

```
sudo apt-get install gawk wget git diffstat unzip texinfo gcc-multilib  chrpath socat cpio python3 python3-pip python3-pexpect 
```

These too??:

```
sudo apt-get install xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint xterm bsdmainutils
```

### Misc

```
sudo apt-get install libssl-dev libgmp-dev libmpc-dev lz4 zstd
```

Might be useful for developer package stuff:

```
sudo apt-get install build-essential libncurses-dev libyaml-dev libssl-dev 
```

Useful tools:

```
sudo apt-get install coreutils bsdmainutils sed curl bc lrzsz corkscrew cvs subversion mercurial nfs-common nfs-kernel-server libarchive-zip-perl dos2unix texi2html libxml2-utils
```

# Yocto-Required Packages for the buildhost

```
$ sudo apt install gawk wget git diffstat unzip texinfo gcc build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev python3-subunit mesa-common-dev zstd liblz4-tool file locales
$ sudo locale-gen en_US.UTF-8
```

Source: [System Requirements section 1.4](https://docs.yoctoproject.org/4.2.4/ref-manual/system-requirements.html#required-packages-for-the-build-host)


## Initialize and Download the repo

[Installing the OpenSTLinux Distribution](https://wiki.st.com/stm32mpu/wiki/STM32MP1_Distribution_Package#Installing_the_OpenSTLinux_distribution)

Note that the `repo init` command is pointing to [tags from ST's manifest repository](https://github.com/STMicroelectronics/oe-manifest).

```
repo init -u https://github.com/STMicroelectronics/oe-manifest.git -b refs/tags/[latest tag]
```

```
repo init -u https://github.com/STMicroelectronics/oe-manifest.git -b refs/tags/openstlinux-6.1-yocto-mickledore-mp1-v23.11.15
repo sync
```

![image](https://github.com/DallasFormulaRacing/DashboardDisplay/assets/71054319/0d6e4bc3-37fb-43d5-a434-27853181feca)


## Initializing the OpenEmbedded Build Environment
Accept terms and agreeements

Available `DISTRO` and `MACHINE` variables are shown in the [OpenSTLinux distribution](https://wiki.st.com/stm32mpu/wiki/OpenSTLinux_distribution) page.

```
DISTRO=openstlinux-eglfs MACHINE=stm32mp1 source layers/meta-st/scripts/envsetup.sh

```

![image](https://github.com/DallasFormulaRacing/DashboardDisplay/assets/71054319/c3833734-f44f-45e2-82d8-76006271f37f)

## Build the Image

```
bitbake [image]
```

```
bitbake st-example-image-qt
```

You can also use the `--continue` flag to keep building despite an error with a package

![image](https://github.com/DallasFormulaRacing/DashboardDisplay/assets/71054319/c9bd94e3-794c-453d-8b04-9fd0855677d2)


Note: Some packages may fail to build. So, use `bitbake --continue st-example-image-qt` to keep building. All of the failed packages will be listed in the output when the command finally finishes. Then, do the following:

```
bitbake -c cleanall [failed_package]
bitbake [failed_package]
```

Do this manually for all the failed packages, and then re-run `bitbake --continue st-example-image-qt`.

This entire process of building the image took about 5 hours.