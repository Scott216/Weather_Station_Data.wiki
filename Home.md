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
* [RFM69registers.h](https://raw.githubusercontent.com/LowPowerLab/RFM69/master/RFM69registers.h)
* Ethernet - Standard Arduino library that needs to be modified
* w5100 - Standard Arduino library that needs to be modified 

All the hard work to make this possible was done by a guy named DeKay and you can find his many [blog posts](DeKay Blog Posts) on decoding the Davis protocols here: [madscientistlabs.blogspot.com](http://madscientistlabs.blogspot.com/).

A couple changes needed to be made to the standard Arduino v1.05 Ethernet and w5100 libraries. First was to add a feature where the sketch could define a slave select (SS) pin. The standard Arduino library hard coded pin D10 for this, but the Moteino used D10 as the slave select for the radio. Second change was to temporarily disable interrupts while the Ethernet module was uploading data. There was a problem where interrupts from the DavisRFM69 library was interfering with the Ethernet communication and the program was crashing. The modified files are [here in my repo](https://github.com/Scott216/Weather_Station_Data/tree/master/Ethernet%20Lib).<br>
The modified library works fine for this project, except ethernet client has to be started with dynamic IP, static doesn't work.  I noticed some of my other projects to have some problems with the modified library. <br>
The standard Arduino Ethernet and w5100 files that you need to replace are located: <br>
**Windows:** <bR>
C:\Program Files(x86)\Arduino\libraries\Ethernet\ <br>
C:\Program Files(x86)\Arduino\libraries\Ethernet\utility\ <br>
**Mac:**<br>
Applications/Arduino.app (show pkg contents) /Contents/Resources/Java/libraries/Ethernet/ <br>
Applications/Arduino.app (show pkg contents) /Contents/Resources/Java/libraries/Ethernet/utility/ <br>


