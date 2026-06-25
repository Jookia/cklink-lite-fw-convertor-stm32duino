# cklink-lite-fw-convertor (STM32Duino branch)

This is a quick port to the STM32Duino bootloader, so you can easily update it without JTAG.

Install the STM32Duino bootloader (flash https://github.com/rogerclarkmelbourne/STM32duino-bootloader/raw/refs/heads/master/binaries/generic_boot20_pc13_fastboot.bin using JTAG or UART).

Then using DFU flash the bin here:

```
dfu-util -d 1eaf:0003 -a 2 -D cklink_lite-2.36_for-STM32Duino.bin
```

To convert other firmware versions use the convert script like this:

```
./cklink-lite-fw-convertor cklink_lite.hex
dfu-util -d 1eaf:0003 -a 2 -D cklink_lite.bin
```

You must have the Python 'intelhex' package installed for hex2bin.py!

The CK-Link firmware flashes its bootloader to 0x8000000 then uploads the firmware to 0x8004000. The cklink-lite-fw-convertor flashes the firmware to 0x8004000 but splits off the interrupt vector table and flashes it to 0x8000000.

For STM32Duino we have to flash a single image 0x8003000 or 0x8005000. Only the first option is viable, so we move the interrupt table to 0x8003000. We then use hex2bin.py to create a padded image containing the interrupt vector table, empty space, then the original firmware. This can be flashed by DFU.

# cklink-lite-fw-convertor

'cklink_lite.hex' shipped with C-Sky debug server can be programmed to STM32F103 bluepill to make your own CK-Link lite debugger. CK-Link debugger can be used with C-Sky series MCU and RISC-V series MCU / CPU from T-Head. 

For C-Sky XT804 MCU tutorial, refer to : https://github.com/cjacker/opensource-toolchain-w80x
For Bouffalo Lab BL series MCU based on T-Head RISC-V cores, refer to : https://github.com/cjacker/opensource-toolchain-bouffalo-lab


The 'cklink_lite.hex' is designed to work with 'cklink_lite_iap.hex' (address range from 0x0800_0000 to 0x0800_4000). due to the circuit differences between Official CKLink lite debugger and STM32F103 bluepill, IAP bootloader + 'cklink_lite.hex' not works with STM32F103.

The firmware need changed to copy the vector table to the beginning of FLASH, then it can be used standalone without requirement to 'cklink_lite_iap.hex'.

To change 'cklink_lite.hex':

- open 'cklink_lite.hex' in your favorite editor.
- copy the lines before address 0x4100 and paste them to the start of file.
- modify address of all lines just copied, from '0x40XX' to '0x00XX'.
- fix the checksum of all lines just copied.

For convenient, I made this tool to convert 'cklink_lite.hex' automatically, the result firmware is 'cklink_lite-for_stm32f103.hex', you can program it to STM32F103 bluepill directly.

After programmed, the pinmap is:

| STM32F103 | CK-Link  |
|-----------|----------|
| A0        | TRST     |
| A1        | TCK      |
| A4        | TDO      |
| A5        | TMS      |
| B9        | TDI      |
| 3V3       | 3V3      |
| GND       | GND      |


The pre-converted firmware is v2.36, if it is outdated, you can find latest 'cklink-lite.hex' firmware and convert it yourself as:

```
./cklink-lite-fw-convertor <hex file>
```


