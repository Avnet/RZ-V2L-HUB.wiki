# Mastering RZBoardV2L Deployment: Understanding eMMC, Micro SD, and Network Boot

Optimize your RZ/V2L deployment process while learning best practices

![rzboard_v2l](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/b09ad2b2-0074-4d58-830c-b674c32adbc5)

Difficulty: Intermediate

## Tutorial Time

- **Hands-on** Estimate: 30 minutes per boot target

## Table of Contents

- [Mastering RZBoardV2L Deployment: Understanding eMMC, Micro SD, and Network Boot](#mastering-rzboardv2l-deployment-understanding-emmc-micro-sd-and-network-boot)
  - [Tutorial Time](#tutorial-time)
  - [Table of Contents](#table-of-contents)
  - [Prerequisites](#prerequisites)
    - [Hardware Requirements](#hardware-requirements)
      - [Primary Components](#primary-components)
      - [Peripherals](#peripherals)
      - [Repository Dependencies](#repository-dependencies)
  - [Introduction](#introduction)
  - [Understanding Embedded Linux Booting](#understanding-embedded-linux-booting)
  - [Tradeoffs and Considerations](#tradeoffs-and-considerations)
  - [The shared bootloader process](#the-shared-bootloader-process)
    - [Hardware Configuration](#hardware-configuration)
    - [Software \& Ubuntu Configuration](#software--ubuntu-configuration)
      - [Gather the Files](#gather-the-files)
      - [Flashing](#flashing)
  - [Running Serial Sessions with RZBoard V2L](#running-serial-sessions-with-rzboard-v2l)
  - [eMMC Deployment \& Booting](#emmc-deployment--booting)
    - [Gather the File](#gather-the-file)
    - [Launching](#launching)
  - [Micro SD Deployment \& Booting](#micro-sd-deployment--booting)
    - [Gather the WIC File](#gather-the-wic-file)
    - [Micro SD Overview](#micro-sd-overview)
    - [Writing to micro SD](#writing-to-micro-sd)
  - [Network Deployment \& Booting](#network-deployment--booting)
    - [Gather the .bin, .dtb, and .bz2 files](#gather-the-bin-dtb-and-bz2-files)
    - [Network Boot Overview](#network-boot-overview)
      - [Setup and Configuration of Ubuntu Machine](#setup-and-configuration-of-ubuntu-machine)
      - [Configure your TFTP server](#configure-your-tftp-server)
      - [Configure your NFS server](#configure-your-nfs-server)
      - [Set a Static IP Address for Ubuntu PC's Ethernet Interface](#set-a-static-ip-address-for-ubuntu-pcs-ethernet-interface)
      - [Setup a Custom U-Boot Configuration](#setup-a-custom-u-boot-configuration)
  - [Feedback and Contributions](#feedback-and-contributions)

## Prerequisites

Before you begin, make sure you have the following hardware and software in place:

### Hardware Requirements

#### Primary Components

- RzBoard V2L
- **Deployment/Build Host**
  - 64-bit Ubuntu 20.04 LTS

#### Peripherals

- Common Peripherals
  - USB Mouse
  - USB Keyboard
  - USB-Serial adapter cable (I'm using PL2303TA)
  - 1x Ethernet cable
- **For Micro-SD Boot**
  - 1x Micro-SD 32 GB
  - 1x micro-SD-USB adapter
- **For eMMC and/or NFS Boot**
  - 1x Ethernet Cable

#### Repository Dependencies

We will be cloning the following repository *later* in the blog

- [Flashing Utility](https://github.com/Avnet/rzboard_flash_util)

## Introduction

The [RZ/V2L](https://github.com/Avnet/RZ-V2L-HUB) is a flexible AI on the edge device with several viable embedded linux boot configurations. It is an engineering decision to decide what boot configuration is most appropriate; this project covers general embedded linux booting details, boot configuration tradeoffs and considerations, and lastly, how to deploy and boot through eMMC, micro SD, and the network.

![boot_configuration](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/ac91de2d-1991-4d20-8fb9-87e875b1c9d4)

The embedded linux boot process has gathered complexities over the years; but, this project will touch on the primary components relevant to RZBoard V2L. You may also find this project writeup generic enough to help with other embedded linux devices. Thankfully, building embedded linux for arm targets is heavily documented, and you may find resources like the [yocto project](https://docs.yoctoproject.org/) or [Arm Trusted Firmware](https://trustedfirmware-a.readthedocs.io/en/latest/index.html) documentation helpful.

In terms of engineering tradeoffs, there are many reasons why developers may favor one boot configuration over the others. This project will touch on the primary factors supporting and opposing eMMC, SD, and network boot configurations. Anecdotally, I've used all three boot configurations on embedded linux devices. As a hobbyist, I found myself often using SD cards (and replacing them as needed), but as a professional developer, I much preferred network boot for iterative development & eMMC for production.

Once the reader has an understanding of embedded linux booting and decides upon a boot configuration, the final sections of the project will cover how to use each configuration in practice.

## Understanding Embedded Linux Booting

Pressing the power switch on the RZBoard V2L is activating an event sequence similar to other linux devices.

![boot_sequence_diagram](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/67ccbcb9-253e-40c1-928a-d2716f8b8bf6)

The boot process involves: bootloader startup, launching the kernel, and parsing the device tree binary (DTB) and root filesystem (rootfs). RZBoard V2L specifically uses [UBoot](https://en.wikipedia.org/wiki/Das_U-Boot), and the kernel/dtb/rootfs components of the build are managed by the various yocto layers present in the build process- read more [here](https://www.hackster.io/lucas-keller/build-deploy-run-a-qt-enabled-image-on-the-rzboard-v2l-de6c41) or [here (src)](https://github.com/Avnet/meta-rzboard).

To summarize, the following table describes the **role(s)** and possible **locations** of the primary components of the RZBoard V2L boot process.

| Name | Description | Location |
|-|-|-|
| Bootloader | The lowest level hardware initializer. Reads and executes storage offsets to find components (like kernel for example), loads the kernel into RAM, and yields device control to the kernel. | eMMC or QSPI flash |
| Kernel | The core component of the linux operating system. Initializes and manages hardware resources like CPU, memory, drivers. Must be loaded into RAM before full system capabilities are unlocked. | eMMC, micro SD, or TFTP server |
| DTB | Hardware abstracted into a datastructure. This binary describes the system hardware in a generic manner for the kernel to consume. | eMMC, micro SD, or TFTP server |
| Rootfs | The operating system files and directories. Mounted by the kernel during the boot process. | eMMC, micro SD, or NFS server |

Now, review the boot configurations diagram below.

![boot_configuration](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/aae00cdb-39ce-4d70-8399-05da86a4c642)

You can see the RzV2L Linux bootloader is *common* to the 3 boot configurations. To elaborate, the 3 bootloader files: image writer, Bl2 image, and FIP image are required to be flashed to RZBoard V2L before using any specific boot configuration. For micro SD and network booting, the bootloader must be flashed to QSPI; for eMMC booting, the bootloader must be flashed to eMMC. This is as simple as specifying a parameter in your RzBoard V2L flashing utility.

Now, you should understand the core difference between the three boot configurations is where the kernel, DTB, and rootfs are located. Next, I will cover some tradeoffs and considerations of the RZBoard V2L boot methods.

## Tradeoffs and Considerations

Understanding the core difference between boot configurations, practical tradeoffs and considerations can be discussed. Specifically, I will speak to eMMC, micro SD, and network booting the RZBoard V2L; but, the details covered here will often be applicable to other embedded linux devices.

| Topic | eMMC | micro SD | Network |
| - | - | - | - |
| Biggest Pro(s) | Sturdy, simple, and hard to tamper with | Replacable, scalable, & mobile data storage | Centralized storage, updates, & maintenance (can even automate) |
| Biggest Cons(s) | Low flexibility/scaling | Degradation over time (can be mitigated) | Latency or network loss -> degraded performance |
| Longevity | Heavy writing and reading will degrade performance & health | Heavy writing and reading will degrade performance & health | As robust as network & server(s) are (generally robust) |
| Boot Time | Mostly constant, will degrade over time | Mostly constant, will degrade over time | Limited by network bandwidth |
| Deployment Ease | Very easy, use FlashUtility | Easy, use sd-card writer tool | Moderately difficult setup & maintenance required |
| Dev. or Prod. | Generally, prod. | Either | Either (makes dev iteration faster) |
| Maintenance | Replace board | Replace SD card | Centralized maintenance, but have to maintain network health |

In summary: eMMC and SD cards have similar pros/cons derived from hardware specs, while network boot tradeoffs are mostly determined by network capabilities.

So, when should you pick one boot configuration over the other? Here are some examples/use cases.

- eMMC is strong for embedded devices that require little maintenance- think self **checkout monitoring device**.
- Micro SD card booting might be more applicable if you plan to replace or swap SD cards often- think **trail cam**.
- Network booting is very strong for development iteration & centralized maintenance, but maintaining the network comes with its own challenges. Think **distributed camera system in a building/warehouse, or application development**.

How do you use these methds in practice? Later sections of this project will cover the shared bootloader process and configuration-specific processes for eMMC, micro SD, and network booting.

## The shared bootloader process

Common to eMMC, micro SD, and network booting, this section covers how to flash your RZBoard V2L with the three bootloader images:
| Image | File Name | Description |
|-|-|-|
| Flash Image Writer | Flash_Writer_SCIF_rzboard.mot | Application loaded in to received bootloader images over serial and write to eMMC |
| BL2 Image |  bl2_bp-rzboard.srec| Bootloader |
| FIP Image | fip-rzboard.srec | Bootloader, ARM TFA (Trusted Firmware-A) BL31, and u-boot in a combined image |

### Hardware Configuration

Firstly, the RZBoard hardware must be in a SCIF flash configuration.

1. Power off the RZBoard
2. Place the RZBoard into "**SCIF download boot-mode**" by setting:
   1. **BOOT2**=1 by strapping J19-pin1 J1-pin2
   2. **BOOT1**=0 by strapping SW1.1 = ON
   3. **BOOT0**=1 by removing the SD card from MicroSD slot
3. Connect RZBoard & build host such that they can be on the same subnet. **For this demonstration, I connected RZBoard directly to build host via ethernet.** This is only technically needed for flashing the system image, but assuming this configuration now will make later steps easier.
4. Connect the RZBoard with the build host via the USB-Serial cable. The fly leads will connect with the 4-pin debug UART header.

![SCIF_setup](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/d8a015f3-026e-49bc-9016-6aab8ab3aafa)

### Software & Ubuntu Configuration

Additionally, you will need the [flash-writer utility](https://github.com/Avnet/rzboard_flash_util) to send the data over the USB-serial cable. To download the flash writer and its related dependencies, run the following:

```bash
$ mkdir ~/rz_qt5 && cd ~/rz_qt5
$ git clone https://github.com/Avnet/rzboard_flash_util.git
$ cd rzboard_flash_util
$ pip3 install -r requirements.txt
```

The flash-writer tool makes a few assumptions ([README](https://github.com/Avnet/rzboard_flash_util)):

1. The images to be flashed are located in the directory of the flash writer `rzboard_flash-util` (with the original names output by bitbake). This can also be bypassed with parameters (see README)
2. /dev/ttyUSB0 is used (check out the flash writer docs for overriding the default serial port)

Before running the flash-writer, you can verify your USB-Serial device is protected. I'm using a Prolific PL2303TA which shows up in `lsusb` like:

```bash
$ lsusb
...
Bus 001 Device 007: ID 067b:2303 Prolific Technology, Inc. PL2303 Serial Port
...
```

#### Gather the Files

Copy the bootloader files over to the target directory `~/rz_qt5/rzboard_flash_util`. These commands assume you built according to the [RZBoard V2L QT project](https://www.hackster.io/lucas-keller/build-deploy-run-a-qt-enabled-image-on-the-rzboard-v2l-de6c41). Otherwise, just manually drag the 3 bootloader files into `~/rz_qt5/rzboard_flash_util`

```bash
$ cd ~/rz_qt5/yocto_rzboard/build/
$ cp tmp/deploy/images/rzboard/Flash_Writer_SCIF_rzboard.mot ~/rz_qt5/rzboard_flash_util/
$ cp tmp/deploy/images/rzboard/bl2_bp-rzboard.srec ~/rz_qt5/rzboard_flash_util/
$ cp tmp/deploy/images/rzboard/fip-rzboard.srec ~/rz_qt5/rzboard_flash_util/
```

#### Flashing

Before flashing, you must know if you want a eMMC, micro SD, or network boot configuration! **If you plan to use micro SD or network booting**, make sure to include the `--qspi` in your `flash_rzboard.py` command; but, **If you want an eMMC boot**, simply use the `--bootloader` parameter and eMMC flashing is assumed!

The next steps require power cycling, here is a reminder of where the power button is:
![power_button](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/e68588bd-10b5-486c-ba8a-d2417fb47211)

When performing a `--bootloader` flash, follow the flash writer output. The general order of operations will be:

0. Power down RZBoard, configure for **SCIF download boot mode**
1. On build host, run `$ python flash_util.py --bootloader` from `~/rz_qt5/rzboard_flash_util` (for eMMC)
2. Power up RZBoard (Still in SCIF download boot mode)
3. Let the `flash_util.py` script flash the flash writer, bl2, and FIP image.
4. Wait for the `Done flashing bootloader!` flash log
5. Power down the RZBoard, removing the BOOT2 flywire strapping J19-pin1 J1-pin2
6. Power on the RZBoard

[Because I just implemented the --qspi feature for the rzboard_flash_util](https://github.com/Avnet/rzboard_flash_util/pull/12), I'll showcase my usage of the utility in preparation for a micro SD boot.

```bash
$ python flash_rzboard.py --qspi --bootloader
Please power on board. Make sure boot2 is strapped.
Writing Flash Writer application.
Done writing Flash Writer application.
Clearing QSPI flash
Done clearing QSPI flash
Flashing bl2 image to QSPI
Done flashing bl2 image to QSPI
Flashing FIP image to QSPI
Done flashing FIP image to QSPI
Done flashing bootloader!
```

## Running Serial Sessions with RZBoard V2L

Ready to boot your RzBoard and interact with it? Need to modify U-Boot parameters before launching? Here are the default serial port parameters for the debug port you're using to flash:

- Baud rate: 115200
- Data bits: 8
- Parity: None
- Stop bits: 1

## eMMC Deployment & Booting

This section will detail the final step of flashing the linux system image, assuming you've already completed the steps of *The shared bootloader process* section above.

<details>
  <summary>Click to expand/collapse eMMC Deployment & Booting</summary>

### Gather the File

This section depends upon one image file:

| Image | File Name | Description |
|-|-|-|
| System Image | avnet-core-image-rzboard.wic | Contains the linux kernel, device tree (dtb), and root filesystem (rootfs) in a minimized format. |

Copy the system image file over to the target directory `~/rz_qt5/rzboard_flash_util`. These commands assume you built according to the [RZBoard V2L QT project](https://www.hackster.io/lucas-keller/build-deploy-run-a-qt-enabled-image-on-the-rzboard-v2l-de6c41). Otherwise, just manually drag the system image file into `~/rz_qt5/rzboard_flash_util`

```bash
$ cd ~/rz_qt5/yocto_rzboard/build/
$ cp tmp/deploy/images/rzboard/avnet-core-image-rzboard.wic ~/rz_qt5/rzboard_flash_util/
```


Lastly, flash the system image using `--rootfs` flash writer parameter. For `--full` *or* `--rootfs`, `flash_util.py` will try to automatically find the RZBoard IP address, unless you specify a static IP. For this demonstration, I preferred to use a static IP.

When performing a `--rootfs` flash, follow the flash writer output. The general order of operations will be:

0. Power down RZBoard, configure for SCIF download boot mode
1. Exit SCIF download mode by removing the BOOT2 flywire strapping J19-pin1 J1-pin2. Leave BOOT1 and BOOT0 untouched.
2. Give build host 192.168.1.X IP so it can share same subnet with RZBoard. Personally, I ran `$ ifconfig eno1 192.168.1.88`, as eno1 was the ethernet port connected directly to the RzBoard.
3. On build host, run `$ python flash_util.py --rootfs --static_ip 192.168.1.99` from `~/rz_qt5/rzboard_flash_util`
4. Wait for the `Power on Board. Make sure boot2 strap is NOT on` flash log
5. Power on the RZBoard
6. Wait for the `Finished. Total time: X.Ys` log before rebooting the RZBoard

>NOTE: Use your prefered parameters/method, but know the RZBoard & build host must be on the **same subnet**. More information on the flashing utility can be found in the [README](https://github.com/Avnet/rzboard_flash_util)

```bash
$ cd ~/rz_qt5/rzboard_flash_util/
$ python flash_rzboard.py --rootfs --static_ip 192.168.1.99
Power on board. Make sure boot2 strap is NOT on.
Waiting for device...
Setting static IP: 192.168.1.99
Putting device into fastboot mode
Device in fastboot mode
error: no response from target
< waiting for udp:192.168.1.99>
fastboot: verbose: Do flash rawimg /home/ljkeller/code/rzv2l/rzboard_flash_util/avnet-core-image-rzboard.wic
fastboot: verbose: target reported max-download-size of 117440512 bytes
Sending sparse 'rawimg' 1/27 (102256 KB)           OKAY [ 11.173s]
Writing 'rawimg'                                   OKAY [ 20.617s]
Sending sparse 'rawimg' 2/27 (114684 KB)           OKAY [ 12.525s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.997s]
Sending sparse 'rawimg' 3/27 (114684 KB)           OKAY [ 12.511s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.965s]
Sending sparse 'rawimg' 4/27 (114684 KB)           OKAY [ 12.522s]
Writing 'rawimg'                                   OKAY [ 10.126s]
Sending sparse 'rawimg' 5/27 (114684 KB)           OKAY [ 12.532s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.935s]
Sending sparse 'rawimg' 6/27 (114684 KB)           OKAY [ 13.524s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [ 10.106s]
Sending sparse 'rawimg' 7/27 (114684 KB)           OKAY [ 12.520s]
Writing 'rawimg'                                   OKAY [  9.933s]
Sending sparse 'rawimg' 8/27 (114684 KB)           OKAY [ 12.543s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [ 10.112s]
Sending sparse 'rawimg' 9/27 (114684 KB)           OKAY [ 13.457s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.931s]
Sending sparse 'rawimg' 10/27 (114684 KB)          OKAY [ 12.519s]
Writing 'rawimg'                                   OKAY [  9.924s]
Sending sparse 'rawimg' 11/27 (114684 KB)          OKAY [ 12.536s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [ 10.106s]
Sending sparse 'rawimg' 12/27 (114684 KB)          OKAY [ 13.537s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.940s]
Sending sparse 'rawimg' 13/27 (114684 KB)          OKAY [ 12.527s]
Writing 'rawimg'                                   OKAY [  9.937s]
Sending sparse 'rawimg' 14/27 (114684 KB)          OKAY [ 12.523s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.925s]
Sending sparse 'rawimg' 15/27 (114684 KB)          OKAY [ 12.609s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.942s]
Sending sparse 'rawimg' 16/27 (114684 KB)          OKAY [ 12.524s]
Writing 'rawimg'                                   OKAY [ 15.702s]
Sending sparse 'rawimg' 17/27 (114684 KB)          OKAY [ 12.527s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.972s]
Sending sparse 'rawimg' 18/27 (113788 KB)          OKAY [ 12.409s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [ 15.134s]
Sending sparse 'rawimg' 19/27 (114684 KB)          OKAY [ 12.531s]
Writing 'rawimg'                                   OKAY [  9.985s]
Sending sparse 'rawimg' 20/27 (114684 KB)          OKAY [ 12.529s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.960s]
Sending sparse 'rawimg' 21/27 (113976 KB)          OKAY [ 12.466s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.885s]
Sending sparse 'rawimg' 22/27 (114684 KB)          OKAY [ 12.532s]
Writing 'rawimg'                                   OKAY [  9.975s]
Sending sparse 'rawimg' 23/27 (114684 KB)          OKAY [ 12.525s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.932s]
Sending sparse 'rawimg' 24/27 (114684 KB)          OKAY [ 12.515s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.948s]
Sending sparse 'rawimg' 25/27 (114684 KB)          OKAY [ 12.514s]
Writing 'rawimg'                                   OKAY [  9.932s]
Sending sparse 'rawimg' 26/27 (114684 KB)          OKAY [ 12.172s]
Writing 'rawimg'                                   (bootloader) writing
OKAY [  9.925s]
Sending sparse 'rawimg' 27/27 (104524 KB)          OKAY [ 11.985s]
Writing 'rawimg'                                   (bootloader) writing
(bootloader) writing
(bootloader) writing
OKAY [ 73.463s]
Finished. Total time: 693.934s
```

Once this process has complete, you should be ready to launch!

### Launching

Upon rebooting your rzboard, you should see the following U-Boot logs from your serial connection:

```text
...
Importing environment from mmc0 ...
switch to partitions #0, OK
mmc0(part 0) is current device
... (kernel launch, etc...)
```

Enjoy!

</details>

## Micro SD Deployment & Booting

This section will detail the final step of flashing the linux system image to microSD, assuming you've already completed the steps of *The shared bootloader process* section above.

<details>
  <summary>Click to expand/collapse Micro SD Deployment & Booting</summary>

### Gather the WIC File

This section depends upon one image file:

| Image | File Name | Description |
|-|-|-|
| System Image | avnet-core-image-rzboard.wic | Contains the linux kernel, device tree (dtb), and root filesystem (rootfs) in a minimized format. |

### Micro SD Overview

Booting from SD card requires a QSPI boot configuration with some extra steps. The procedure can be summarized as:

1. Power off the RZBoard
2. Configure BOOT parameters:
   1. **BOOT2**=0 (no flywire strapping J19-pin1 J1-pin2)
   2. **BOOT1**=0 by strapping SW1.1 = ON
   3. **BOOT0**=1 by removing the SD card from MicroSD slot
3. Deploy system image to micro SD (covered below)
4. Insert micro SD card into RZBoard
5. Power on the RzBoard

Here is an image depicting the boot configuration:

![qspi_boot_configuration](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/94068d32-30a0-44f4-b204-155ca9181be7)

Follow steps 1 and 2 before continuing.

### Writing to micro SD

Writing to the micro SD is trivial thanks to Ubuntu's build in disk image writer tool. Here are the steps with some visual aid.

Insert your micro SD card into your Ubuntu machine. Personally, I use a USB C hub for this.

Find your .wic file in the ubuntu File explorer. Right click > `Open With Disk Image Writer`

![open_with_disk_image_writer_wic](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/8c8f64e9-341e-4c81-b25c-1109a3ce6dca)

Now, select the micro SD in the list of available disks.

![select_sd_wic](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/c1ba8959-3b48-45ab-9e70-80d5e323e28d)

Begin writing by clicking `Start Restoring...`.

![start_restoring_wic](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/f4c7b863-0de8-442b-b2a7-a7ce102249bb)

Confirm you want to write the SD card by clicking `Restore`.

![restore_wic](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/281a1bd5-618a-4a13-bdff-bbc551666775)

The disk writing process will now begin, and the image writer will notify you the process is complete. Once the process is complete, you should see how the micro SD is now partitioned:

![partitions_wic](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/82c9f965-1155-48c6-a15d-980b2b430773)

The device tree and kernel are in the 500 MB FAT32 partition, while the rootfs is placed in the 4.1 GB Ext4 partition.

Make sure to Eject the micro SD in software before physically ejecting it. Next, insert the micro SD into the RzBoard before powering the board on.

Here is an example of the micro SD boot logs:

![uboot_logs_sd](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/6677d1e7-befd-4366-abb2-1521af9c8b3f)

Look how easy the micro sd process is- go ahead and login!

**Username**: root

**Password**: avnet


</details>

## Network Deployment & Booting

This section will detail the network boot process, assuming you've already completed the steps of *The shared bootloader process* section above.

<details>
  <summary>Click to expand/collapse Network Deployment & Booting</summary>

### Gather the .bin, .dtb, and .bz2 files

This section depends upon three files:

| Image | File Name | Description |
|-|-|-|
| Kernel Image | Image-rzboard.bin | Contains the linux kernel (on the order of 20 MB) |
| DTB | rzboard.dtb | Contains the device tree (dtb) ( on the order 50 kB) |
| Rootfs Image | avnet-core-image-rzboard.tar.bz2 | Contains the root filesystem (rootfs) (on the order of 2 GB) |

After gathering these files, you are ready to setup your Ubuntu machine for network deployment.

### Network Boot Overview

Network boot requires a custom QSPI boot configuration on the RzBoard with a nfs and tftp server setup on an Ubuntu machine. The procedure can be summarized as:

1. Power off the RZBoard
2. Configure BOOT parameters:
   1. **BOOT2**=0 (no flywire strapping J19-pin1 J1-pin2)
   2. **BOOT1**=0 by strapping SW1.1 = ON
   3. **BOOT0**=1 by removing the SD card from MicroSD slot
3. Initialize NFS and TFTP server on Ubuntu machine
   1. Deploy system image and DTB to TFTP server
   2. Deploy rootfs to NFS server
4. Power on the RzBoard
5. Configure RzBoard for NFS boot in U-Boot
6. Reboot RzBoard

Here is an image depicting the boot configuration:

![qspi_boot_configuration](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/94068d32-30a0-44f4-b204-155ca9181be7)

Follow steps 1 and 2 before continuing.

#### Setup and Configuration of Ubuntu Machine

First, you must download nfs and tftp server dependencies; then create a directory to serve the kernel and DTB out of.

```bash
$ sudo apt-get update
$ sudo apt-get install tftp tftpd-hpa nfs-common nfs-kernel-server cu
$ sudo mkdir /tftpboot
```

#### Configure your TFTP server

Configure your tftp server for serving out of `/tftpboot` on port 69. This requires sudo permissions. For example

```bash
sudo vi /etc/default/tftpd-hpa
```

Update the params to look like:

```text
TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/tftpboot"
TFTP_ADDRESS=":69"
TFTP_OPTIONS="--secure"
```

Start the TFTP server, then confirm it has started using the commands below:

```bash
$ sudo systemctl enable tftpd-hpa
$ sudo systemctl restart tftpd-hpa

$ sudo chmod 777 /tftpboot
$ sudo echo “Hello” > /tftpboot/hello.txt
$ sudo tftp localhost
> get hello.txt
```

If no error message is displayed, the TFTP server is successfully started. Enter `q` to exit from the tftp prompt

> Note: If above command did not show the expected result, then you should restart the Ubuntu hostPC, and try this again

Locate RZBoard's Linux kernel Image file and dtb file, then move/copy these into the TFTP server folder at /tftpboot. **The image file should be shortened to Image.bin, while the DTB file should be renamed to rzboard.dtb.** Renaming these files will make our U-Boot configuration later easier.

For example, my most recent build files looked like this originally (at my build path `/home/username/code/rzv2l/main/yocto_rzboard/build/tmp/deploy/images/rzboard`):

```text
Image--5.10.145+gitAUTOINC+fe9d9833ad-r1-rzboard-20230915143205.bin
rzboard--5.10.145+gitAUTOINC+fe9d9833ad-r1-rzboard-20230915143205.dtb
```

```bash
ls /tftpboot
Image.bin  rzboard.dtb
```

#### Configure your NFS server

Start the NFS server and create a directory for RZBoard's NFS service:

```bash
$ sudo /etc/init.d/nfs-kernel-server start
$ sudo mkdir /nfs/rzv2l -p
```

Modify the NFS server configuration, by adding the following line at end of the `/etc/exports` file:

```bash
$ vi /etc/exports
```

```text
…
/nfs/rzv2l *(rw,no_subtree_check,sync,no_root_squash)
```

Refresh the NFS server, then confirm the NFS server is successfully started by executing the following command. If the same result is shown, the NFS server is successfully started.

```bash
$ sudo exportfs -a
$ showmount -e localhost

Export list for localhost:
/nfs/rzv2l *
```

Note: If above command did not show the expected result, please restart the Ubuntu PC, and try it again.

Locate the large Linux filesystem archive file. My most recent build output `avnet-core-image-rzboard-20230919181523.rootfs.tar.bz2` for example, and **rename the file to avnet-core-image-rzboard.rootfs.tar.bz2** . Finally, execute the following command on the Ubuntu host PC (with NFS server already started) to extract the RZBoard file system into the NFS server folder:

```bash
$ sudo tar xfj <PATH_to_FILE>/avnet-core-image-rzboard.tar.bz2 -C /nfs/rzv2l
```

The rootfs should extract into the `/nfs/rzv2l` directory as follows:

```bash
$ ls /nfs/rzv2l
bin  boot  dev  etc  home  lib  lib64  media  mnt  proc  run  sbin  sys  tmp  usr  var
```

#### Set a Static IP Address for Ubuntu PC's Ethernet Interface

For the Ethernet communication between host PC and RZBoard, the IP address of the Ubuntu PC must be static. Implement this using one of these two methods:

- Configure the DHCP server of your network router to reserve / always assign the same IP address (eg. 192.168.1.77) to the Ubuntu host PC
- Alternatively, disable the default network settings on the Ubuntu PC, then create a new network netplan.yaml file, specifying this static IP address. eg.Disable the network settings:

```bash
$ sudo mv /etc/netplan/01-network-manager-all.yaml /etc/netplan/01-network-manager-all.yaml.disabled
```

Create `/etc/netplan/99-netcfg.yaml` and add the following line (the name `enp0s3` may be different, depending on environment):

```bash
network:
    version: 2
    ethernets:
        enp0s3:
            addresses: [192.168.1.77/24]
            gateway4: 192.168.1.1
            nameservers:
                addresses: [192.168.1.1]
                search: []
            optional: true
```

Restart the network:

```bash
$ sudo netplan apply
```

#### Setup a Custom U-Boot Configuration

Open a serial terminal like putty/screen/minicom & connect with the default settings in the *Running Serial Sessions with RZBoard V2L* section above. Power on your RZBoard V2L. Immediately following power-up of RZBoard, repeatedly press the ENTER key in your serial terminal to interrupt the u-boot autoboot sequence.

At the u-boot console prompt, enter new u-boot environment settings as follows:

```bash
env default -a
setenv ipaddr 192.168.1.11
setenv serverip 192.168.1.77
setenv netmask 255.255.255.0
setenv ethaddr 02:11:22:33:44:55
setenv boot_tftp 'tftpboot 0x48080000 Image.bin; tftpboot 0x48000000 rzboard.dtb; booti 0x48080000 - 0x48000000'
setenv bootargs root=/dev/nfs rw nfsroot=${​​​​serverip}​​​​​​​​​​​:/nfs/rzv2l,nfsvers=3 ip=${​​​​​​​​​​​ipaddr}​​​​​​​​​​​​​​​​​​:${​​​​​​​​​​​​​​​​​​serverip}​​​​​​​​​​​​​​​​​​::${​​​​​​​​​​​​​​​​​​netmask}​​​​​​​​​​​​​​​​​​:rzv2l:eth0
setenv bootcmd run boot_tftp
saveenv
boot
```

Entering boot command at end of this list, restarts the bootloader sequence. You should notice some obvious, network-specific U-Boot logs at this point. Example:

![nfs_boot_uboot_logs](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/8d069462-a5f2-462a-9449-7d6caef98875)

After U-boot, log messages from successful loading of Linux should be displayed.

Now, changes to your ubuntu files in /nfs/rzv2l will be be directly reflected on RZBoard V2L!

</details>

## Feedback and Contributions

We welcome feedback, bug reports, and contributions. If you encounter any issues or have suggestions for improvements, please feel free to [open an issue](https://github.com/Avnet/meta-rzboard/issues) or submit a pull request. Our support will be focused on the meta-rzboard repository.
