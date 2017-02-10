The code requires a real time clock, it connects via IC2 SDA\SDL pins 20,21  
I am currently using a DS1307 (because it was there), but recommend a DS3231 as a better option. 

The time is set as you upload from your PC by rtc.adjust(DateTime), if this doesn't work for you there is a manual option commented out just above it.
Currently there is no function to change time once uploaded, so for DST changes you will need to reload the code.
This is the first priority for the configMenu.
  
Keeping track of time (+/- a few seconds) makes it easier for us to manage display updates,  
Hour and Temp displays share the same CGRam and we also use minute change as a refresh trigger.  
Initially calculateTime() was querying the time clock on every cycle but that takes over a millisecond, so we now save the result and refresh occasionally based on tempTimeCycle.  
A more robust solution may be DS3231's alarm2 set to trigger 'on the minute' which effectively provides a tick every minute via a hardware interrupt.  
If we see some sort of android integration, then the DS3231 'on the minute' and androids ACTION_TIME_TICK would give us a similar structure to work with. So spend a few more cents and pick up a DS3231.  
  
rtc library courtesy of the Adafruit team.  
[Adafruit RTC library](https://github.com/adafruit/RTClib)
