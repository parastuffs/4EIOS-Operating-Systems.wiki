Let us play with [mutexes](https://docs.zephyrproject.org/latest/kernel/services/synchronization/mutexes.html) so that only one LED can be on at the same time.
- Create a global mutex variable: `struct k_mutex my_mutex;`
- Define and initialise the mutex: `K_MUTEX_DEFINE(my_mutex);`
- Try to get the mutex: `k_mutex_lock(&my_mutex, K_FOREVER);`
- Release the mutex: `k_mutex_unlock(&my_mutex);`

Implement the following sequence:
```
GPIO HIGH
Lock mutex
  LED ON
  Sleep
  LED OFF
Release mutex
GPIO LOW
```