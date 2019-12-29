# Deep Dive Example
Key additions to do logging across boot events.

## Start the new log
Add this somewhere in your code where you want to see the logging start at, before the restart.
Normally the EvLog buffer is zeroed at boot. Adding `EVLOG_NOZERO_COOKIE` to the logging state will prevent `evlog_preinit()` from zeroing the log buffer, thus preserving logged data across the boot.
```cpp
...
    evlog_restart(EVLOG_NOZERO_COOKIE | 1U);
...
```

## Required additions
Add `EVLOG1(...)` and `init_flash_stats()` to `user_init()` in `core_esp8266_main.cpp`:
```cpp
extern "C" void user_init(void) {
    EVLOG1("*** user_init() - Core");
    // The NONOS SDK updates `flashchip` as part of its initialization. 
    // We pickup those changes here.
    init_flash_stats();

    struct rst_info *rtc_info_ptr = system_get_rst_info();
    memcpy((void *) &resetInfo, (void *) rtc_info_ptr, sizeof(resetInfo));
...
}
```
Add these to the beginning of `app_entry_redefinable()` in `core_esp8266_main.cpp`:
```cpp
extern "C" void app_entry_redefinable(void)
{
    evlog_preinit(1);
    EVLOG1("*** app_entry_redefinable()");
    preinit_flash_stats(); // Handles "C" initialization manually.
...
    /* Call the entry point of the SDK code. */
    EVLOG1("*** call_user_start() - NONOS SDK");
    call_user_start();
}
```
## Includes
You will need to add these everywhere you call on EvLog
```cpp
#include <evlog/src/event_logger.h>
#include <evlog/src/flash_stats.h>
```

## Useful Indicator
For a helpful indicator that reboot occurred or the process was started, add this to the beginning of `EspClass::restart` in `Esp.cpp`:
```cpp
void EspClass::restart(void)
{
    EVLOG1("*** ESP.restart()");
...
}
```