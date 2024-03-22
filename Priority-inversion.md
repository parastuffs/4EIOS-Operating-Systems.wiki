By default, Zephyr implements priority inheritance to counteract priority inversion problems.
We can disable it by setting a kernel configuration entry.

Add the following line in the `prj.conf` file of your project:
```
CONFIG_PRIORITY_CEILING=100
```
It tells the kernel down to which priority level that inheritance can climb ([doc](https://docs.zephyrproject.org/latest/kconfig.html#CONFIG_PRIORITY_CEILING)).
Remember that in Zephyr, a lower priority value takes precedence over higher values.
So if we had a thread running at priority 150, the above setting limits its inheritance down to 100.

Play around with mutexes and thread priorities to illustrate the priority inversion problem.
Use the logic analyser like in the previous exercise to highlight a high priority thread being delayed.