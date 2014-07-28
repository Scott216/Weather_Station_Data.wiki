## Upload weather station data to Weather Underground

This project receives the wireless data that's transmitted by Davis Vantage Pro wireless weather station (aka ISS - Integrated Sensor Suite) and then sends it to Weather Underground's Personal Weather Station (PWS) network.  

Typically the way someone would send data to Weather Underground would be to purchase an adapter that connects the Davis console to a PC. Then software on the PC would upload the data to Weather Underground.  

Main Hardware: 
* [Moteino Transceiver](https://lowpowerlab.com/shop/index.php?_route_=moteino-r4), RFM69W, 868/915Mhz, (you don't need the  Flash chip option).
* [WIZ811MJ Ethernet Module](http://www.sparkfun.com/products/9473)
* [Barometric Pressure Sensor](https://www.adafruit.com/products/1603)
* Optionally: I have some LEDs for: Power, received good packet from ISS, received bad packet from ISS, Successfully uploaded data to Weather Underground

Libraries
* [DavisRFM69](https://github.com/dekay/DavisRFM69)
* [RFM69registers.h](https://raw.githubusercontent.com/LowPowerLab/RFM69/master/RFM69registers.h)
* Ethernet - Standard Arduino library that needs to be modified
* w5100 - Standard Arduino library that needs to be modified 

All the hard work to make this possible was done by a guy named DeKay and you can find his many blog posts on decoding the Davis protocols [madscientistlabs.blogspot.com](http://madscientistlabs.blogspot.com/) 