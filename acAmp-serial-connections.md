The acAmp serial data s inverted, the circuit itself appears to be very sensitive and I was unable to obtain reliable data captures by simply tapping off the existing wiring.  
The data lines need to be pulled high by a 10K resistor as the inbuilt 20K Arduino pull up resistors are not suitable.  
  
For testing I cut the wires an about 30mm above the center panel console connector (G1-10) and extended the wires so i could get to them easily. Alternatively for static testing you could unplug G1-10 and connect pins I & J with a few Arduino style male\female jumper cables.  
 