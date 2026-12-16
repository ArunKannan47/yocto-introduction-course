# Raspberry Pi U-Boot Build from Source
 
## Environment
 
| Item | Value |
|---|---|
| Host | Ubuntu 24.04 VM (`arunkannan@worklab`) |
| Target | Raspberry Pi 4 Model B, **emulated in QEMU** (I don't have a physical board) |
| U-Boot | v2024.10 (upstream, `source.denx.de`) |
| Defconfig | `rpi_arm64_defconfig` |
| Cross-compiler | `aarch64-linux-gnu-` (Ubuntu `gcc-aarch64-linux-gnu`) |
| Emulator | QEMU 11.0.3, built from source (`aarch64-softmmu`), machine `raspi4b` |
 
I built QEMU 11 from source (lecture slides 32–33) because Ubuntu 24.04 ships
QEMU 8.2, which has no `raspi4b` machine; that machine arrived in QEMU 9.0.
 
### Final folder layout
 
```
~/
├── build_uboot/
│   ├── u-boot/          U-Boot source (shallow clone of v2024.10)
│   │   └── build/       out-of-tree build output (O=build)
│   ├── firmware/        Raspberry Pi firmware (shallow clone)
│   └── boot/            my working folder: the files for the SD card
└── qemu-11.0.3/
    └── qemu-out/usr/local/bin/qemu-system-aarch64
```
 
---
 
## Part 0: Install QEMU 11.0.3 
 
I don't have a Raspberry Pi, so I run U-Boot in QEMU. I need a recent QEMU for
the `raspi4b` machine, so I built version 11.0.3 from source.
 
### Install the prerequisites
 
```bash
sudo apt update
sudo apt install -y --no-install-recommends \
    build-essential ca-certificates curl xz-utils \
    ninja-build pkg-config python3 python3-venv \
    libglib2.0-dev libpixman-1-dev libslirp-dev libfdt-dev zlib1g-dev
```
 
The slide says `sudo update`; the correct command is `sudo apt update`.
 
| Package | Why QEMU needs it |
|---|---|
| `build-essential` | Native `gcc`, `make` |
| `ninja-build`, `python3`, `python3-venv` | QEMU's build uses Meson (run in a Python virtual environment) and Ninja |
| `pkg-config` | Finds the libraries below during `./configure` |
| `libglib2.0-dev` | GLib, QEMU's core utility library |
| `libpixman-1-dev` | Pixel manipulation for the emulated display |
| `libslirp-dev` | User-mode networking (`--enable-slirp`) |
| `libfdt-dev` | Device-tree library; QEMU reads and edits the DTB passed with `-dtb` |
| `zlib1g-dev` | Compression |
| `curl`, `xz-utils`, `ca-certificates` | Downloading and unpacking the source tarball |
 
### Download, configure and build
 
From my home folder:
 
```bash
cd ~
curl -fsSL "https://download.qemu.org/qemu-11.0.3.tar.xz" -o qemu.tar.xz
tar xf qemu.tar.xz
cd qemu-11.0.3/
./configure \
    --prefix=/usr/local \
    --target-list=aarch64-softmmu \
    --enable-slirp \
    --disable-docs --disable-gtk --disable-sdl --disable-vnc \
    --disable-curses --disable-spice --disable-guest-agent
make -j"$(nproc)"
```
 
| Configure option | Meaning |
|---|---|
| `--prefix=/usr/local` | Install location (combined with `DESTDIR` below) |
| `--target-list=aarch64-softmmu` | Build only the 64-bit ARM *system* emulator (`qemu-system-aarch64`), not every architecture. This saves a lot of build time |
| `--enable-slirp` | User-mode networking, no root or bridge setup needed |
| `--disable-docs/gtk/sdl/vnc/curses/spice` | No documentation or graphical front ends; I only need the serial console |
| `--disable-guest-agent` | The agent is for running inside guests; not needed here |
 
### Install
 
```bash
make install DESTDIR=../qemu-out
```
 
`DESTDIR` installs into a staging folder instead of the real `/usr/local`, so no
`sudo` is needed and the system stays untouched. Because QEMU's `make` runs from
its internal `build/` folder, `../qemu-out` resolved to `~/qemu-11.0.3/qemu-out`.
 
My home folder afterwards:
 
```text
arunkannan@worklab:~$ ls
build_uboot  Documents  hello-shared  Music     Public       qemu.tar.xz  Templates
Desktop      Downloads  index.html    Pictures  qemu-11.0.3  snap         Videos
```
 
### Verify
 
```text
arunkannan@worklab:~$ cd qemu-11.0.3/qemu-out/usr/local/bin/
arunkannan@worklab:~/qemu-11.0.3/qemu-out/usr/local/bin$ ls
qemu-edid  qemu-io   qemu-pr-helper       qemu-system-aarch64
qemu-img   qemu-nbd  qemu-storage-daemon  qemu-vmsr-helper
arunkannan@worklab:~/qemu-11.0.3/qemu-out/usr/local/bin$ ./qemu-system-aarch64 --version
QEMU emulator version 11.0.3
Copyright (c) 2003-2026 Fabrice Bellard and the QEMU Project developers
```
 

 
---
 
## Part 1: Build the binaries
 
### Task 1.1: Clone the source
 
I ran:
 
```bash
mkdir -p ~/build_uboot && cd ~/build_uboot
git clone --depth=1 --branch v2024.10 https://source.denx.de/u-boot/u-boot.git
```
 
This gave me `~/build_uboot/u-boot`:
 
```text
arunkannan@worklab:~/build_uboot/u-boot$ ls
api    boot   common     disk     dts       fs       Kconfig   MAINTAINERS  post     test
arch   build  config.mk  doc      env       include  lib       Makefile     README   tools
board  cmd    configs    drivers  examples  Kbuild   Licenses  net          scripts
```
 
**Why I chose a shallow clone:**
 
| | Shallow (`--depth=1 --branch v2024.10`) | Full |
|---|---|---|
| Download size and time | Small, fast | Large, slow |
| Build result | Identical | Identical |
| `git log`, `git blame`, `git bisect` | Not useful (one commit) | Work |
| Switching versions | Needs another fetch | `git checkout <tag>` |
 
A shallow clone is enough to build one known release. A full clone matters when
I need history: bisecting a regression, finding why code changed, backporting
fixes, or moving between releases. I can convert later with
`git fetch --unshallow`.
 
The clone depth doesn't affect the boot output. The version in the banner
(`U-Boot 2024.10`) comes from `VERSION`/`PATCHLEVEL` in the top-level
`Makefile` of the checked-out tag. I built a known tag rather than `master` so
the build is reproducible.
 
### Task 1.2: Identify the board
 
I read `doc/board/broadcom/raspberrypi.rst`:
 
| | Raspberry Pi 4 Model B |
|---|---|
| SoC | BCM2711 (Cortex-A72) |
| Architecture I used | **64-bit (AArch64)** |
| Defconfig | **`rpi_arm64_defconfig`** (also covers the Pi 3 in 64-bit mode; the board is chosen by the DTB at run time) |
| 32-bit alternative | `rpi_4_32b_defconfig` |
 
### Task 1.3: Install the toolchain
 
My board is 64-bit, so I need the **ARM64 (AArch64)** cross-compiler. I found
the missing build packages one at a time, from build errors.
 
**First configure attempt.** I ran:
 
```bash
make O=build rpi_arm64_defconfig
```
 
Output:
 
```text
make[1]: Entering directory '/home/arunkannan/build_uboot/u-boot/build'
  GEN     Makefile
  YACC    scripts/kconfig/zconf.tab.c
/bin/sh: 1: bison: not found
make[2]: *** [scripts/Makefile.lib:230: scripts/kconfig/zconf.tab.c] Error 127
make[1]: *** [/home/arunkannan/build_uboot/u-boot/Makefile:586: rpi_arm64_defconfig] Error 2
make[1]: Leaving directory '/home/arunkannan/build_uboot/u-boot/build'
make: *** [Makefile:177: sub-make] Error 2
```
 
The Kconfig parser (`zconf.tab.c`) is generated during the build by `bison`,
and its lexer (`zconf.lex.c`) by `flex`. So I installed both:
 
```bash
sudo apt install bison flex
```
 
**Later, during the build**, I got two more missing-header errors:
 
```text
fatal error: openssl/evp.h: No such file or directory
fatal error: uuid/uuid.h: No such file or directory
```
 
I fixed them with:
 
```bash
sudo apt install libssl-dev
sudo apt install uuid-dev
```
 
And the cross-compiler itself:
 
```bash
sudo apt install gcc-aarch64-linux-gnu
```
 
| Error | Package | Why it's needed |
|---|---|---|
| `bison: not found` | `bison` | Generates the Kconfig parser |
| (needed alongside bison) | `flex` | Generates the Kconfig lexer |
| `openssl/evp.h: No such file` | `libssl-dev` | Host tool `mkimage` signs and verifies FIT images |
| `uuid/uuid.h: No such file` | `uuid-dev` | Host tools such as `mkeficapsule` generate GUIDs |
 
**What I learned:** the header errors come from **host tools**, programs
compiled with the native `gcc` to run on my Ubuntu machine. Only `u-boot.bin`
is compiled with the cross-compiler for the Pi.
 
### Task 1.4: Configure the build (out-of-tree)
 
From the top of the source tree (`~/build_uboot/u-boot`), I ran:
 
```bash
make O=build rpi_arm64_defconfig
```
 
This time it completed and wrote `build/.config`. At first plain `ls build`
didn't show the file. `ls -a build` did, because files starting with `.` are
hidden on Linux.
 
`O=build` keeps the source tree clean, and lets me build several configs side
by side from one source tree (for example `O=build-rpi3`, `O=build-rpi4`).
 
### Task 1.5: Point the build at the cross-compiler
 
I ran:
 
```bash
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=arm64
```
 
- `CROSS_COMPILE` is the toolchain prefix. `make` calls `${CROSS_COMPILE}gcc`,
  `${CROSS_COMPILE}ld` and so on.
- `ARCH`: U-Boot mostly takes the architecture from the config
  (`CONFIG_SYS_ARCH="arm"` covers both 32- and 64-bit ARM), so `CROSS_COMPILE`
  is the variable that really matters.
- These should be exported **before** the defconfig, because Kconfig checks the
  compiler while it configures. `export` only lasts for the current shell.
 
### Task 1.6: Build and collect the outputs
 
**First attempt:** I ran the build command as written in the answer key:
 
```bash
make -j$(nproc)
```
 
Output:
 
```text
  HOSTCC  scripts/basic/fixdep
  HOSTCC  scripts/kconfig/conf.o
  YACC    scripts/kconfig/zconf.tab.c
  LEX     scripts/kconfig/zconf.lex.c
  HOSTCC  scripts/kconfig/zconf.tab.o
  HOSTLD  scripts/kconfig/conf
scripts/kconfig/conf  --syncconfig Kconfig
***
*** Configuration file ".config" not found!
***
*** Please run some configurator (e.g. "make oldconfig" or
*** "make menuconfig" or "make xconfig").
***
make[2]: *** [scripts/kconfig/Makefile:75: syncconfig] Error 1
make[1]: *** [Makefile:586: syncconfig] Error 2
make: *** No rule to make target 'include/config/auto.conf', needed by 'include/config/uboot.release'.  Stop.
```
 
**Why it failed:** I configured with `O=build`, so the config is in
`build/.config`. Plain `make` treats the current folder as the output folder and
looks for `u-boot/.config`, which doesn't exist. Every `make` must use the same
`O=` as the configure step. `-j$(nproc)` was not the problem; it only runs one
parallel job per CPU core.
 
The failed attempt had generated files inside the source tree, so I cleaned it
and rebuilt with `O=build`:
 
```bash
make mrproper
make O=build -j$(nproc)
```
 
This time the build completed (after installing the missing packages from Task
1.3). Near the end it printed `SHIPPED dts/dt.dtb`, where the build copies the
device tree that gets appended to `u-boot.bin`.
 
The build folder afterwards:
 
```text
arunkannan@worklab:~/build_uboot/u-boot/build$ ls
arch   common   env       lib       source      u-boot.bin  u-boot.map
board  disk     examples  Makefile  System.map  u-boot.cfg  u-boot-nodtb.bin
boot   drivers  fs        net       tools       u-boot.dtb  u-boot.srec
cmd    dts      include   scripts   u-boot      u-boot.lds  u-boot.sym
```
 
- `u-boot` is the ELF file, with symbols (useful for debugging).
- `u-boot-nodtb.bin` is the raw binary without a device tree.
- `u-boot.bin` is `u-boot-nodtb.bin` with `u-boot.dtb` appended. This is the
  file the firmware or QEMU loads.
 
**I collected the outputs into my working folder:**
 
```bash
mkdir -p ~/build_uboot/boot
cp ~/build_uboot/u-boot/build/u-boot.bin ~/build_uboot/boot/
cp ~/build_uboot/u-boot/build/arch/arm/dts/bcm2711-rpi-4-b.dtb ~/build_uboot/boot/
```
 
The `.dts` source stays in `u-boot/arch/arm/dts/`. The compiled `.dtb` goes to
the same relative path under `build/`.
 
**DTB naming pattern:** `<SoC>-rpi-<model number>-<model letter>.dtb`
 
| Board | SoC | DTB |
|---|---|---|
| Pi 4 Model B | BCM2711 | `bcm2711-rpi-4-b.dtb` |
| Pi 3 Model B | BCM2837 | `bcm2837-rpi-3-b.dtb` |
| **Pi 2 Model B** | BCM2836 | **`bcm2836-rpi-2-b.dtb`** |
 
---
 
## Part 2: Prepare the binaries and the SD card
 
**QEMU note:** QEMU replaces the GPU firmware stage. `-kernel u-boot.bin`
loads U-Boot at `0x80000`, and `-dtb` passes the device tree to it, which is
what `start4.elf` does on real hardware after reading `config.txt`. I still
prepared the firmware files and `config.txt`, so the boot folder is ready for a
real board.
 
### Task 2.1: Fetch the firmware
 
I ran:
 
```bash
cd ~/build_uboot
git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
```
 
```text
arunkannan@worklab:~/build_uboot$ ls
boot  firmware  u-boot
```
 
### Task 2.2: Copy the right blobs
 
| File | Pi 1/2/3 | Pi 4 | Purpose |
|---|---|---|---|
| `bootcode.bin` | needed | **skipped** | Second-stage GPU bootloader |
| `start.elf` / `fixup.dat` | needed | no | GPU firmware for VideoCore IV and its matching fixup |
| `start4.elf` / `fixup4.dat` | no | **needed** | GPU firmware for VideoCore VI and its matching fixup |
| `overlays/disable-bt.dtbo` | needed | **needed** | Frees the PL011 UART from Bluetooth for the console |
 
I copied the Pi 4 files:
 
```bash
cd ~/build_uboot/boot
cp ../firmware/boot/start4.elf ../firmware/boot/fixup4.dat .
cp ../firmware/boot/overlays/disable-bt.dtbo .
```
 
- **Why the Pi 4 skips `bootcode.bin`:** on the Pi 4 the second-stage
  bootloader is stored in an on-board SPI EEPROM. On the Pi 1/2/3, the boot ROM
  loads `bootcode.bin` from the SD card.
- **Why `start*.elf` differs:** the Pi 4's BCM2711 has a newer GPU
  (VideoCore VI) than the Pi 1/2/3 (VideoCore IV), so it needs different
  firmware. `start4.elf` and `fixup4.dat` must be used as a matching pair.
 
**To fix before using real hardware:** `disable-bt.dtbo` is currently at the top
of `boot/`. The firmware looks for overlays in an `overlays/` subfolder, so it
needs moving there (`mkdir overlays && mv disable-bt.dtbo overlays/`).
 
### Task 2.3: Minimal `config.txt`
 
I created `~/build_uboot/boot/config.txt`:
 
```ini
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
```
 
| Line | Effect | QEMU equivalent |
|---|---|---|
| `enable_uart=1` | Enables the UART console | `-serial ...` |
| `kernel=u-boot.bin` | The firmware loads U-Boot as the "kernel" | `-kernel u-boot.bin` |
| `arm_64bit=1` | Starts the ARM cores in AArch64 mode (32-bit is the default; remove for ARM32 builds) | `qemu-system-aarch64` |
| `dtoverlay=disable-bt` | Moves Bluetooth off the PL011 so U-Boot and Linux share one UART | `-serial null -serial mon:stdio` port choice |
 
My working folder now contains:
 
```text
arunkannan@worklab:~/build_uboot/boot$ ls
bcm2711-rpi-4-b.dtb  config.txt  disable-bt.dtbo  fixup4.dat  start4.elf  u-boot.bin
```
 
### Tasks 2.4 and 2.5: Format the SD card and copy the files
 
**Not performed.** I have no physical card, and the QEMU run (lecture slide 34)
boots U-Boot without an SD image. For a real card, the steps would be:
 
```bash
sudo dmesg | tail          # or lsblk: identify the card as /dev/sdX, carefully
sudo umount /dev/sdX1      # if mounted
sudo parted /dev/sdX --script mklabel msdos mkpart primary fat32 1MiB 100%
sudo mkfs.vfat -F 32 /dev/sdX1
sudo mkdir -p /mnt/boot
sudo mount /dev/sdX1 /mnt/boot
sudo cp start4.elf fixup4.dat bcm2711-rpi-4-b.dtb u-boot.bin config.txt /mnt/boot/
sudo mkdir /mnt/boot/overlays
sudo cp disable-bt.dtbo /mnt/boot/overlays/
sync
sudo umount /mnt/boot
```
 
In QEMU, a disk image attached through a loop device (`losetup`) could stand in
for `/dev/sdX`, then be given to QEMU with
`-drive file=sd.img,if=sd,format=raw`.
 
### Task 2.6: Boot (QEMU)
 
QEMU is installed at `~/qemu-11.0.3/qemu-out/usr/local/bin/` (see Part 0).
 
**Getting the paths right.** My first attempts from `~/build_uboot/boot` used
the wrong relative path to QEMU:
 
```text
arunkannan@worklab:~/build_uboot/boot$ ../../qemu-out/usr/local/bin/qemu-system-aarch64 -M raspi4b ...
bash: ../../qemu-out/usr/local/bin/qemu-system-aarch64: No such file or directory
```
 
From `~/build_uboot/u-boot/build`, three levels up is `~`, so the path is
`../../../qemu-11.0.3/qemu-out/...`. Next, the DTB wasn't in the current
folder:
 
```text
arunkannan@worklab:~/build_uboot/u-boot/build$ ../../../qemu-11.0.3/qemu-out/usr/local/bin/qemu-system-aarch64 -M raspi4b -kernel u-boot.bin -dtb bcm2711-rpi-4-b.dtb -display none -serial null -serial mon:stdio
Couldn't open dtb file bcm2711-rpi-4-b.dtb
```
 
**Working command**, using the DTB from my working folder:
 
```bash
cd ~/build_uboot/u-boot/build
../../../qemu-11.0.3/qemu-out/usr/local/bin/qemu-system-aarch64 -M raspi4b -kernel u-boot.bin -dtb ../../boot/bcm2711-rpi-4-b.dtb -display none -serial null -serial mon:stdio
```
 
| Option | Meaning |
|---|---|
| `-M raspi4b` | Emulated Raspberry Pi 4 Model B |
| `-kernel u-boot.bin` | Load U-Boot the way the firmware would (`kernel=` in `config.txt`) |
| `-dtb ...` | Device tree passed to U-Boot |
| `-display none` | No graphics window |
| `-serial null -serial mon:stdio` | First UART discarded; the console UART and the QEMU monitor go to the terminal |
 
I exit with `Ctrl-A`, then `X`. (The lecture slide wraps the command after
`-display`. It has to be typed on one line, or continued with `\`.)
 
#### Serial output
 
```text
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-pcie has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-rng200 has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-thermal has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-genet-v5 has been disabled!
 
 
U-Boot 2024.10 (Dec 14 2026 - 21:27:30 +0530)
 
DRAM:  960 MiB
RPI 4 Model B (0xb03115)
Core:  173 devices, 14 uclasses, devicetree: board
MMC:   mmc@7e300000: 0, mmc@7e340000: 1
Loading Environment from FAT... MMC: no card present
** Bad device specification mmc 0 **
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
cyclic function video_init took too long: 7242us vs 5000us max
Net:   No ethernet found.
 
starting USB...
Bus usb@7e980000: USB DWC2
scanning bus usb@7e980000 for devices... 1 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot:  0
MMC: no card present
MMC: no card present
No EFI system partition
No EFI system partition
Failed to persist EFI variables
Missing RNG device for EFI_RNG_PROTOCOL
MMC: no card present
MMC: no card present
MMC: no card present
MMC: no card present
MMC: no card present
MMC: no card present
MMC: no card present
MMC: no card present
No ethernet found.
No ethernet found.
U-Boot>
```
 
**Result:** U-Boot 2024.10, which I built, started on the emulated Pi 4 and
reached the `U-Boot>` prompt.
 
#### Environment (`printenv`)
 
```text
U-Boot> printenv
arch=arm
baudrate=115200
board=rpi
board_name=4 Model B
board_rev=0x11
board_rev_scheme=1
board_revision=0xB03115
boot_targets=mmc usb pxe dhcp
bootcmd=bootflow scan
bootdelay=2
cpu=armv8
dhcpuboot=usb start; dhcp u-boot.uimg; bootm
ethaddr=52:54:00:12:34:57
fdt_addr=8000000
fdt_addr_r=0x02600000
fdt_high=ffffffffffffffff
fdtcontroladdr=3bb2efc0
fdtfile=broadcom/bcm2711-rpi-4-b.dtb
initrd_high=ffffffffffffffff
kernel_addr_r=0x00080000
loadaddr=0x1000000
preboot=pci enum; usb start;
pxefile_addr_r=0x02500000
ramdisk_addr_r=0x02700000
scriptaddr=0x02400000
serial#=0000000000000000
soc=bcm283x
stderr=serial,vidconsole
stdin=serial,usbkbd
stdout=serial,vidconsole
usb_ignorelist=0x1050:*,
usbethaddr=52:54:00:12:34:57
vendor=raspberrypi
 
Environment size: 742/16380 bytes
```
 
Notes on the environment:
 
- `bootcmd=bootflow scan` with `boot_targets=mmc usb pxe dhcp` explains the
  autoboot attempts. U-Boot tried MMC (no card), USB (no storage), then the
  network (no Ethernet), found nothing to boot, and dropped to the prompt.
- `preboot=pci enum; usb start;` runs before autoboot, which is why
  `starting USB...` appears.
- `kernel_addr_r=0x00080000`, `fdt_addr_r`, `ramdisk_addr_r` are the RAM
  addresses where a later stage will load a Linux kernel, its DTB and an initrd.
- `fdtfile=broadcom/bcm2711-rpi-4-b.dtb` is the DTB a distro boot would load for
  the kernel.
- `fdtcontroladdr=3bb2efc0` is where U-Boot's own running copy of the device
  tree sits after relocation to the top of RAM.
- `ethaddr=52:54:00:...` uses `52:54:00`, the MAC prefix QEMU uses, so it comes
  from the emulated board.
 
#### Comparison with the expected (real Pi 4) log
 
| Expected (real Pi 4) | My QEMU run | Reason |
|---|---|---|
| `U-Boot 2024.10 (Mar 27 2026 ...)` | `U-Boot 2024.10 (Dec 14 2026 - 21:27:30 +0530)` | Same version; the date is my local build time |
| `DRAM: 948 MiB (effective 3.9 GiB)` | `DRAM: 960 MiB` | Different emulated memory size and layout |
| `RPI 4 Model B (0xc03115)` | `RPI 4 Model B (0xb03115)` | QEMU reports a different board revision code (memory-size field `b` vs `c`) |
| `Core: 177 devices, 17 uclasses` | `Core: 173 devices, 14 uclasses` | QEMU disabled PCIe, RNG, thermal and GENET nodes in the DTB (the four warnings at the top) |
| `Card did not respond to voltage select! : -110` | `MMC: no card present` | No SD image attached (`-drive` not used) |
| `Net: eth0: ethernet@7d580000` | `Net: No ethernet found.` | GENET Ethernet (`bcm2711-genet-v5`) is not emulated |
| `PCIe BRCM: link up, 5.0 Gbps x1` | (missing) | PCIe (`bcm2711-pcie`) is not emulated |
| `Bus xhci_pci ...` (USB 3 behind PCIe) | `Bus usb@7e980000: USB DWC2` | Without PCIe there's no VL805 XHCI; QEMU does emulate the DWC2 USB controller |
| (none) | `cyclic function video_init took too long` | Emulation is slower than real hardware |
| (none) | `Missing RNG device for EFI_RNG_PROTOCOL` | Hardware RNG (`rng200`) disabled by QEMU |
| `PHY auto negotiation ... TIMEOUT` | `No ethernet found.` | No Ethernet device at all, so no PHY to wait for |
| `U-Boot>` | `U-Boot>` | Same success condition |
 
---
 
## Doubts for the live session
 
1. If the firmware (or QEMU's `-dtb`) passes a DTB to U-Boot, why does
   `u-boot.bin` also embed one (`u-boot.dtb`)? When is the built-in one used?
2. QEMU printed `bcm2711 dtc: ... has been disabled!`, so it **edits** the DTB I
   pass before giving it to U-Boot. Does the real Pi firmware also modify the
   DTB (memory size, serial number, MAC address, overlays)?
3. `ARCH=arm64` vs `CONFIG_SYS_ARCH="arm"`: which really selects the
   architecture in U-Boot's build?
4. Why does QEMU report `DRAM: 960 MiB` with no "effective" total, while the
   real board shows `948 MiB (effective 3.9 GiB)`? How does U-Boot work out the
   memory banks on the Pi?
5. `fdt_addr=8000000` vs `fdtcontroladdr=3bb2efc0`: which is the DTB handed
   over by the firmware or QEMU, and which is U-Boot's relocated copy?
6. Why does the firmware repo call the Pi 3 DTB `bcm2710-rpi-3-b.dtb` while
   U-Boot and Linux call it `bcm2837-rpi-3-b.dtb`?
7. The Pi 4 has PL011 and mini UARTs. Exactly why is the mini UART unsuitable as
   a console (its clock is tied to the VPU core frequency)?
8. What does `start4.elf` do before jumping to U-Boot, and where does the Pi 4
   EEPROM bootloader end and `start4.elf` begin?
9. In what order does `bootflow scan` try the targets, and how would I make it
   boot from TFTP first (lecture slide 31's fallback pattern)?
10. Which later course steps (Ethernet/TFTP, USB 3, PCIe) will QEMU `raspi4b`
    not be able to cover, and will we need real hardware for them?
 
## Outputs kept for later stages
 
- `~/build_uboot/u-boot/build/`: the complete build (`u-boot`, `u-boot.bin`,
  `u-boot.dtb`, `System.map`, `u-boot.map`, `.config`)
- `~/build_uboot/boot/`: `u-boot.bin`, `bcm2711-rpi-4-b.dtb`, `start4.elf`,
  `fixup4.dat`, `config.txt`, `disable-bt.dtbo`
- `~/qemu-11.0.3/qemu-out/usr/local/bin/qemu-system-aarch64` (QEMU 11.0.3)
- This serial log and environment dump
