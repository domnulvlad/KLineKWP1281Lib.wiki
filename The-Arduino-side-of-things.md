This libraryhas been tested well on the Arduino, MEGA, UNO and Nano (and it will work the same on its counterparts, the Pro Micro and Pro Mini) and on the ESP32 and ESP8266.

Included are two library demos, `connection_test.ino` and `measurement_test.ino`.

## Using the library
Please refer to the included demos for simple usage tutorials.
* An additional hardware serial port is preferred (Serial1, Serial2 etc.), and the demo sketches require at least one additional serial port, as the regular Serial is used for displaying info.
* On the UNO this is solved with the [AltSoftSerial library](https://github.com/PaulStoffregen/AltSoftSerial).
* I was not able to find a suitable software serial library for the ESP8266 so unfortunately it cannot be used for the demos right now. But it works perfectly if the regular Serial is chosen for communication on KWP1281 and, for example, an external display is used to show parameters.
* **If using the standard Serial for KWP1281, the adapter cable must be disconnected to allow sketches to upload, and no calls to ***Serial.print*** (etc.) should be made!**

## Saving memory
If the code does not fit on your selected microcontroller, it is possible to reduce the size of the library by editing the options found at the top of the `KLineKWP1281Lib/src/KLineKWP1281Lib.h` file.
* Comment out the line `#define KWP1281_DEBUG_SUPPORTED` to remove all debugging strings, if you don't plan on using the feature.
* Comment out the line `#define KWP1281_TEXT_TABLE_SUPPORTED` to remove all measurement strings (there is a special type of measurement in a Measuring Block that returns text; disabling this will result in the returned string being `"ENA25!"` if this special type is encountered). You can see these strings in the `KLineKWP1281Lib/src/text_table.h` file.

---

### This page is a work in progress, it will also contain documentation 😁
*All functions are very well documented in the .h and .cpp files of the library.*