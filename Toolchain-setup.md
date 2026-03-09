Zephyr comes with a handy tool called `West` that does most of the heavy lifting for you.
The official documentation has [a guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html) to help you install everything you need on your computer.

> [!CAUTION]
> Do not use WSL. If on Windows, follow the Windows tab in the [guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html).

Follow it thoroughly, but here are the main steps:

1. [Install general dependencies](https://docs.zephyrproject.org/latest/develop/getting_started/index.html#install-dependencies). I had to install `python-pyelftools` as well on my computer.
2. [Install West in a virtual Python enrivonment](https://docs.zephyrproject.org/latest/develop/getting_started/index.html#get-zephyr-and-install-python-dependencies), create a project with `west init ~/zephyrproject` (it takes a few seconds), then update the project to download Zephyr sources with `west update` (it takes a few **minutes** to download everything). The folder takes around **5GB** of disk space. Most of it is taken up by the various HAL in `modules/hal`. If you just want to use the Longan Nano and want to free up some space, you can remove everything *except* the `gigadevice` and `nordic` folders.
3. [Install the Zephyr SDK](https://docs.zephyrproject.org/latest/develop/getting_started/index.html#install-the-zephyr-sdk). The archive you need to download is over 1GB and is over **7GB** once extracted. Again, we only need the `riscv64` toolchain, so you can remove the others if you are short of disk space (do so at your own risks). This can be done by specifying the toolchain to install with the SDK: `west sdk install --toolchains riscv64-zephyr-elf`

The next step is to build a sample to make sure everything works. Navigate to your project directory (replace with the correct path):
```sh
cd zephyrproject/zephyr
```
and build the project:
```sh
west build -p always -b longan_nano samples/basic/blinky
```
`-p always` means we clean up the build directory before compiling the current project, we start from scratch.
`-b longan_nano` tells which board we target.
`samples/basic/blinky` is the path to the project folder. Go take a look, you should see the following structure:

```
.
├── CMakeLists.txt
├── prj.conf
├── README.rst
├── sample.yaml
└── src
    └── main.c
```

## Meet your board
The [Longan Nano](https://wiki.sipeed.com/hardware/en/longan/Nano/Longan_nano.html) is a RISC-V development board that runs on a GigaDevice GD32VF103CBT6 single core. Amongst other things, it has an embedded RGB LED, two buttons and UART/JTAG interfaces that sticks out on the opposite side from the USB-C port.

![Longan-nano_PINOUT](https://github.com/parastuffs/4EIOS-Operating-Systems/assets/2773644/69adf3b3-d96b-4edb-a963-8a132be8cf0c)

To flash the board with the program you built earlier, connect the USB-C cable, and follow this procedure to put it in DFU mode:
1. Press and hold the `BOOT0` button.
2. Press and release the `RESET` button.
3. Release the `BOOT0` button.
You should see a solid red light close to the USB port.

From the same terminal where you built you sample, run the following command:
```sh
west flash --runner dfu-util
```
It should show you the erasure and then flashing progress.

Press the reset button and voilà, you should see the red LED blink.


## Windows procedure
By default, Windows does not have the required driver to flash the board using DFU.

1. Download [this DFU driver archive](https://claco.ecam.be/#/workspace/4eios40/resources/gd32-mcu-dfu-tool-v3-8-1-5784-1) (alternative link [here](https://mega.nz/folder/A8g1Hb4J#WcuoqvbpasKlVB8-YEpWPA/file/NhhkCYpA)).
2. Extract the archive and navigate to the folder `GD32_MCU_Dfu_Tool_V3.8.1.5784_1/GD32 MCU Dfu Drivers_v1.0.1.2316/x64`. 
3. Launch the executable `GD32 MCU Dfu Drivers.exe` as an administrator and install the driver.
4. **Reboot your computer**.
4. Download [USB Driver Tool](https://visualgdb.com/UsbDriverTool/) and launch it.
5. Set your board in DFU mode, it should appear in the USB Driver Tool window as `GD32 Device in DFU Mode` with vendor ID `28E9` and Device ID `0189`. Right click that element and select `Install Libusb - WinUSB`.
You only need to do this once in order for Windows to now recognise this device correctly and have the appropriate driver installed.
6. Download the [DFU static binary](https://claco.ecam.be/#/workspace/4eios40/resources/dfu-util-static-win32) (alternative link [here](https://mega.nz/folder/A8g1Hb4J#WcuoqvbpasKlVB8-YEpWPA/file/VtoWyCwD)).
7. Extract the archive and add the resulting folder to your `PATH`.

You should now be able to run the command `west flash --runner dfu-util` to flash your board.
You might get an error message stating an error 74, but as long as you see before `File downloaded successfully`, we don't care.