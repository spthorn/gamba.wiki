Processor - [Spark.io](https://www.spark.io/dev-kits) core - ARM controller with CC3000 wifi module. Not cheap, runs around $35, but it's compact and full-featured. *Update - the Spark Photon is now available; faster, smarter, better wifi, and only $19. Works great!

GPS - Ideas? [Sparkfun](https://www.sparkfun.com/pages/GPS_Guide) [Adafruit](https://www.adafruit.com/categories/58) Cheapest is around $40. That drives up the cost of this project! As well as taking up space.

RTC - something like a DS1307 (or even a [kit](http://www.adafruit.com/products/264)). Ideas?

12V adapter - the core (w/out peripherals) pulls 100-300mA, so a battery won't cut it for long. We will use a standard cigarette-lighter type plug to an accessory outlet. Assuming it will power off when the ignition is off.

12V regulator - the core's input regulator is max 6V. Need to step down from 12V. Ideas?

Big Red Switch - minimalist design means only one input device, this big switch. Hopefully I'll be able to disembowel it and fit our hardware inside, with a power cable tail.

Tri-color LED - again, minimalist. Between colors and flashing, we can communicate all that's necessary.

Large capacitor - we want to save the current state of the system when power is removed; this cap will hold voltage long enough to do so.
