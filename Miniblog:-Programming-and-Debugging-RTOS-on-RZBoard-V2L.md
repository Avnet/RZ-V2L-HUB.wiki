# Bootstrapping RTOS Development on RZBoard V2L

## Getting Started

Picking the right processing unit for the job is usually your operating system's responsibility. Yet, when it comes to systems like RZBoard V2L with two high powered CPU cores, an AI accelerator, and a seperate efficiency core, the developer is in control.

Doing real-time computer vision on the AI accelerator + A55 cores is the obvious choice, but how can we offload work to the non-linux, efficiency core on RZBoard? This brief project will bridge that gap. Offloading processing to RZboard's M33 core is not difficult or confusing, it just requires downloading an IDE, downloading a software package, and obtaining a Segger J-Link tool. Of course, there is some minor configuration besides that, but I'll show you how to bootstrap RTOS development on RZBoard V2L.

Let's start by downloading the official documentation to work alongside. To know what you're looking for, you'll need some background information.
Renesas provides a flexible software package (FSP) that provides a foundation to development on the M33 core. This package contains abstractions like the hardware abstraction layer (HAL) to developers on RZV family devices; additionally, this package helps configure RTOS or no-RTOS projects because the M33 core does not run Linux like the A55s. **Yes, multi-os development. You'll have two operating systems running concurrently, sharing memory and peripherals.**

Lets get started by visiting the Renesas [Renesas RZV2L product page](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/rz-mpus/rzv2l-general-purpose-microprocessor-equipped-renesas-original-ai-accelerator-drp-ai-12ghz-dual-core-arm) and downloading the FSP documentation: _Getting Started with Flexible Software Package document_

![chrome_Fd3klCBttQ](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/0659cc11-2870-40b6-b26f-0241b6ed3d16)

Make sure to read through the documentation briefly. Note the minimum system requirements:

![image](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/180365ce-5a16-4708-9c2f-0a58ad149b2d)

### Download Renesas e2 Studio

