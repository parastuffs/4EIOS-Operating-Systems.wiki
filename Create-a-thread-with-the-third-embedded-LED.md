The `threads` sample code only uses two out of the three embedded LED on the Longan Nano.
In this exercise, you will add a new thread to make this third LED blink as well.

## Create a new project
Refrain from modifying the sample code, keep it clean for future reference.
Copy the project folder `samples/basic/threads/` anywhere you want.
In my case, I set it in `OS-LAB/GPIO-blink-three-LEDs/`

The structure of your project folder should be as follows:
```sh
.
├── CMakeLists.txt
├── prj.conf
├── sample.yaml
└── src
    └── main.c
```
You can keep the three files other than `main.c` as-is, their content does not matter for the exercise.

## Where are the LED defined?
In the code, LEDs are defined using a mysterious line:
```c
#define LED0_NODE DT_ALIAS(led0)
```

The `led0` keyword is defined in another file entirely.
Like most modern Linux operating systems, Zephyr defines its hardware using a [**device tree**](https://www.devicetree.org/), which uses configuration files passed at boot time, rather than hardcoding details.

There are three main files that are of interest to us.
1. `zephyr/dts/riscv/gd/gd32vf103.dtsi`
It defines most of the devices available in the SoC: timers, UART, SPI, GPIOs, ADCs, ...

2. `zephyr/boards/riscv/longan_nano/longan_nano-common.dtsi` (on Windows: `zephyr\boards\sipeed\longan_nano\longan_nano-common.dtsi`)

3. `/zephyr/build/zephyr/zephyr.dts`
Compiled DTS that will actually be used by Zephyr. It contains everything, but it requires the project to be built. In order to build this file, we need the aforementioned two files that lie in Zephyr source tree.
It defines some of the default devices and **aliases**.
Take a closer look at that part of the file.

You should see the following line:
```
led0 = &led_red;
```

The left part is the alias we used in the code, the right part is a reference to another part of the DTS.
Tracking it down, we find these lines (in `zephyr/boards/sipeed/longan_nano/longan_nano-common.dtsi`):
```
led_red: led_red {
  gpios = <&gpioc 13 GPIO_ACTIVE_LOW>;
  label = "LED_R";
};
```
This means that the red LED is actually connected to the `C13` GPIO of the SoC.



## Add the blue LED
Now that you understand how we defined the first two LEDs, define a new thread that makes the blue LED blink.


