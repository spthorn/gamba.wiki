Processor - [Spark.io](https://store.particle.io/) Photon - ARM controller with wifi module. Runs around $20. See [Photon datasheet](https://docs.particle.io/datasheets/photon-datasheet/)

GPS - Ideas? [Sparkfun](https://www.sparkfun.com/pages/GPS_Guide) [Adafruit](https://www.adafruit.com/categories/58) Cheapest is around $40. That drives up the cost of this project! As well as taking up space.

RTC - something like a DS1307 (or even a [kit](http://www.adafruit.com/products/264)). Probably don't need this. Photon has an internal RTC (see [Community](https://community.particle.io/t/photon-vbat-rtc-demonstation/13501)), but it is reset on power down. Can use a battery to Vbat pin, which draws ~3.5uA in standby (powering only the RTC and 4K SRAM). How long would a battery last? Should we always power this project with 12v??

12V adapter - We will use a standard cigarette-lighter type plug to an accessory outlet. Assuming it will power off when the ignition is off. But maybe we don't want that?

12V regulator - Need to step down from 12V to the onboard 3.6VDC-5.5VDC regulator (to Vin). Ideas? Typ. draw is 80mA with 5V @ VIN with Wi-Fi on. See [Operating Conditions](https://docs.particle.io/datasheets/photon-datasheet/#recommended-operating-conditions).

Big Red Switch - minimalist design means only one input device, this big switch. Hopefully I'll be able to disembowel it and fit our hardware inside, with a power cable tail.

Tri-color LED indicator - again, minimalist. Between colors and flashing, we can communicate all that's necessary.

Large capacitor - we want to save the current state of the system when power is removed; this cap will hold voltage long enough to do so.

Wifi - Photon requires 2.4GHz band (with separate SSID from 5GHz, if it's a dual 2.4/5 router). Also, only channels 11 and lower. See [BCM43352A2 docs](https://www.broadcom.com/products/wireless-connectivity/wireless-lan/bcm43362). Note: 802.11a/b/g are fine; 802.11n is dual.