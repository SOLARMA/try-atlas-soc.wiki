### Getting Latest SD Card Image

Reference: https://rocketboards.org/foswiki/Documentation/AtlasSoCSdCardImage

> How to get the latest Atlas SD card image

Logged as gmacario@mac-tizy

```
cd $HOME/Dropbox/Atlas
wget http://releases.rocketboards.org/release/2015.10/atlas/atlas_sdcard_v1.1.img.tgz
```

Then extract the tarball and use [Etcher](https://etcher.io/) to burn the `atlas_sdcard_v1.1.img` file to a Micro SD-Card.

### Booting Atlas-Soc with atlas_sdcard_v1.1.img

(2018-05-06 17:00 CEST)

Checking original 4 GB MicroSD Card provided with the Atlas-SoC Kit

```
root@atlas_sockit:~# cat /proc/version
Linux version 4.0.0-altera (dwesterg@sj-dwesterg2-ll) (gcc version 4.9.3 20141031 (prerelease) (Linaro GCC 4.9-2014.11) ) #1 SMP Mon Oct 5 07:51:48 PDT 2015
root@atlas_sockit:~# 
```

(2018-05-06 17:30 CEST)

Comparing prompt with the new 16 GB MicroSD Card programmed with `atlas_sdcard_v1.1.img.tgz`

``` 
.---O---.
|       |                  .-.           o o
|   |   |-----.-----.-----.| |   .----..-----.-----.
|       |     | __  |  ---'| '--.|  .-'|     |     |
|   |   |  |  |     |---  ||  --'|  |  |  '  | | | |
'---'---'--'--'--.  |-----''----''--'  '-----'-'-'-'
                -'  |
                '---'

The Angstrom Distribution atlas_sockit ttyGS0

Angstrom v2014.12 - Kernel 4.0.0-altera

atlas_sockit login: root
root@atlas_sockit:~# cat /proc/version
Linux version 4.0.0-altera (dwesterg@sj-dwesterg2-ll) (gcc version 4.9.3 20141031 (prerelease) (Linaro GCC 4.9-2014.11) ) #1 SMP Mon Oct 5 07:51:48 PDT 2015
root@atlas_sockit:~#
```

### Analyzing U-Boot

Connect a serial terminal (115200,8,n,1) to the Mini-USB port

```
U-Boot SPL 2013.01.01 (Sep 21 2015 - 06:53:43)
BOARD : Altera SOCFPGA Cyclone V Board
CLOCK: EOSC1 clock 25000 KHz
CLOCK: EOSC2 clock 25000 KHz
CLOCK: F2S_SDR_REF clock 0 KHz
CLOCK: F2S_PER_REF clock 0 KHz
CLOCK: MPU clock 925 MHz
CLOCK: DDR clock 400 MHz
CLOCK: UART clock 100000 KHz
CLOCK: MMC clock 50000 KHz
CLOCK: QSPI clock 3613 KHz
RESET: WARM
SDRAM: Initializing MMR registers
SDRAM: Calibrating PHY
SEQ.C: Preparing to start memory calibration
SEQ.C: CALIBRATION PASSED
SDRAM: 1024 MiB
ALTERA DWMMC: 0
reading ATLAS_SOC_GHRD/u-boot.img
reading ATLAS_SOC_GHRD/u-boot.img


U-Boot 2013.01.01 (Sep 21 2015 - 06:53:50)

CPU   : Altera SOCFPGA Platform
BOARD : Altera SOCFPGA Cyclone V Board
I2C:   ready
DRAM:  1 GiB
MMC:   ALTERA DWMMC: 0
*** Warning - bad CRC, using default environment

In:    serial
Out:   serial
Err:   serial
Skipped ethaddr assignment due to invalid EMAC address in EEPROM
Net:   mii0
Warning: failed to set MAC address

Hit any key to stop autoboot:  0
SOCFPGA_CYCLONE5 #
```

#### Print U-Boot version

```
SOCFPGA_CYCLONE5 # version

U-Boot 2013.01.01 (Sep 21 2015 - 06:53:50)
arm-altera-eabi-gcc (Sourcery CodeBench Lite 2014.11-13) 4.9.1
GNU ld (Sourcery CodeBench Lite 2014.11-13) 2.24.51.20140217
SOCFPGA_CYCLONE5 #
```

#### Print U-Boot help

```
SOCFPGA_CYCLONE5 # help
?       - alias for 'help'
base    - print or set address offset
bdinfo  - print Board Info structure
boot    - boot default, i.e., run 'bootcmd'
bootd   - boot default, i.e., run 'bootcmd'
bootm   - boot application image from memory
bootp   - boot image via network using BOOTP/TFTP protocol
bootz   - boot Linux zImage image from memory
chipid2mac- chip2mac - use chipid in soc workshop design to generate temporary mac address.

chpart  - change active partition
cmp     - memory compare
coninfo - print console devices and information
cp      - memory copy
crc32   - checksum calculation
dhcp    - boot image via network using DHCP/TFTP protocol
echo    - echo args to console
editenv - edit environment variable
env     - environment handling commands
exit    - exit script
ext2load- load binary file from a Ext2 filesystem
ext2ls  - list files in a directory (default /)
false   - do nothing, unsuccessfully
fatinfo - print information about filesystem
fatload - load binary file from a dos filesystem
fatls   - list files in a directory (default /)
fatwrite- write file into a dos filesystem
fdt     - flattened device tree utility commands
fpga    - loadable FPGA image support
go      - start application at address 'addr'
help    - print command description/usage
i2c     - I2C sub-system
iminfo  - print header information for application image
imxtract- extract a part of a multi-image
itest   - return true/false on integer compare
loadb   - load binary file over serial line (kermit mode)
loads   - load S-Record file over serial line
loady   - load binary file over serial line (ymodem mode)
loop    - infinite loop on address range
md      - memory display
mdio    - MDIO utility commands
mii     - MII utility commands
mm      - memory modify (auto-incrementing address)
mmc     - MMC sub system
mmcinfo - display MMC info
mtdparts- define flash/nand partitions
mtest   - simple RAM read/write test
mw      - memory write (fill)
nfs     - boot image via network using NFS protocol
nm      - memory modify (constant address)
ping    - send ICMP ECHO_REQUEST to network host
printenv- print environment variables
reset   - Perform RESET of the CPU
run     - run commands in an environment variable
saveenv - save environment variables to persistent storage
setenv  - set environment variables
setexpr - set environment variable as the result of eval expression
sf      - SPI flash sub-system
showvar - print local hushshell variables
sleep   - delay execution for some time
source  - run script from memory
test    - minimal test like /bin/sh
tftpboot- boot image via network using TFTP protocol
true    - do nothing, successfully
usb     - USB sub-system
usbboot - boot from USB device
version - print monitor, compiler and linker version
SOCFPGA_CYCLONE5 #
```

<!-- EOF -->