I believe the processor used by the RX8 display is a NJU6623 from New Japan Radio, the product description is  
15-CHARACTER 1-LINE DOT MATRIX LCD CONTROLLER DRIVER with OUTPUT PORT  
[dataSheet](http://pdf.datasheetcatalog.com/datasheets/1150/455239_DS.pdf)  
  
Behavior is much like any standard LCD, but it is not exactly the same so read the data sheet carefully.
There are 2 pins for controlling display function(s) RS (mode0) and AC mode(1).  
  
Connectivity is a standard SPI interface 9600 (the rx8 speed), MSBfrist, SPI_Mode3.  
Testing the display I have found it stable on the bench with the SPI speed set at 10Meg and it did run faster, but speeds above 10Meg did not result in any overall reduction in Arduino processing time.  
  
There are 3 separate methods employed to drive the Chars, Icons and (7)Segments.    
  
### Main display DDRAM  
The 12 main text characters on the display are via DDRAM addresses 0x80 to 0x8B. 
You populate these from the NJU6623’s CGROM character map, or make your own symbols via the CGRAM Matrix – it’s pretty standard LCD type functionality.  
  
Writing data to any 'RAM' address requires a 41.38 microSecond delay immediately after the transfer is completed.
For a full display refresh this costs us 1.470 milliSeconds (35 x 42), but without the delays RAM transfers are erratic and unpredictable.
    
### Icons  
The icons and the (clock) minute 7segments are driven by a matrix arrangement from addresses 0x90 to 0x9D.  
Each icon address controls up to 5 icons (or minute segments) at registers 0x01, 0x02, 0x04, 0x08, 0x10 - I said ‘up to’ because all registers may not be utilized at any specific address.  
To turn on all icons at address 0x92 you would write 0x1F to this address, to turn none of them on write 0x00 (IE to turn them off).  
To turn on the first icon write 0x01 only, the second 0x02, the third 0x04, icons 1 and 3 0x05 etc.  
If an icon is on and you update the address but do not rewrite it as on, it will be turned off.  
So if you had all 5 icons at 0x92 on and you then wrote 0x02 to the address; icons 1,3,4,5 would be turned off, icon 2 would remain on.  
You may also find you need to write 0x00 to all 0x9* addresses during your power-on sequence to ensure all icons are all initially off.  
  
### Seven Segment  
The (clock) 2 x Hour 7segment displays and (temp) 3 x 7segment displays are driven by the DDRAM addresses 0x8C and 0x8D  
Note: these 2 DDRAM addresses are part of the main character display, but are effectively hidden as the main display only has 12 visible characters. This means if you try to utilize the driver chips built-in scroll functions, you will end up with unexpected results as the visible chars are scrolled into the 0x8C/D address space and 0x8C/D chars scroll into the users view @ 0x80 to 0x8B. It also means that you could populate these 2 addresses with chars from the standard CGROM char map, probably also producing an unexpected result.  
The ‘on’ segments are set by creating a CGRAM custom char and copying it to the appropriate DDRAM address - basically you are creating a map which represents the active\on segments within the 7segment displays.  
This utilizes 1 matrix column per character, with the 7 individual segments of the character controlled by the 7 rows of the matrix (rows 0-6).  
The 7segments map as;  
Hh = DDRAM address 0x8C, driven by CGRAM column 0x10  
hH = DDRAM address 0x8C, driven by CGRAM column 0x08  
Tmp = DDRAM address 0x8D, driven by CGRAM column 0x04  
tMp = DDRAM address 0x8D, driven by CGRAM column 0x02  
tmP = DDRAM address 0x8C, driven by CGRAM column 0x01
As each of the 7segment display characters references a separate column in the matrix, you could utilize 1 CGRAM char map for all 5 of the 7segment displays, by copying the char map to both 0x8C and 0x8D.  
EG; For the ‘hours’ (Hh & hH) segments to read 11, a CGRAM character is created with the column 0x10 row2 and row5 set on, and 0x08 row2 and row5 set on.  
This CGRAM custom character is then written to the (unseen) display address of 0x8C.  
Remember that the right hand 7segement temp (tmP) display is also driven by address 0x8C, so the above action would result in this 7segement being off.  
If you then wanted to change either of the hour values you would write a new matrix map into a CGRAM address space and then update the display by copying this CGRAM custom char to the DDRAM address.  
  



