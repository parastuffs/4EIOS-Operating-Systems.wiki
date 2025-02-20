A program running on Zephyr can use `printf` or `printk` to print stuff, but we need a way to actually see those messages.
By enabling the kernel option `CONFIG_PRINTK`, we can send the `printk` output to the UART.

Using a CH340G USB-UART board, select the 3.3V option using the jumper in the middle of the board.

![CH340G](https://github.com/parastuffs/4EIOS-Operating-Systems/assets/2773644/dcc93bca-bab4-4acd-9ee1-5325bcb40c5c)

Connect the pins like so:

| CH340G | Longan Nano |
|-----|-----|
| `RXD` | `TO` |
| `TXD` | `RO` |
| `GND` | `GND` |

Then use a serial terminal to read the data, such as `minicom` on Linux or [`Putty`](https://pbxbook.com/voip/sputty.html) on Windows.
The default baudrate is `115200`.

Example on Linux:
`sudo picocom /dev/ttyUSB0`

## Serial communication on MacOS
Find where your device is located:
```sh
> ls /dev/cu.*
/dev/cu.usbserial-110
```
Use `screen` to open a serial terminal:
```sh
> screen /dev/cu.usbserial-110 115200
```
