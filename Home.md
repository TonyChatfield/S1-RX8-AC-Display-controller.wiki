This is currently a Beta\test release.

This project is intended to be a DIY option for RX8 A\C and display control - so you can replace the OEM head unit. This may also be compatible with early 2000’s Mazda 3/6?  
The OEM and existing commercial products do little other than update the display continuously and the aim of this project is a solution that updates the display when needed, leaving plenty of capacity for 'special things' of your own.  
The code requires an Arduino Mega 2560, it may run on a Due but it utilities port manipulation to minimize processing delay and so may not be a direct replacement?  
The Arduino IDE allows separate tab's which makes it easy to manage\group code, if your IDE doesn't allow for tab's just paste the files together, as long as the content of the 1st file is at the top.

  
If anyone with Android skills would like to make the world a better place, a small simple background app that will send us 'Now playing' metadata and Time (in local format) at ACTION_TIME_TICK, would be very very nice.
  

### Outstanding issues\things left to do (at least the ones that have been identified).
  
* The LCD and Menu functions are basic, at some future point in time they will be improved.  

* A dimming solution is still required for both the display back light and the switch module background LED's.
Once there is a dimming solution I will provide details for PCB pcb or Arduino prototype board to hold the dimmer control, LCD voltage regulator, inverter\buffer and any loose +5 and gnd connections.  
  
* Display and switch panel connection details are in the wiki, but there is currently no supporting documentation for the other connections\wiring.

* There is currently no option to display ambient temperature in Fahrenheit, but it's on the list.  
While the menu selection exists it only changes the icon and AMB is only shown in C.
  
* There is no support for concurrent button presses. Any OEM A\C functions that rely on multiple button presses need to be identified, so we can deliver these via the configuration menu.  
  
I must also confess I don't have this running in a real vehicle, but that should change in the coming weeks.

