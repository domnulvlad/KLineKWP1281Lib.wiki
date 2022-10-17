#### The interface adapter
* The easiest way to obtain an adapter is to modify a VAG-KKL cable, the cheaper the better.
* The cheapest cables often contain a Serial-to-USB chip (commonly WCH-CH340 or FTDI-FT232RL, which we don't need) and a 12V-5V logic level shifter, usually an LM339 comparator.
* In essence, the K-Line diagnostic protocol is a serial interface with 12V logic instead of the usual 5V.

#### Modifying a cable

_For simple cables_, [**Alexander Grau**'s method](http://grauonline.de/wordpress/wp-content/uploads/obd_adapter_arduino.jpg) is the most straightforward.
* The idea is to cut the connection between the level shifter and the USB chip on the TX (transmit line) so it doesn't interfere with our communications.
* The TX (receive line) can be left alone because it has no negative effects on communication.
* The both 5V and 12V power to the cable are necessary, read about power options [here](https://github.com/domnulvlad/KW1281_dv/wiki/Powering-options)... and don't forget the ground!

_It's also possible with more complicated cables_, as [**mkirbst** shows on GitHub](https://github.com/mkirbst/lupo-gti-tripcomputer-kw1281).
* The core idea is the same, but the author chose to cut both data lines.
* In such a cable where RX / TX lines control (or are controlled with) transistors, the wires for the Arduino need to be connected to the same trace that used to lead directly into the USB chip before cutting them.

_My solution_

As I had one of the cheaper interfaces, I chose **Alexander**'s method, but I also wanted to keep and reuse the USB cable for ease of connection to the Arduino.
- Like him, I cut the TX trace, but also the D+ and D- going from the USB cable to the Serial-USB converter chip.
- Next, I soldered the TX line (point on the cut trace, on the LM393's side) to where USB D- previously was (white wire from USB cable), and then the RX line (point on the circuit board connected as close as possible to the LM393 level shifter) to where D+ previously was (green wire from USB cable). Of course, it's your own choice whether RX and TX correspond to D- and D+ or vice-versa, but don't forget which way you chose.
- *Warning*, as with every modified USB cable that isn't actual USB anymore... please don't plug it into a computer after modifying!

#### Photos
My board, before modifying it:
![PCB_front-side_before](https://user-images.githubusercontent.com/64601697/196186615-781282a3-7dae-42bd-a773-d458d1298174.png) 
![PCB_back-side_before](https://user-images.githubusercontent.com/64601697/196186776-271a370c-5a24-46e8-b939-667159e130e5.png)

And afterwards:
![PCB_front-side_after](https://user-images.githubusercontent.com/64601697/196186960-22abe9ca-2497-4bac-9e09-fb2cbda55ccd.png)
![PCB_back-side_after](https://user-images.githubusercontent.com/64601697/196186976-2bea7c2f-8722-4393-8377-5dd0632e1340.png)

