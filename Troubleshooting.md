## In WSL, my board is not recognised.
By default, USB devices are not shared between Windows and the WSL virtual machine.
To make the board available to WSL, follow [this guide by Microsoft](https://learn.microsoft.com/en-us/windows/wsl/connect-usb).

## `pip` cannot resolve domain names
In a terminal, type `sudo systemctl restart systemd-resolved`.

## My VM hosted on Windows cannot access the Internet
Set the ETHER network as private. Also make sure that your VM network config is in NAT.

## My VM starts on a black screen.
- Check if if it's storage drive is not full.
- Pressing `Alt+F2` might spawn a terminal. `df -h` gives info on the storage status.
The black screen might mean that the desktop manager is not starting. For Manjaro XFCE, it's `lightdm`. Asking for its status show us it's not starting: `sudo systemcl status lightdm`.