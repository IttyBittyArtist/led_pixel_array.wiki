Any controller that can send DMX will work for this array, permitting it is able to send enough values or "Channels" to the LED's.

Some things to keep in mind:
* Every 512 channels are grouped into a DMX "Universe" 
* An RGB LED takes up 3 DMX channels or values, so one DMX Universe will be able to output to (512 channels)/3 or 170 lights with 2 extra channels

Any program that can output DMX to a controller can technically control the pixel array. The challenge is to find a solution that allows you to visualize the content as well as control the output. For this, we use TouchDesigner. The free version of the tool is more than ample to control a fairly large sized pixel array. 


## Wiring

![Alt](https://github.com/IttyBittyArtist/led_pixel_array/blob/main/diagrams/PixelArray-DMXcontrol.svg)

![alt](../../diagrams/PixelArray-DMXcontrol.svg)