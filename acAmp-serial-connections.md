The acAmp serial data s inverted, the circuit itself appears to be very sensitive and I was unable to obtain reliable data captures by simply tapping off the existing wiring.  
The data lines need to be pulled high by a 10K resistor, as the inbuilt 20K Arduino pull up resistors are not suitable  
and buffered.  
As we need to invert the signals I used a generic 74HC14 inverting schmitt trigger. You could also buffer (and invert) with a couple of adruino digital pins and hang a data analyzer off the output pin but don't be tempted to do any more than a loop with read\write for the pins, the time it tasks for a serial print to the console will cause invalid output data.  
  
![Test circuit]( S1-RX8-AC-Display-controller/wiki_images/test circuit.jpg )
  
For testing I cut the wires an about 30mm above the center panel console connector (G1-10) and extended them for easy access.  
Alternatively for static testing you could unplug G1-10 and connect pins I & J with a few Arduino style male\female jumper cables. 
 