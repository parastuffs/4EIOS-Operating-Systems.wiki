Up until now, we only used devices that were already defined in the DTS. For example, LEDs had an alias entry that made them easy to include in our code.
What if we want to use a single GPIO pin?

## Add an entry in the DTS: create an overlay

Zephyr works with an *overlay* system. It is a DTS-like definition that is applied on top of the default DTS in order to easily define new aliases, chosen devices, ...

Create a new file called `app.overlay` in the root folder of your project.
Your project structure should look like this:
```
.
├── app.overlay
├── CMakeLists.txt
├── prj.conf
├── sample.yaml
└── src
    └── main.c
```

Let us define the `A7` in the `app.overlay` file:
```
/ {
  pins {
    compatible = "gpio-leds";
    a7: a7 {
      gpios = <&gpioa 7 GPIO_ACTIVE_HIGH>;
      label = "PIN_TRIGGER_LOGIC_A7";
    };
  };
};
```

## Use the GPIO in your code
Since we did not define an *alias* for the GPIO, we cannot use the exact same macro as for the LED.
It stays simple, though:
```c
#define A7_NODE DT_NODELABEL(a7)
```
The argument of the macro if the label we defined in the overlay earlier.

Now do things with this GPIO in your code. Look at how the LED is used, your new GPIO can use the exact same functions, namely:
```c
gpio_pin_configure_dt() // set the GPIO as an output
gpio_pin_set() // Set the GPIO high or low
```


## Use the logic analyser to watch the GPIO
Connect the logic analyser to your pin and capture data to see it toggle.

## Illustrate thread scheduling using GPIOS
Add two more GPIOs (A3 and A4), so that you have one GPIO for each LED thread.
The aim is to toggle the LED at the same time as the LED.
A basic infinite loop could thus look like so:
```c
while (1) {
  /* Set the value of the pin, 0 or 1 */
  gpio_pin_set(spec->port, spec->pin, 1);
  gpio_pin_set(spec_trig->port, spec_trig->pin, 1);
  k_msleep(ontime_ms);
  gpio_pin_set(spec->port, spec->pin, 0);
  gpio_pin_set(spec_trig->port, spec_trig->pin, 0);
  k_msleep(period_ms);
}
```

Connecting each of the three GPIOs (A3, A4 and 47) to three of the logic analyser inputs, you should get a capture that looks like the one below. Check the period of your threads and the ON-duration of each LED.

![Screenshot_20240318_232212](https://github.com/parastuffs/4EIOS-Operating-Systems/assets/2773644/35f2c0fd-6c66-4689-9c98-e33a17190ea5)






