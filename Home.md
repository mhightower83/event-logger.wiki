# WIP
This is rather preliminary - I find I am constantly rethinking how the management/control aspect of this should work. As such there will be a few changes from what I have initially described here.

# EvLog a Simple Event Logger for Debugging

## An Event Logger for using with Arduino ESP8266 Core
The goal is to capture some debug information w/o the processing overhead of executing a _printf_ inline with the code. Ideally, this information would still be available after a crash and boot episode. In addition to the execution time a _printf_ function call, there is also the delay associated with the serial printing and buffer full waits.

My initial solution was a simple event logger that saved a `const` string (created with `PSTR()`) and a word (32-bit) data value in user RTC Memory. The logging was a linear, fill and stop when full.
I originally used User RTC Memory minus the 128 bytes that the OTA/eboot task consumed. That left 384 bytes for logging.

Well, that's what I started with. EvLog can now save up to 6 words, 24 bytes, per log entry. That is:
 * one `printf` format string created with `PSTR()`, this is used when printing the report.
 * 4 additional arguments (4 - words), that can be used later with the `printf` format string. (The number of additional arguments is set at compile-time by `#define #define EVLOG_TOTAL_ARGS` in `event_logger.h` with a valid range of 2 - 5.)
 * a 32-bit timestamp, [Optional](#timestamp-options)
 * logged to DRAM

It now uses the highest address of DRAM available from the heap. Or more
accurately I take a block of memory, DRAM, away from the heap. This block is
no longer managed by anyone but EvLog. Nobody zero's it. I have been
successful in carrying data forward between boot cycles. This assumes you do not use _deep sleep_ or strobe the _PD_ pin. TODO: Need a more definitive list of what restart events may or may not harm data integrity.

STATUS: It has been a while since I last used the RTC build option. So the
RTC build will not work. There is logic to support circular logging or
linear logging. `EVLOG_CIRCULAR` has not been tested a lot seems to be working. The linear logging option has been working well. Linear logging is the default when `#define EVLOG_CIRCULAR` is omitted.

### Timestamp options
* `EVLOG_TIMESTAMP_CLOCKCYCLES` - lowest overhead least intrusive to get. Safe
call in every context or just about. A good option for when paranoid. The safest option when logging before "C" initialization has occurred.
* `EVLOG_TIMESTAMP_MICROS` - next in line. Handle up to an hour before wrapping.
No experience at this time. Events cannot be logged until `user_init()` in `core_esp8266_main.cpp` has been  entered. In other words, the SDK init has finished initing.
* `EVLOG_TIMESTAMP_MILLIS` - last in line. It can go for 49 days before wrapping.
More code is executed to get time - unsure of general safety at this time.
It may not be good for time-critical logging. No experience at this time. Events cannot be logged until after `user_init()` in `core_esp8266_main.cpp` has completed. It may be possible to use this earlier in `user_init()`, it looks like the "C" zero initialization has occurred before `user_init()` was entered. Which appears to be all that is needed for `millis()` to work. The key is that `micros_at_last_overflow_tick` has been zeroed before we start calling.

To select an option set `#define EVLOG_TIMESTAMP` in `event_logger.h` to the timestamp option you want.

Example:
```cpp
#define EVLOG_TIMESTAMP     EVLOG_TIMESTAMP_CLOCKCYCLES
```
For no timestamp:
```cpp
#define EVLOG_TIMESTAMP
// or
#undef EVLOG_TIMESTAMP
```
## General Logging

A few basic managment calls:
* `evlog_preinit(1);` - Initialize and start the logger enabled.
* `evlog_preinit(0);` - Initialize and start the logger disabled. No `EVLOG1()`, `EVLOG2()`, ... calls will be processed.
* `evlog_restart(EVLOG_NOZERO_COOKIE | 1);` Clears any existing log data, sets a flag to stop data from being zeroed automatically at the next `evlog_preinit()` call.
* `evlog_clear();` - Clears existing log data.
* `uint32_t current_state = evlog_get_state();` - get EvLog state
* `uint32_t previous_state = evlog_set_state(0);` - set a new EvLog state.
* `evlog_set_state(evlog_get_state() | EVLOG_NOZERO_COOKIE);` - Add the no zero flag to the current EvLog state.
* `evlogPrintReport(Serial);` - Print an EvLog Report of logged events to the Serial.

Use macros `EVLOG1`, `EVLOG2`, `EVLOG3`, `EVLOG4` to log 1, 2, 3, or 4 values respectfully. The 1st argument is a `printf` style format string. Leave out the `'\n'` character. At this time you can only log 3 additional values after the format. For logging purposes, all data values are cast to `uint32_t`.
```cpp
#include <Arduino.h>
#include <evlog/src/event_logging.h>

extern "C" void preinit (void) {
    evlog_preinit(1);
}

void somewhere(void) {
...
    EVLOG1("Lets get started.");
...
    uint32_t chip_size = flashchip->chip_size;
    EVLOG3("Flash size as recognized by SDK: %08X, %u", chip_size, chip_size);

...
}

/*
  An example of loging SPIRead API calls
 */
#ifndef ROM_SPIRead
#define ROM_SPIRead         0x40004b1cU
#endif
typedef int (*fp_SPIRead_t)(uint32_t addr, void *dest, size_t size);
constexpr fp_SPIRead_t real_SPIRead = (fp_SPIRead_t)ROM_SPIRead;

int ICACHE_RAM_ATTR SPIRead(uint32_t addr, void *dest, size_t size) {
    int err = real_SPIRead(addr, dest, size);
    EVLOG5("%d = SPIRead(0x%08X, 0x%08X ,%u)", err, addr, dest, size);
    return err;
}
```

## Boot ROM API Logging
An add on to use with Evlog.
```cpp
#include <Arduino.h>
#include <evlog/src/event_logging.h>
#include <evlog/src/flash_stats.h>

...
evlogPrintReport(Serial);
printFlashStatsReport(Serial);
...
```
The purpose here is to gain insight into what and how the ROM routines are used.
Two areas of interest
  1) Flash access
  2) Boot ROM Function calls

ROM functions entry points are provided through a linker load table using the
PROVIDE directive. This is, in essence, a weak link and can be replaced. We
can watch ROM function calls by offering replacement functions that then
pass through to the original ROM function. EvLog is used to capture
interesting information. Some counters are kept on other Flash functions.

## EvLog to DRAM
To use EvLog with DRAM you will need to apply some edits to `umm_malloc_cfg.h`. More details 
[here](https://github.com/mhightower83/event-logger/wiki/Changes-for-EvLog-to-DRAM#evlog-to-dram).
