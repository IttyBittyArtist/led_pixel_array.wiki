To build the LED pixel array, you will need a laser cutter that is capable of cutting through a minimum 3mm acrylic or wood pieces. 

There are files in this repo for 3mm thick material and files for 5.25 mm material. These files were designed for smaller laser cutters. In the future we plan to build and test larger files  . 

We will not go over the specifics of how to operate a laser cutter - but we will talk about the files that are included in this project and what to do with them once they are cut:

## Materials

To construct one segment of the LED pixel array, you will need:
* 4 pieces of 12" x 12" acrylic (we used glossy black for our build). Use whatever acrylic you can afford, but for a good quality result you should use cast acrylic.
* 16 M4 x 14 socket head screw caps
* 16 M4 nuts
* Strands of RGB LED Pebble/Fairy Lights - where the lights are spaced 10CM apart  ([https://www.amazon.com/dp/B0CMZND5Q9](https://www.amazon.com/dp/B0CMZND5Q9))
* 3-strand JST Connectors (one for each strand of fairy lights)

## Assembling the boxes

The first thing you will need to do is laser cut the parts in the repo. You will need:
* 4 of the plain side pieces
* 4 of the side pieces that accept bolts
* 2 top pieces
* 2 bottom pieces
* 16 M4 x 14mm bolts with matching nuts

### Assembly Notes:
* The videos show putting the nuts all in at the same time, but in reality you should put one nut into place and then screw in the bolt.
* Hand tighten the bolts - DO NOT over-tighten or you can crack the acrylic. Acrylic is a fairly brittle medium - so be gentle with the pieces!


[![Video](https://lh3.googleusercontent.com/pw/AP1GczOjBvzgkS8e86H3mdliSIH59kbD6ZHlaNrPbd1tw_TnSF5QnSLlx3_QGM_H9ejC6W93IolrqIfqV9CUie_DjcEkO6UvlRtQsM1WNF4O6eSAFLxHfAzwEHborhqizpVbZf11Oh9FLeFZIYHyk3zdD2Yhog=w1920-h1080-s-no-gm?authuser=0)](https://vimeo.com/929193249)

[![Video](https://lh3.googleusercontent.com/pw/AP1GczP_4X33DVuPFZ6A2Q1BN3eZ77TC0EG6QE6YTTFlbmtM4CEndbZC98VLYknYSD_eYL0etgnHNY1HP1xJapwXxnG7JmISqfy4dFIong6zTLene6I9PBwDi-UgXLX3dxMGYvRCmru3GTY9_zI1a6ppfLFsOQ=w1920-h1080-s-no-gm?authuser=0)](https://vimeo.com/929193249)



## Stringing the Lights

For the fairy lights, the amount you need will depend on two factors:
1. What LED controller are you using and/or how many do you want to use? If you are using the controller with this build, you'll have 4 outputs.
2. How many modules do you want in your array? We recommend creating as many as possible, but you have to make sure your controller has enough outputs. 
3. How long do you want your array to be? Here's our recommendation to get started:
- If you want the display to be 10 pixels high (~1 Meter), you'll need to use one strand of 100 lights
- We'll assume a 4 module array for your first version, where the modules are arranged 2 x 2


# Calculating how many LED's for different heights

The mechanism that holds the LED's in place "hugs" or pinches the LED's on the top or bottom, so to do the math appropriately if you have 10 LEDs in your array, you'll actually need 12 LED per column to make it happen. 

```
x|-|-o-----o-----o-----o-----o-----o-----o-----o-----o-----o----|x|
 |x|----o-----o-----o-----o-----o-----o-----o-----o-----o-----o-|-|x

```

* x: unlit LED
* o: lit LED
* |: edge of the box

The box's thickness is 5cm + the thickness of the box. This is to allow for a 5cm spacing offset. You could design an array without an offset, but we think it looks a little nicer this way - the pixels look a bit more dense. 
