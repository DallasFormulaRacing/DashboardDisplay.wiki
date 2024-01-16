## Running a User-space Application

### Cross-compiling

Activate/source the SDK.

Create the application directory:

```
mkdir hello_world_example
cd hello_world_example
```

Add the following `hello_world_example.c` source code and Makefile:

```C
// SPDX-identifier: GPL-2.0
/*
 * Copyright (C) STMicroelectronics SA 2018
 *
 * Authors: Jean-Christophe Trotin <jean-christophe.trotin@st.com>
 *
 */

#include <stdio.h>
#include <unistd.h>

int main(int argc, char **argv)
{
	int i =11;

	printf("\nUser space example: hello world from STMicroelectronics\n");
	setbuf(stdout,NULL);
	while (i--) {
		printf("%i ", i);
		sleep(1);
	}
	printf("\nUser space example: goodbye from STMicroelectronics\n");

	return(0);
}
```

```Makefile
PROG = hello_world_example
SRCS = hello_world_example.c
OBJS = $(SRCS:.c=.o)

CLEANFILES = $(PROG)
INSTALL_DIR = ./install_artifact/usr/local/bin

# Add / change option in CFLAGS if needed
# CFLAGS += <new option>

$(PROG):  $(OBJS)
	$(CC) $(CFLAGS) -o $(PROG) $(OBJS)

.c.o:
	$(CC) $(CFLAGS) -c $< -o $@

all: $(PROG)
 
 
clean:
	rm -f $(CLEANFILES) $(patsubst %.c,%.o, $(SRCS)) *~

install: $(PROG)
	mkdir -p $(INSTALL_DIR)
	install $(PROG) $(INSTALL_DIR)
```

You should have the following:

```
developer-package/
|-- sdk-installation/
|-- SDK/
|-- hello_world_example/
    |-- hello_world_example.c
    |-- Makefile
```

Note that the Makefile is using flags belonging to the SDK. This allows us to cross-compile the code to run on the board:

```
make
make install
```

Due to the `install` option defined in the Makefile, the resulting binary is stored in `./install_artifact/usr/local/bin`. Copy this binary file to a USB flash drive.

### Transferring

Connect the USB flash drive into the stm32MP1. If your host device is connected to the device's ST-Link through a Minicom session, you will see the USB flash drive detected.

![usb_detected](https://github.com/DallasFormulaRacing/DashboardDisplay/assets/71054319/dd9384a4-778d-4285-a9a2-51b4a8858aec)

Mount the contents of the USB flash drive (detected as `sda1`) to a mounting point:

```
root@stm32mp1:~# mount /dev/sda1 /mnt
```

Copy the binary file from the USB flash drive to local storage:

```
root@stm32mp1:~# cp /mnt/temp/hello_world_example /usr/local
```

Refresh:

```
root@stm32mp1:~# sync
```

### Run

mark the binary file as an executable and run.

```
root@stm32mp1:~# cd /usr/local
root@stm32mp1:~# chmod +x hello_world_example
root@stm32mp1:~# ./hello_world_example
```

If successful, you will see the following output from the application:

![app_running_output](https://github.com/DallasFormulaRacing/DashboardDisplay/assets/71054319/a6a4ae2b-0f28-4ab9-a49c-33c2ff720427)
