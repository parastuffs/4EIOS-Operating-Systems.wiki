## Build and flash
Build and flash the thread sample located in `samples/basic/threads/`:

```sh
west build -p always -b longan_nano samples/basic/threads
west flash --runner dfu-util
```

You should see the red and green LEDs flashing at a different frequency.

## UART
Connect the UART to USB converter, open a serial console and read what the board is telling you.
You should see messages looking like this:
```sh
Toggled led0; counter=3
Toggled led0; counter=4
Toggled led0; counter=5
Toggled led0; counter=6
Toggled led1; counter=3
```

## Source code analysis
Open the `src/main.c` file. You can notice that there is no `main()` function. Zephyr is fine with this lack of entry point because we create threads inside the program. Thus when the program is started, Zephyr immediately creates the threads and execute them.

Threads can be created using the following macro ([doc](https://docs.zephyrproject.org/latest/kernel/services/threads/index.html#c.K_THREAD_DEFINE)):
```c
K_THREAD_DEFINE(name, stack_size, entry, p1, p2, p3, prio, options, delay)
```
In our program, we defined some of the fields:
```c
K_THREAD_DEFINE(blink0_id, STACKSIZE, blink0, NULL, NULL, NULL, PRIORITY, 0, 0);
```
|   |   |
|---|---|
|`blink0_id`|Name of the thread|
|`STACKSIZE`|Memory allocated|
|`blink0`|Entry point, function to execute|
|`PRIORITY`|Priority|

In Zephyr, [priorities](https://docs.zephyrproject.org/latest/kernel/services/threads/index.html#thread-priorities) are positive or negative integers. Numerically lower priorities takes precedence over numerically higher values.

The `blink()` function starts by configuring the LED pin as an output:
```c
ret = gpio_pin_configure_dt(spec, GPIO_OUTPUT);
```

An infinite loop toggles the pin, sets data to be written and sleeps using `k_msleep()`.

To write data on the UART, we could use a simple `printk()`, but this sample offloads handles it in a more clever way.
```c
// Set the data to be written
struct printk_data_t tx_data = { .led = id, .cnt = cnt };
size_t size = sizeof(struct printk_data_t);
// Allocate enough memory to hold this data in a new buffer
char *mem_ptr = k_malloc(size);
// Check the allocation went OK
__ASSERT_NO_MSG(mem_ptr != 0);
// Copy the content of tx_data into the mem_ptr buffer
memcpy(mem_ptr, &tx_data, size);
// Put the buffer at the end of a fifo
k_fifo_put(&printk_fifo, mem_ptr);
```

A separate thread then handles all the printing. This makes sure that two threads do not try to write at the same time, potentially being preempted while writing and thus outputting garbage.

```c
void uart_out(void)
{
  while (1) {
    // Get the first element in the fifo
    struct printk_data_t *rx_data = k_fifo_get(&printk_fifo, K_FOREVER);
    printk("Toggled led%d; counter=%d\n", rx_data->led, rx_data->cnt);
    // Don't forget to free the memory used for the buffer, allocated in the other thread
    k_free(rx_data);
  }
}
```


