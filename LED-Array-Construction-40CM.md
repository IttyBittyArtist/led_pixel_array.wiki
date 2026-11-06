This is the version that we use when we teach the pixel array class. (If you're interested in a class, please reach out!)

To build the LED pixel array, you will need a laser cutter that is capable of cutting through 5.2mm wood paneling with a bed size of greater than 40x40CM. (If you would like to order pieces directly from us, we can ship them to you. It may take a few weeks to get the order made and sent your way.) 

We will not go over the specifics of how to operate a laser cutter - but we will talk about the files that are included in this project and what to do with them once they are cut:

## Materials

To construct one segment of the LED pixel array, you will need:
* 5.2MM wooden underlayment (the brand name "Patriot Ply" is the correct thickness - but there are other brands.)
* 16 M4 x 14 socket head screw caps
* 16 M4 nuts
* LED Controller
* DC Power Supply
* Strands of Addressable RGB LED Pebble/Fairy Lights - where the lights are spaced 10CM apart
  * Usually are WS2812 or labelled as WS2811
  * Come in 12VDC and 5VDC variants
  * Can be acquired from places like Amazon, Alibaba/AliExpress, etc for relatively cheap...
* 3-pin JST-SM Male / Female Connectors (one pair for each strand of fairy lights)
  * Sometimes lights will already come with these connectors attached.  Occasionally maybe a different style of connector.
  * Often manufacturers have wired up LED strips / strands reverse from common practice - IE the input connector attached to the LED strip / strand is a Female Connector where it would usually be male in most other electrical wiring circumstances. (think about your wall plugs and extension cords - electricity comes out of the female plug in the wall and goes into the male plug on the cord)

## Assembling the boxes

The first thing you will need to do is laser cut the parts in the repo. You will need:
* 1 of piece A
* 1 of piece B
* 2 of piece C
* 4 of the side pieces that accept bolts
* 4 of the side pieces that only have tabs
* 16 M4 x 14mm bolts with matching nuts


### Assembly Notes:
* If you want to paint the array, you should do it before assembly. We recommend black spray paint in a semi-gloss or gloss finish. Two coats is usually enough.
* Make sure to orient your pieces the way that we do in the diagrams. It's pretty easy to flip the bottom pieces the wrong way and not realize you did it. 



## Stringing the Lights

Your array can be as tall or as short as you'd like it to be - and down the line you can re-string the lights to change the height if you want to. (It's a little tedious, but it can be done.) 


# Calculating how many LED's for different heights
* How tall do you want this thing to be? If you have 1000 lights to work with, you can make it approxmately 3M tall. (You need to cut the strand in half to achieve this.
* There are 16 visible strands in 1/2 of an array
** Between each visible strand you need to leave two LEDs to hang into the frame  
** At the beginning, we recommend leaving extra lights (10 or so) so that if you have multiple arrays you have some flexibility in where to place your controller. 
** After the last strand, you need at least one light to connect into the frame (to make the math easier, let's say two). 

SO if you have 500 lights...
* 32 of the lights will be between visible strands/at the end. (500-32 = 468)
* 468 lights are available for vertical strands - and whatever the remainder is needs to be used for the lead-in. (468/16 = 29.25)
* There would be 29 lights - and since we are using 10CM spacing between lights that means the array would be 290CM tall plus the height of the frame. 
* Use the remainder value (.25*16... or 4) for the number of lights for the lead-in. If you want more lights at the beginning, you'll reduce the number of visible lights... so you'd have 28 visible and another 16 to use at the beginning and/or end.


Notes:
* Any more than 500 LEDs connected in sequence will need power injection at the end of the strand. (This means you connect the power and ground at both the beginning and end. Do not connect the data at the end of the line - you only want that at the beginning.  
* We string these up completely lit up. It's the only way to manage that many pixels without completely losing your sanity. Instructions for how to do this in WLED follow...
 

The mechanism that holds the LED's in place "hugs" or pinches the LED's on the top or bottom, so to do the math appropriately if you have 10 LEDs in your array, you'll actually need 12 LED per column to make it happen. 

```
x|-|-o-----o-----o-----o-----o-----o-----o-----o-----o-----o----|x|
 |x|----o-----o-----o-----o-----o-----o-----o-----o-----o-----o-|-|x

```

* x: unlit LED
* o: lit LED
* |: edge of the box

The box's thickness is 5cm + the thickness of the material you use (should be 5.2mm). This is to allow for a 5cm spacing offset. You could design an array without an offset, but we think it looks a little nicer this way - the pixels look a bit more dense. 

...Asembly instructions coming...