A program running on Zephyr can use `printf` or `printk` to print stuff, but we need a way to actually see those messages.
By enabling enabling the kernel option `CONFIG_PRINTK`, we can send the `printk` output to the UART.

Using a CH340G USB-UART board, select the 3.3V option using the jumper in the middle of the board.

![CH340G](https://github.com/parastuffs/4EIOS-Operating-Systems/assets/2773644/dcc93bca-bab4-4acd-9ee1-5325bcb40c5c)

Connect the `RXD` of the CH340G to the `TX` of the Longan Nano.