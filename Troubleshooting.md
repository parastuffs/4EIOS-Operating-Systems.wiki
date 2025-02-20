## In WSL, my board is not recognised.
By default, USB devices are not shared between Windows and the WSL virtual machine.
To make the board available to WSL, follow [this guide by Microsoft](https://learn.microsoft.com/en-us/windows/wsl/connect-usb).

## `pip` cannot resolve domain names
In a terminal, type `sudo systemctl restart systemd-resolved`.

## My VM hosted on Windows cannot access the Internet
Set the ETHER network as private. Also make sure that your VM network config is in NAT.