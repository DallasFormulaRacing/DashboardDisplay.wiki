## CubeProgrammer & CubeCLT

### Run CubeProgrammer
- Download the installer on [stm32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html).
  - This also includes the stm32CubeCLT (Command Line Tool) internally.
- Run the installer (the file ending with `.linux`) and accept all default options.
- To use the executable icon to launch the program, right-click it and select `Allow Launching`.
- Running the executable should successfully yield the following window:

![image](https://github.com/DallasFormulaRacing/DashboardDisplay/assets/71054319/eb847e4c-f247-48f1-99a5-1a60df65a853)

### Add the CLT to your environment paths
Open the file that runs everytime a Linux terminal is booted.
```
nano .bashrc
```

At the bottom of the file, add the following line to add the binaries to your paths. Then, save and close the file.
- When using `nano` to edit the file, press `ctrl+o` followed by `enter` to write to the file, then `ctrl+x` to exit.
```
export PATH=$HOME/STMicroelectronics/STM32Cube/STM32CubeProgrammer/bin:$PATH
```

Test that the following command works in a new terminal session:
```
STM32_Programmer_CLI --h
```

If successful, you should expect the following output:
 
![image](https://github.com/DallasFormulaRacing/DashboardDisplay/assets/71054319/b55089a7-42dd-4ce6-8bbc-faba43e90e61)

