## The early days

This journey began in late 2013 / early 2014 on a Raspberry Pi Model B, which was connected to my Helios EC 300 Pro using a USB RS485 converter. The Raspberry Pi ran a parallel instance of my home automation system called `smarthome.py`, dedicated solely to the ventilation. It read out data from the ventilation unit using an external Python script.<br/><br/>

Before that, Marcel Tiews, a fellow forum member, had created that [standalone Python script](https://github.com/mtiews/smarthomepy-helios), which provided a solid and robust framework for working with Helios ventilation systems. (I still have no clue where Marcel got all the necessary information from, but am still thankful for that). However, in the beginning, only a few registers could be read or written.<br/><br/>

Then, a single pdf document popped up on the Internet while Googling. In Finnish (_Yikes!_). For a Vallox ventilation system (_Who the h*ck is Vallox?_). But the hex protocol was looking extremely familiar. A friend from Finland, along with the early versions of Google Translate, helped me translate it (for me, it was more 'decoding' than 'translating'; my respect to all people in Finland who have to speak this 'language'). However, this significantly increased the number of known variables and improved our understanding of the protocol as a whole.<br/><br/>

## The improvements

After successfully implementing additional variables and wrapping the standalone script into a fully functional smarthome.py plugin, a new challenge arose: maintaining and synchronizing the parallel home automation on the Raspi instance with the main installation became increasingly cumbersome.<br/><br/>

At some point, I became aware of the `socat` command, which can tunnel a serial connetion through a network. In 2016, I implemented a new approach: the USB-to-serial direct connection on the Raspberry Pi was replaced with a LAN-to-serial setup. This allowed tunneling a socat virtual serial port from the main home automation system directly to the ventilation unit - without a Raspi / USB connection. For the next eight years, this system ran 24/7 without any modifications.<br/><br/>

Soon, other home automation platforms like FHEM, openHAB, and many others adopted the concept, developing their own implementations based on the original smarthome.py script. The idea quickly spread across the community.<br/><br/>

## The latest developments

With my migration from `SmartHomeNG` (the successor to smarthome.py) to `Home Assistant` in 2024, a new challenge emerged: it was easy to read the output of a Python script in HA, but integrating socat into HAOS proved to be quite difficult. It is possible, but only through some not-so-nice hacks (nothing a standard end-user would like to do). As a result, the former plugin was adjusted to replace serial communication with direct socket-based communication, making socat obsolete. Also, it was integrated into the HA general framework, si it is now running as part of HA.<br/><br/>

And here we are - a fully featured Home Assistant integration using sockets!