Up until now, the two time arguments of our thread entry point were not *really* its period and its active time. Rather, the period was a bit more than the sum of the two durations since we sleep during both.

A better approach would be to sleep at the end of the infinite loop only for enough cycles so that the period of the thread is indeed constant.
If I want a period of 100ms, I check how much time elapsed during this loop (say 15 ms) and sleep for the difference (100ms - 15ms = 85ms).

Implement this by checking the [system clock API](https://docs.zephyrproject.org/apidoc/latest/group__clock__apis.html) to find relevant functions.

Check again the period of your threads using the logic analyser.


---

Note: An even better way to handle thread periodicity would be using [**timers**](https://docs.zephyrproject.org/latest/kernel/services/timing/timers.html), but that's for another time.