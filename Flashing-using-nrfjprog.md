To flash firmware using nrfjprog, please ensure you have the latest version of the nRF Command Line tools installed from https://www.nordicsemi.com/Products/Development-tools/nRF-Command-Line-Tools which is available for Windows, Linux and mac. These tools will also install the Segger J-Link drivers.

Note that this process should be followed if you are using hex files from the releases tab from Github or elsewhere, if you are trying to flash firmware from a Zephyr/nRF Connect SDK build tree then you should instead use `ninja` or `west` as described on https://docs.zephyrproject.org/latest/guides/west/build-flash-debug.html#west-build-flash-debug

If the application you are loading has a single hex file only, this is likely an application which only runs on the application of the nRF5340 SoC, if there are 2 hex files then this will contain images for the network and application cores of the nRF5340 SoC. Depending upon the application being loaded, you might want to perform an in-place erase only, or a full flash erase, or a full flash and QSPI erase. A full flash and QSPI erase will clear all data including application data and mcuboot upgrade data (e.g. BLE Gateway Firmware) but will be much slower, an in-place erase is sufficient for most loading during evaluation of the BL5340 module. If you are loading an application which only uses the application core, you can skip all operations relating to the network core.

### Full Erase of Application Core
Use this command to erase the application core flash:

`nrfjprog -f NRF53 --coprocessor CP_APPLICATION --eraseall`

Note that if you get an error about readback protection being active, you will need to recover the application core as described below.

### Full Erase of QSPI flash
Use this command to erase the QSPI flash (this will only work if there is no code running on the application core, perform a full erase of the application core if unsure before running this command):

`nrfjprog -f NRF53 --qspieraseall`

Note that if you get an error about readback protection being active, you will need to recover the application core as described below and then run this command again. Note that this command can take 2-5 minutes to run depending on operating speed/mode of the QSPI flash and voltage. If this command seems to complete relatively quick in less than 10 seconds, it is likely that is has failed because there is code running on the application core, perform a full erase as described above and try again.

### Full Erase of Network Core
Use this command to erase the network core flash:

`nrfjprog -f NRF53 --coprocessor CP_NETWORK --eraseall`

Note that if you get an error about readback protection being active, you will need to recover the network core as described below.

### Recover Application Core
Use this command to recover the application core which will erase all code and settings:

`nrfjprog -f NRF53 --coprocessor CP_APPLICATION --recover`

Note that this will write a small application to the application and network cores to disable readback protection when they start, you can either do a full erase after this or do an in-place erase to erase them.

### Recover Network Core
Use this command to recover the network core which will erase all code and settings:

`nrfjprog -f NRF53 --coprocessor CP_NETWORK --recover`

Note that this will write a small application to the network core to disable readback protection when it starts, you can either do a full erase after this or do an in-place erase to erase it.

### Flash of empty Application Core
Use this command to flash the application core flash with a hex file - the flash must be erased prior to running this:

`nrfjprog -f NRF53 --coprocessor CP_APPLICATION --program X.hex`

where X.hex is the relative or full path to the application core hex file.

### Flash of empty QSPI flash
Use this command to flash the application core flash with a hex file - the QSPI flash must be erased prior to running this (this will only work if there is no code running on the application core, perform a full erase of the application core if unsure before running this command):

`nrfjprog -f NRF53 --program X.hex`

where X.hex is the relative or full path to the QSPI flash hex file.

### Flash of empty Network Core
Use this command to flash the application core flash with a hex file - the flash must be erased prior to running this:

`nrfjprog -f NRF53 --coprocessor CP_NETWORK --program X.hex`

where X.hex is the relative or full path to the network core hex file.

### In-place Flash of Application Core
Use this command to flash the application core flash with a hex file - this will erase only the application core flash sectors that are to be programmed prior to programming, all other application core flash sectors will be left as they were:

`nrfjprog -f NRF53 --coprocessor CP_APPLICATION --program X.hex --sectorerase`

where X.hex is the relative or full path to the application core hex file.

### In-place Flash of QSPI flash
Use this command to flash the application core flash with a hex file - this will erase only the QSPI flash sectors that are to be programmed prior to programming, all other QSPI flash flash sectors will be left as they were (this will only work if there is no code running on the application core, perform a full erase of the application core if unsure before running this command):

`nrfjprog -f NRF53 --coprocessor CP_APPLICATION --program X.hex --qspisectorerase`

where X.hex is the relative or full path to the QSPI flash hex file.

### In-place Flash of Network Core
Use this command to flash the network core flash with a hex file - this will erase only the network core flash sectors that are to be programmed prior to programming, all other network core flash sectors will be left as they were:

`nrfjprog -f NRF53 --coprocessor CP_NETWORK --program X.hex --sectorerase`

where X.hex is the relative or full path to the network core hex file.

### Reset/start execution
Use this command to reset the BL5340 module which will then begin execution of programmed code:

`nrfjprog -f NRF53 --reset`

# Examples
The following examples show commands that can be use or tailored to a specific scenario

### Flashing both Application and Network Cores with unknown state

```
nrfjprog -f NRF53 --recover
nrfjprog -f NRF53 --coprocessor CP_APPLICATION --eraseall
nrfjprog -f NRF53 --coprocessor CP_NETWORK --eraseall
nrfjprog -f NRF53 --coprocessor CP_APPLICATION --program XAPP.hex
nrfjprog -f NRF53 --coprocessor CP_NETWORK --program XNET.hex
nrfjprog -f NRF53 --reset
```

where XAPP.hex is the relative or full path to the application core hex file and XNET.hex is the relative or full path to the network core hex file.

### Flashing both Application and Network Cores with unknown state and clearing QSPI flash

```
nrfjprog -f NRF53 --recover
nrfjprog -f NRF53 --coprocessor CP_APPLICATION --eraseall
nrfjprog -f NRF53 --coprocessor CP_NETWORK --eraseall
nrfjprog -f NRF53 --qspieraseall
nrfjprog -f NRF53 --coprocessor CP_APPLICATION --program XAPP.hex
nrfjprog -f NRF53 --coprocessor CP_NETWORK --program XNET.hex
nrfjprog -f NRF53 --reset
```

where XAPP.hex is the relative or full path to the application core hex file and XNET.hex is the relative or full path to the network core hex file.

### Flashing Application Core with unknown state

```
nrfjprog -f NRF53 --recover
nrfjprog -f NRF53 --coprocessor CP_APPLICATION --eraseall
nrfjprog -f NRF53 --coprocessor CP_APPLICATION --program X.hex
nrfjprog -f NRF53 --reset
```

where X.hex is the relative or full path to the application core hex file.

### Flashing Application Core with known state

```
nrfjprog -f NRF53 --coprocessor CP_APPLICATION --program X.hex --sectorerase
nrfjprog -f NRF53 --reset
```

where X.hex is the relative or full path to the application core hex file.