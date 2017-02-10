The code requires a real time clock, it connects via IC2 SDA\SDL pins 20,21  
I am currently using a DS1307 (because it was there), but recommend a DS3231 as a better option. 

The time can be set from your PC in the setup code; rtc.adjust(DateTime(F(__DATE__), F(__TIME__))). If this doesn't work for you there is also a manual configuration option.  
Both options for rtc.adjust(DateTime) have been commented out as a default, as I found that when I removed power from my Mega on subsequent power up the DS1307 reset itself to the power down time.  
My fix is to uncomment the 'adjust' line, load the code once to set the time-clock, then comment out and load again. 
Once the clock has been set correctly there is no need to repeatedly adjust it, however you may not have the same issue and you can include\exclude as you desire.  

Currently there is no function to change time once uploaded, so for DST changes you will need to reload the code.
This is the first priority for the configMenu.
  
Keeping track of time (+/- a few seconds) makes it easier for us to manage display updates,  
Hour and Temp displays share the same CGRam and we also use minute change as a refresh trigger.  
Initially calculateTime() was querying the time clock on every cycle but that takes over a millisecond, so we now save the result and refresh occasionally based on tempTimeCycle.  
A more robust solution may be DS3231's alarm2 set to trigger 'on the minute' which effectively provides a tick every minute via a hardware interrupt.  
If we see some sort of android integration, then the DS3231 'on the minute' and androids ACTION_TIME_TICK would give us a similar structure to work with. So spend a few more cents and pick up a DS3231.  
  
rtc library courtesy of the Adafruit team.  
[Adafruit RTC library](https://github.com/adafruit/RTClib)
