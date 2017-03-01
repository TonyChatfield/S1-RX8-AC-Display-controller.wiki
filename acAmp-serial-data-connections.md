The acAmp serial data is inverted, the circuit itself appears to be very sensitive and I was unable to obtain reliable data captures by simply tapping a data analyser off the existing connections.  
I found the results best with the lines buffered and pulled high by a 10K resistor - the Arduino's inbuilt 20K pull-up resistors are not suitable.  
  
As we need to invert the signals to read them, I used a generic 74HC14 inverting Schmitt trigger.  
For testing\data collection you could also buffer (and invert) with a couple of Adruino digital pins and hang a data analyser off the output pin; But don't be tempted to do any more within your loop than the digital pin read\writes, as the time it takes for a serial print to the console will result in invalid data reads.  
As you have inverted the signal (for measurement) you need to invert again for your return feed.  
For testing I cut the wires an about 30mm above the center panel console connector (G1-10) and extended them for easy access.  
Alternatively for static testing you could unplug G1-10 and connect pins I & J with a few Arduino style male\female jumper cables.  
Don't forget to tie the Arduino 0v to vehicle ground.  
Grounding a logic analyser may also cause unexpected results (at least if it's a cheap one).
  
### Testing\data monitoring  
 ![buffered_test_circuit](https://github.com/TonyChatfield/S1-RX8-AC-Display-controller/blob/master/wiki_images/buffered_test_circuit.jpg)
  
### Real world use  
For normal operation you need to ensure an inverted signal...... hello again 74HC14.  
Only the acAmp Tx circuit (pin G1-01 R) needs to be pulled high, as the sensitive head unit TX is replaced by the Arduino.  
  
![Normal circuit](https://github.com/TonyChatfield/S1-RX8-AC-Display-controller/blob/master/wiki_images/standard_circuit.jpg)