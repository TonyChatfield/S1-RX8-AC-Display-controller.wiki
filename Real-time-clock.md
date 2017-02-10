The code expects a real time clock, it connects via IC2 SDA\SDL pins 20,21  
I am currently using a DS1307 (because it was there), but recommend a DS3231 as a better option.  
  
Keeping track of time (+/- a few seconds) makes it easier for us to manage display updates,  
Hour and Temp displays share the same CGRam and we also use minute change as a refresh trigger.  
Initially calculateTime() was querying the time clock on every cycle but that takes over a millisecond, so we now save the result and refresh occasionally based on tempTimeCycle.  
A more robust solution may be DS3231's alarm2 set to trigger 'on the minute' but this would require a hardware interrupt.  
If we see some sort of android integration, then the DS3231 'on the minute' and androids ACTION_TIME_TICK would give us a similar structure to work with. So spend a few more cents and pick up a DS3231.  
  
[Adafruit RTC library](https://github.com/adafruit/RTClib)
