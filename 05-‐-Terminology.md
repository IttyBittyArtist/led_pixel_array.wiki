We are defining the terms used for different parts of the array and project so that it is as clear as possible what we're talking about. 

Physical Display Terms:

**module** - a chunk or complete section of the LED display. Many modules arranged in a grid layout can comprise a display, or a display can be made up of just one module. 

**string** - an entire strand of LED lights. For our example, strands are made up of 100 lights. Multiple strings may be used in a module

**run** - a segment of LED's that are contiguous and actively used in the display. There can be several or many runs per string of LED lights.

**null pixel** - an LED that is not included in a run of lights. For the pixel array, these are pixels that are between runs or at the end of a strand. They take up channels in the DMX output, but they aren't part of the actual display. 

**active pixel** - an LED that is included or used in a run of lights. It receives RGB data and is part of the display. 



Controller terms:
**output** - 


LED Programming Terms:

**DMX** - This is the protocol that is used to send data to the lights. To learn more, please check out [this article](https://en.wikipedia.org/wiki/DMX512).

**universe** - In one "universe" of DMX, there are 512 channels that you can send data along. When working with RBG LED's, each LED takes up 3 channels of DMX data (one for Red, one for Blue, one for Green - in that order). This means that if there are 512 channels for one DMX universe, you end up with enough data for 170 lights, plus two extra channels. It is likely that one pixel array will use many universes. 


