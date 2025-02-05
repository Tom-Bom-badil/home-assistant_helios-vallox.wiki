To talk to each other, computers need a so-called _protocol_, which is something like a 'common language' all connected devices speak and share. Famous protocols are e.g. Modbus, or the Transmission Control Protocol / Internet Protocol (TCP/IP), which every computer is using to communicate with the Internet.

The protocol the Helios / Vallox ventilations are using is similar to Modbus, but not exactly the same (which is the reason we need an own integration for it).

The main characteristics of the Helios / Vallox protocol are:

- Each device has a fixed so-called 'unique address', e.g. 11 for the mainboard of the ventilation device, 21 for the first remote control.<br/>
  In addition, there are so-called broadcast-addresses for groupos of devices; e.g. 10 for all mainboards, 20 for all remotes.

- Each transmission packet has a length of exactly 6 bytes:<br/>
  [start_always_1]   [sender_address]   [receiver_address]    [data1]    [data2]    [checksum]

- If [data1] is 00, its a request, followed by the number/ID of the requested register in [data2].

- If [data1] is not 00, its a response to a request; [data1] contains register number/ID, followed by its value in [data2].

```log
01 21 11 00 a3 d6    FB1>MB1: remote control (21) requests from mainboard (11) the power state (a3)
01 11 21 a3 01 df    MB1>FB1: mainboard (11) replies to remote control (21): power state (a3) is 1
```

  
  








## Regular broadcasts

The mainboard will broadcast the following packets every ~12 seconds to the RS485:
```hex
01 11 20 2b 00 5d      CO2 (upper byte)
01 11 20 2c 00 5e      CO2 (lower byte)
01 11 20 35 94 fb      Supply air temperature
01 11 20 34 9c 02      Exhaust air temperature
01 11 20 32 73 d7      Outdoor air temperature
01 11 20 33 7a df      Extract air temperature
01 11 20 2a 29 85      Max humidity measured
```

Vice versa, each remote will request information for its display from the mainboard every ~5.5 seconds:
```hex
01 2e 11 00 a3 e3      Request A3 (Flags 1: power, CO2, rH, heat recovery, LED's)
01 11 2e a3 09 ec      Response of mainboard
01 2e 11 00 29 69      Request 29 (power status)
01 11 2e 29 1f 88      Response of mainboard
01 2e 11 00 35 75      Request 35 (supply air)
01 11 2e 35 94 09      Response of mainboard
01 2e 11 00 a3 e3      Request A3
01 11 2e a3 09 ec      Response of mainboard
01 2e 11 00 71 b1      Request 71 (Flags 2: Boost settings)
01 11 2e 71 00 b1      Response of mainboard
```


