# Sourcing Materials and Hardware

## LEDs

This may be the toughest to source reliably and cheaply.  There are many similar looking types of LEDs out there, many of them NOT addressable.  Some keys to look out for when searching:

* Use and look for keywords like "Addressable LED", "WS2812" , "WS2811" "RGBIC"
* Look at images of the LEDs - how many wires are there between LEDs? What are the wires labelled?
  * 2 Wires means that they are not addressable and only light up one color (usually white)
  * 3 Wires is almost always going to be correct - look for `Positive Voltage`, `Ground`, and `Data` (or some variation thereof) as the 3 wire labels
  * 4 wires might not be correct, especially if the labels are `Red`, `Green`, `Blue` and something else denoting voltage like `VCC`, `V+`, `5V` or `12V`
* Look to the reviews and videos of other people buying the product.  Can you see video of the LEDs lighting up different colors at the same time?  Sometimes the still photos will show a string of LEDs with many colors, but that is photoshopped and it might be that the whole string is just one color at a time - aka not addressable.

### Suggestions (subject to change / be out of date)

* ([https://www.amazon.com/dp/B0CMZND5Q9](https://www.amazon.com/dp/B0CMZND5Q9))
* ([https://www.amazon.com/dp/B0CMZND5Q9](https://www.amazon.com/dp/B09B7Q1T34))
* ([https://www.amazon.com/dp/B01DC0ITX4](https://www.amazon.com/dp/B01DC0ITX4))
* ([https://www.amazon.com/dp/B0BXKHVM45](https://www.amazon.com/dp/B0BXKHVM45)) - (12VDC)



## Controllers

There are many different types of LED Controllers and many types of DMX controllers.  Only some of them will work for this project and there are only a few that are best suited for it.

* Controllers that go direct from ArtNet / sACN to LED control (sometimes called SPI) and skips the interstitial "Serial DMX" state (aka 3 or 5pin XLR and similar single DMX universe methods)
* Controllers that have Ethernet Input (WiFi is problematic)
* For budgetary reasons, stick with Arduino / ESP32 based solutions like WLED.
* You generally will not need "Long Range / Differential" controllers as the LED start-points are all very close together.

### Suggestions

* WLED Based Controllers with Ethernet
  * [Wasatch Pixels](https://wasatchpixels.com/)
  * [QuinLED](https://quinled.info/)
* [DMXking LeDMX Max](https://dmxking.com/led-pixel-control/ledmx4-max)
* [AlphaPix](https://www.holidaycoro.com/Flex-Expansion-System-Boards-s/2096.htm) / [FalconController](https://pixelcontroller.com) / other "Christmas Light Nerd" controllers
* [Advatek PixLite](https://www.advateklighting.com/)