Second, download the e2 Studio IDE. At the time of this blog, [e² studio](https://www.renesas.com/us/en/software-tool/e-studio#overview) hosts
 the latest installer for windows: _e2 Studio 2023-10_. Download the latest windows installer- you will have to log in or sign up as necessary.

> [!NOTE]
> If you're far in the future, check out the _Getting Started with Flexible Software Package_ document, head to the Download section. Visit Renesas' website to download e² studio 2023-X installer for Windows.

![chrome_q0s4PDJOW1](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/2e75c8f5-3f9c-4faf-a599-e4f95fad6a19)

Once the zip package is done downloading, extract and run the e2 Studio exe. For example, is named _setup_e2_studio_2023-10.exe_.

### Configuring Renesas e2 Studio Download

Your download configuration may differ from mine, please take care to read the Getting Started with Flexible Software Package document notes. Here, I'll show a basic configuration.

> [!WARNING]
> Be sure to select your toolchain dependencies **GNU ARM Embedded 9.2.1 2019q4** , **LibGen for GNU ARM Embedded** in the _Additional Software_ tab, or there will be issues in the compile/deploy stage.

![installer_fXHvBsIbI1](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/232cfe41-d1c8-41f3-a0b7-e6be94574181)

> [!NOTE]
> If you install your e2 studio to a non-standard location, make sure to take note of the path. You will need this later in [FSP Setup](#FSP-setup)

#### Toolchain Setup

You should eventually see some popups to configure your language, and toolchain. Step through the configuration applying settings as necessary. You may want to take note of the GNU ARM Embedded 9.2.1 2019q4 install location for later.

![gcc-arm-none-eabi-9-2019-q4-major-win32-sha2_V01YCaH1FL](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/0a2af1a2-38d0-47f0-84d8-090257f6a350)

Make sure to select _Add path to environment variable_

![image](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/d6484c47-21e4-448b-873b-a19297b38488)

Finally, setup LibGen for GNU ARM Embedded against your GNU ARM Embedded 9.2.1 2019q4.

![LibgenUpdateInstall_v1 2022 09_zHuJ4bAvQo](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/b410330b-d924-418c-9cdb-2d8fb07eb2ff)

#### FSP Setup

Before we can get started with our project, we need to download the FSP into e2 studio. Currently, we have the toolchain dependencies, but not the board specific packages that are used to generate the HAL + RTOS/bare metal code. There should be a direct link to the FSP pack inside the _Getting Started with Flexible Software Package document_ documentation; however, you should also be able to find the FSP pack on the [Renesas RZV2L product page](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/rz-mpus/rzv2l-general-purpose-microprocessor-equipped-renesas-original-ai-accelerator-drp-ai-12ghz-dual-core-arm)

![chrome_5CxgU6MQje](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/e3065173-786e-43c0-837f-4fabcf7a9c82)

Now (with e2 Studio not running) run the FSP setup executable, installing into your Renesas e2 studio file path.
> [!NOTE]
> e2 studio is installed to C:\Renesas\e2_studio\ by default. Having trouble finding your install location? Run e2 Studio and check the help menu. In the top of the main window **Help > About e2 studio > Installation details** (now several tabs, like _Configuration_ will have more details).

![RZV_FSP_Packs_v1 1 0_(1)_HiKDNaz7qt](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/49e11c43-0929-42ff-aa5b-64752ae52e04)

## Creating the Blinky Project

Finally, its time to get into the IDE and develop! Launch e2 studio, and start a new c/c++ project configuring for the RZV FSP and arm toolchain. Most of these configuration options are up to you- I'll be writing a c program that uses RTOS with dynamic allocation.

![e2studio_dFw4DxInRh](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/b2ae8607-e12b-43e5-83b7-784846b637c0)

> [!NOTE]
> If your project creation looks vastly different to mine (no templates or OS selection), e2 studio may be struggling to find the FSP install. I recommend
> carefully reinstalling the FSP.

### Testing the Build / Toolchain

Briefly, lets compile the project to see if the generated code and toolchain get along nicely. Click the hammer icon in the top left of e2 studio.

![e2studio_v59hwOeMnZ](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/7e3dcb80-6a5d-4b47-831c-fc60d0eb5e9d)

Great, in the console output we can see we built our .elf in only 3 seconds!

> [!NOTE]
> If this process failed for you, you may have the wrong [toolchain setup](#Toolchain-Setup)

### Setup the hardware

![e2studio_n1G12FnbC4](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/1b559563-9175-4fdc-959c-7231f2835604)

### Reading the code

Feel free to read _Getting Started with Flexible Software Package_ more to understand how the code generation works in this project (and what modules are included for development). I'm going to give a high-level overview of the important files and what they do.

| File | Description |
| ---- | ----------- |
| blinky\rzv_gen\main.c | Initializes board / HAL, queueing blinky thread |
| blinky\src\blinky_thread_entry.c | Continuously Toggles g_bsp_leds IO |
| blinky\rzv\board\rzv2l_smarc\board_leds.c | Defines the array of IO we want to toggle |

**blinky\rzv\board\rzv2l_smarc\board_leds.c** is the only file we need to change. The generated code assumes we are using an LED peripheral module (PMOD), but RZBoard has on-board LEDs!

### Writing code and deploying

Knowing board_leds.c contains the LED array definition, we just need to adjust the array to target our on-board GPIO.

Reviewing the [RZBoard Hardware user guide](https://www.avnet.com/wps/wcm/connect/onesite/86d72e54-3eef-4ceb-8464-de54e28dd79f/RzBoard+V2L+Hardware+User+Guide+%28v1.0%29.pdf?MOD=AJPERES&CACHEID=ROOTWORKSPACE.Z18_NA5A1I41L0ICD0ABNDMDDG0000-86d72e54-3eef-4ceb-8464-de54e28dd79f-ogmeSxB), its obvious that our on-board LEDS are on three GPIO pins. Fortunately, all we need to do is reference these HAL defined pins in our `g_bsp_prv_leds` array. The program automatically accommodates for the increased array size, all we have to do is deploy 🙂.

![image](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/7ce6e469-8e65-4e00-bfb1-34de33e28be7)

Reading through HAL code (bsp_io.h), you will discover the pins mentioned above correspond to the HAL definitions below.

| LED Color | HAL PIN |
| --------- | ------- |
| Red | BSP_IO_PORT_08_PIN_01 |
| Green | BSP_IO_PORT_17_PIN_02 |
| Blue | BSP_IO_PORT_19_PIN_01 |

Optionally, you may disable the blue LED on the Linux side before building & deploying your M33 code by running `echo none > /sys/class/leds/led_blue/trigger` in your Linux shell.

Here is an example of the full process.

https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/4963d1ee-71e4-4c41-87c9-62800b8aec51

## Conclusion

There you have it! You now know how to get started with multi-OS development on RZBoard.

As you can see, the Renesas e2 IDE with FSP integration automates a significant portion of the boilerplate and fiddling that you may find yourself doing in traditional embedded environments. Furthermore, RZBoard's out of box support for multi-os development means developers can get straight to developing. There is no reason you couldn't get started with concurrent Linux and RTOS development the day your RZBoard is unboxed. 
