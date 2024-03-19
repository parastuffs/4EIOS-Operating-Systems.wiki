We will be using a logic analyser to check the status of different pins and watch what is happening with thread scheduling.
The one we use is from [AzDelivery](http://sigrok.org/wiki/AZDelivery_Logic_Analyzer), and thus will be the subject of the rest of this guide.

![azdelivery-logic-analzer](https://github.com/parastuffs/4EIOS-Operating-Systems/assets/2773644/f061754e-fe95-4315-8774-08ca4ec6220a)

## Install PulseView
1. Download and install PulseView from [this page](https://sigrok.org/wiki/PulseView).
2. Open PulseView and configure the device:

![pulseview - device selection toolbar](https://github.com/parastuffs/4EIOS-Operating-Systems/assets/2773644/d2e6afd5-da37-4509-aa4f-ad6607c795dd)

3. Select the driver `fx2lafw`, scan for devices and select `Salae Logic` that should appear.

![pulseview - device selection](https://github.com/parastuffs/4EIOS-Operating-Systems/assets/2773644/28fd1a97-adfe-4be6-a659-b5ffe902ea31)

If you encounter problems, you can check [this guide](https://support.saleae.com/logic-software/driver-install). On Windows, you might need to install an extra driver using `Zadig` (a program installed alongside PulseView).

![zadig - winusb firware](https://github.com/parastuffs/4EIOS-Operating-Systems/assets/2773644/4fe872c9-3aab-4ae7-bfc0-16faf56c10ea)

