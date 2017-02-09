The A\C amplifier returns a continuous messages stream of 6 x 9bit bytes, with about 6mS between these transmissions.  
We do not wait for as full message, instead looping until we have all 6 bytes;  
Then if there has been any change in data the message is processed.  
As there is no end of message deliminator we look for known start of message values and reset\reindex when they are encountered,  
then we assume the message is complete at byte 6.

The data is more\less separated into nybbles based on functionality,  
but there are exceptions and I have not reliably translated all bit changes.  
The icons appear to be on a bit basis, with some of this not being necessary, as we can draw a number of logical conclusions during processing.  
 
Byte 0 indicates the on\off state and the Normal\AMB function  
Off = 0x00F  
On = 0x10D  
AMB = 0x10E  

For other bytes the ‘off’ state is 0x0FF – 0 1111 1111  
As a result during acAmp power up some icons (mainly mode) can flicker and to prevent this we reference Byte[4],  
with a value of 0xFF flagging the acAmp as off.  

Note: The last byte is crc\checksum, it is not deciphered and not currently utilized.  

### Byte[0]  
***1 0000 0000***   1 0000 0000   1 0000 0000   1 0000 0000   1 0000 0000 1 0000 0000   
bit[8]  On\Off  
  
High nybble always 0  

Low nybble  
Bit[3] Always on  
Bit[2] Always on  
Bit[1] AMB mode = On, always the opposite of bit[0]  
Bit[0] Normal operation = On, always the opposite of bit[1]  
  
### Byte[1] 
1 0000 0000   ***1 0000 0000***   1 0000 0000   1 0000 0000   1 0000 0000   1 0000 0000  
bit[8]  Always off  
  
High nybble  
bit[7] Always on
bit[6] Always on  
bit[5] Always on
bit[4] Possibly fan on where on = 0, off = 1  
 
Low nibble  
bit[3]-bit[0] A binary number; the most significant character of the temp seven segment display.  
  
### Byte[2]
1 0000 0000   1 0000 0000   ***1 0000 0000***   1 0000 0000   1 0000 0000   1 0000 0000   
bit[8]  Not deciphered  
  
High nybble  
bit[7] Always on  
bit[6]-bit[4] Fan Speed. Translates as a binary number from 0-7;  
Anything greater than 6 = Off. For values 0-6, add 1 and this equals the fan speed.  
  
Low nybble  
bit[3]-bit[0] a binary number, the middle character of the temp seven segment display.  
  
### Byte[3]  
1 0000 0000   1 0000 0000   1 0000 0000   ***1 0000 0000***   1 0000 0000   1 0000 0000  
bit[8]  Not deciphered, appears A\C related  
  
High nybble  
bit[7] Always on  
bit[6] Auto icon and LED  
bit[5] A/C icon and LED  
bit[4] Eco Icon  

Low nybble  
bit[3]-bit[0] a binary number, the least significant character of the temp seven segment display.  
  

### Byte[4]  
1 0000 0000   1 0000 0000   1 0000 0000   1 0000 0000   ***1 0000 0000***   1 0000 0000   
bit[8]  not deciphered  
  
High nybble
bit[7] Always on  
bit[6] Front demist Icon and LED, also impacts mode icons  
bit[5] Rear demist LED  
bit[4] Always off  

Low nybble  
bit[3] Air Source fresh\recirc Icon and related LED’s  
bit[2] Demist icon. Overrides the mode down\foot arrow icon when necessary  
bit[1]-bit[0] Mode Icons. The demist icon is also dependent on bit[6]   
   
   
### Byte[5]
1 0000 0000   1 0000 0000   1 0000 0000   1 0000 0000   1 0000 0000   ***1 0000 0000***  
CRC or checksum. 
  

  



