To allow for flexibility the push button switches have been configured for short or long presses.  
The switches have a debounce timer ‘buttonDebounce’,  
this is not 100% necessary but it does keep the button cycle time ‘buttonCount’ to an easily manageable size.  

shortPushButton is valid when buttonCount is  <= X and the button has been released.  
This is normal acAmp operation.  
  
longPushButton becomes valid if buttonCount > X  
AMB temp can currently be toggled via a long press of the Off button.  
confMode (when it gets here) will be access by a long push of the mode button.  
  
The buttons actions are 1 shot and buttons must be released before they can be re-triggered.  
This means that any vendor configuration requiring concurrent button presses will not work;  
The only action I am currently aware of is the 'cold air default to recirculate' function, and this function will be rolled into the configuration menu.  

If there are any other concurrent button actions, they can be included as identified\required.

