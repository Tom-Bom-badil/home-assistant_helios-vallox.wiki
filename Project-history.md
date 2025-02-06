This journey began in late 2013 / early 2014 on a Raspberry Pi Model B, which was connected to my Helios EC 300 Pro using a USB RS485 converter. The Raspberry Pi ran a parallel instance of my home automation system called `smarthome.py`, dedicated solely to the ventilation by reading out the ventilation unit with an external script. Because my fellow forum member Marcel Tiews had created a [stand-alone Python script](https://github.com/mtiews/smarthomepy-helios), that implemented a solid and robust framework to work with Helios ventilation systems (I still have no clue where Marcel got all the necessary information from). So, in the beginning, only a few registers could be handled.

And then, this single document on the Internet popped up. In Finnish language (yikes!). For a Vallox ventilation (who is that?). But hex protocol was looking very familar.

A friend from Finland helped me translate it, which significantly improved my number of known variables, and the understanding of the protocol in general.

After successfully implementing more variables and a wrap-around to make the stand-alone script a full smarthome.py plugin, the idea soon arose to eliminate the parallel home automation instance on the Raspberry Pi, as maintaining and synchronizing it with the main installation required considerable effort.

Googling made me aware of the `socat` command, and in 2016, the idea was implemented: the USB-to-serial direct connection on the Raspberry Pi was replaced with a LAN-to-serial setup, tunneling a socat virtual serial port from the home automation system to the ventilation.

Soon, other home automation systems like FHEM, openHAB, and many others adopted the concept, developing their own implementations based on the original smarthome.py Python script. So, the idea spread out.

With the transition of my entire home automation from SmartHomeNG (the successor to smarthome.py) to Home Assistant in 2024, it became evident that integrating socat into HAOS was rather challenging. Consequently, the script was modified to replace serial communication with direct, socket-based communication, making socat obsolete. And here we go - a fully-featured HA integration with sockets.