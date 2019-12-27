# EvLog a Simple Event Logger for Debugging
* TODO: Explain core changes needed to use etc.
* TODO: Explain how to use

## An Event Logger for using with Arduino ESP8266 Core
The goal is to capture some debug information w/o the overhead of inserting a printf inline with the code. Ideally, this information would still be available after a crash and boot episode.

My initial solution was a simple event logger that saved a `const` string (created with `PSTR()`) and a word (32-bit) data value in user RTC Memory. The logging was a linear fill and stop when full.
I originally used User RTC Memory minus the 128 bytes that the OTA/eboot task consumed. That left 384 bytes for logging.

Well, that's what I started with. EvLog can now save up to 5 words, 20 bytes, per log entry. That is:
 * one `printf` format string created with `PSTR()`, this is used when printing the report.
 * 3 additional arguments (3 - words), that can be used later with the `printf` format string.
 * a 32-bit timestamp.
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
It may not be good for time-critical logging. No experience at this time. Events cannot be logged until after `user_init()` in `core_esp8266_main.cpp` has run. It may be possible to use this earlier in `user_init()`, it looks like the "C" zero initialization has occurred before `user_init()` was entered. Which appears to be all that is needed for `millis()` to work. The key is that `micros_at_last_overflow_tick` has been zeroed before we start calling.

## Boot ROM API Logging
An add on to use with Evlog.
```cpp
#include <Arduino.h>
#include <evlog/src/event_loggin.h>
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
To use EvLog with DRAM you will need to apply the following edits to `umm_malloc_cfg.h`.

Find this block of code:
```cpp
#ifdef TEST_BUILD
extern char test_umm_heap[];
#endif
```
_new stuff will go here_
```cpp
#ifdef TEST_BUILD
/* Start addresses and the size of the heap */
#define UMM_MALLOC_CFG_HEAP_ADDR (test_umm_heap)
#define UMM_MALLOC_CFG_HEAP_SIZE 0x10000
#else
/* Start addresses and the size of the heap */
extern char _heap_start[];
#define UMM_MALLOC_CFG_HEAP_ADDR   ((uint32_t)&_heap_start[0])
#define UMM_MALLOC_CFG_HEAP_SIZE   ((size_t)(0x3fffc000 - UMM_MALLOC_CFG_HEAP_ADDR))
#endif

/* A couple of macros to make packing structures less compiler dependent */
```
Insert this block after the 1st `#endif`:
```cpp
/*
 * Reserve a block of space from the Heap DRAM.
 * Reserved space will not be zeroed by umm_init.
 * Reserved space is excluded from the heap allocation pool.
 *   ie. not reported by umm_info.
 * For all purposes, the Heap Manager does not know it exists.
 * May be used for debugging issues across boot events and other applications.
 */
#define HEAP_STATIC_RESERVE_SIZE 1536
#ifndef HEAP_STATIC_RESERVE_SIZE
#define HEAP_STATIC_RESERVE_SIZE 0
#endif

#define HEAP_STATIC_RESERVE_ALIGN8_SIZE ((HEAP_STATIC_RESERVE_SIZE + 7U) & ~7U)

#if HEAP_STATIC_RESERVE_SIZE
constexpr void * umm_static_reserve_addr =
  (void *)((uint32_t)0x3fffc000 - (uint32_t)HEAP_STATIC_RESERVE_ALIGN8_SIZE);
#else
constexpr void * umm_static_reserve_addr = NULL;
#endif

constexpr size_t umm_static_reserve_size = (size_t)HEAP_STATIC_RESERVE_SIZE;

inline __attribute__((__always_inline__))
void *umm_get_static_reserve_addr(void) {
  return umm_static_reserve_addr;
}

inline __attribute__((__always_inline__))
size_t umm_get_static_reserve_size(void) {
  return umm_static_reserve_size;
}
```
Then edit this line:
```cpp
#define UMM_MALLOC_CFG_HEAP_SIZE   ((size_t)(0x3fffc000 - UMM_MALLOC_CFG_HEAP_ADDR))
```
To look like this:
```cpp
#define UMM_MALLOC_CFG_HEAP_SIZE   ((size_t)(0x3fffc000 - UMM_MALLOC_CFG_HEAP_ADDR - HEAP_STATIC_RESERVE_ALIGN8_SIZE))
```

To change the buffer size find and update this line for the amount of DRAM you want EvLog to use:
```cpp
#define HEAP_STATIC_RESERVE_SIZE 1536
```


