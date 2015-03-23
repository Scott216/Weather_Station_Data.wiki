### Upload weather station data to Weather Underground

This project receives the wireless data that's transmitted by [Davis Vantage Pro](http://www.davisnet.com/weather/products/vantage-pro-professional-weather-stations.asp) wireless weather station (aka ISS - Integrated Sensor Suite) and then sends it to Weather Underground's [Personal Weather Station](http://www.wunderground.com/weatherstation/index.asp) (PWS) network.  

Typically the way someone would send data to Weather Underground is to use a special adapter that connects the Davis console to a PC. Then [software](http://www.davisnet.com/weather/products/weather_product.asp?pnum=06510USB) on the PC would upload the data to Weather Underground.  This project bypasses the console and adapter and just sends it directly to Weather Underground. 

**Hardware**
* [Moteino Transceiver R4](https://lowpowerlab.com/shop/index.php?_route_=moteino-r4), RFM69W, 868/915Mhz, (you don't need the  Flash chip option).  This is basically an [Arduino](http://www.arduino.cc/) Uno and a radio transceiver on the same board.  You can program it with the Arduino IDE.
* [WIZ811MJ Ethernet Module](http://www.sparkfun.com/products/9473) 
* [Barometric Pressure Sensor](https://www.adafruit.com/products/1603)
* Optionally: I have some LEDs to indicate: Power, received good packet from ISS, received bad packet from ISS, successfully uploaded data to Weather Underground

**Libraries**
* [DavisRFM69](https://github.com/dekay/DavisRFM69) - Library that decodes ISS wireless data
* [LowPowerLabs RFM69registers.h](https://github.com/LowPowerLab/RFM69/blob/2d233df459d404583243d0ceb3c7881f8bb43f3f/RFM69registers.h) - don't use the latest rev, use the Jan 2, 2014 version linked here.
* Modified Ethernet & w5100 library - [SurferTim](http://forum.arduino.cc/index.php?action=profile;u=49379) (on the Arduino Forum) modified the Ethernet.h/cpp and w5100.h/cpp files so the user can choose a different slave select pin.  Files can be found here: 
** [Arduino 1.0.5, 1.0.6](http://forum.arduino.cc/index.php?topic=217423.msg1881620#msg1881620)
** [Arduino 1.5.8](http://forum.arduino.cc/index.php?topic=217423.msg1962182#msg1962182)

Most of the hard work to make this possible was done by a guy named DeKay and you can find his many [blog posts](DeKay Blog Posts) on decoding the Davis protocols here: [madscientistlabs.blogspot.com](http://madscientistlabs.blogspot.com/).

A couple changes needed to be made to the standard Arduino v1.05 Ethernet and w5100 libraries. First was to add a feature where the sketch could define a slave select (SS) pin. The standard Arduino library hard coded pin D10 for this, but the Moteino used D10 as the slave select for the radio. Second change was to temporarily disable interrupts while the Ethernet module was uploading data. There was a problem where interrupts from the DavisRFM69 library was interfering with the Ethernet communication and the program was crashing. The modified files are [here in my repo](https://github.com/Scott216/Weather_Station_Data/tree/master/Ethernet%20Lib).<br>
I noticed one of my other projects has some problems with the modified Ethernet library. <br>
The standard Arduino Ethernet and w5100 files that you need to replace are located: <br>
**Windows:** <bR>
C:\Program Files(x86)\Arduino\libraries\Ethernet\ <br>
C:\Program Files(x86)\Arduino\libraries\Ethernet\utility\ <br>
**Mac:**<br>
Applications/Arduino.app (show pkg contents) /Contents/Resources/Java/libraries/Ethernet/ <br>
Applications/Arduino.app (show pkg contents) /Contents/Resources/Java/libraries/Ethernet/utility/ <br>


