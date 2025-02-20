## In WSL, my board is not recognised.
By default, USB devices are not shared between Windows and the WSL virtual machine.
To make the board available to WSL, follow [this guide by Microsoft](https://learn.microsoft.com/en-us/windows/wsl/connect-usb).

## `pip` cannot resolve domain names
In a terminal, type `sudo systemctl restart systemd-resolved`.